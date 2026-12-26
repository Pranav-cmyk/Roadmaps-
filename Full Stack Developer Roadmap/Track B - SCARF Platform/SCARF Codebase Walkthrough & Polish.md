# SCARF Codebase Walkthrough & Polish

Your trainer-to-client app [scarf-platform](https://github.com/Pranav-cmyk/scarf-platform) already has strong bones: Obsidian-style `@xyflow/react` program canvas, sequential **Today** view for clients, `snapshot_json` frozen history, optimistic concurrency (`409`), and Argon2 + rotated cookie auth. Polish the real daily UX for **Archana & Harshita** before chasing flashy extras!

Focus on the friction points actual clients hit on a phone in the gym:
- Fast numeric entry for sets/reps/load/RPE without keyboard fighting
- Clear visual separation between **trainer-private notes** and **client-visible cues**
- Graceful empty/loading/offline-retry states inside `ClientToday.tsx`

**Read / clone:** [SCARF Platform Repo](https://github.com/Pranav-cmyk/scarf-platform) · [Your Client Routines (`Routine/`)](../../Routine/)

### Daily milestones

- [ ] **Day 1 (~35 min) — Trace SCARF's Backend & Migrations:** Skim the Compose/session/router walkthrough in [FastAPI + Postgres + SQLAlchemy + Alembic + Docker Compose](https://www.youtube.com/watch?v=JWQEostzy60) (~20 min) and [Setting Up Alembic with SQLAlchemy](https://www.youtube.com/watch?v=nt5sSr1A_qw) (~15 min) side by side with `scarf-platform/backend/`.
	- **Learn specifically:** Where `snapshot_json` is frozen on workout completion and which columns belong to trainer-private notes vs client-visible cues.
	- **Done when:** You seed a 4-week block and walk through 1 full workout on your phone over local Wi-Fi (**Ex 1**).
- [ ] **Day 2 (~45 min) — Smoke Tests & Snapshot Regression Safety:** Watch the fixtures, API client, and assertions chapters of [Pytest in 90 Minutes](https://www.youtube.com/watch?v=hoWPZMJ03UA) (~45 min) before touching any UI or backend refactor.
	- **Learn specifically:** Locking down critical invariants (`delete card != delete past workout log`) in automated tests before polishing UX.
	- **Done when:** You file 5 real phone UX issues on GitHub (**Ex 2**) and pass the snapshot-preservation verification (**Ex 3**).

### Try it

- [ ] Seed one full 4-week block from Archana's or Harshita's actual markdown routine into SCARF and walk through an entire workout on your phone via local Wi-Fi.

> [!check]- Solution — Ex 1 (4-Week Routine Seed + Phone Wi-Fi Test Commands)
> **1. Sample 4-week block JSON payload (`seed_block.json`) — adapt exercise names/loads from `Routine/`:**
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
> **2. Reach your Lenovo LOQ dev server from your phone on the same Wi-Fi:**
> ```bash
> # Find your laptop's LAN IP (e.g. 192.168.1.42)
> ip -4 addr show | grep -oP '(?<=inet\s)192\.168\.\d+\.\d+' | head -n1
>
> # Confirm Nginx listens on 0.0.0.0:80 (not just 127.0.0.1)
> docker compose ps
> # Open http://<LAN_IP>/ on your phone browser and complete 1 full Lower A session!
> ```
> **3. Gym-friendly numeric input fix for `ClientToday.tsx`:**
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
> Using `text-base` (16 px) stops iOS Safari from auto-zooming on focus, and `inputMode="decimal"` opens the fast numeric keypad immediately!

- [ ] Write down the top 5 UX annoyances you hit while logging sets/reps one-handed and turn them into GitHub Issues on `scarf-platform`.

> [!check]- Solution — Ex 2 (5 High-Impact Gym UX Issues via `gh issue create`)
> Customize the titles/notes to match what you actually hit on your phone, then file them in one go:
> ```bash
> gh issue create --repo Pranav-cmyk/scarf-platform \
>   --title "UX: Use inputMode='decimal' and >=16px font on set/load inputs" \
>   --label "enhancement" \
>   --body "One-handed phone logging triggers full QWERTY keyboard and Safari auto-zoom. Add inputMode='decimal', min-h-11 (44px tap target), and text-base."
>
> gh issue create --repo Pranav-cmyk/scarf-platform \
>   --title "UX: Pre-fill previous session's load/reps as inline placeholder" \
>   --label "enhancement" \
>   --body "Clients shouldn't have to scroll back to recall last week's working weight while resting."
>
> gh issue create --repo Pranav-cmyk/scarf-platform \
>   --title "UX: Add visual badge separating trainer-private notes vs client cues" \
>   --label "enhancement" \
>   --body "Prevent accidental sharing of coaching notes by labeling private vs client-visible fields distinctly."
>
> gh issue create --repo Pranav-cmyk/scarf-platform \
>   --title "UX: Add optimistic offline retry banner when gym Wi-Fi drops" \
>   --label "bug" \
>   --body "Queue failed set saves in memory/sessionStorage and show a Retry button instead of silently dropping the tap."
>
> gh issue create --repo Pranav-cmyk/scarf-platform \
>   --title "UX: One-tap 'Copy Previous Set' button for straight sets" \
>   --label "enhancement" \
>   --body "Logging 4x8 at the same weight should take 1 tap per set, not re-typing load/reps four times."
> ```

- [ ] Verify that deleting or editing a canvas workout card leaves past completed logs in `ProgramProgress.tsx` completely intact.

> [!check]- Solution — Ex 3 (Snapshot Immutability Pytest Test)
> ```python
> def test_editing_or_deleting_canvas_card_preserves_completed_snapshot(
>     client, trainer_headers, client_headers, seeded_program
> ):
>     node_id = seeded_program["first_node_id"]
>     program_id = seeded_program["id"]
>
>     # 1. Client completes the workout -> freezes snapshot_json
>     complete = client.post(
>         f"/api/client/sessions/{node_id}/complete",
>         headers=client_headers,
>         json={"sets": [{"exercise": "Back Squat", "reps": 8, "load_kg": 60, "rpe": 7.5}]},
>     )
>     assert complete.status_code in (200, 201)
>
>     # 2. Trainer deletes/renames that card from the live canvas
>     delete = client.delete(
>         f"/api/programs/{program_id}/nodes/{node_id}",
>         headers=trainer_headers,
>     )
>     assert delete.status_code in (200, 204)
>
>     # 3. Historical progress MUST still contain the exact original workout name & load
>     progress = client.get(f"/api/programs/{program_id}/progress", headers=trainer_headers)
>     assert progress.status_code == 200
>     logs = progress.json()
>     assert any(
>         s["exercise"] == "Back Squat" and s["load_kg"] == 60
>         for entry in logs
>         for s in entry["snapshot_json"]["sets"]
>     )
> ```
> **Manual UI check:** After deleting the card in `ProgramCanvas`, refresh `ProgramProgress.tsx` — the completed session must still render `"Back Squat — 60 kg × 8 @ RPE 7.5"` with zero broken `"Unknown exercise"` labels.

---

← [[Docker Compose, Nginx & Testing (Pytest)]]  |  **Next:** [[Trainer-Client Comms & Notifications]] — Close the communication loop between trainers and clients right inside the workout flow.
