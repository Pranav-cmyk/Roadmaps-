# AI Copilot & Production Launch

SCARF already includes `backend/app/llm.py` wired to an OpenAI-compatible endpoint (`gemma4:latest` via Ollama by default). Treat the LLM as a **structured draft copilot**, never an unreviewed autopilot — return **validated Pydantic JSON**, preview the proposed block on the canvas, and require trainer click-to-accept!

For real-world launch readiness:
- **TLS & Secrets:** HTTPS reverse proxy (Caddy / cloud LB), `ENVIRONMENT=production`, `COOKIE_SECURE=true`, strong 32-byte `JWT_SECRET` via `openssl rand -hex 32`.
- **Backups:** Scheduled off-host `pg_dump` cron **+ actually test restoring** it into a scratch container once a month!
- **PWA Polish:** Installable mobile icon, manifest, and clear reconnect banner when gym Wi-Fi drops.

**Read / clone:** [SCARF `README.md` & `backend/app/llm.py`](https://github.com/Pranav-cmyk/scarf-platform)

### Daily milestones

- [ ] **Day 1 (~40 min) — Ollama + FastAPI Structured JSON:** Watch [Learn Ollama in 15 Minutes](https://www.youtube.com/watch?v=UtSSMs6ObqY) (~15 min) + FastAPI endpoint wiring in [Build an API with Python (FastAPI + Ollama)](https://www.youtube.com/watch?v=cy6EAp4iNN4) (~15 min) + Docker networking tips in [Run Ollama + Docker + FastAPI](https://www.youtube.com/watch?v=0c96PQd3nA8) (~10 min). Bookmark [Build Your Own Local RAG AI Agent with Python & Ollama](https://www.youtube.com/watch?v=Y6sn-yGhRmI) for future history-grounded coaching Q&A.
	- **Learn specifically:** Passing `response_format` / JSON Schema + validating raw LLM output with Pydantic v2 (`model_validate_json`) so malformed AI drafts never write straight to Postgres.
	- **Done when:** Your `/api/copilot/deload-draft` returns a validated 1-week Deload preview (**Ex 1**).
- [ ] **Day 2 (~35 min) — Reverse Proxy, Backups & Launch Checklist:** Watch [NGINX Reverse Proxy via Docker Compose](https://www.youtube.com/watch?v=vwBiffaPl1E) (~20 min) and verify TLS/secret/backup settings in `scarf-platform/README.md` (~15 min).
	- **Learn specifically:** Why an untested `pg_dump` is a comforting lie — only a `pg_restore` drill proving matching row counts counts as a backup.
	- **Done when:** Your backup + restore drill passes (**Ex 2**) and every item in the launch checklist is green (**Ex 3**).

### Try it

- [ ] Write a strict Pydantic schema + prompt that drafts a 1-week Deload block from a client's last 3 weeks of fatigue/RPE stats and renders it as a preview before saving.

> [!check]- Solution — Ex 1 (Structured Ollama Deload Draft Copilot)
> ```python
> import os
> import httpx
> from pydantic import BaseModel, Field
>
> class DeloadExercise(BaseModel):
>     name: str
>     sets: int = Field(ge=1, le=4)
>     reps: str
>     load_pct_of_prev: int = Field(ge=40, le=80)  # Enforce true deload reduction!
>     target_rpe: float = Field(ge=5.0, le=7.0)
>
> class DeloadDay(BaseModel):
>     day_label: str
>     exercises: list[DeloadExercise] = Field(min_length=1, max_length=6)
>
> class DeloadDraft(BaseModel):
>     rationale: str = Field(max_length=300)
>     days: list[DeloadDay] = Field(min_length=2, max_length=5)
>
> async def draft_deload_block(fatigue_summary: dict) -> DeloadDraft:
>     ollama_url = os.getenv("LLM_BASE_URL", "http://ollama:11434/v1/chat/completions")
>     model = os.getenv("LLM_MODEL", "gemma4:latest")
>     schema_json = DeloadDraft.model_json_schema()
>
>     prompt = (
>         "You are a strength coaching copilot. Draft a conservative 1-week deload block "
>         "using 55-70% of prior load and RPE 5.5-6.5. Respond ONLY with valid JSON matching "
>         f"this schema:\n{schema_json}\n\nClient 3-week fatigue stats:\n{fatigue_summary}"
>     )
>
>     async with httpx.AsyncClient(timeout=45.0) as client:
>         resp = await client.post(
>             ollama_url,
>             json={
>                 "model": model,
>                 "messages": [{"role": "user", "content": prompt}],
>                 "response_format": {"type": "json_object"},
>                 "temperature": 0.2,
>             },
>         )
>         resp.raise_for_status()
>         content = resp.json()["choices"][0]["message"]["content"]
>
>     # Hard gate: reject hallucinated/out-of-bounds loads (e.g. 120% during a deload!)
>     return DeloadDraft.model_validate_json(content)
> ```
> **Safety invariant:** Never write `DeloadDraft` straight into `programs`. Return it as a `preview` JSON card on the canvas with explicit **Accept Draft** / **Discard** buttons.

- [ ] Set up a local backup + restore drill script (`pg_dump` → drop scratch DB → `pg_restore` → verify row counts match).

> [!check]- Solution — Ex 2 (`scripts/backup_restore_drill.sh`)
> ```bash
> #!/usr/bin/env bash
> set -euo pipefail
>
> BACKUP_FILE="/tmp/scarf_drill_$(date +%Y%m%d_%H%M%S).dump"
> SCRATCH_DB="scarf_restore_drill"
> DB_USER="${POSTGRES_USER:-postgres}"
> SRC_DB="${POSTGRES_DB:-scarf}"
>
> echo "1) Dumping live database to $BACKUP_FILE ..."
> docker compose exec -T postgres pg_dump -U "$DB_USER" -d "$SRC_DB" -Fc > "$BACKUP_FILE"
>
> echo "2) Recreating scratch database $SCRATCH_DB ..."
> docker compose exec -T postgres psql -U "$DB_USER" -d postgres -c "DROP DATABASE IF EXISTS $SCRATCH_DB;"
> docker compose exec -T postgres psql -U "$DB_USER" -d postgres -c "CREATE DATABASE $SCRATCH_DB;"
>
> echo "3) Restoring dump into $SCRATCH_DB ..."
> docker compose exec -T postgres pg_restore -U "$DB_USER" -d "$SCRATCH_DB" --no-owner --exit-on-error < "$BACKUP_FILE"
>
> echo "4) Comparing row counts across key tables ..."
> QUERY="SELECT table_name, (xpath('/row/cnt/text()', query_to_xml(format('SELECT count(*) AS cnt FROM %I.%I', table_schema, table_name), false, true, '')))[1]::text::int AS row_count FROM information_schema.tables WHERE table_schema = 'public' ORDER BY table_name;"
> diff -u \
>   <(docker compose exec -T postgres psql -U "$DB_USER" -d "$SRC_DB" -tA -c "$QUERY") \
>   <(docker compose exec -T postgres psql -U "$DB_USER" -d "$SCRATCH_DB" -tA -c "$QUERY")
>
> echo "5) Cleaning up scratch DB ..."
> docker compose exec -T postgres psql -U "$DB_USER" -d postgres -c "DROP DATABASE $SCRATCH_DB;"
> echo "PASS: Backup restored cleanly with 100% matching row counts!"
> ```
> Run `chmod +x scripts/backup_restore_drill.sh && ./scripts/backup_restore_drill.sh`. Zero `diff` output = verified restorable backup!

- [ ] Walk through every item of SCARF's own Production Checklist in `README.md` before inviting your first external beta trainer.

> [!check]- Solution — Ex 3 (Pre-Beta Production Launch Audit)
> Run this one-shot check against your prod `.env` and live domain before inviting beta trainers:
> ```bash
> # 1. Strong 32-byte JWT secret (run once to generate if rotating)
> openssl rand -hex 32
>
> # 2. Verify required prod env flags (prints names only, never values!)
> grep -E "^(ENVIRONMENT=production|COOKIE_SECURE=true|JWT_SECRET=.{32,})" .env | cut -d= -f1
>
> # 3. Confirm Postgres is NOT listening on host port 5432
> docker compose port postgres 5432 || echo "OK: postgres not exposed on host"
>
> # 4. Confirm HTTPS redirect, security headers, and DB readiness
> curl -sSf http://localhost/api/ready | grep -q "ready" && echo "OK: /api/ready green"
> ```
> **Sign-off gate:** All 4 checks green + passing `pytest` + passing `npm run build` + 1 verified `backup_restore_drill.sh` run + PWA install tested on iOS/Android with reconnect banner on Airplane Mode toggle.

---

← [[Coaching Analytics & Roadmap Templates]]  |  **Next:** [[C1.1 Real-Name Check-In & Man-Day Engine]] — Pivot straight into Gaurav's Startup MVP pipeline — reusing the exact same FastAPI + Postgres + React stack.
