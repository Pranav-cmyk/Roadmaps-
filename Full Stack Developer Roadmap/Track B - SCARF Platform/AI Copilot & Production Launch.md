# AI Copilot & Production Launch

SCARF already includes `backend/app/llm.py` wired to an OpenAI-compatible endpoint (`gemma4:latest` via Ollama by default). Treat the LLM as a **structured draft copilot**, never an unreviewed autopilot — return **validated Pydantic JSON**, preview the proposed block on the canvas, and require trainer click-to-accept!

For real-world launch readiness:
- **TLS & Secrets:** HTTPS reverse proxy (Caddy / cloud LB), `ENVIRONMENT=production`, `COOKIE_SECURE=true`, strong 32-byte `JWT_SECRET` via `openssl rand -hex 32`.
- **Backups:** Scheduled off-host `pg_dump` cron **+ actually test restoring** it into a scratch container once a month!
- **PWA Polish:** Installable mobile icon, manifest, and clear reconnect banner when gym Wi-Fi drops.

**Read / clone:** [SCARF `README.md` & `backend/app/llm.py`](https://github.com/Pranav-cmyk/scarf-platform)

### Try it

- [ ] Write a strict Pydantic schema + prompt that drafts a 1-week Deload block from a client's last 3 weeks of fatigue/RPE stats and renders it as a preview before saving.
- [ ] Set up a local backup + restore drill script (`pg_dump` → drop scratch DB → `pg_restore` → verify row counts match).
- [ ] Walk through every item of SCARF's own Production Checklist in `README.md` before inviting your first external beta trainer.

---

← [[Coaching Analytics & Roadmap Templates]]  |  **Next:** [[C1.1 Real-Name Check-In & Man-Day Engine]] — Pivot straight into Gaurav's Startup MVP pipeline — reusing the exact same FastAPI + Postgres + React stack.
