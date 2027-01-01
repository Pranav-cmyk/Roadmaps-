# Docker Compose, Nginx & Testing (Pytest)

*1-Week Module · Track A · Goal: Containerize the 4-service stack, harden Nginx with rate limits & headers, and ship 5 green core Pytest checks.*

## 1. Introduction

Mirror `scarf-platform`'s 4-service Compose stack (`docker compose up --build`) so both **SCARF** and **Con-Fin-Ops** boot identically on your laptop and in production:

1. `postgres` — internal only, persistent volume + healthcheck
2. `migrate` — one-shot `alembic upgrade head` (no replica races)
3. `backend` — FastAPI waiting on `migrate`
4. `frontend` — Nginx serving built React assets + proxying `/api/*` → `backend:8000`

**Read / clone:** [SCARF `compose.yaml` & `backend/tests/test_api.py`](https://github.com/Pranav-cmyk/scarf-platform)

## 2. Quickstart — Jump Straight to What We're Building

Boot the full 4-service stack and run backend tests in two commands:

```bash
docker compose up --build -d && (cd backend && uv run --with pytest --with httpx --with . pytest -v)
```

Expected output: `migrate` exits `0`, `postgres`/`backend`/`frontend` show healthy, and every Pytest test reports `PASSED`.

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~40 min) — 4-Service Compose Stack & Fixtures

- [ ] Watch [Learn Docker — Full DevOps Course (freeCodeCamp 2026)](https://www.youtube.com/watch?v=rjjES5IsPdg) **(Part 1: ~0:00–0:40 — multi-stage builds, volumes, healthchecks; save rest as reference)** (or [Docker Tutorial for Beginners](https://www.youtube.com/watch?v=fqMOX6JJhGo)).
- [ ] Focus on the one-shot `migrate` service with `service_completed_successfully` (prevents replica races).

> **Why it matters:** A one-shot `migrate` container prevents multiple API workers from colliding when altering database tables on startup.

**Try it:**

- [ ] Run SCARF's backend tests locally (`cd backend && uv run --with pytest --with httpx --with . pytest`) and inspect how test fixtures (`@pytest.fixture`) isolate database state.

*See how a 20-line fixture gives every single test a spotless, isolated database:*

> **Solution (Solution — Ex 1 (Run Pytest & `conftest.py` Fixture)):** [[Docker Compose, Nginx & Testing (Pytest) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~35 min) — Hardened Nginx Reverse Proxy

- [ ] Watch [Full NGINX Tutorial — Demo Project with Docker](https://www.youtube.com/watch?v=q8OleYuqntY) (~0:00–0:20).
- [ ] Watch [Configure a Docker Nginx Reverse Proxy](https://www.youtube.com/watch?v=ZmH1L1QeNHk) (~0:00–0:15).
- [ ] Configure same-origin `/api/*` (avoids CORS pain), `limit_req_zone` (rate limit), `client_max_body_size`, and `nosniff`/`DENY` headers.

> **Why it matters:** Nginx shields FastAPI from raw internet traffic, stops login brute-forcing with `429`, and keeps cookies same-origin automatically.

**Try it:**

- [ ] Add Nginx security headers (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `client_max_body_size` cap, and rate-limit zones on `/api/auth/login`).

*Drop in this hardened `default.conf` and verify it passes `nginx -t`:*

> **Solution (Solution — Ex 2 (Hardened `frontend/nginx/default.conf`)):** [[Docker Compose, Nginx & Testing (Pytest) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~45 min) — Pytest Business Invariants & Playwright

- [ ] Watch [Pytest Tutorial — freeCodeCamp](https://www.youtube.com/watch?v=cHYq1MRoyI0) **(Part 1: ~0:00–0:30)** (or [Pytest in 90 Min](https://www.youtube.com/watch?v=hoWPZMJ03UA) — ~0:00–0:30).
- [ ] Watch [Playwright Tutorial Crash Course with TypeScript](https://www.youtube.com/watch?v=Ov9e_F8I5zc) (~0:00–0:15).
- [ ] Focus on DB isolation & negative business invariants (testing rejected cases).

> **Why it matters:** Testing failure cases — expired inductions, duplicate scans, illegal ticket jumps — protects billing integrity before a single rupee moves.

**Try it:**

- [ ] Write 5 Pytest tests for Gaurav's Startup covering: valid check-in, expired-induction rejection, duplicate scan idempotency (no double count), ticket state transition, and RA-billing math.

*Run these 5 tests and watch your core Con-Fin-Ops rules turn green in milliseconds:*

> **Solution (Solution — Ex 3 (`test_confinops_core.py`)):** [[Docker Compose, Nginx & Testing (Pytest) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 4 (~25 min) — Track A Wrap & Merge Gate

- [ ] Run `docker compose exec frontend nginx -t`, `pytest -v`, and `npm run build` end to end.
- [ ] Mark your Track A nodes Green once every check passes.

> **Why it matters:** You now own the complete, repeatable full-stack engineering spine — ready to ship straight into SCARF (Track B) and Con-Fin-Ops (Track C1).

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Docker Compose` | Tool running multiple containers together from one `compose.yaml` file |
| `multi-stage build` | Dockerfile technique discarding build tools to keep final images tiny |
| `volume` | Persistent disk area so database data survives container restarts |
| `healthcheck` | Periodic probe confirming Postgres is ready to accept connections |
| `migrate` / `alembic upgrade head` | One-shot container applying all pending database schema updates |
| `replica race` | Two API containers running migrations at the same instant and crashing |
| `service_completed_successfully` | Compose wait rule ensuring `backend` waits until `migrate` exits cleanly |
| `Nginx` / `reverse proxy` | Front-door web server serving static files and forwarding `/api/*` to FastAPI |
| `same-origin` / `CORS` | Serving UI & API on one domain so browsers don't block cross-origin calls |
| `limit_req_zone` | Nginx rule throttling requests per IP to slow brute-force logins |
| `429` | HTTP Too Many Requests — returned when a client trips a rate limit |
| `client_max_body_size` | Nginx cap blocking oversized file uploads (`10m` = 10 MB) |
| `X-Content-Type-Options: nosniff` | Header stopping browsers from guessing file types (blocks script sniffing) |
| `X-Frame-Options: DENY` | Header blocking other sites from embedding your app in an iframe (clickjacking) |
| `Referrer-Policy` / `Permissions-Policy` | Headers limiting leaked URLs and unused camera/mic/GPS APIs |
| `Pytest` | Python automated testing framework |
| `@pytest.fixture` | Reusable helper that creates and cleans up test DBs/clients |
| `Playwright` | Automated browser tool for end-to-end UI smoke tests |
| `SQLite` | Lightweight in-memory database used for fast unit tests |
| `RLS` / `NUMERIC` / `EXPLAIN` | PostgreSQL-only features that require testing against real Postgres |
| `negative business invariant` | Test proving invalid actions (expired ID, illegal jump) are rejected |
| `idempotency` | Running the same scan twice produces the exact same result without duplicates |
| `RA billing` / `paise` | Running Account billing / 1/100th of a Rupee stored as an exact integer |
| `uv` | Fast Python package and virtual environment runner |

## 5. Next Module

← [[Data Viz, Forms & React Flow Canvas]]  |  **Next:** [[SCARF Codebase Walkthrough & Polish]] — Apply this core stack immediately to polish your live SCARF platform.
