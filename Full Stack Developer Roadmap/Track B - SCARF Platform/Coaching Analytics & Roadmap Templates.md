# Coaching Analytics & Roadmap Templates

*1-Week Module · Track B · Goal: Ship 1-click canvas template cloning, Epley e1RM + fatigue flags, and privacy-safe public progress share links.*

## 1. Introduction

Scale **SCARF** beyond 2 clients (Archana & Harshita) by pairing **reusable program templates** with **automated SQLAlchemy red flags** (`backend/app/analytics.py`) so coaching insights appear automatically instead of living in spreadsheets:

- **Adherence %:** completed ÷ scheduled over trailing 14/30 days
- **Epley e1RM:** `load * (1 + reps / 30)` across weeks
- **Deload Flag:** RPE up ≥1.5 across 2 consecutive sessions at flat load
- **Template Cloning:** deep-copy blueprint with fresh UUIDs, remapped edges, reset completion

**Read / clone:** [SCARF `backend/app/analytics.py` & `canvas_layout.py`](https://github.com/Pranav-cmyk/scarf-platform) · [App Features.md](../../App%20Features.md)

## 2. Quickstart — Jump Straight to What We're Building

One tiny function turns raw logged sets into an estimated 1-rep max trendline:

```python
def epley_e1rm(load_kg: float, reps: int) -> float:
    return round(load_kg, 1) if reps <= 1 else round(load_kg * (1.0 + reps / 30.0), 1)
```

Expected output: `epley_e1rm(60, 8)` returns `76.0` kg so you can compare progress even when rep ranges change week to week.

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~40 min) — Deep-Copy Template Cloning

- [ ] Watch [Master React Flow in 1 Video — Advanced Course](https://www.youtube.com/watch?v=rk_WSjrmHp8) **(Part 1: ~0:00–0:40 — custom nodes, edge remapping, JSON import/export)**.
- [ ] Regenerate node UUIDs (unique IDs) and remap edge `source`/`target` IDs so cloned graphs never collide.

> **Why it matters:** If you forget to remap edge IDs when cloning, new arrows silently point back to the template's old workout cards.

**Try it:**

- [ ] Add a **Clone Program Template** endpoint (deep-copying nodes/edges with fresh UUIDs) so duplicating an entire 6-week block for a new client takes 1 click.

*Duplicate any 6-week canvas cleanly with zero colliding IDs:*

> **Solution (Solution — Ex 1 (Deep-Copy Template Cloner)):** [[Coaching Analytics & Roadmap Templates — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~45 min) — Analytics SQL (`GROUP BY`, `FILTER`, `LAG`)

- [ ] Watch [PostgreSQL 5h One-Shot](https://www.youtube.com/watch?v=yP1VT0qDLmI) **(Part 1: ~0:00–0:45 — `GROUP BY`, `FILTER (WHERE ...)`, `LAG`, rolling averages; skip rest for reference)**.
- [ ] Compute adherence %, Epley e1RM (estimated 1-rep max), and fatigue flags from `snapshot_json`.

> **Why it matters:** Spotting rising RPE at the same weight automatically tells the trainer to schedule a deload *before* a client burns out or stalls.

**Try it:**

- [ ] Plot adherence % and top-3 exercise progression curves (Epley e1RM) on `ProgramProgress.tsx` using real logged `snapshot_json` data.

*Turn frozen workout logs into instant adherence %, strength trends, and deload alerts:*

> **Solution (Solution — Ex 2 (Adherence %, Epley e1RM & Fatigue Flag)):** [[Coaching Analytics & Roadmap Templates — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~30 min) — Privacy-Safe Public Share Toggle

- [ ] Ship `/programs/{id}/share-toggle` + `/public/share/{token}` using a strict `PublicShareCard` allowlist.

> **Why it matters:** Returning a strict `PublicShareCard` allowlist guarantees private coaching notes or emails never leak even when new columns are added to `programs`.

**Try it:**

- [ ] Add an optional **public progress share card** toggle (from your `App Features.md` note!) exposing only chosen milestones via an allowlist — never private notes or body metrics.

*Let clients brag about their milestones without ever leaking private coaching notes:*

> **Solution (Solution — Ex 3 (Privacy-Safe Public Share Allowlist)):** [[Coaching Analytics & Roadmap Templates — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 4 (~20 min) — Quick Wrap & Share-Link Test

- [ ] Toggle sharing OFF and confirm `/public/share/{token}` immediately returns `404`.
- [ ] Clone one template onto a test client and verify zero old completions carried over.

> **Why it matters:** With templates, analytics, and privacy-safe sharing live, SCARF is ready for its final AI copilot & production hardening sprint.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Adherence %` | Share of scheduled workouts actually completed over 14/30 days |
| `Epley e1RM` | Estimated 1-Rep Max formula (`load * (1 + reps / 30)`) tracking strength gain |
| `RPE` | Rate of Perceived Exertion — 1–10 subjective effort score per set |
| `Deload Flag` | Early warning that fatigue is rising even though weight stayed flat |
| `UUID` | Unique random ID; regenerated on clone so templates and copies never collide |
| `deep copy` | Copying nested dicts/lists cleanly (`deepcopy`) so edits don't mutate the original |
| `source` / `target` | Start and end node IDs of an arrow (`edge`) on the React Flow canvas |
| `FILTER (WHERE ...)` | Postgres SQL clause counting/summing only rows matching a condition |
| `LAG` | SQL window function peeking at the previous session's row for comparison |
| `snapshot_json` | Frozen copy of logged sets/reps/load/RPE saved when a session finishes |
| `sparkline` | Tiny inline `<svg>` line chart showing trend direction at a glance |
| `allowlist` (`response_model`) | Strict output schema permitting *only* approved public fields |
| `secrets.token_urlsafe(24)` | Cryptographically random URL-safe share token (unguessable) |
| `KPI` | Key Performance Indicator — headline metric like Adherence % |
| `404` / `201` | HTTP Not Found (hides private programs) / Created |

## 5. Next Module

← [[Trainer-Client Comms & Notifications]]  |  **Next:** [[AI Copilot & Production Launch]] — Layer in safe AI-assisted program drafts and harden SCARF for real paying users.
