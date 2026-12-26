# Coaching Analytics & Roadmap Templates

Trainers scale from 2 clients (Archana & Harshita) to 50 clients only when **programming takes minutes** (reusable templates!) and **red flags surface automatically** (missed sessions, stalled lifts, climbing RPE).

Compute clean coaching KPIs directly in SQLAlchemy (`backend/app/analytics.py`):
- **Adherence %:** completed sessions ÷ scheduled sessions over trailing 14/30 days
- **Estimated 1RM / Volume Trend:** `load * (1 + reps / 30)` (Epley formula) per movement across weeks
- **Fatigue / Deload Flag:** average RPE rising ≥1.5 points across two consecutive sessions with flat load
- **Template Cloning:** deep-copy a `Strength / Hypertrophy / Deload` canvas blueprint into a new client's program with fresh IDs and reset completion state!

**Read / clone:** [SCARF `backend/app/analytics.py` & `canvas_layout.py`](https://github.com/Pranav-cmyk/scarf-platform) · [App Features.md](../../App%20Features.md)

### Daily milestones

- [ ] **Day 1 (~40 min) — Reusable React Flow Template Cloning:** Watch the custom nodes, edge remapping, and JSON export/import sections of [Master React Flow in 1 Video — Advanced Course](https://www.youtube.com/watch?v=rk_WSjrmHp8).
	- **Learn specifically:** Why deep-copying a template **must regenerate every node UUID and remap edge `source`/`target` IDs** (leaving old IDs corrupts React Flow state and collides DB primary keys!).
	- **Done when:** Your **Clone Program Template** endpoint duplicates a 6-week block in 1 request (**Ex 1**).
- [ ] **Day 2 (~45 min) — Analytics SQL & Window Functions:** Watch the `GROUP BY`, `FILTER (WHERE ...)`, and window-function (`LAG`, rolling averages) chapters of [PostgreSQL 5h One-Shot](https://www.youtube.com/watch?v=yP1VT0qDLmI).
	- **Learn specifically:** Computing trailing 30-day adherence %, weekly Epley e1RM progression, and fatigue flags directly from `snapshot_json` without loading raw history into Python memory.
	- **Done when:** You ship the adherence + top-3 lift progression endpoint/chart (**Ex 2**) and the privacy-safe public share card toggle (**Ex 3**).

### Try it

- [ ] Add a **Clone Program Template** endpoint so duplicating an entire 6-week block for a new client takes 1 click.

> [!check]- Solution — Ex 1 (Deep-Copy Template Cloner with Remapped IDs)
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
>     """Deep-copy nodes/edges with fresh UUIDs and reset completion state."""
>     id_map: dict[str, str] = {}
>     new_nodes: list[dict] = []
>
>     for raw in nodes:
>         node = deepcopy(raw)
>         old_id = str(node["id"])
>         new_id = str(uuid4())
>         id_map[old_id] = new_id
>         node["id"] = new_id
>         data = node.setdefault("data", {})
>         data["completed"] = False
>         data["completed_at"] = None
>         new_nodes.append(node)
>
>     new_edges: list[dict] = []
>     for raw in edges:
>         src, tgt = str(raw["source"]), str(raw["target"])
>         if src not in id_map or tgt not in id_map:
>             continue  # Drop dangling edges safely
>         edge = deepcopy(raw)
>         edge["id"] = str(uuid4())
>         edge["source"] = id_map[src]
>         edge["target"] = id_map[tgt]
>         new_edges.append(edge)
>
>     return new_nodes, new_edges
>
> @router.post("/{template_id}/clone", status_code=status.HTTP_201_CREATED)
> def clone_template(template_id: UUID, payload: CloneRequest, db: DbDep, user: CurrentUser):
>     src = db.get(Program, template_id)
>     if not src or src.trainer_id != user.id:
>         raise HTTPException(status.HTTP_404_NOT_FOUND, "Template not found")
>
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

- [ ] Plot adherence % and top-3 exercise progression curves on `ProgramProgress.tsx` using real logged `snapshot_json` data.

> [!check]- Solution — Ex 2 (Adherence % + Epley e1RM + Fatigue Flag)
> **Backend helper (`backend/app/analytics.py`):**
> ```python
> from collections import defaultdict
> from datetime import datetime, timedelta, timezone
>
> def epley_e1rm(load_kg: float, reps: int) -> float:
>     if reps <= 1:
>         return round(load_kg, 1)
>     return round(load_kg * (1.0 + reps / 30.0), 1)
>
> def compute_coaching_metrics(sessions: list[dict], days: int = 30) -> dict:
>     cutoff = datetime.now(timezone.utc) - timedelta(days=days)
>     recent = [s for s in sessions if s["scheduled_at"] >= cutoff]
>     scheduled = len(recent)
>     completed = sum(1 for s in recent if s["completed_at"] is not None)
>     adherence_pct = round((completed / scheduled) * 100.0, 1) if scheduled else 0.0
>
>     # Best Epley e1RM per exercise per date + RPE fatigue check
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
>
>     top3 = sorted(series.items(), key=lambda kv: len(kv[1]), reverse=True)[:3]
>     progression = []
>     for name, pts in top3:
>         deload_flag = False
>         if len(pts) >= 2:
>             prev, curr = pts[-2], pts[-1]
>             deload_flag = (curr["load_kg"] <= prev["load_kg"]) and ((curr["rpe"] - prev["rpe"]) >= 1.5)
>         progression.append({"exercise": name, "points": pts, "deload_flag": deload_flag})
>
>     return {"window_days": days, "adherence_pct": adherence_pct, "top_lifts": progression}
> ```
> **Frontend render (`ProgramProgress.tsx`):** Show a single `Adherence {metrics.adherence_pct}%` KPI card plus one mini `<svg>` sparkline card per entry in `top_lifts`, highlighting `deload_flag` with an amber badge (*"RPE jumped ≥1.5 at flat load — consider deload"*).

- [ ] Add an optional **public progress share card** toggle (from your `App Features.md` note!) exposing only chosen milestones — never private notes or body metrics.

> [!check]- Solution — Ex 3 (Privacy-Safe Public Share Card Allowlist)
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
> # Explicit allowlist schema — impossible to accidentally leak trainer notes or bodyweight!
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
>
>     prog.share_enabled = enabled
>     if enabled and not prog.share_token:
>         prog.share_token = secrets.token_urlsafe(24)  # Unpredictable 192-bit token
>     elif not enabled:
>         prog.share_token = None  # Revokes old link immediately
>     db.commit()
>     return {"share_enabled": prog.share_enabled, "share_token": prog.share_token}
>
> @router.get("/public/share/{token}", response_model=PublicShareCard)
> def get_public_share(token: str, db: DbDep):
>     prog = db.scalar(
>         select(Program).where(Program.share_token == token, Program.share_enabled.is_(True))
>     )
>     if not prog:
>         raise HTTPException(status.HTTP_404_NOT_FOUND, "Share link inactive")
>     return PublicShareCard(
>         program_title=prog.title,
>         adherence_pct=prog.cached_adherence_pct or 0.0,
>         milestones=list(prog.public_milestones_json or []),  # Opt-in milestones only
>     )
> ```
> **Security invariant:** Returning `response_model=PublicShareCard` guarantees private notes, emails, session IDs, and body metrics can **never** leak even if the SQLAlchemy model gains new columns later.

---

← [[Trainer-Client Comms & Notifications]]  |  **Next:** [[AI Copilot & Production Launch]] — Layer in safe AI-assisted program drafts and harden SCARF for real paying users.
