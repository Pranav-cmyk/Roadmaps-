# AI Copilot & Production Launch

*1-Week Module · Track B · Goal: Ship a Pydantic-validated Ollama deload draft copilot, run a real `pg_restore` drill, and pass the pre-beta launch audit.*

## 1. Introduction

`backend/app/llm.py` calls an OpenAI-compatible local model endpoint (`gemma4:latest` via **Ollama**). Treat LLMs (Large Language Models) as **validated draft copilots** — force strict Pydantic JSON output, preview it on canvas, and require a human trainer click-to-accept — before completing launch essentials:

- **TLS & Secrets:** HTTPS proxy, `ENVIRONMENT=production`, `COOKIE_SECURE=true`, 32-byte `JWT_SECRET` (`openssl rand -hex 32`).
- **Backups:** Off-host `pg_dump` cron + monthly `pg_restore` drill.
- **PWA:** Installable icon/manifest + offline reconnect banner.

**Read / clone:** [SCARF `README.md` & `backend/app/llm.py`](https://github.com/Pranav-cmyk/scarf-platform)

## 2. Quickstart — Jump Straight to What We're Building

One line verifies production secrets, Postgres isolation, and `/api/ready` readiness in seconds:

```bash
grep -E "^(ENVIRONMENT=production|COOKIE_SECURE=true|JWT_SECRET=.{32,})" .env | cut -d= -f1 && curl -sSf http://localhost/api/ready
```

Expected output: prints all 3 required env var keys (never their secret values!) followed by `{"status":"ready","database":"ok"}`.

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~40 min) — Local Ollama & Structured JSON Draft

- [ ] Watch [Learn Ollama in 15 Minutes](https://www.youtube.com/watch?v=UtSSMs6ObqY) (~0:00–0:15).
- [ ] Watch [Build an API with Python (FastAPI + Ollama)](https://www.youtube.com/watch?v=cy6EAp4iNN4) (~0:00–0:15).
- [ ] Watch [Run Ollama + Docker + FastAPI](https://www.youtube.com/watch?v=0c96PQd3nA8) (~0:00–0:10; ref: [Build Your Own Local RAG AI Agent with Python & Ollama](https://www.youtube.com/watch?v=Y6sn-yGhRmI)).
- [ ] Enforce `response_format` + `model_validate_json` (strict JSON gate).

> **Why it matters:** LLMs sometimes hallucinate extra fields or extreme loads — validating output with Pydantic and requiring trainer approval keeps clients safe.

**Try it:**

- [ ] Write a strict Pydantic schema + prompt that drafts a 1-week Deload (recovery) block from a client's last 3 weeks of fatigue/RPE (effort score) stats and renders it as a preview before saving.

*Force Ollama to speak strict, bounded Pydantic JSON — never auto-save unreviewed AI drafts:*

> **Solution (Solution — Ex 1 (Structured Ollama Deload Draft)):** [[AI Copilot & Production Launch — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~35 min) — Reverse Proxy & Backup/Restore Drill

- [ ] Watch [NGINX Reverse Proxy via Docker Compose](https://www.youtube.com/watch?v=vwBiffaPl1E) (~0:00–0:20).
- [ ] Read `scarf-platform/README.md` (~15 min).

> **Why it matters:** Untested backup files fail silently the day you need them most; restoring to a scratch DB proves every row comes back intact.

**Try it:**

- [ ] Set up a local backup + restore drill script (`pg_dump` → drop scratch DB → `pg_restore` → verify row counts match).

*Run this drill once a month — only a tested restore counts as a real backup:*

> **Solution (Solution — Ex 2 (`scripts/backup_restore_drill.sh`)):** [[AI Copilot & Production Launch — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~25 min) — Pre-Beta Production Audit

- [ ] Walk through SCARF's Production Checklist and confirm Postgres port `5432` stays unexposed.

> **Why it matters:** Running a 4-line launch gate before inviting external trainers catches plain-HTTP cookies and weak JWT secrets immediately.

**Try it:**

- [ ] Walk through every item of SCARF's own Production Checklist in `README.md` before inviting your first external beta trainer.

*Run these 4 fast checks before sharing your live link:*

> **Solution (Solution — Ex 3 (Pre-Beta Launch Audit)):** [[AI Copilot & Production Launch — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 4 (~15 min) — Celebrate & Pivot to Track C1

- [ ] Mark your Track B nodes Green and archive one 30-second demo clip of SCARF running end to end.

> **Why it matters:** Everything you hardened here — auth, migrations, Nginx, tests, backups — transfers straight into Gaurav's Con-Fin-Ops MVP next.

## 4. Key Terms Used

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

## 5. Next Module

← [[Coaching Analytics & Roadmap Templates]]  |  **Next:** [[C1.1 Real-Name Check-In & Man-Day Engine]] — Pivot straight into Gaurav's Startup MVP pipeline — reusing the exact same FastAPI + Postgres + React stack.
