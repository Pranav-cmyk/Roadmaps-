# AI Copilot & Production Launch — Solutions
*Back to note: [[AI Copilot & Production Launch]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1 (Structured Ollama Deload Draft)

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


## Solution — Ex 2 (`scripts/backup_restore_drill.sh`)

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


## Solution — Ex 3 (Pre-Beta Launch Audit)

> [!check]- Solution — Ex 3 (Pre-Beta Launch Audit)
> ```bash
> openssl rand -hex 32
> grep -E "^(ENVIRONMENT=production|COOKIE_SECURE=true|JWT_SECRET=.{32,})" .env | cut -d= -f1
> docker compose port postgres 5432 || echo "OK: postgres not exposed on host"
> curl -sSf http://localhost/api/ready | grep -q "ready" && echo "OK: /api/ready green"
> ```
> Gate: 4 checks green + `pytest` + `npm run build` + `backup_restore_drill.sh` + PWA offline banner tested.

