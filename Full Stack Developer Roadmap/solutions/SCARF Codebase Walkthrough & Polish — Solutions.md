# SCARF Codebase Walkthrough & Polish — Solutions
*Back to note: [[SCARF Codebase Walkthrough & Polish]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1 (4-Week Seed + Phone Test + Numeric Input)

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


## Solution — Ex 2 (5 Gym UX Issues via `gh issue create`)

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


## Solution — Ex 3 (Snapshot Immutability Pytest)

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

