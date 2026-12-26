# Trainer-Client Comms & Notifications

Anchor feedback directly to **program cards, sessions, and check-ins** instead of external chat apps:
- **Session-threaded comments** in Postgres (`session_id`, `author_id`, `body`, `created_at`)
- **Polling or SSE** for v1 notifications before WebSockets
- **Form-check video links/uploads** with Nginx size caps

**Read / clone:** [SCARF `routers/coaching.py` & `routers/client.py`](https://github.com/Pranav-cmyk/scarf-platform)

### Daily milestones

- [ ] **Day 1 (~35 min) — Real-Time Notifications & WS:** [The BEST Way to Build Real-Time Notifications (FastAPI)](https://www.youtube.com/watch?v=MFg6Oi805wA) (~20 min) + [How WebSockets Work — FastAPI & Python](https://www.youtube.com/watch?v=jQMl8E9hUp8) (`accept`, `receive_json`, `WebSocketDisconnect`, ~15 min). *Focus:* polling/SSE vs WS; durable Postgres rows. *Done:* migrate `session_comments` + `notifications` (**Ex 1**).
- [ ] **Day 2 (~35 min) — Auth Channels & Scoping:** [Build a Secure WebSocket System in Python (JWT Auth)](https://www.youtube.com/watch?v=wIbybhfvkVE) (verify JWT before `accept()`, scope by `(trainer_id, client_id)`). *Focus:* assert `user.id IN (session.client_id, session.trainer_id)` on every route. *Done:* wire Readiness prompt (**Ex 2**) & isolation test (**Ex 3**).

### Try it

- [ ] Design a minimal `session_comments` + `notifications` schema and run the Alembic migration.

> [!check]- Solution — Ex 1 (Schema + Alembic Migration)
> ```python
> from datetime import datetime
> from uuid import UUID, uuid4
> from sqlalchemy import CheckConstraint, DateTime, ForeignKey, Index, String, Text, func
> from sqlalchemy.orm import Mapped, mapped_column
>
> class SessionComment(Base):
>     __tablename__ = "session_comments"
>     id: Mapped[UUID] = mapped_column(primary_key=True, default=uuid4)
>     session_id: Mapped[UUID] = mapped_column(ForeignKey("workout_sessions.id", ondelete="CASCADE"), nullable=False)
>     author_id: Mapped[UUID] = mapped_column(ForeignKey("users.id", ondelete="RESTRICT"), nullable=False)
>     body: Mapped[str] = mapped_column(Text, nullable=False)
>     readiness_score: Mapped[int | None] = mapped_column()
>     created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())
>     __table_args__ = (
>         CheckConstraint("length(trim(body)) > 0", name="ck_comment_body_nonempty"),
>         CheckConstraint("readiness_score IS NULL OR readiness_score BETWEEN 1 AND 5", name="ck_readiness_range"),
>         Index("ix_session_comments_session_created", "session_id", "created_at"),
>     )
>
> class Notification(Base):
>     __tablename__ = "notifications"
>     id: Mapped[UUID] = mapped_column(primary_key=True, default=uuid4)
>     recipient_id: Mapped[UUID] = mapped_column(ForeignKey("users.id", ondelete="CASCADE"), nullable=False)
>     comment_id: Mapped[UUID | None] = mapped_column(ForeignKey("session_comments.id", ondelete="SET NULL"))
>     kind: Mapped[str] = mapped_column(String(32), nullable=False)
>     message: Mapped[str] = mapped_column(String(240), nullable=False)
>     read_at: Mapped[datetime | None] = mapped_column(DateTime(timezone=True))
>     created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())
>     __table_args__ = (
>         Index("ix_notifications_recipient_unread", "recipient_id", "created_at", postgresql_where=(read_at.is_(None))),
>     )
> ```
> ```bash
> cd backend
> alembic revision --autogenerate -m "add session comments and notifications"
> alembic upgrade head
> ```

- [ ] Add a **Readiness / Quick Note** prompt at the end of `ClientToday.tsx` that surfaces straight on `TrainerDashboard.tsx` as an unread badge.

> [!check]- Solution — Ex 2 (`routers/comms.py` + `ReadinessNoteCard`)
> ```python
> from datetime import datetime, timezone
> from uuid import UUID
> from fastapi import APIRouter, HTTPException, status
> from pydantic import BaseModel, Field
> from sqlalchemy import func, select
> from app.deps import CurrentUser, DbDep
> from app.models import Notification, SessionComment, WorkoutSession
>
> router = APIRouter(prefix="/api", tags=["comms"])
>
> class CommentIn(BaseModel):
>     body: str = Field(min_length=1, max_length=1000)
>     readiness_score: int | None = Field(default=None, ge=1, le=5)
>
> def _assert_session_participant(session: WorkoutSession | None, user) -> WorkoutSession:
>     if session is None or user.id not in (session.client_id, session.trainer_id):
>         raise HTTPException(status.HTTP_404_NOT_FOUND, "Session not found")
>     return session
>
> @router.post("/sessions/{session_id}/comments", status_code=status.HTTP_201_CREATED)
> def post_comment(session_id: UUID, payload: CommentIn, db: DbDep, user: CurrentUser):
>     session = _assert_session_participant(db.get(WorkoutSession, session_id), user)
>     comment = SessionComment(
>         session_id=session.id, author_id=user.id,
>         body=payload.body.strip(), readiness_score=payload.readiness_score,
>     )
>     db.add(comment)
>     db.flush()
>     recipient_id = session.trainer_id if user.id == session.client_id else session.client_id
>     db.add(Notification(
>         recipient_id=recipient_id, comment_id=comment.id,
>         kind="readiness_alert" if (payload.readiness_score or 5) <= 2 else "session_note",
>         message=payload.body.strip()[:140],
>     ))
>     db.commit()
>     return {"id": str(comment.id), "created_at": comment.created_at}
>
> @router.get("/notifications/unread-count")
> def unread_count(db: DbDep, user: CurrentUser) -> dict[str, int]:
>     cnt = db.scalar(select(func.count(Notification.id)).where(
>         Notification.recipient_id == user.id, Notification.read_at.is_(None),
>     ))
>     return {"unread": cnt or 0}
>
> @router.post("/notifications/{notif_id}/read")
> def mark_read(notif_id: UUID, db: DbDep, user: CurrentUser):
>     notif = db.get(Notification, notif_id)
>     if not notif or notif.recipient_id != user.id:
>         raise HTTPException(status.HTTP_404_NOT_FOUND, "Notification not found")
>     notif.read_at = datetime.now(timezone.utc)
>     db.commit()
>     return {"ok": True}
> ```
> ```tsx
> import { useState } from "react";
> import { apiFetch } from "../api";
> export function ReadinessNoteCard({ sessionId }: { sessionId: string }) {
>   const [readiness, setReadiness] = useState(4);
>   const [note, setNote] = useState("");
>   const [saved, setSaved] = useState(false);
>   async function submit(e: React.FormEvent) {
>     e.preventDefault();
>     if (!note.trim()) return;
>     await apiFetch(`/api/sessions/${sessionId}/comments`, {
>       method: "POST",
>       body: JSON.stringify({ body: note.trim(), readiness_score: readiness }),
>     });
>     setNote("");
>     setSaved(true);
>   }
>   return (
>     <form onSubmit={submit} className="space-y-3 rounded-xl border border-slate-200 bg-white p-4">
>       <p className="text-sm font-semibold text-slate-900">Readiness & Quick Note for Coach</p>
>       <div className="flex gap-2">
>         {[1, 2, 3, 4, 5].map((n) => (
>           <button
>             key={n} type="button" onClick={() => setReadiness(n)}
>             className={`h-10 w-10 rounded-lg border text-sm font-semibold ${readiness === n ? "border-teal-700 bg-teal-700 text-white" : "border-slate-300 text-slate-700"}`}
>           >{n}</button>
>         ))}
>       </div>
>       <textarea
>         rows={2} value={note} onChange={(e) => setNote(e.target.value)}
>         placeholder="Soreness, sleep, or exercise swap request..."
>         className="w-full rounded-lg border border-slate-300 p-2 text-base"
>       />
>       <div className="flex items-center justify-between">
>         <button type="submit" className="rounded-lg bg-teal-700 px-4 py-2 text-sm font-semibold text-white">Send note</button>
>         {saved && <span className="text-xs font-medium text-emerald-700">Sent to trainer</span>}
>       </div>
>     </form>
>   );
> }
> ```
> Poll `/api/notifications/unread-count` every 30s (or SSE) and render `{unread > 0 && <span className="rounded-full bg-rose-600 px-2 py-0.5 text-xs font-bold text-white">{unread}</span>}`.

- [ ] Add one Pytest test proving a third unrelated client **cannot** read or post comments on another client's workout session.

> [!check]- Solution — Ex 3 (Cross-Client Thread Isolation Pytest)
> ```python
> def test_unrelated_client_cannot_read_or_post_on_other_session(
>     client, client_a_headers, client_b_headers, session_for_client_a
> ):
>     sid = session_for_client_a["id"]
>     ok = client.post(
>         f"/api/sessions/{sid}/comments",
>         headers=client_a_headers,
>         json={"body": "Left knee felt tight on set 3", "readiness_score": 3},
>     )
>     assert ok.status_code == 201
>     assert client.get(f"/api/sessions/{sid}/comments", headers=client_b_headers).status_code in (403, 404)
>     assert client.post(
>         f"/api/sessions/{sid}/comments",
>         headers=client_b_headers,
>         json={"body": "Spoofed message", "readiness_score": 1},
>     ).status_code in (403, 404)
> ```

---

← [[SCARF Codebase Walkthrough & Polish]]  |  **Next:** [[Coaching Analytics & Roadmap Templates]] — Turn logged sets, RPE, and check-ins into actionable trainer analytics and reusable templates.
