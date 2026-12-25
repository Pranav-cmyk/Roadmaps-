# Docker Compose, Nginx & Testing (Pytest)

What separates a hobby demo from a shippable startup backend is **one command to boot cleanly** (`docker compose up --build`) and **automated tests proving auth, billing math, and concurrency don't silently break**.

Follow the exact four-service Compose pattern already working in `scarf-platform`:
1. `postgres` (internal network only, named persistent volume + healthcheck)
2. `migrate` (runs `alembic upgrade head` once and exits — prevents race conditions when scaling!)
3. `backend` (stateless FastAPI replicas waiting for `migrate` to succeed)
4. `frontend` (Nginx serving built React static assets and proxying `/api/*` → `backend:8000` on the same origin!)

**Read / clone:** [SCARF `compose.yaml` & `backend/tests/test_api.py`](https://github.com/Pranav-cmyk/scarf-platform)

### Watch & learn

1. **Docker & Compose:** Start with [Learn Docker — Full DevOps Course (freeCodeCamp 2026)](https://www.youtube.com/watch?v=rjjES5IsPdg) (or [Docker Tutorial for Beginners](https://www.youtube.com/watch?v=fqMOX6JJhGo)).
2. **Nginx Reverse Proxy:** Watch [Full NGINX Tutorial — Demo Project with Docker](https://www.youtube.com/watch?v=q8OleYuqntY) and [Configure a Docker Nginx Reverse Proxy](https://www.youtube.com/watch?v=ZmH1L1QeNHk).
3. **Testing (Pytest + Playwright):** Watch [Pytest Tutorial — freeCodeCamp](https://www.youtube.com/watch?v=cHYq1MRoyI0) (or [Pytest in 90 Min](https://www.youtube.com/watch?v=hoWPZMJ03UA)), and for E2E frontend tests watch [Playwright Tutorial Crash Course with TypeScript](https://www.youtube.com/watch?v=Ov9e_F8I5zc).

### Try it

- [ ] Run SCARF's backend tests locally (`cd backend && uv run --with pytest --with httpx --with . pytest`) and inspect how test fixtures isolate database state.
- [ ] Add Nginx security headers (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `client_max_body_size` cap, and rate-limit zones on `/api/auth/login`).
- [ ] Write 5 Pytest tests for Gaurav's Startup covering: valid check-in, expired-induction rejection, duplicate scan idempotency, ticket state transition, and RA-billing math.

---

← [[Data Viz, Forms & React Flow Canvas]]  |  **Next:** [[SCARF Codebase Walkthrough & Polish]] — Apply this core stack immediately to polish your live SCARF platform.
