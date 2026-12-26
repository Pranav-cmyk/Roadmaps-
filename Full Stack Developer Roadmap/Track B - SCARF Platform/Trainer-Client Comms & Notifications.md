# Trainer-Client Comms & Notifications

Right now your clients rely on separate chat apps to report soreness, swap an exercise, or celebrate a PR — disconnecting context from the actual workout log. Anchor communication directly to **program cards, sessions, and check-ins**!

Keep v1 simple and reliable:
- **Session-threaded comments** (stored in Postgres with `session_id`, `author_id`, `body`, `created_at`) — no messy separate chat app required initially.
- **Polling or Server-Sent Events (SSE)** for near-real-time trainer notifications before ever introducing heavy WebSocket scaling complexity.
- **Form-check video links / uploads** (short clipped uploads to object storage or signed URLs, capped in Nginx size!).

**Read / clone:** [SCARF `routers/coaching.py` & `routers/client.py`](https://github.com/Pranav-cmyk/scarf-platform)

### Daily milestones

- [ ] **Day 1 (~35 min) — FastAPI Real-Time Notifications & WebSockets:** Watch [The BEST Way to Build Real-Time Notifications (FastAPI)](https://www.youtube.com/watch?v=MFg6Oi805wA) (~20 min) and the lifecycle basics (`accept`, `receive_json`, `WebSocketDisconnect`) in [How WebSockets Work — FastAPI & Python](https://www.youtube.com/watch?v=jQMl8E9hUp8) (~15 min).
	- **Learn specifically:** When simple polling/SSE beats WebSockets for v1 (stateless horizontal scaling!), and how to keep notification rows durable in Postgres even if the socket disconnects.
	- **Done when:** You create and migrate `session_comments` + `notifications` (**Ex 1**).
- [ ] **Day 2 (~35 min) — Authenticated Channels & Tenant Scoping:** Watch [Build a Secure WebSocket System in Python (JWT Auth)](https://www.youtube.com/watch?v=wIbybhfvkVE) focusing on verifying the JWT/cookie **before** calling `websocket.accept()` and scoping channels by `(trainer_id, client_id)`.
	- **Learn specifically:** Why every comment/notification route and WS handshake must assert `user.id IN (session.client_id, session.trainer_id)` — never trust `session_id` from the client URL alone.
	- **Done when:** You wire the Readiness/Quick Note prompt (**Ex 2**) and pass the cross-client authorization Pytest test (**Ex 3**).

### Try it

- [ ] Design a minimal `session_comments` + `notifications` schema and run the Alembic migration.

> [!check]- Solution — Ex 1 (`session_comments` & `notifications` SQLAlchemy 2.0 + Migration)
> Add to `backend/app/models.py`:
> ```python
> from datetime import datetime
> from uuid import UUID, uuid4
> from sqlalchemy import CheckConstraint, DateTime, ForeignKey, Index, String, Text, func
> from sqlalchemy.orm import Mapped, mapped_column
>
> class SessionComment(Base):
>     __tablename__ = "session_comments"
>
>     id: Mapped[UUID] = mapped_column(primary_key=True, default=uuid4)
>     session_id: Mapped[UUID] = mapped_column(ForeignKey("workout_sessions.id", ondelete="CASCADE"), nullable=False)
>     author_id: Mapped[UUID] = mapped_column(ForeignKey("users.id", ondelete="RESTRICT"), nullable=False)
>     body: Mapped[str] = mapped_column(Text, nullable=False)
>     readiness_score: Mapped[int | None] = mapped_column()  # optional 1–5 check-in
>     created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())
>
>     __table_args__ = (
>         CheckConstraint("length(trim(body)) > 0", name="ck_comment_body_nonempty"),
>         CheckConstraint("readiness_score IS NULL OR readiness_score BETWEEN 1 AND 5", name="ck_readiness_range"),
>         Index("ix_session_comments_session_created", "session_id", "created_at"),
>     )
>
> class Notification(Base):
>     __tablename__ = "notifications"
>
>     id: Mapped[UUID] = mapped_column(primary_key=True, default=uuid4)
>     recipient_id: Mapped[UUID] = mapped_column(ForeignKey("users.id", ondelete="CASCADE"), nullable=False)
>     comment_id: Mapped[UUID | None] = mapped_column(ForeignKey("session_comments.id", ondelete="SET NULL"))
>     kind: Mapped[str] = mapped_column(String(32), nullable=False)  # "session_note" | "readiness_alert"
>     message: Mapped[str] = mapped_column(String(240), nullable=False)
>     read_at: Mapped[datetime | None] = mapped_column(DateTime(timezone=True))
>     created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())
>
>     __table_args__ = (
>         # Fast unread-badge lookup on TrainerDashboard.tsx
>         Index("ix_notifications_recipient_unread", "recipient_id", "created_at", postgresql_where=(read_at.is_(None))),
>     )
> ```
> **Generate & apply migration:**
> ```bash
> cd backend
> alembic revision --autogenerate -m "add session comments and notifications"
> alembic upgrade head
> ```

- [ ] Add a **Readiness / Quick Note** prompt at the end of `ClientToday.tsx` that surfaces straight on `TrainerDashboard.tsx` as an unread badge.

> [!check]- Solution — Ex 2 (Backend Route + `ReadinessNoteCard` + Unread Badge)
> **FastAPI endpoint (`routers/comms.py`):**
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
>         session_id=session.id,
>         author_id=user.id,
>         body=payload.body.strip(),
>         readiness_score=payload.readiness_score,
>     )
>     db.add(comment)
>     db.flush()
>
>     recipient_id = session.trainer_id if user.id == session.client_id else session.client_id
>     db.add(
>         Notification(
>             recipient_id=recipient_id,
>             comment_id=comment.id,
>             kind="readiness_alert" if (payload.readiness_score or 5) <= 2 else "session_note",
>             message=payload.body.strip()[:140],
>         )
>     )
>     db.commit()
>     return {"id": str(comment.id), "created_at": comment.created_at}
>
> @router.get("/notifications/unread-count")
> def unread_count(db: DbDep, user: CurrentUser) -> dict[str, int]:
>     cnt = db.scalar(
>         select(func.count(Notification.id)).where(
>             Notification.recipient_id == user.id,
>             Notification.read_at.is_(None),
>         )
>     )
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
> **Client prompt (`ClientToday.tsx`):**
> ```tsx
> import { useState } from "react";
> import { apiFetch } from "../api";
>
> export function ReadinessNoteCard({ sessionId }: { sessionId: string }) {
>   const [readiness, setReadiness] = useState(4);
>   const [note, setNote] = useState("");
>   const [saved, setSaved] = useState(false);
>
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
>
>   return (
>     <form onSubmit={submit} className="space-y-3 rounded-xl border border-slate-200 bg-white p-4">
>       <p className="text-sm font-semibold text-slate-900">Readiness & Quick Note for Coach</p>
>       <div className="flex gap-2">
>         {[1, 2, 3, 4, 5].map((n) => (
>           <button
>             key={n}
>             type="button"
>             onClick={() => setReadiness(n)}
>             className={`h-10 w-10 rounded-lg border text-sm font-semibold ${
>               readiness === n ? "border-teal-700 bg-teal-700 text-white" : "border-slate-300 text-slate-700"
>             }`}
>           >
>             {n}
>           </button>
>         ))}
>       </div>
>       <textarea
>         rows={2}
>         value={note}
>         onChange={(e) => setNote(e.target.value)}
>         placeholder="Soreness, sleep, or exercise swap request..."
>         className="w-full rounded-lg border border-slate-300 p-2 text-base"
>       />
>       <div className="flex items-center justify-between">
>         <button type="submit" className="rounded-lg bg-teal-700 px-4 py-2 text-sm font-semibold text-white">
>           Send note
>         </button>
>         {saved && <span className="text-xs font-medium text-emerald-700">Sent to trainer</span>}
>       </div>
>     </form>
>   );
> }
> ```
> **Unread badge on `TrainerDashboard.tsx`:** Poll `/api/notifications/unread-count` every 30s (or upgrade to SSE) and render `{unread > 0 && <span className="rounded-full bg-rose-600 px-2 py-0.5 text-xs font-bold text-white">{unread}</span>}`.

- [ ] Add one Pytest test proving a third unrelated client **cannot** read or post comments on another client's workout session.

> [!check]- Solution — Ex 3 (Cross-Client Thread Isolation Pytest)
> ```python
> def test_unrelated_client_cannot_read_or_post_on_other_session(
>     client, client_a_headers, client_b_headers, session_for_client_a
> ):
>     sid = session_for_client_a["id"]
>
>     # Positive control: Client A can post to their own session
>     ok = client.post(
>         f"/api/sessions/{sid}/comments",
>         headers=client_a_headers,
>         json={"body": "Left knee felt tight on set 3", "readiness_score": 3},
>     )
>     assert ok.status_code == 201
>
>     # Attack 1: Client B tries to read Client A's thread -> 404 (no existence leak!)
>     r_read = client.get(f"/api/sessions/{sid}/comments", headers=client_b_headers)
>     assert r_read.status_code in (403, 404)
>
>     # Attack 2: Client B tries to inject a comment -> 404
>     r_post = client.post(
>         f"/api/sessions/{sid}/comments",
>         headers=client_b_headers,
>         json={"body": "Spoofed message", "readiness_score": 1},
>     )
>     assert r_post.status_code in (403, 404)
> ```

---

← [[SCARF Codebase Walkthrough & Polish]]  |  **Next:** [[Coaching Analytics & Roadmap Templates]] — Turn logged sets, RPE, and check-ins into actionable trainer analytics and reusable templates.
