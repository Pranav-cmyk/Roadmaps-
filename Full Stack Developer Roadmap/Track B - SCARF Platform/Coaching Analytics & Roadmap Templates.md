# Coaching Analytics & Roadmap Templates

Trainers scale from 2 clients (Archana & Harshita) to 50 clients only when **programming takes minutes** (reusable templates!) and **red flags surface automatically** (missed sessions, stalled lifts, climbing RPE).

Compute clean coaching KPIs directly in SQLAlchemy (`backend/app/analytics.py`):
- **Adherence %:** completed sessions ÷ scheduled sessions over trailing 14/30 days
- **Estimated 1RM / Volume Trend:** `load * (1 + reps / 30)` (Epley formula) per movement across weeks
- **Fatigue / Deload Flag:** average RPE rising ≥1.5 points across two consecutive sessions with flat load
- **Template Cloning:** deep-copy a `Strength / Hypertrophy / Deload` canvas blueprint into a new client's program with fresh IDs and reset completion state!

**Read / clone:** [SCARF `backend/app/analytics.py` & `canvas_layout.py`](https://github.com/Pranav-cmyk/scarf-platform) · [App Features.md](../../App%20Features.md)

### Watch & learn

1. **Roadmap Graph Builder:** Watch [Master React Flow in 1 Video — Advanced Course](https://www.youtube.com/watch?v=rk_WSjrmHp8) for reusable node templates, edges, and JSON serialization.
2. **Analytics SQL:** Watch [PostgreSQL 5h One-Shot](https://www.youtube.com/watch?v=yP1VT0qDLmI) (aggregations, window functions, `GROUP BY`) to compute adherence and streak metrics cleanly in Postgres.

### Try it

- [ ] Add a **Clone Program Template** endpoint so duplicating an entire 6-week block for a new client takes 1 click.
- [ ] Plot adherence % and top-3 exercise progression curves on `ProgramProgress.tsx` using real logged `snapshot_json` data.
- [ ] Add an optional **public progress share card** toggle (from your `App Features.md` note!) exposing only chosen milestones — never private notes or body metrics.

---

← [[Trainer-Client Comms & Notifications]]  |  **Next:** [[AI Copilot & Production Launch]] — Layer in safe AI-assisted program drafts and harden SCARF for real paying users.
