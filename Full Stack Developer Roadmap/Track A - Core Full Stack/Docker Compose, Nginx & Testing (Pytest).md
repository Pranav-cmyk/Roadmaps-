# Docker Compose, Nginx & Testing (Pytest)

What separates a hobby demo from a shippable startup backend is **one command to boot cleanly** (`docker compose up --build`) and **automated tests proving auth, billing math, and concurrency don't silently break**.

Follow the exact four-service Compose pattern already working in `scarf-platform`:
1. `postgres` (internal network only, named persistent volume + healthcheck)
2. `migrate` (runs `alembic upgrade head` once and exits — prevents race conditions when scaling!)
3. `backend` (stateless FastAPI replicas waiting for `migrate` to succeed)
4. `frontend` (Nginx serving built React static assets and proxying `/api/*` → `backend:8000` on the same origin!)

**Read / clone:** [SCARF `compose.yaml` & `backend/tests/test_api.py`](https://github.com/Pranav-cmyk/scarf-platform)

### Daily milestones

- [ ] **Day 1 (~40 min) — Docker Compose 4-Service Stack:** Watch the multi-stage builds, volumes, healthchecks, and Compose networking sections of [Learn Docker — Full DevOps Course (freeCodeCamp 2026)](https://www.youtube.com/watch?v=rjjES5IsPdg) (or [Docker Tutorial for Beginners](https://www.youtube.com/watch?v=fqMOX6JJhGo)).
	- **Learn specifically:** Why the one-shot `migrate` service (`service_completed_successfully`) prevents two scaled FastAPI replicas from racing on `alembic upgrade head`.
	- **Done when:** You run `scarf-platform`'s Compose stack + inspect test fixtures in `test_api.py` (**Ex 1**).
- [ ] **Day 2 (~35 min) — Hardened Nginx Reverse Proxy:** Watch [Full NGINX Tutorial — Demo Project with Docker](https://www.youtube.com/watch?v=q8OleYuqntY) (~20 min) + proxy/header wiring in [Configure a Docker Nginx Reverse Proxy](https://www.youtube.com/watch?v=ZmH1L1QeNHk) (~15 min).
	- **Learn specifically:** Same-origin `/api/*` proxying, `limit_req_zone` brute-force protection on login, `client_max_body_size` upload caps, and security headers (`nosniff`, `DENY`).
	- **Done when:** Your `frontend/nginx/default.conf` passes `nginx -t` with all security headers and rate limiting (**Ex 2**).
- [ ] **Day 3 (~45 min) — Pytest Backend Suite + Playwright Smoke:** Watch fixtures, parametrization, and DB isolation in [Pytest Tutorial — freeCodeCamp](https://www.youtube.com/watch?v=cHYq1MRoyI0) (or [Pytest in 90 Min](https://www.youtube.com/watch?v=hoWPZMJ03UA)) (~30 min), plus skim [Playwright Tutorial Crash Course with TypeScript](https://www.youtube.com/watch?v=Ov9e_F8I5zc) (~15 min) for end-to-end login/dashboard checks.
	- **Learn specifically:** Fast per-test transaction rollbacks and testing **negative** business invariants (expired induction, duplicate scan, invalid state transition).
	- **Done when:** All 5 Gaurav Startup Pytest tests pass green (**Ex 3**).

### Try it

- [ ] Run SCARF's backend tests locally (`cd backend && uv run --with pytest --with httpx --with . pytest`) and inspect how test fixtures isolate database state.

> [!check]- Solution — Ex 1 (Run Pytest & Inspect Fixture Isolation)
> Run inside `~/dev/scarf-platform`:
> ```bash
> cd backend
> uv run --with pytest --with httpx --with . pytest -v
>
> # Inspect how DB isolation fixtures are wired
> rg -n -C 5 "@pytest.fixture|override|rollback|tmp_path" tests/
> ```
> **Key fixture pattern to copy into `confinops-mvp/backend/tests/conftest.py`:**
> ```python
> import pytest
> from fastapi.testclient import TestClient
> from sqlalchemy import create_engine
> from sqlalchemy.orm import sessionmaker
> from app.db import get_db
> from app.main import app
> from app.models import Base
>
> @pytest.fixture()
> def db_session():
>     engine = create_engine("sqlite+pysqlite:///:memory:", connect_args={"check_same_thread": False})
>     Base.metadata.create_all(engine)
>     TestingSession = sessionmaker(bind=engine, expire_on_commit=False)
>     with TestingSession() as session:
>         yield session
>     Base.metadata.drop_all(engine)
>
> @pytest.fixture()
> def client(db_session):
>     def _override_db():
>         yield db_session
>     app.dependency_overrides[get_db] = _override_db
>     with TestClient(app) as c:
>         yield c
>     app.dependency_overrides.clear()
> ```
> *(For PostgreSQL-specific tests — RLS, `NUMERIC`, `EXPLAIN ANALYZE` — point `TEST_DATABASE_URL` at a throwaway Postgres container and wrap each test in a rolled-back transaction.)*

- [ ] Add Nginx security headers (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `client_max_body_size` cap, and rate-limit zones on `/api/auth/login`).

> [!check]- Solution — Ex 2 (Hardened `frontend/nginx/default.conf`)
> ```nginx
> # Define rate-limit zone at http context (e.g. /etc/nginx/conf.d/00-ratelimit.conf or top of default.conf)
> limit_req_zone $binary_remote_addr zone=login_limit:10m rate=5r/m;
>
> server {
>     listen 80;
>     server_name _;
>
>     # Reject oversized uploads (snapshots / short clips) before hitting FastAPI
>     client_max_body_size 10m;
>
>     # Hide Nginx version fingerprint
>     server_tokens off;
>
>     # Security headers (always = apply on 4xx/5xx responses too!)
>     add_header X-Content-Type-Options "nosniff" always;
>     add_header X-Frame-Options "DENY" always;
>     add_header Referrer-Policy "strict-origin-when-cross-origin" always;
>     add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
>
>     # Strict brute-force rate limit on login
>     location = /api/auth/login {
>         limit_req zone=login_limit burst=10 nodelay;
>         limit_req_status 429;
>         proxy_pass http://backend:8000;
>         proxy_set_header Host $host;
>         proxy_set_header X-Real-IP $remote_addr;
>         proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
>         proxy_set_header X-Forwarded-Proto $scheme;
>     }
>
>     # General API reverse proxy
>     location /api/ {
>         proxy_pass http://backend:8000;
>         proxy_http_version 1.1;
>         proxy_set_header Host $host;
>         proxy_set_header X-Real-IP $remote_addr;
>         proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
>         proxy_set_header X-Forwarded-Proto $scheme;
>     }
>
>     # React SPA static bundle
>     location / {
>         root /usr/share/nginx/html;
>         try_files $uri $uri/ /index.html;
>     }
> }
> ```
> **Verify config & headers inside the running container:**
> ```bash
> docker compose exec frontend nginx -t
> curl -I http://localhost/ | grep -iE "x-content-type-options|x-frame-options|server:"
> ```

- [ ] Write 5 Pytest tests for Gaurav's Startup covering: valid check-in, expired-induction rejection, duplicate scan idempotency, ticket state transition, and RA-billing math.

> [!check]- Solution — Ex 3 (5 Core Domain Pytest Tests — `test_confinops_core.py`)
> ```python
> from datetime import date, timedelta
> import pytest
>
> # Minimal self-contained domain rules matching your FastAPI services/billing.py
> def process_checkin(worker: dict, today: date, idem_key: str, seen_keys: dict[str, dict]) -> dict:
>     if idem_key in seen_keys:
>         return seen_keys[idem_key]
>     if worker["induction_valid_until"] < today:
>         record = {"status": "RED", "reason": "induction_expired", "worker_id": worker["id"]}
>     else:
>         record = {"status": "GREEN", "reason": None, "worker_id": worker["id"]}
>     seen_keys[idem_key] = record
>     return record
>
> ALLOWED_TRANSITIONS = {
>     "OPEN": {"ASSIGNED"},
>     "ASSIGNED": {"RESOLVED"},
>     "RESOLVED": set(),
> }
>
> def transition_ticket(current: str, target: str) -> str:
>     if target not in ALLOWED_TRANSITIONS[current]:
>         raise ValueError(f"Illegal transition {current} -> {target}")
>     return target
>
> def compute_ra_bill_paise(logs: list[dict], penalty_paise_per_open_critical: int = 0) -> int:
>     gross = sum(l["daily_rate_paise"] for l in logs if l["status"] == "GREEN")
>     open_critical = sum(1 for l in logs if l.get("open_critical_ticket"))
>     return max(0, gross - open_critical * penalty_paise_per_open_critical)
>
>
> def test_1_valid_checkin_returns_green():
>     today = date(2026, 12, 26)
>     worker = {"id": "W-1", "induction_valid_until": today + timedelta(days=30)}
>     res = process_checkin(worker, today, "scan-001", {})
>     assert res == {"status": "GREEN", "reason": None, "worker_id": "W-1"}
>
>
> def test_2_expired_induction_is_rejected_red():
>     today = date(2026, 12, 26)
>     worker = {"id": "W-2", "induction_valid_until": today - timedelta(days=1)}
>     res = process_checkin(worker, today, "scan-002", {})
>     assert res["status"] == "RED"
>     assert res["reason"] == "induction_expired"
>
>
> def test_3_duplicate_scan_is_idempotent():
>     today = date(2026, 12, 26)
>     worker = {"id": "W-3", "induction_valid_until": today + timedelta(days=10)}
>     seen: dict[str, dict] = {}
>     first = process_checkin(worker, today, "scan-dup-99", seen)
>     second = process_checkin(worker, today, "scan-dup-99", seen)
>     assert first == second
>     assert len(seen) == 1  # No duplicate attendance row created!
>
>
> def test_4_ticket_state_transitions_enforced():
>     assert transition_ticket("OPEN", "ASSIGNED") == "ASSIGNED"
>     assert transition_ticket("ASSIGNED", "RESOLVED") == "RESOLVED"
>     with pytest.raises(ValueError):
>         transition_ticket("OPEN", "RESOLVED")  # Cannot skip assignment
>     with pytest.raises(ValueError):
>         transition_ticket("RESOLVED", "OPEN")  # Cannot silently reopen closed audit log
>
>
> def test_5_ra_billing_math_uses_integer_paise():
>     logs = [
>         {"status": "GREEN", "daily_rate_paise": 65050},  # ₹650.50
>         {"status": "GREEN", "daily_rate_paise": 80000, "open_critical_ticket": True},
>         {"status": "RED", "daily_rate_paise": 70000},    # Excluded!
>         {"status": "ABSENT", "daily_rate_paise": 70000}, # Excluded!
>     ]
>     # Gross = 65050 + 80000 = 145050; minus 10000 penalty = 135050 paise (₹1,350.50)
>     assert compute_ra_bill_paise(logs, penalty_paise_per_open_critical=10000) == 135050
> ```
> Run `pytest backend/tests/test_confinops_core.py -v` — swap the helper calls for your FastAPI `TestClient` routes once wired to Postgres.

---

← [[Data Viz, Forms & React Flow Canvas]]  |  **Next:** [[SCARF Codebase Walkthrough & Polish]] — Apply this core stack immediately to polish your live SCARF platform.
