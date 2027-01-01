# Trainer-Client Comms & Notifications

*1-Week Module · Track B · Goal: Add session-threaded comments, unread notification badges, and cross-client isolation tests to SCARF.*

## 1. Introduction

Keep coaching feedback anchored directly to **program cards, sessions, and check-ins** instead of getting buried in external chat apps. This module gives **SCARF** a durable, privacy-safe communication loop:

- **Session-threaded comments** saved durably in Postgres (`session_id`, `author_id`, `body`, `created_at`)
- **Polling or SSE** for v1 unread badges before reaching for WebSockets
- **Form-check video links/uploads** protected with Nginx size caps

**Read / clone:** [SCARF `routers/coaching.py` & `routers/client.py`](https://github.com/Pranav-cmyk/scarf-platform)

## 2. Quickstart — Jump Straight to What We're Building

One tiny partial index keeps unread notification badge queries instant forever:

```python
Index("ix_notifications_recipient_unread", "recipient_id", "created_at", postgresql_where=(read_at.is_(None)))
```

Expected outcome: polling `/api/notifications/unread-count` scans only unread rows — staying sub-millisecond even after thousands of read messages.

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~35 min) — Notifications & WebSockets Intro

- [ ] Watch [The BEST Way to Build Real-Time Notifications (FastAPI)](https://www.youtube.com/watch?v=MFg6Oi805wA) (~0:00–0:20).
- [ ] Watch [How WebSockets Work — FastAPI & Python](https://www.youtube.com/watch?v=jQMl8E9hUp8) (`accept`, `receive_json`, `WebSocketDisconnect` — ~0:00–0:15).
- [ ] Compare polling/SSE (simpler one-way alerts) vs WebSockets (two-way chat), keeping durable Postgres rows as truth.

> **Why it matters:** Storing notifications in Postgres first ensures a dropped Wi-Fi connection never permanently loses a client's soreness warning or exercise swap request.

#### Day 2 (~35 min) — Migrate `session_comments` & `notifications`

- [ ] Add `CheckConstraint` guards (`readiness_score BETWEEN 1 AND 5`) and a partial unread index, then run Alembic.

> **Why it matters:** Database-level checks keep empty notes and bogus readiness scores out of your trainer dashboard forever.

**Try it:**

- [ ] Design a minimal `session_comments` + `notifications` schema (with `CheckConstraint` and a partial unread index) and run the Alembic migration.

*Copy these two lean SQLAlchemy 2.0 tables and migrate them cleanly:*

> **Solution (Solution — Ex 1 (Schema + Alembic Migration)):** [[Trainer-Client Comms & Notifications — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~35 min) — Readiness Card & Unread Badge

- [ ] Watch [Build a Secure WebSocket System in Python (JWT Auth)](https://www.youtube.com/watch?v=wIbybhfvkVE) (verify JWT (login token) before `accept()`, scope by `(trainer_id, client_id)` — ~0:00–0:35).
- [ ] Assert `user.id IN (session.client_id, session.trainer_id)` on every comment/notification route.

> **Why it matters:** Low-readiness alerts (`1–2 / 5`) surface soreness early so coaches adjust today's session before an injury happens.

**Try it:**

- [ ] Add a **Readiness / Quick Note** prompt at the end of `ClientToday.tsx` that surfaces straight on `TrainerDashboard.tsx` as an unread badge (polling or SSE).

*Wire both the FastAPI router and the phone-ready React readiness prompt:*

> **Solution (Solution — Ex 2 (`routers/comms.py` + `ReadinessNoteCard`)):** [[Trainer-Client Comms & Notifications — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 4 (~25 min) — Cross-Client Thread Isolation Test

- [ ] Run a Pytest test proving Client B cannot read or post on Client A's workout thread.

> **Why it matters:** Checking participation on both reads and writes prevents a third client from peeking at or spoofing someone else's injury or readiness notes.

**Try it:**

- [ ] Add one Pytest test proving a third unrelated client **cannot** read or post comments on another client's workout session (`403`/`404`).

*Prove thread privacy automatically before shipping:*

> **Solution (Solution — Ex 3 (Cross-Client Thread Isolation Pytest)):** [[Trainer-Client Comms & Notifications — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 5 (~15 min) — Quick Wrap & Badge Demo

- [ ] Post a readiness-2 test note from a client tab and watch the red unread badge pop up on `TrainerDashboard.tsx`.

> **Why it matters:** Closing the coach-client feedback loop inside the app turns SCARF from a static tracker into a daily coaching habit.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Polling` | Browser asking `/api/notifications/unread-count` every 30s for new alerts |
| `SSE` | Server-Sent Events — one-way live stream from server to browser over HTTP |
| `WebSocket` (`WS`) | Two-way persistent live connection between browser and server |
| `accept()` / `receive_json` / `WebSocketDisconnect` | FastAPI WebSocket handshake, message reader, and disconnect exception |
| `JWT` | JSON Web Token — signed login token verified *before* accepting a socket |
| `FK` (`ForeignKey`) | Database link enforcing valid parent session/user/comment IDs |
| `ON DELETE CASCADE` | Removing a session automatically cleans up its comments/notifications |
| `ON DELETE RESTRICT` | Blocks deleting a user who authored comments in the history |
| `ON DELETE SET NULL` | Keeps a notification intact even if its linked comment is removed |
| `CheckConstraint` | DB rule enforcing non-empty text and `readiness_score` between `1` and `5` |
| `partial index` (`postgresql_where`) | Small fast index containing only *unread* notifications (`read_at IS NULL`) |
| `db.flush()` | Sends SQL to get `comment.id` immediately without ending the transaction yet |
| `scoping` | Checking `user.id IN (client_id, trainer_id)` so outsiders see `404` |
| `201` / `403` / `404` | HTTP Created / Forbidden / Not Found (hides private session existence) |
| `Alembic` / `Pytest` | DB migration tool / Python test runner |

## 5. Next Module

← [[SCARF Codebase Walkthrough & Polish]]  |  **Next:** [[Coaching Analytics & Roadmap Templates]] — Turn logged sets, RPE, and check-ins into actionable trainer analytics and reusable templates.
