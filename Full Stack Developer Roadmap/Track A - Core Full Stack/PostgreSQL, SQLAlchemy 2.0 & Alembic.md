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

### Daily milestones

- [ ] **Day 1 (~45 min) — Relational Keys, Constraints & Normalization:** Watch the keys, foreign-key actions (`CASCADE` vs `SET NULL`), and normalization chapters of [Relational Database Design — Full Course (freeCodeCamp)](https://www.youtube.com/watch?v=26ls5lNiijk) (~25 min) + `CREATE TABLE`, `GROUP BY`, and aggregates in [PostgreSQL Full Course — freeCodeCamp (4h)](https://www.youtube.com/watch?v=qw--VYLpxG4) (or the newer [PostgreSQL Beginner Tutorial](https://www.youtube.com/watch?v=SpfIwlAYaKk)) (~20 min).
	- **Learn specifically:** Why `ON DELETE SET NULL` protects historical logs when a parent card/template is deleted, and why money belongs in `BIGINT` paise or `NUMERIC(14, 2)`.
	- **Done when:** You inspect `0001_initial.py` and confirm how SCARF protects workout snapshots (**Ex 1**).
- [ ] **Day 2 (~45 min) — SQLAlchemy 2.0 Models & Alembic Autogenerate:** Watch [FastAPI Part 15: PostgreSQL & Alembic (Corey Schafer)](https://www.youtube.com/watch?v=e8NnDz8uT7o) (~20 min), the `Mapped[...]` / `select()` setup in [FastAPI with SQLAlchemy 2, Alembic & Postgres](https://www.youtube.com/watch?v=gg7AX1iRnmg) (~15 min), and [Alembic Intro — Migrations & Autogenerate](https://www.youtube.com/watch?v=i9RX03zFDHU) (~10 min).
	- **Learn specifically:** How `target_metadata = Base.metadata` in `alembic/env.py` drives `--autogenerate`, and why you MUST manually inspect generated migration files before running `upgrade head`.
	- **Done when:** You create and migrate all 4 Con-Fin-Ops tables (**Ex 2**) and run the daily headcount aggregation query (**Ex 3**).

### Try it

- [ ] Inspect `backend/alembic/versions/0001_initial.py` in `scarf-platform` and note how `ON DELETE SET NULL` protects workout history.

> [!check]- Solution — Ex 1 (Inspecting `ON DELETE SET NULL` & History Protection)
> Run inside `~/dev/scarf-platform`:
> ```bash
> rg -n -C 2 "ondelete|ForeignKey|snapshot" backend/alembic/versions/0001_initial.py backend/app/models.py
> ```
> **Why `ON DELETE SET NULL` matters (vs `CASCADE`):**
> - **Bad (`ondelete="CASCADE"`):** Trainer deletes a program node/exercise card → PostgreSQL silently wipes every historical completed workout row referencing that node! Client PR history vanishes.
> - **Good (`ondelete="SET NULL"` + `snapshot_json`):** The foreign key `node_id` becomes `NULL`, while the logged session retains its immutable `snapshot_json` (exercise name, prescribed sets/reps/load at completion time).
> - **Same rule in Gaurav's Startup:** On `attendance_logs` and `safety_tickets`, use `RESTRICT` or `SET NULL` (never `CASCADE` delete from `workers` or `sites`) so deleting/archiving a worker never alters certified RA billing history!

- [ ] Design 4 normalized tables for Gaurav's Startup: `sites`, `workers`, `attendance_logs`, and `safety_tickets` — generate and apply your first Alembic migration (`alembic upgrade head`).

> [!check]- Solution — Ex 2 (SQLAlchemy 2.0 Models + Alembic Commands)
> Save as `backend/app/models.py`:
> ```python
> from datetime import date, datetime
> from uuid import UUID, uuid4
> from sqlalchemy import (
>     BigInteger, CheckConstraint, Date, DateTime, ForeignKey,
>     Index, String, UniqueConstraint, func, text,
> )
> from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship
>
> class Base(DeclarativeBase):
>     pass
>
> class Site(Base):
>     __tablename__ = "sites"
>
>     id: Mapped[UUID] = mapped_column(primary_key=True, default=uuid4)
>     code: Mapped[str] = mapped_column(String(32), unique=True, nullable=False)
>     name: Mapped[str] = mapped_column(String(120), nullable=False)
>     city: Mapped[str] = mapped_column(String(64), nullable=False)
>     created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())
>
> class Worker(Base):
>     __tablename__ = "workers"
>
>     id: Mapped[UUID] = mapped_column(primary_key=True, default=uuid4)
>     site_id: Mapped[UUID] = mapped_column(ForeignKey("sites.id", ondelete="RESTRICT"), nullable=False)
>     employee_code: Mapped[str] = mapped_column(String(40), nullable=False)
>     full_name: Mapped[str] = mapped_column(String(120), nullable=False)
>     subcontractor: Mapped[str] = mapped_column(String(120), nullable=False)
>     trade: Mapped[str] = mapped_column(String(48), nullable=False)  # mason | carpenter | mep
>     daily_rate_paise: Mapped[int] = mapped_column(BigInteger, nullable=False)
>     induction_valid_until: Mapped[date] = mapped_column(Date, nullable=False)
>     is_active: Mapped[bool] = mapped_column(default=True, server_default=text("true"), nullable=False)
>
>     __table_args__ = (
>         UniqueConstraint("site_id", "employee_code", name="uq_worker_site_code"),
>         CheckConstraint("daily_rate_paise > 0", name="ck_worker_rate_positive"),
>     )
>
> class AttendanceLog(Base):
>     __tablename__ = "attendance_logs"
>
>     id: Mapped[UUID] = mapped_column(primary_key=True, default=uuid4)
>     site_id: Mapped[UUID] = mapped_column(ForeignKey("sites.id", ondelete="RESTRICT"), nullable=False)
>     worker_id: Mapped[UUID] = mapped_column(ForeignKey("workers.id", ondelete="RESTRICT"), nullable=False)
>     work_date: Mapped[date] = mapped_column(Date, nullable=False)
>     status: Mapped[str] = mapped_column(String(12), nullable=False)  # GREEN | RED | ABSENT
>     idempotency_key: Mapped[str] = mapped_column(String(128), unique=True, nullable=False)
>     checked_in_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())
>     reason: Mapped[str | None] = mapped_column(String(120))
>
>     worker: Mapped[Worker] = relationship()
>
>     __table_args__ = (
>         CheckConstraint("status IN ('GREEN', 'RED', 'ABSENT')", name="ck_attendance_status"),
>         Index("ix_attendance_site_date", "site_id", "work_date"),
>     )
>
> class SafetyTicket(Base):
>     __tablename__ = "safety_tickets"
>
>     id: Mapped[UUID] = mapped_column(primary_key=True, default=uuid4)
>     site_id: Mapped[UUID] = mapped_column(ForeignKey("sites.id", ondelete="RESTRICT"), nullable=False)
>     worker_id: Mapped[UUID | None] = mapped_column(ForeignKey("workers.id", ondelete="SET NULL"))
>     camera_id: Mapped[str] = mapped_column(String(64), nullable=False)
>     violation_type: Mapped[str] = mapped_column(String(32), nullable=False)
>     status: Mapped[str] = mapped_column(String(16), nullable=False, server_default="OPEN")
>     snapshot_url: Mapped[str] = mapped_column(String(512), nullable=False)
>     created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())
>     resolved_at: Mapped[datetime | None] = mapped_column(DateTime(timezone=True))
>
>     __table_args__ = (
>         CheckConstraint("status IN ('OPEN', 'ASSIGNED', 'RESOLVED')", name="ck_ticket_status"),
>         Index("ix_tickets_site_status_created", "site_id", "status", "created_at"),
>     )
> ```
> **Generate & apply migration (in `backend/`):**
> ```bash
> alembic revision --autogenerate -m "create core confinops tables"
> # Inspect the generated file in alembic/versions/ before applying!
> alembic upgrade head
> alembic current
> ```

- [ ] Write a single SQLAlchemy 2.0 query returning daily `GREEN / RED / ABSENT` headcount grouped by `subcontractor` and `trade`.

> [!check]- Solution — Ex 3 (Single SQLAlchemy 2.0 Conditional Aggregation Query)
> ```python
> from datetime import date
> from uuid import UUID
> from sqlalchemy import case, func, select
> from sqlalchemy.orm import Session
> from app.models import AttendanceLog, Worker
>
> def daily_headcount_by_subcontractor_trade(
>     db: Session,
>     site_id: UUID,
>     work_date: date,
> ) -> list[dict]:
>     stmt = (
>         select(
>             Worker.subcontractor,
>             Worker.trade,
>             func.count(case((AttendanceLog.status == "GREEN", 1))).label("green"),
>             func.count(case((AttendanceLog.status == "RED", 1))).label("red"),
>             func.count(case((AttendanceLog.status == "ABSENT", 1))).label("absent"),
>             func.sum(
>                 case(
>                     (AttendanceLog.status == "GREEN", Worker.daily_rate_paise),
>                     else_=0,
>                 )
>             ).label("certified_paise"),
>         )
>         .join(Worker, Worker.id == AttendanceLog.worker_id)
>         .where(
>             AttendanceLog.site_id == site_id,
>             AttendanceLog.work_date == work_date,
>         )
>         .group_by(Worker.subcontractor, Worker.trade)
>         .order_by(Worker.subcontractor, Worker.trade)
>     )
>     return [dict(row._mapping) for row in db.execute(stmt).all()]
> ```
> **Why this beats Python loops:** PostgreSQL returns all 3 status counts **and** certified payroll in integer paise in **one single round-trip** using `COUNT(CASE WHEN ... END)` — zero N+1 queries and zero floating-point rounding bugs.

---

← [[FastAPI, Pydantic v2 & REST Design]]  |  **Next:** [[Auth, RBAC, Security & Firewalls]] — Lock down every endpoint, cookie, secret, and tenant boundary using OWASP-grade security.
