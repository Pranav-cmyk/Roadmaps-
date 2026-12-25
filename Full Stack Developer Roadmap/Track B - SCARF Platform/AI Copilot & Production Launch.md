# AI Copilot & Production Launch

SCARF already includes `backend/app/llm.py` wired to an OpenAI-compatible endpoint (`gemma4:latest` via Ollama by default). Treat the LLM as a **structured draft copilot**, never an unreviewed autopilot — return **validated Pydantic JSON**, preview the proposed block on the canvas, and require trainer click-to-accept!

For real-world launch readiness:
- **TLS & Secrets:** HTTPS reverse proxy (Caddy / cloud LB), `ENVIRONMENT=production`, `COOKIE_SECURE=true`, strong 32-byte `JWT_SECRET` via `openssl rand -hex 32`.
- **Backups:** Scheduled off-host `pg_dump` cron **+ actually test restoring** it into a scratch container once a month!
- **PWA Polish:** Installable mobile icon, manifest, and clear reconnect banner when gym Wi-Fi drops.

**Read / clone:** [SCARF `README.md` & `backend/app/llm.py`](https://github.com/Pranav-cmyk/scarf-platform)

### Watch & learn

1. **Local Ollama + FastAPI Integration:** Follow [Learn Ollama in 15 Minutes](https://www.youtube.com/watch?v=UtSSMs6ObqY), [Build an API with Python (FastAPI + Ollama)](https://www.youtube.com/watch?v=cy6EAp4iNN4), and [Run Ollama + Docker + FastAPI](https://www.youtube.com/watch?v=0c96PQd3nA8).
2. **RAG / Agent Extension:** Bookmark [Build Your Own Local RAG AI Agent with Python & Ollama](https://www.youtube.com/watch?v=Y6sn-yGhRmI) for grounding workout feedback in each client's history.
3. **Deploy Behind Nginx:** Follow [NGINX Reverse Proxy via Docker Compose](https://www.youtube.com/watch?v=vwBiffaPl1E).

### Try it

- [ ] Write a strict Pydantic schema + prompt that drafts a 1-week Deload block from a client's last 3 weeks of fatigue/RPE stats and renders it as a preview before saving.
- [ ] Set up a local backup + restore drill script (`pg_dump` → drop scratch DB → `pg_restore` → verify row counts match).
- [ ] Walk through every item of SCARF's own Production Checklist in `README.md` before inviting your first external beta trainer.

---

← [[Coaching Analytics & Roadmap Templates]]  |  **Next:** [[C1.1 Real-Name Check-In & Man-Day Engine]] — Pivot straight into Gaurav's Startup MVP pipeline — reusing the exact same FastAPI + Postgres + React stack.
