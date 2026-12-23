# Docker Compose, Nginx & Testing (Pytest)

What separates a hobby demo from a shippable startup backend is **one command to boot cleanly** (`docker compose up --build`) and **automated tests proving auth, billing math, and concurrency don't silently break**.

Follow the exact four-service Compose pattern already working in `scarf-platform`:
1. `postgres` (internal network only, named persistent volume + healthcheck)
2. `migrate` (runs `alembic upgrade head` once and exits — prevents race conditions when scaling!)
3. `backend` (stateless FastAPI replicas waiting for `migrate` to succeed)
4. `frontend` (Nginx serving built React static assets and proxying `/api/*` → `backend:8000` on the same origin!)

**Read / clone:** [SCARF `compose.yaml` & `backend/tests/test_api.py`](https://github.com/Pranav-cmyk/scarf-platform)

### Try it

- [ ] Run SCARF's backend tests locally (`cd backend && uv run --with pytest --with httpx --with . pytest`) and inspect how test fixtures isolate database state.
- [ ] Add Nginx security headers (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `client_max_body_size` cap, and rate-limit zones on `/api/auth/login`).
- [ ] Write 5 Pytest tests for Gaurav's Startup covering: valid check-in, expired-induction rejection, duplicate scan idempotency, ticket state transition, and RA-billing math.

---

← [[Data Viz, Forms & React Flow Canvas]]  |  **Next:** [[SCARF Codebase Walkthrough & Polish]] — Apply this core stack immediately to polish your live SCARF platform.
