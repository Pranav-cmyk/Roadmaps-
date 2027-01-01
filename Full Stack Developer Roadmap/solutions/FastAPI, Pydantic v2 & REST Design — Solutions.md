# FastAPI, Pydantic v2 & REST Design — Solutions
*Back to note: [[FastAPI, Pydantic v2 & REST Design]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 2 (`POST/GET /api/events`)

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


## Solution — Ex 1 (`deps.py` Injection Pattern)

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


## Solution — Ex 3 (Liveness vs Readiness Probe)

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

