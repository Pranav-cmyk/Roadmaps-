# PostgreSQL, SQLAlchemy 2.0 & Alembic

Both startups manage **relational, auditable truth** — SCARF freezes workout snapshots so deleting canvas cards never erases client history, and Gaurav's Startup computes **certified RA billing** from immutable check-in and ticket logs.

In SQLAlchemy 2.0, prefer explicit `select()` + `.where()` statements over legacy `.query()` calls, push aggregations (`GROUP BY`, `SUM`) to PostgreSQL instead of Python loops, and manage **every** schema change through versioned **Alembic** migrations (never `create_all()` in production!).

```python
stmt = (
    select(AttendanceLog.trade, func.count(AttendanceLog.id))
    .where(AttendanceLog.site_id == site_id, AttendanceLog.status == "GREEN")
    .group_by(AttendanceLog.trade)
)
```
When storing money (**₹** in RA billing / Leakage Shield) never use floats — store **integer paise** or PostgreSQL `NUMERIC(14, 2)` so rounding bugs can never skew an invoice.

**Read / clone:** [FastAPI SQL Tutorial](https://fastapi.tiangolo.com/tutorial/sql-databases/) · [SCARF `models.py` & `alembic/`](https://github.com/Pranav-cmyk/scarf-platform)

### Watch & learn

1. **PostgreSQL From Zero:** Watch [PostgreSQL Full Course — freeCodeCamp (4h)](https://www.youtube.com/watch?v=qw--VYLpxG4) (or the newer [PostgreSQL Beginner Tutorial](https://www.youtube.com/watch?v=SpfIwlAYaKk)).
2. **SQLAlchemy 2.0 & Migrations:** Follow [FastAPI Part 15: PostgreSQL & Alembic (Corey Schafer)](https://www.youtube.com/watch?v=e8NnDz8uT7o), [FastAPI with SQLAlchemy 2, Alembic & Postgres](https://www.youtube.com/watch?v=gg7AX1iRnmg), and [Alembic Intro — Migrations & Autogenerate](https://www.youtube.com/watch?v=i9RX03zFDHU).
3. **Schema Design Rigor:** Watch [Relational Database Design — Full Course (freeCodeCamp)](https://www.youtube.com/watch?v=26ls5lNiijk) for keys, constraints, and normalization.

### Try it

- [ ] Inspect `backend/alembic/versions/0001_initial.py` in `scarf-platform` and note how `ON DELETE SET NULL` protects workout history.
- [ ] Design 4 normalized tables for Gaurav's Startup: `sites`, `workers`, `attendance_logs`, and `safety_tickets` — generate and apply your first Alembic migration (`alembic upgrade head`).
- [ ] Write a single SQLAlchemy 2.0 query returning daily `GREEN / RED / ABSENT` headcount grouped by `subcontractor` and `trade`.

---

← [[FastAPI, Pydantic v2 & REST Design]]  |  **Next:** [[Auth, RBAC, Security & Firewalls]] — Lock down every endpoint, cookie, secret, and tenant boundary using OWASP-grade security.
