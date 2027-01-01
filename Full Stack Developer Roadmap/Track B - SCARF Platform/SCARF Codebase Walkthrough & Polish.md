# SCARF Codebase Walkthrough & Polish

*1-Week Module · Track B · Goal: Seed a real 4-week block, log sets on your phone over LAN Wi-Fi, file 5 UX issues, and prove `snapshot_json` immutability.*

## 1. Introduction

[scarf-platform](https://github.com/Pranav-cmyk/scarf-platform) already includes an `@xyflow/react` program canvas, sequential client **Today** view, frozen `snapshot_json` history, `409` optimistic locking, and Argon2/cookie auth. Before adding new features, this week polishes the daily gym UX (user experience) for **Archana & Harshita**:

- Fast numeric entry for sets/reps/load/RPE
- Distinct **trainer-private notes** vs **client-visible cues**
- Clear empty/loading/offline-retry states in `ClientToday.tsx`

**Read / clone:** [SCARF Platform Repo](https://github.com/Pranav-cmyk/scarf-platform) · [Your Client Routines (`Routine/`)](../../Routine/)

## 2. Quickstart — Jump Straight to What We're Building

One HTML attribute opens the phone numeric keypad and stops iOS auto-zoom in the gym:

```tsx
<input type="text" inputMode="decimal" className="min-h-11 w-20 text-center text-base tabular-nums" value={load} onChange={(e) => setLoad(e.target.value)} />
```

Expected output: tapping the load box on your phone pops open the decimal keypad with a 44px thumb-friendly target and zero jarring screen zoom.

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~35 min) — Trace Backend & Migrations

- [ ] Watch [FastAPI + Postgres + SQLAlchemy + Alembic + Docker Compose](https://www.youtube.com/watch?v=JWQEostzy60) (~0:00–0:20).
- [ ] Watch [Setting Up Alembic with SQLAlchemy](https://www.youtube.com/watch?v=nt5sSr1A_qw) (~0:00–0:15) alongside `scarf-platform/backend/`.
- [ ] Trace where `snapshot_json` (frozen workout log) gets saved and confirm private vs client-visible columns.

> **Why it matters:** Testing on your own phone over Wi-Fi exposes tiny gym annoyances (zooming inputs, tiny tap targets) that you never notice on a laptop screen.

#### Day 2 (~35 min) — Seed a Real 4-Week Block & Phone Walk-Through

- [ ] Load one real 4-week block into SCARF and complete an entire workout one-handed on your phone over local Wi-Fi.

> **Why it matters:** Real data from Archana's or Harshita's routine reveals edge cases (long cues, decimal loads) that fake `"Test 1"` cards never trigger.

**Try it:**

- [ ] Seed one full 4-week block from Archana's or Harshita's actual markdown routine into SCARF and walk through an entire workout on your phone via local Wi-Fi (`LAN IP`).

*Grab this realistic seed JSON, find your LAN IP, and test the numeric keypad input live:*

> **Solution (Solution — Ex 1 (4-Week Seed + Phone Test + Numeric Input)):** [[SCARF Codebase Walkthrough & Polish — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~45 min) — Pytest Fixtures & Log 5 Phone UX Issues

- [ ] Watch [Pytest in 90 Minutes](https://www.youtube.com/watch?v=hoWPZMJ03UA) **(Part 1: ~0:00–0:45 — fixtures, API client, assertions; save Part 2 for Day 4)**.
- [ ] Turn your top 5 friction points from the phone test into crisp GitHub Issues.

> **Why it matters:** Capturing UX friction as scoped issues keeps your polish sprint focused instead of spiraling into random CSS tweaks.

**Try it:**

- [ ] Write down the top 5 UX annoyances you hit while logging sets/reps one-handed and turn them into GitHub Issues on `scarf-platform`.

*Fire off all 5 gym UX issues in one terminal sweep:*

> **Solution (Solution — Ex 2 (5 Gym UX Issues via `gh issue create`)):** [[SCARF Codebase Walkthrough & Polish — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 4 (~45 min) — Snapshot Immutability Smoke Test

- [ ] Watch [Pytest in 90 Minutes](https://www.youtube.com/watch?v=hoWPZMJ03UA) **(Part 2: ~0:45–1:30 — assertions & test isolation)**.
- [ ] Guard `delete card != delete past workout log` with an automated test.

> **Why it matters:** Clients lose trust instantly if rearranging next week's plan erases last week's personal records.

**Try it:**

- [ ] Verify that deleting or editing a canvas workout card leaves past completed logs (`snapshot_json`) in `ProgramProgress.tsx` completely intact.

*Prove with one test that past PRs survive canvas edits untouched:*

> **Solution (Solution — Ex 3 (Snapshot Immutability Pytest)):** [[SCARF Codebase Walkthrough & Polish — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 5 (~15 min) — Quick Wrap & 15s Phone Clip

- [ ] Record a 15-second screen capture of logging Lower A on your phone for your weekly check-in.

> **Why it matters:** Seeing a smooth one-handed workout log in motion builds real confidence before layering trainer-client messaging next week.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `@xyflow/react` | React Flow library powering SCARF's visual workout block canvas |
| `snapshot_json` | Frozen copy of sets/reps/load saved at completion so card edits don't alter history |
| `409` (`optimistic locking`) | HTTP Conflict preventing two open tabs from overwriting each other |
| `Argon2` | Secure slow password-hashing algorithm |
| `RPE` | Rate of Perceived Exertion — 1–10 effort rating after a set |
| `UX` | User Experience — how effortless the app feels one-handed in a gym |
| `inputMode="decimal"` | HTML attribute opening the phone numeric keypad instead of full QWERTY |
| `tabular-nums` | CSS rule giving all digits equal width for clean alignment |
| `sessionStorage` | Temporary browser-tab storage for queuing failed offline taps |
| `LAN IP` (`192.168.x.x`) | Your laptop's local Wi-Fi address for testing on your phone |
| `Pytest` | Python automated test runner |
| `smoke test` | Quick core test proving critical paths don't break |
| `gh issue create` | GitHub CLI command filing an issue directly from the terminal |
| `200` / `201` / `204` | HTTP OK / Created / No Content (deleted cleanly) |
| `Alembic` / `SQLAlchemy` | Database migration tool / Python ORM |

## 5. Next Module

← [[Docker Compose, Nginx & Testing (Pytest)]]  |  **Next:** [[Trainer-Client Comms & Notifications]] — Close the communication loop between trainers and clients right inside the workout flow.
