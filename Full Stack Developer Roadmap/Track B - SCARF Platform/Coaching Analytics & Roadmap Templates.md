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

> [!check]- Solution — Ex 1 (Deep-Copy Template Cloner)
> ```python
> from copy import deepcopy
> from uuid import UUID, uuid4
> from fastapi import APIRouter, HTTPException, status
> from pydantic import BaseModel
> from app.deps import CurrentUser, DbDep
> from app.models import Program
>
> router = APIRouter(prefix="/api/programs", tags=["templates"])
>
> class CloneRequest(BaseModel):
>     target_client_id: UUID
>     new_title: str
>
> def clone_canvas_graph(nodes: list[dict], edges: list[dict]) -> tuple[list[dict], list[dict]]:
>     id_map: dict[str, str] = {}
>     new_nodes: list[dict] = []
>     for raw in nodes:
>         node = deepcopy(raw)
>         new_id = str(uuid4())
>         id_map[str(node["id"])] = new_id
>         node["id"] = new_id
>         data = node.setdefault("data", {})
>         data["completed"] = False
>         data["completed_at"] = None
>         new_nodes.append(node)
>     new_edges: list[dict] = []
>     for raw in edges:
>         src, tgt = str(raw["source"]), str(raw["target"])
>         if src not in id_map or tgt not in id_map:
>             continue
>         edge = deepcopy(raw)
>         edge["id"] = str(uuid4())
>         edge["source"] = id_map[src]
>         edge["target"] = id_map[tgt]
>         new_edges.append(edge)
>     return new_nodes, new_edges
>
> @router.post("/{template_id}/clone", status_code=status.HTTP_201_CREATED)
> def clone_template(template_id: UUID, payload: CloneRequest, db: DbDep, user: CurrentUser):
>     src = db.get(Program, template_id)
>     if not src or src.trainer_id != user.id:
>         raise HTTPException(status.HTTP_404_NOT_FOUND, "Template not found")
>     new_nodes, new_edges = clone_canvas_graph(src.canvas_nodes_json, src.canvas_edges_json)
>     cloned = Program(
>         trainer_id=user.id,
>         client_id=payload.target_client_id,
>         title=payload.new_title.strip(),
>         canvas_nodes_json=new_nodes,
>         canvas_edges_json=new_edges,
>         version=1,
>     )
>     db.add(cloned)
>     db.commit()
>     db.refresh(cloned)
>     return {"id": str(cloned.id), "title": cloned.title, "nodes_copied": len(new_nodes)}
> ```

#### Day 2 (~45 min) — Analytics SQL (`GROUP BY`, `FILTER`, `LAG`)

- [ ] Watch [PostgreSQL 5h One-Shot](https://www.youtube.com/watch?v=yP1VT0qDLmI) **(Part 1: ~0:00–0:45 — `GROUP BY`, `FILTER (WHERE ...)`, `LAG`, rolling averages; skip rest for reference)**.
- [ ] Compute adherence %, Epley e1RM (estimated 1-rep max), and fatigue flags from `snapshot_json`.

> **Why it matters:** Spotting rising RPE at the same weight automatically tells the trainer to schedule a deload *before* a client burns out or stalls.

**Try it:**

- [ ] Plot adherence % and top-3 exercise progression curves (Epley e1RM) on `ProgramProgress.tsx` using real logged `snapshot_json` data.

*Turn frozen workout logs into instant adherence %, strength trends, and deload alerts:*

> [!check]- Solution — Ex 2 (Adherence %, Epley e1RM & Fatigue Flag)
> ```python
> from collections import defaultdict
> from datetime import datetime, timedelta, timezone
>
> def epley_e1rm(load_kg: float, reps: int) -> float:
>     return round(load_kg, 1) if reps <= 1 else round(load_kg * (1.0 + reps / 30.0), 1)
>
> def compute_coaching_metrics(sessions: list[dict], days: int = 30) -> dict:
>     cutoff = datetime.now(timezone.utc) - timedelta(days=days)
>     recent = [s for s in sessions if s["scheduled_at"] >= cutoff]
>     scheduled = len(recent)
>     completed = sum(1 for s in recent if s["completed_at"] is not None)
>     adherence_pct = round((completed / scheduled) * 100.0, 1) if scheduled else 0.0
>     series: dict[str, list[dict]] = defaultdict(list)
>     for s in sorted(recent, key=lambda x: x["completed_at"] or x["scheduled_at"]):
>         if not s.get("snapshot_json"):
>             continue
>         day_key = (s["completed_at"] or s["scheduled_at"]).date().isoformat()
>         for ex in s["snapshot_json"].get("sets", []):
>             e1rm = epley_e1rm(float(ex["load_kg"]), int(ex["reps"]))
>             series[ex["exercise"]].append(
>                 {"date": day_key, "e1rm": e1rm, "load_kg": float(ex["load_kg"]), "rpe": float(ex.get("rpe", 0))}
>             )
>     top3 = sorted(series.items(), key=lambda kv: len(kv[1]), reverse=True)[:3]
>     progression = []
>     for name, pts in top3:
>         deload_flag = (
>             len(pts) >= 2
>             and pts[-1]["load_kg"] <= pts[-2]["load_kg"]
>             and (pts[-1]["rpe"] - pts[-2]["rpe"]) >= 1.5
>         )
>         progression.append({"exercise": name, "points": pts, "deload_flag": deload_flag})
>     return {"window_days": days, "adherence_pct": adherence_pct, "top_lifts": progression}
> ```
> Render `Adherence {metrics.adherence_pct}%` KPI + one `<svg>` sparkline per `top_lifts` item with amber badge when `deload_flag` is true.

#### Day 3 (~30 min) — Privacy-Safe Public Share Toggle

- [ ] Ship `/programs/{id}/share-toggle` + `/public/share/{token}` using a strict `PublicShareCard` allowlist.

> **Why it matters:** Returning a strict `PublicShareCard` allowlist guarantees private coaching notes or emails never leak even when new columns are added to `programs`.

**Try it:**

- [ ] Add an optional **public progress share card** toggle (from your `App Features.md` note!) exposing only chosen milestones via an allowlist — never private notes or body metrics.

*Let clients brag about their milestones without ever leaking private coaching notes:*

> [!check]- Solution — Ex 3 (Privacy-Safe Public Share Allowlist)
> ```python
> import secrets
> from pydantic import BaseModel
> from fastapi import APIRouter, HTTPException, status
> from sqlalchemy import select
> from app.deps import CurrentUser, DbDep
> from app.models import Program
>
> router = APIRouter(prefix="/api", tags=["share"])
>
> class PublicShareCard(BaseModel):
>     program_title: str
>     adherence_pct: float
>     milestones: list[str]
>
> @router.post("/programs/{program_id}/share-toggle")
> def toggle_share(program_id: str, enabled: bool, db: DbDep, user: CurrentUser):
>     prog = db.get(Program, program_id)
>     if not prog or user.id not in (prog.client_id, prog.trainer_id):
>         raise HTTPException(status.HTTP_404_NOT_FOUND, "Program not found")
>     prog.share_enabled = enabled
>     if enabled and not prog.share_token:
>         prog.share_token = secrets.token_urlsafe(24)
>     elif not enabled:
>         prog.share_token = None
>     db.commit()
>     return {"share_enabled": prog.share_enabled, "share_token": prog.share_token}
>
> @router.get("/public/share/{token}", response_model=PublicShareCard)
> def get_public_share(token: str, db: DbDep):
>     prog = db.scalar(select(Program).where(Program.share_token == token, Program.share_enabled.is_(True)))
>     if not prog:
>         raise HTTPException(status.HTTP_404_NOT_FOUND, "Share link inactive")
>     return PublicShareCard(
>         program_title=prog.title,
>         adherence_pct=prog.cached_adherence_pct or 0.0,
>         milestones=list(prog.public_milestones_json or []),
>     )
> ```
> `response_model=PublicShareCard` prevents private notes/emails/body metrics from leaking even as columns grow.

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
