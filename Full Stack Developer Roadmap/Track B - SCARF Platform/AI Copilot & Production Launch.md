# AI Copilot & Production Launch

`backend/app/llm.py` calls an OpenAI-compatible local model endpoint (`gemma4:latest` via Ollama). Treat LLMs (Large Language Models) as **validated draft copilots** — force strict Pydantic JSON output, preview it on canvas, and require a human trainer click-to-accept — before completing launch essentials:

- **TLS & Secrets:** HTTPS proxy, `ENVIRONMENT=production`, `COOKIE_SECURE=true`, 32-byte `JWT_SECRET` (`openssl rand -hex 32`).
- **Backups:** Off-host `pg_dump` cron + monthly `pg_restore` drill.
- **PWA:** Installable icon/manifest + offline reconnect banner.

**Read / clone:** [SCARF `README.md` & `backend/app/llm.py`](https://github.com/Pranav-cmyk/scarf-platform)

### Terms used here

| Term / Symbol | Plain-English meaning |
|---|---|
| `LLM` / `Ollama` | Large Language Model / local server running open models like `gemma4:latest` |
| `RAG` | Retrieval-Augmented Generation — grounding LLM prompts in your own data |
| `response_format` | API option nudging the LLM to return valid JSON instead of prose |
| `model_validate_json` | Pydantic v2 check parsing and verifying LLM JSON against strict bounds |
| `Deload` | Planned lighter training week (~55–70% load) to clear fatigue |
| `RPE` | Rate of Perceived Exertion — 1–10 scale of how hard a set felt |
| `TLS` / `HTTPS` | Transport Layer Security — encrypted web connection |
| `COOKIE_SECURE=true` | Sends auth cookies strictly over HTTPS (never plain HTTP) |
| `JWT_SECRET` | Secret key signing login tokens (`openssl rand -hex 32` generates 32 bytes) |
| `pg_dump` / `pg_restore` | PostgreSQL tools exporting and restoring database backup archives |
| `cron` | Scheduled background job runner (e.g., nightly automated backups) |
| `PWA` / `manifest` | Progressive Web App — lets a website install like a phone app |
| `Reverse Proxy` (`Nginx`) | Front-door server terminating HTTPS and forwarding `/api/*` to FastAPI |
| `CI/CD` / launch gate | Pre-release checklist (`pytest`, build, backup drill, `/api/ready`) |

---

### Daily milestones

#### Day 1 (~40 min) — Ollama Structured JSON

- [ ] Watch [Learn Ollama in 15 Minutes](https://www.youtube.com/watch?v=UtSSMs6ObqY) (~15 min).
- [ ] Watch [Build an API with Python (FastAPI + Ollama)](https://www.youtube.com/watch?v=cy6EAp4iNN4) (~15 min).
- [ ] Watch [Run Ollama + Docker + FastAPI](https://www.youtube.com/watch?v=0c96PQd3nA8) (~10 min; ref: [Build Your Own Local RAG AI Agent with Python & Ollama](https://www.youtube.com/watch?v=Y6sn-yGhRmI)).
- [ ] Enforce `response_format` + `model_validate_json` (strict JSON gate) and ship the `/api/copilot/deload-draft` preview (**Ex 1**).

> **Why it matters:** LLMs sometimes hallucinate extra fields or extreme loads — validating output with Pydantic and requiring trainer approval keeps clients safe.

**Try it:**

- [ ] Write a strict Pydantic schema + prompt that drafts a 1-week Deload (recovery) block from a client's last 3 weeks of fatigue/RPE (effort score) stats and renders it as a preview before saving.

> [!check]- Solution — Ex 1 (Structured Ollama Deload Draft)
> ```python
> import os, httpx
> from pydantic import BaseModel, Field
>
> class DeloadExercise(BaseModel):
>     name: str
>     sets: int = Field(ge=1, le=4)
>     reps: str
>     load_pct_of_prev: int = Field(ge=40, le=80)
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
>     prompt = (
>         "You are a strength coaching copilot. Draft a conservative 1-week deload block "
>         "using 55-70% of prior load and RPE 5.5-6.5. Respond ONLY with valid JSON matching "
>         f"this schema:\n{DeloadDraft.model_json_schema()}\n\nClient 3-week fatigue stats:\n{fatigue_summary}"
>     )
>     async with httpx.AsyncClient(timeout=45.0) as client:
>         resp = await client.post(ollama_url, json={
>             "model": model,
>             "messages": [{"role": "user", "content": prompt}],
>             "response_format": {"type": "json_object"},
>             "temperature": 0.2,
>         })
>         resp.raise_for_status()
>         content = resp.json()["choices"][0]["message"]["content"]
>     return DeloadDraft.model_validate_json(content)
> ```
> Return as preview JSON with **Accept Draft** / **Discard** buttons — never auto-save to `programs`.

#### Day 2 (~35 min) — Proxy, Backups & Launch

- [ ] Watch [NGINX Reverse Proxy via Docker Compose](https://www.youtube.com/watch?v=vwBiffaPl1E) (~20 min).
- [ ] Read `scarf-platform/README.md` (~15 min).
- [ ] Run the backup/restore drill (**Ex 2**) — only a tested `pg_restore` counts as a real backup — and pass the pre-beta audit (**Ex 3**).

> **Why it matters:** Untested backup files fail silently the day you need them most; restoring to a scratch DB proves every row comes back intact.

**Try it:**

- [ ] Set up a local backup + restore drill script (`pg_dump` → drop scratch DB → `pg_restore` → verify row counts match).

> [!check]- Solution — Ex 2 (`scripts/backup_restore_drill.sh`)
> ```bash
> #!/usr/bin/env bash
> set -euo pipefail
> BACKUP_FILE="/tmp/scarf_drill_$(date +%Y%m%d_%H%M%S).dump"
> SCRATCH_DB="scarf_restore_drill"
> DB_USER="${POSTGRES_USER:-postgres}"
> SRC_DB="${POSTGRES_DB:-scarf}"
> docker compose exec -T postgres pg_dump -U "$DB_USER" -d "$SRC_DB" -Fc > "$BACKUP_FILE"
> docker compose exec -T postgres psql -U "$DB_USER" -d postgres -c "DROP DATABASE IF EXISTS $SCRATCH_DB;"
> docker compose exec -T postgres psql -U "$DB_USER" -d postgres -c "CREATE DATABASE $SCRATCH_DB;"
> docker compose exec -T postgres pg_restore -U "$DB_USER" -d "$SCRATCH_DB" --no-owner --exit-on-error < "$BACKUP_FILE"
> QUERY="SELECT table_name, (xpath('/row/cnt/text()', query_to_xml(format('SELECT count(*) AS cnt FROM %I.%I', table_schema, table_name), false, true, '')))[1]::text::int AS row_count FROM information_schema.tables WHERE table_schema = 'public' ORDER BY table_name;"
> diff -u \
>   <(docker compose exec -T postgres psql -U "$DB_USER" -d "$SRC_DB" -tA -c "$QUERY") \
>   <(docker compose exec -T postgres psql -U "$DB_USER" -d "$SCRATCH_DB" -tA -c "$QUERY")
> docker compose exec -T postgres psql -U "$DB_USER" -d postgres -c "DROP DATABASE $SCRATCH_DB;"
> echo "PASS: Backup restored cleanly with 100% matching row counts!"
> ```

- [ ] Walk through every item of SCARF's own Production Checklist in `README.md` before inviting your first external beta trainer.

> [!check]- Solution — Ex 3 (Pre-Beta Launch Audit)
> ```bash
> openssl rand -hex 32
> grep -E "^(ENVIRONMENT=production|COOKIE_SECURE=true|JWT_SECRET=.{32,})" .env | cut -d= -f1
> docker compose port postgres 5432 || echo "OK: postgres not exposed on host"
> curl -sSf http://localhost/api/ready | grep -q "ready" && echo "OK: /api/ready green"
> ```
> Gate: 4 checks green + `pytest` + `npm run build` + `backup_restore_drill.sh` + PWA offline banner tested.

---

← [[Coaching Analytics & Roadmap Templates]]  |  **Next:** [[C1.1 Real-Name Check-In & Man-Day Engine]] — Pivot straight into Gaurav's Startup MVP pipeline — reusing the exact same FastAPI + Postgres + React stack.
