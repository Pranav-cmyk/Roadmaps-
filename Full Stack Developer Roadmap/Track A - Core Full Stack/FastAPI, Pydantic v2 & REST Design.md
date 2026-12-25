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

### Watch & learn

1. **Flagship 19-Hour Build-Along:** Work through [Python API Development (FastAPI, Pydantic, SQLAlchemy, Postgres, Auth, Pytest, Docker) — freeCodeCamp](https://www.youtube.com/watch?v=0sOvCWFmrtA) (companion outline on [freeCodeCamp News](https://www.freecodecamp.org/news/creating-apis-with-python-free-19-hour-course/)).
2. **Quick Modern Refresher:** Use [FastAPI + SQLAlchemy 2 + Alembic + Postgres](https://www.youtube.com/watch?v=gg7AX1iRnmg) for up-to-date Python 3.12+ patterns.

### Try it

- [ ] Read `backend/app/routers/programs.py` and `coaching.py` in `scarf-platform` and trace how `deps.py` injects the current user and DB session.
- [ ] Build a clean `/api/events` POST + GET endpoint in FastAPI using strict Pydantic v2 validation and verify `/docs` (OpenAPI) rejects `confidence=1.5` with `422`.
- [ ] Add a `/api/ready` endpoint that executes `SELECT 1` on PostgreSQL and returns `503` if the DB is unreachable.

---

← [[02. Glodon Benchmark & Con-Fin-Ops Spec]]  |  **Next:** [[PostgreSQL, SQLAlchemy 2.0 & Alembic]] — Persist those validated FastAPI payloads safely in PostgreSQL with SQLAlchemy 2.0 and Alembic.
