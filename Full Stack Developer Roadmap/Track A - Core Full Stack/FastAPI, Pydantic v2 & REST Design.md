# FastAPI, Pydantic v2 & REST Design

FastAPI already drives `scarf-platform/backend` and will drive **Gaurav's Startup** API too. Thinking in clean **typed schemas, explicit status codes, and thin route handlers** keeps both codebases maintainable as they grow from MVP to multi-site production.

```python
from pydantic import BaseModel, Field

class SafetyEventIn(BaseModel):
    site_id: str
    camera_id: str
    violation_type: str  # "no_helmet" | "no_vest" | "zone_intrusion"
    confidence: float = Field(ge=0.0, le=1.0)
    snapshot_url: str
```
Keep routes thin: validate with Pydantic → call a service/domain helper (`analytics.py`, `billing.py`) → commit inside one DB session dependency → return typed output schemas. Use `409 Conflict` for optimistic concurrency (exactly like SCARF's `expected_version` canvas save!) and distinguish **liveness** (`/api/health`) from **readiness** (actual PostgreSQL ping).

**Read / clone:** [FastAPI SQL Databases Guide](https://fastapi.tiangolo.com/tutorial/sql-databases/) · [SCARF Backend Routers](https://github.com/Pranav-cmyk/scarf-platform)

### Daily milestones

- [ ] **Day 1 (~40 min) — FastAPI Routing, Pydantic v2 & Status Codes:** Work through the intro, path operations, Pydantic schema validation, and HTTPException chapters of [Python API Development (FastAPI, Pydantic, SQLAlchemy, Postgres, Auth, Pytest, Docker) — freeCodeCamp](https://www.youtube.com/watch?v=0sOvCWFmrtA) (use the companion outline on [freeCodeCamp News](https://www.freecodecamp.org/news/creating-apis-with-python-free-19-hour-course/) to jump directly to those sections).
	- **Learn specifically:** How Pydantic v2 enforces `Literal` enums, `Field(ge=0, le=1)` bounds, and `model_config = ConfigDict(from_attributes=True)` to return `422 Unprocessable Entity` automatically before your route runs.
	- **Done when:** You build `POST /api/events` + `GET /api/events` and verify `confidence=1.5` returns `422` in `/docs` (**Ex 2**).
- [ ] **Day 2 (~35 min) — Modern Dependencies, Lifespan & DB Wiring:** Watch [FastAPI + SQLAlchemy 2 + Alembic + Postgres](https://www.youtube.com/watch?v=gg7AX1iRnmg) focusing on Python 3.12+ typed `Annotated[..., Depends(...)]` dependencies and router composition.
	- **Learn specifically:** The difference between stateless liveness (`/api/health`) and DB-aware readiness (`/api/ready`), plus how `deps.py` keeps auth and session cleanup DRY across every router.
	- **Done when:** You trace `programs.py`, `coaching.py`, and `deps.py` (**Ex 1**) and ship `/api/ready` returning `503` when Postgres is down (**Ex 3**).

### Try it

- [ ] Read `backend/app/routers/programs.py` and `coaching.py` in `scarf-platform` and trace how `deps.py` injects the current user and DB session.

> [!check]- Solution — Ex 1 (`deps.py` Injection Pattern & Trace Checklist)
> Run this quick command inside `~/dev/scarf-platform` to inspect the exact signatures and dependencies:
> ```bash
> rg -n "def |Depends\(|409|expected_version" backend/app/deps.py backend/app/routers/programs.py backend/app/routers/coaching.py
> ```
> **Reference `deps.py` pattern (shared by SCARF & Con-Fin-Ops):**
> ```python
> from collections.abc import Generator
> from typing import Annotated
> from fastapi import Depends, HTTPException, Request, status
> from sqlalchemy.orm import Session
> from app.db import SessionLocal
>
> def get_db() -> Generator[Session, None, None]:
>     db = SessionLocal()
>     try:
>         yield db
>     finally:
>         db.close()
>
> DbDep = Annotated[Session, Depends(get_db)]
>
> def get_current_user(request: Request, db: DbDep):
>     token = request.cookies.get("access_token")
>     if not token:
>         raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="Not authenticated")
>     # Decode JWT -> fetch User from DB -> verify active
>     return _load_user_from_token(token, db)
>
> CurrentUser = Annotated[object, Depends(get_current_user)]
> ```
> **Trace checklist to verify in both routers:**
> 1. Every route declares `db: DbDep` and `user: CurrentUser` — never constructs `SessionLocal()` inside a handler.
> 2. Ownership check happens immediately in the query (`WHERE trainer_id = :uid`).
> 3. Optimistic-concurrency updates compare `expected_version` and raise `HTTPException(409, "Version conflict — reload and retry")` on mismatch.
> 4. Heavy business logic lives in service helpers (`analytics.py`, `billing.py`), keeping route handlers short and readable.

- [ ] Build a clean `/api/events` POST + GET endpoint in FastAPI using strict Pydantic v2 validation and verify `/docs` (OpenAPI) rejects `confidence=1.5` with `422`.

> [!check]- Solution — Ex 2 (Strict Pydantic v2 `POST/GET /api/events`)
> Save as `backend/app/routers/events.py` (or run standalone with `uvicorn events:app --reload`):
> ```python
> from datetime import datetime, timezone
> from typing import Annotated, Literal
> from uuid import UUID, uuid4
>
> from fastapi import APIRouter, FastAPI, Query, status
> from pydantic import BaseModel, ConfigDict, Field, HttpUrl
>
> ViolationType = Literal["no_helmet", "no_vest", "zone_intrusion"]
>
> class SafetyEventIn(BaseModel):
>     model_config = ConfigDict(extra="forbid", str_strip_whitespace=True)
>
>     site_id: str = Field(min_length=1, max_length=64)
>     camera_id: str = Field(min_length=1, max_length=64)
>     violation_type: ViolationType
>     confidence: float = Field(ge=0.0, le=1.0)
>     snapshot_url: HttpUrl
>
> class SafetyEventOut(BaseModel):
>     model_config = ConfigDict(from_attributes=True)
>
>     id: UUID
>     site_id: str
>     camera_id: str
>     violation_type: ViolationType
>     confidence: float
>     snapshot_url: str
>     created_at: datetime
>
> router = APIRouter(prefix="/api/events", tags=["events"])
> _STORE: list[SafetyEventOut] = []  # Swap with SQLAlchemy Session in production
>
> @router.post("", response_model=SafetyEventOut, status_code=status.HTTP_201_CREATED)
> def create_event(payload: SafetyEventIn) -> SafetyEventOut:
>     event = SafetyEventOut(
>         id=uuid4(),
>         site_id=payload.site_id,
>         camera_id=payload.camera_id,
>         violation_type=payload.violation_type,
>         confidence=payload.confidence,
>         snapshot_url=str(payload.snapshot_url),
>         created_at=datetime.now(timezone.utc),
>     )
>     _STORE.append(event)
>     return event
>
> @router.get("", response_model=list[SafetyEventOut])
> def list_events(
>     site_id: str | None = None,
>     limit: Annotated[int, Query(ge=1, le=200)] = 50,
> ) -> list[SafetyEventOut]:
>     items = [e for e in _STORE if site_id is None or e.site_id == site_id]
>     return list(reversed(items))[:limit]
>
> app = FastAPI(title="Con-Fin-Ops API")
> app.include_router(router)
> ```
> **Verify rejection of `confidence=1.5` (`422`) and valid creation (`201`):**
> ```bash
> # Expect HTTP 422 Unprocessable Entity
> curl -i -X POST http://localhost:8000/api/events \
>   -H "Content-Type: application/json" \
>   -d '{"site_id":"site-a","camera_id":"cam-01","violation_type":"no_helmet","confidence":1.5,"snapshot_url":"https://cdn.example.invalid/snap1.jpg"}'
>
> # Expect HTTP 201 Created
> curl -i -X POST http://localhost:8000/api/events \
>   -H "Content-Type: application/json" \
>   -d '{"site_id":"site-a","camera_id":"cam-01","violation_type":"no_helmet","confidence":0.92,"snapshot_url":"https://cdn.example.invalid/snap1.jpg"}'
> ```

- [ ] Add a `/api/ready` endpoint that executes `SELECT 1` on PostgreSQL and returns `503` if the DB is unreachable.

> [!check]- Solution — Ex 3 (Liveness vs DB-Aware Readiness Probe)
> ```python
> import logging
> from typing import Annotated
> from fastapi import APIRouter, Depends, HTTPException, status
> from sqlalchemy import text
> from sqlalchemy.exc import SQLAlchemyError
> from sqlalchemy.orm import Session
> from app.deps import get_db
>
> logger = logging.getLogger(__name__)
> router = APIRouter(prefix="/api", tags=["health"])
>
> @router.get("/health")
> def health() -> dict[str, str]:
>     """Liveness probe: process is running (no external deps)."""
>     return {"status": "ok"}
>
> @router.get("/ready")
> def ready(db: Annotated[Session, Depends(get_db)]) -> dict[str, str]:
>     """Readiness probe: confirms PostgreSQL accepts queries."""
>     try:
>         db.execute(text("SELECT 1"))
>     except SQLAlchemyError as exc:
>         logger.warning("Readiness DB check failed: %s", exc)
>         raise HTTPException(
>             status_code=status.HTTP_503_SERVICE_UNAVAILABLE,
>             detail="database_unavailable",
>         ) from exc
>     return {"status": "ready", "database": "ok"}
> ```
> **Test failure path locally:**
> ```bash
> docker compose stop postgres
> curl -i http://localhost/api/health  # Still 200 {"status":"ok"}
> curl -i http://localhost/api/ready   # Returns 503 {"detail":"database_unavailable"}
> docker compose start postgres
> curl -i http://localhost/api/ready   # Returns 200 {"status":"ready","database":"ok"}
> ```

---

← [[02. Glodon Benchmark & Con-Fin-Ops Spec]]  |  **Next:** [[PostgreSQL, SQLAlchemy 2.0 & Alembic]] — Persist those validated FastAPI payloads safely in PostgreSQL with SQLAlchemy 2.0 and Alembic.
