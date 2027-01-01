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

> [!check]- Solution — Ex 1 (4-Week Seed + Phone Test + Numeric Input)
> ```json
> {
>   "title": "Block 1 — Strength Base (4 Weeks)",
>   "weeks": 4,
>   "sessions": [
>     {
>       "day_index": 1,
>       "label": "Lower A",
>       "exercises": [
>         { "name": "Back Squat", "sets": 4, "reps": "6-8", "target_rpe": 7.5, "client_cue": "Brace 360°, control 2s descent" },
>         { "name": "Romanian Deadlift", "sets": 3, "reps": "8-10", "target_rpe": 7.5, "client_cue": "Hips back, soft knees" }
>       ]
>     },
>     {
>       "day_index": 2,
>       "label": "Upper A",
>       "exercises": [
>         { "name": "Incline DB Press", "sets": 3, "reps": "8-10", "target_rpe": 8.0, "client_cue": "Pause 1s at chest" },
>         { "name": "Chest-Supported Row", "sets": 4, "reps": "10-12", "target_rpe": 8.0, "client_cue": "Pull elbows to hips" }
>       ]
>     }
>   ]
> }
> ```
> ```bash
> ip -4 addr show | grep -oP '(?<=inet\s)192\.168\.\d+\.\d+' | head -n1
> docker compose ps
> # Open http://<LAN_IP>/ on phone and log Lower A
> ```
> ```tsx
> <input
>   type="text"
>   inputMode="decimal"
>   pattern="[0-9]*[.]?[0-9]*"
>   enterKeyHint="next"
>   className="min-h-11 w-20 rounded-lg border px-3 text-center text-base tabular-nums"
>   value={load}
>   onChange={(e) => setLoad(e.target.value)}
> />
> ```
> `text-base` (16px) prevents iOS auto-zoom; `inputMode="decimal"` opens the numeric keypad.

#### Day 3 (~45 min) — Pytest Fixtures & Log 5 Phone UX Issues

- [ ] Watch [Pytest in 90 Minutes](https://www.youtube.com/watch?v=hoWPZMJ03UA) **(Part 1: ~0:00–0:45 — fixtures, API client, assertions; save Part 2 for Day 4)**.
- [ ] Turn your top 5 friction points from the phone test into crisp GitHub Issues.

> **Why it matters:** Capturing UX friction as scoped issues keeps your polish sprint focused instead of spiraling into random CSS tweaks.

**Try it:**

- [ ] Write down the top 5 UX annoyances you hit while logging sets/reps one-handed and turn them into GitHub Issues on `scarf-platform`.

*Fire off all 5 gym UX issues in one terminal sweep:*

> [!check]- Solution — Ex 2 (5 Gym UX Issues via `gh issue create`)
> ```bash
> gh issue create --repo Pranav-cmyk/scarf-platform \
>   --title "UX: Use inputMode='decimal' and >=16px font on set/load inputs" \
>   --label "enhancement" \
>   --body "One-handed phone logging triggers full QWERTY keyboard and Safari auto-zoom. Add inputMode='decimal', min-h-11 (44px tap target), and text-base."
> gh issue create --repo Pranav-cmyk/scarf-platform \
>   --title "UX: Pre-fill previous session's load/reps as inline placeholder" \
>   --label "enhancement" \
>   --body "Clients shouldn't have to scroll back to recall last week's working weight while resting."
> gh issue create --repo Pranav-cmyk/scarf-platform \
>   --title "UX: Add visual badge separating trainer-private notes vs client cues" \
>   --label "enhancement" \
>   --body "Prevent accidental sharing of coaching notes by labeling private vs client-visible fields distinctly."
> gh issue create --repo Pranav-cmyk/scarf-platform \
>   --title "UX: Add optimistic offline retry banner when gym Wi-Fi drops" \
>   --label "bug" \
>   --body "Queue failed set saves in memory/sessionStorage and show a Retry button instead of silently dropping the tap."
> gh issue create --repo Pranav-cmyk/scarf-platform \
>   --title "UX: One-tap 'Copy Previous Set' button for straight sets" \
>   --label "enhancement" \
>   --body "Logging 4x8 at the same weight should take 1 tap per set, not re-typing load/reps four times."
> ```

#### Day 4 (~45 min) — Snapshot Immutability Smoke Test

- [ ] Watch [Pytest in 90 Minutes](https://www.youtube.com/watch?v=hoWPZMJ03UA) **(Part 2: ~0:45–1:30 — assertions & test isolation)**.
- [ ] Guard `delete card != delete past workout log` with an automated test.

> **Why it matters:** Clients lose trust instantly if rearranging next week's plan erases last week's personal records.

**Try it:**

- [ ] Verify that deleting or editing a canvas workout card leaves past completed logs (`snapshot_json`) in `ProgramProgress.tsx` completely intact.

*Prove with one test that past PRs survive canvas edits untouched:*

> [!check]- Solution — Ex 3 (Snapshot Immutability Pytest)
> ```python
> def test_editing_or_deleting_canvas_card_preserves_completed_snapshot(
>     client, trainer_headers, client_headers, seeded_program
> ):
>     node_id = seeded_program["first_node_id"]
>     program_id = seeded_program["id"]
>     complete = client.post(
>         f"/api/client/sessions/{node_id}/complete",
>         headers=client_headers,
>         json={"sets": [{"exercise": "Back Squat", "reps": 8, "load_kg": 60, "rpe": 7.5}]},
>     )
>     assert complete.status_code in (200, 201)
>     delete = client.delete(f"/api/programs/{program_id}/nodes/{node_id}", headers=trainer_headers)
>     assert delete.status_code in (200, 204)
>     progress = client.get(f"/api/programs/{program_id}/progress", headers=trainer_headers)
>     assert progress.status_code == 200
>     assert any(
>         s["exercise"] == "Back Squat" and s["load_kg"] == 60
>         for entry in progress.json()
>         for s in entry["snapshot_json"]["sets"]
>     )
> ```
> Manual check: refresh `ProgramProgress.tsx` after deleting the card — `"Back Squat — 60 kg × 8 @ RPE 7.5"` must persist.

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
