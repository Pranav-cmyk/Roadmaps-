# FastAPI, Pydantic v2 & REST Design

FastAPI drives `scarf-platform/backend` and **Gaurav's Startup** API. Keep route handlers thin — validate input with Pydantic v2 (schema checker), call a service helper (`analytics.py`, `billing.py`), commit inside one dependency-injected DB session, and return typed output schemas — while using `409 Conflict` for simultaneous edits and separating **liveness** (`/api/health`) from **readiness** (`SELECT 1`).

```python
from pydantic import BaseModel, Field

class SafetyEventIn(BaseModel):
    site_id: str
    camera_id: str
    violation_type: str  # "no_helmet" | "no_vest" | "zone_intrusion"
    confidence: float = Field(ge=0.0, le=1.0)
    snapshot_url: str
```

**Read / clone:** [FastAPI SQL Databases Guide](https://fastapi.tiangolo.com/tutorial/sql-databases/) · [SCARF Backend Routers](https://github.com/Pranav-cmyk/scarf-platform)

### Terms used here

| Term / Symbol | Plain-English meaning |
|---|---|
| `FastAPI` | High-speed Python framework built on ASGI for typed web APIs |
| `ASGI` | Asynchronous Server Gateway Interface — modern Python async web standard |
| `REST` | Representational State Transfer — URL + HTTP verb (`GET`/`POST`) API design |
| `Pydantic v2` | Python library validating request/response JSON shapes automatically |
| `DTO` / schema | Data Transfer Object (`SafetyEventIn`/`Out`) defining exact API input/output |
| `Literal` | Python type restricting a string field to an exact list of allowed values |
| `Field(ge=0, le=1)` | Pydantic constraint (`ge` = greater/equal, `le` = less/equal) |
| `from_attributes=True` | Lets Pydantic convert SQLAlchemy DB objects directly into JSON responses |
| `extra="forbid"` | Rejects unexpected unknown JSON keys instead of silently ignoring them |
| `HttpUrl` | Pydantic validator ensuring a field is a properly formatted `http(s)://` URL |
| `UUID` | Universally Unique Identifier — random 128-bit ID (harder to guess than `1, 2, 3`) |
| `Annotated[..., Depends(...)]` | FastAPI dependency injection — wires DB sessions/auth cleanly into routes |
| `DRY` | Don't Repeat Yourself — share common logic in `deps.py` instead of copy-pasting |
| `HTTPException` | FastAPI error raised to return a specific HTTP status code and JSON message |
| `OpenAPI` / `/docs` | Auto-generated interactive Swagger API docs created by FastAPI |
| `liveness` (`/api/health`) | Probe checking only "is the Python process still running?" |
| `readiness` (`/api/ready`) | Probe checking "can the API actually reach PostgreSQL (`SELECT 1`)?" |
| `optimistic concurrency` | Passing `expected_version` so stale writes fail safely instead of overwriting |
| `201` / `401` / `409` / `422` / `503` | Created / Unauthorized / Conflict / Validation Error / Service Unavailable |
| `DB` / `SQLAlchemy` | Database / Python ORM talking to PostgreSQL |
| `ORM` | Object-Relational Mapper — maps Python classes to database tables |

---

### Daily milestones

#### Day 1 (~40 min) — Routing, Pydantic v2 & Status Codes

- [ ] Watch [Python API Development (FastAPI, Pydantic, SQLAlchemy, Postgres, Auth, Pytest, Docker) — freeCodeCamp](https://www.youtube.com/watch?v=0sOvCWFmrtA) (outline: [freeCodeCamp News](https://www.freecodecamp.org/news/creating-apis-with-python-free-19-hour-course/) — intro, schemas, `HTTPException`).
- [ ] Practice `Literal`, `Field(ge=0, le=1)` (bounds check), `from_attributes=True`, and auto `422` (validation error).
- [ ] Build `POST/GET /api/events` and verify `confidence=1.5` returns `422` (**Ex 2**).

> **Why it matters:** Strict Pydantic schemas stop malformed camera/gate payloads right at the door so bad data never reaches PostgreSQL or billing math.

**Try it:**

- [ ] Build a clean `/api/events` POST + GET endpoint in FastAPI using strict Pydantic v2 validation and verify `/docs` (OpenAPI interactive UI) rejects `confidence=1.5` with `422` (Validation Error).

> [!check]- Solution — Ex 2 (`POST/GET /api/events`)
> ```python
> from datetime import datetime, timezone
> from typing import Annotated, Literal
> from uuid import UUID, uuid4
> from fastapi import APIRouter, FastAPI, Query, status
> from pydantic import BaseModel, ConfigDict, Field, HttpUrl
>
> ViolationType = Literal["no_helmet", "no_vest", "zone_intrusion"]
>
> class SafetyEventIn(BaseModel):
>     model_config = ConfigDict(extra="forbid", str_strip_whitespace=True)
>     site_id: str = Field(min_length=1, max_length=64)
>     camera_id: str = Field(min_length=1, max_length=64)
>     violation_type: ViolationType
>     confidence: float = Field(ge=0.0, le=1.0)
>     snapshot_url: HttpUrl
>
> class SafetyEventOut(BaseModel):
>     model_config = ConfigDict(from_attributes=True)
>     id: UUID
>     site_id: str
>     camera_id: str
>     violation_type: ViolationType
>     confidence: float
>     snapshot_url: str
>     created_at: datetime
>
> router = APIRouter(prefix="/api/events", tags=["events"])
> _STORE: list[SafetyEventOut] = []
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
> ```bash
> curl -i -X POST http://localhost:8000/api/events -H "Content-Type: application/json" \
>   -d '{"site_id":"site-a","camera_id":"cam-01","violation_type":"no_helmet","confidence":1.5,"snapshot_url":"https://cdn.example.invalid/snap1.jpg"}' # 422
> curl -i -X POST http://localhost:8000/api/events -H "Content-Type: application/json" \
>   -d '{"site_id":"site-a","camera_id":"cam-01","violation_type":"no_helmet","confidence":0.92,"snapshot_url":"https://cdn.example.invalid/snap1.jpg"}' # 201
> ```

#### Day 2 (~35 min) — Typed Dependencies & DB Probes

- [ ] Watch [FastAPI + SQLAlchemy 2 + Alembic + Postgres](https://www.youtube.com/watch?v=gg7AX1iRnmg) (`Annotated[..., Depends(...)]`, routers).
- [ ] Separate `/api/health` (liveness) vs `/api/ready` (readiness) and keep `deps.py` DRY (Don't Repeat Yourself).
- [ ] Trace `programs.py`/`coaching.py`/`deps.py` (**Ex 1**) and ship `/api/ready` returning `503` (Service Unavailable) when Postgres is down (**Ex 3**).

> **Why it matters:** Load balancers and Docker need a real DB readiness probe (`SELECT 1`) so they stop sending user traffic to a container that lost its database.

**Try it:**

- [ ] Read `backend/app/routers/programs.py` and `coaching.py` in `scarf-platform` and trace how `deps.py` injects the current user and DB session (`Depends`).

> [!check]- Solution — Ex 1 (`deps.py` Injection Pattern)
> ```bash
> rg -n "def |Depends\(|409|expected_version" backend/app/deps.py backend/app/routers/programs.py backend/app/routers/coaching.py
> ```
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
>     return _load_user_from_token(token, db)
>
> CurrentUser = Annotated[object, Depends(get_current_user)]
> ```
> **Check:** `db: DbDep` + `user: CurrentUser` (no raw `SessionLocal()`), ownership in `WHERE`, `expected_version` raises `409`, logic in services.

- [ ] Add a `/api/ready` endpoint that executes `SELECT 1` on PostgreSQL and returns `503` (Service Unavailable) if the DB is unreachable.

> [!check]- Solution — Ex 3 (Liveness vs Readiness Probe)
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
>     return {"status": "ok"}
>
> @router.get("/ready")
> def ready(db: Annotated[Session, Depends(get_db)]) -> dict[str, str]:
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
> ```bash
> docker compose stop postgres
> curl -i http://localhost/api/health  # 200 {"status":"ok"}
> curl -i http://localhost/api/ready   # 503 {"detail":"database_unavailable"}
> docker compose start postgres
> curl -i http://localhost/api/ready   # 200 {"status":"ready","database":"ok"}
> ```

---

← [[02. Glodon Benchmark & Con-Fin-Ops Spec]]  |  **Next:** [[PostgreSQL, SQLAlchemy 2.0 & Alembic]] — Persist those validated FastAPI payloads safely in PostgreSQL with SQLAlchemy 2.0 and Alembic.
