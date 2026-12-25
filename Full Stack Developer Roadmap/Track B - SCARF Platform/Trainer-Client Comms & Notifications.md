# Trainer-Client Comms & Notifications

Right now your clients rely on separate chat apps to report soreness, swap an exercise, or celebrate a PR — disconnecting context from the actual workout log. Anchor communication directly to **program cards, sessions, and check-ins**!

Keep v1 simple and reliable:
- **Session-threaded comments** (stored in Postgres with `session_id`, `author_id`, `body`, `created_at`) — no messy separate chat app required initially.
- **Polling or Server-Sent Events (SSE)** for near-real-time trainer notifications before ever introducing heavy WebSocket scaling complexity.
- **Form-check video links / uploads** (short clipped uploads to object storage or signed URLs, capped in Nginx size!).

**Read / clone:** [SCARF `routers/coaching.py` & `routers/client.py`](https://github.com/Pranav-cmyk/scarf-platform)

### Watch & learn

1. **Real-Time WebSockets in FastAPI:** Follow [The BEST Way to Build Real-Time Notifications (FastAPI)](https://www.youtube.com/watch?v=MFg6Oi805wA) and [How WebSockets Work — FastAPI & Python](https://www.youtube.com/watch?v=jQMl8E9hUp8).
2. **Secure Authenticated Channels:** Upgrade with [Build a Secure WebSocket System in Python (JWT Auth)](https://www.youtube.com/watch?v=wIbybhfvkVE) so trainer-client threads stay strictly scoped.

### Try it

- [ ] Design a minimal `session_comments` + `notifications` schema and run the Alembic migration.
- [ ] Add a **Readiness / Quick Note** prompt at the end of `ClientToday.tsx` that surfaces straight on `TrainerDashboard.tsx` as an unread badge.
- [ ] Add one Pytest test proving a third unrelated client **cannot** read or post comments on another client's workout session.

---

← [[SCARF Codebase Walkthrough & Polish]]  |  **Next:** [[Coaching Analytics & Roadmap Templates]] — Turn logged sets, RPE, and check-ins into actionable trainer analytics and reusable templates.
