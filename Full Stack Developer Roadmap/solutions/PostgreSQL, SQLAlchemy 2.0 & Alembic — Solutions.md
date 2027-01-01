# PostgreSQL, SQLAlchemy 2.0 & Alembic — Solutions
*Back to note: [[PostgreSQL, SQLAlchemy 2.0 & Alembic]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1 (`ON DELETE SET NULL` Check)

> [!check]- Solution — Ex 1 (`ON DELETE SET NULL` Check)
> ```bash
> rg -n -C 2 "ondelete|ForeignKey|snapshot" backend/alembic/versions/0001_initial.py backend/app/models.py
> ```
> - `ondelete="CASCADE"` wipes historical logs when a parent card/worker is deleted.
> - `ondelete="SET NULL"` + `snapshot_json` keeps completed sessions intact with `node_id = NULL`.
> - **Con-Fin-Ops:** use `RESTRICT` or `SET NULL` on `attendance_logs` / `safety_tickets` so archiving a worker never alters RA billing.


## Solution — Ex 2 (SQLAlchemy 2.0 Models + Alembic)

> [!check]- Solution — Ex 2 (SQLAlchemy 2.0 Models + Alembic)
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
>     id: Mapped[UUID] = mapped_column(primary_key=True, default=uuid4)
>     code: Mapped[str] = mapped_column(String(32), unique=True, nullable=False)
>     name: Mapped[str] = mapped_column(String(120), nullable=False)
>     city: Mapped[str] = mapped_column(String(64), nullable=False)
>     created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())
>
> class Worker(Base):
>     __tablename__ = "workers"
>     id: Mapped[UUID] = mapped_column(primary_key=True, default=uuid4)
>     site_id: Mapped[UUID] = mapped_column(ForeignKey("sites.id", ondelete="RESTRICT"), nullable=False)
>     employee_code: Mapped[str] = mapped_column(String(40), nullable=False)
>     full_name: Mapped[str] = mapped_column(String(120), nullable=False)
>     subcontractor: Mapped[str] = mapped_column(String(120), nullable=False)
>     trade: Mapped[str] = mapped_column(String(48), nullable=False)
>     daily_rate_paise: Mapped[int] = mapped_column(BigInteger, nullable=False)
>     induction_valid_until: Mapped[date] = mapped_column(Date, nullable=False)
>     is_active: Mapped[bool] = mapped_column(default=True, server_default=text("true"), nullable=False)
>     __table_args__ = (
>         UniqueConstraint("site_id", "employee_code", name="uq_worker_site_code"),
>         CheckConstraint("daily_rate_paise > 0", name="ck_worker_rate_positive"),
>     )
>
> class AttendanceLog(Base):
>     __tablename__ = "attendance_logs"
>     id: Mapped[UUID] = mapped_column(primary_key=True, default=uuid4)
>     site_id: Mapped[UUID] = mapped_column(ForeignKey("sites.id", ondelete="RESTRICT"), nullable=False)
>     worker_id: Mapped[UUID] = mapped_column(ForeignKey("workers.id", ondelete="RESTRICT"), nullable=False)
>     work_date: Mapped[date] = mapped_column(Date, nullable=False)
>     status: Mapped[str] = mapped_column(String(12), nullable=False)
>     idempotency_key: Mapped[str] = mapped_column(String(128), unique=True, nullable=False)
>     checked_in_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())
>     reason: Mapped[str | None] = mapped_column(String(120))
>     worker: Mapped[Worker] = relationship()
>     __table_args__ = (
>         CheckConstraint("status IN ('GREEN', 'RED', 'ABSENT')", name="ck_attendance_status"),
>         Index("ix_attendance_site_date", "site_id", "work_date"),
>     )
>
> class SafetyTicket(Base):
>     __tablename__ = "safety_tickets"
>     id: Mapped[UUID] = mapped_column(primary_key=True, default=uuid4)
>     site_id: Mapped[UUID] = mapped_column(ForeignKey("sites.id", ondelete="RESTRICT"), nullable=False)
>     worker_id: Mapped[UUID | None] = mapped_column(ForeignKey("workers.id", ondelete="SET NULL"))
>     camera_id: Mapped[str] = mapped_column(String(64), nullable=False)
>     violation_type: Mapped[str] = mapped_column(String(32), nullable=False)
>     status: Mapped[str] = mapped_column(String(16), nullable=False, server_default="OPEN")
>     snapshot_url: Mapped[str] = mapped_column(String(512), nullable=False)
>     created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())
>     resolved_at: Mapped[datetime | None] = mapped_column(DateTime(timezone=True))
>     __table_args__ = (
>         CheckConstraint("status IN ('OPEN', 'ASSIGNED', 'RESOLVED')", name="ck_ticket_status"),
>         Index("ix_tickets_site_status_created", "site_id", "status", "created_at"),
>     )
> ```
> ```bash
> alembic revision --autogenerate -m "create core confinops tables"
> alembic upgrade head
> alembic current
> ```


## Solution — Ex 3 (Conditional Aggregation Query)

> [!check]- Solution — Ex 3 (Conditional Aggregation Query)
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
>                 case((AttendanceLog.status == "GREEN", Worker.daily_rate_paise), else_=0)
>             ).label("certified_paise"),
>         )
>         .join(Worker, Worker.id == AttendanceLog.worker_id)
>         .where(AttendanceLog.site_id == site_id, AttendanceLog.work_date == work_date)
>         .group_by(Worker.subcontractor, Worker.trade)
>         .order_by(Worker.subcontractor, Worker.trade)
>     )
>     return [dict(row._mapping) for row in db.execute(stmt).all()]
> ```
> Single SQL round-trip (`COUNT(CASE WHEN ... END)`), zero N+1 queries, exact integer paise.

