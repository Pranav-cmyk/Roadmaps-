# Auth, RBAC, Security & Firewalls

Enterprise construction builders **will not touch** a site dashboard unless tenant data, worker identities, and billing webhooks are locked behind real security. SCARF already gets the auth foundation right: **Argon2 password hashing** + short-lived JWT access cookie + rotated DB-backed refresh cookie (`HttpOnly`, `SameSite=Lax`).

Think in **three layers of defense**:
1. **Authentication (Who are you?):** Argon2id hashed passwords (never SHA-256 or plaintext), `HttpOnly; Secure; SameSite` cookies (never `localStorage` tokens, which leak on any XSS!), and cryptographically random API keys / HMAC signatures for edge cameras & biometric gates.
2. **Authorization (What can you touch?):** Check **role + ownership on every query** (`trainer_id == user.id` in SCARF; `site_id IN user.allowed_sites` for Builder / Safety Officer / Subcontractor in Gaurav's Startup!).
3. **Network / Firewall Boundary:** Keep PostgreSQL internal to the Docker network (no public port `5432`!), expose only `80/443` through Nginx/TLS, rate-limit login & webhook routes, and isolate site camera VLANs from the public internet.

**Read / clone:** [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) · [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) · [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) · [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

### Daily milestones

- [ ] **Day 1 (~40 min) — Password Hashing & JWT Cookie Auth:** Watch [FastAPI Part 10: Registration & Login with JWT (Corey Schafer)](https://www.youtube.com/watch?v=Go4wYJJhR3k) (~20 min) + cookie/refresh flow in [JWT Auth for React & FastAPI](https://www.youtube.com/watch?v=YpvcqxYiyNE) (~15 min; optional modern refresher: [FastAPI JWT Authentication 2025](https://www.youtube.com/watch?v=I11jbMOCY0c)). Skim Argon2id params in the OWASP Password Storage Cheat Sheet (~5 min).
	- **Learn specifically:** Why short-lived access JWT + rotated DB-backed `HttpOnly; SameSite=Lax` refresh cookie beats `localStorage`, and why compromised refresh tokens can be revoked immediately.
	- **Done when:** You audit `security.py` and `routers/auth.py` in `scarf-platform` (**Ex 1**).
- [ ] **Day 2 (~45 min) — API Security Top 10 & Webhook Signing:** Watch the BOLA/IDOR (broken object-level auth) and authentication chapters of [OWASP API Security Top 10 Course — freeCodeCamp](https://www.youtube.com/watch?v=YYe0FdfdgDU) (~25 min) + input/secrets hardening from [Cybersecurity for Back End Developers — Full Course (freeCodeCamp)](https://www.youtube.com/watch?v=aFfeYlz90vw) (~20 min).
	- **Learn specifically:** Why **BOLA/IDOR** (Site A reading Site B's UUID) is the #1 API bug in multi-tenant startups, and how `hmac.compare_digest` stops timing attacks on webhook signatures.
	- **Done when:** You ship the cross-site RBAC Pytest test (**Ex 2**) and HMAC-SHA256 webhook verifier (**Ex 3**).
- [ ] **Day 3 (~25 min) — Defense-in-Depth with Postgres RLS:** Watch [PostgreSQL Row-Level Security (RLS) Deep Dive](https://www.youtube.com/watch?v=PdEutzhsrws) focusing on `ENABLE ROW LEVEL SECURITY` + `CREATE POLICY`.
	- **Learn specifically:** How RLS acts as a second safety net if a developer ever forgets `.where(site_id == ...)` in a SQLAlchemy query.
	- **Done when:** You can write a 4-line RLS policy isolating rows by `current_setting('app.site_id')`.

### Try it

- [ ] Review `backend/app/security.py` and `routers/auth.py` in `scarf-platform` and confirm where `JWT_SECRET`, Argon2, and refresh token rotation are enforced.

> [!check]- Solution — Ex 1 (Security Audit Checklist & Commands)
> Run inside `~/dev/scarf-platform`:
> ```bash
> rg -n "argon2|JWT_SECRET|httponly|samesite|secure|refresh" backend/app/security.py backend/app/config.py backend/app/routers/auth.py
> ```
> **Verify all 5 invariants (flag anything missing as a GitHub Issue):**
> 1. **`JWT_SECRET`:** Loaded from environment (never hardcoded default in prod); length ≥ 32 random bytes (`openssl rand -hex 32`).
> 2. **Password hashing:** Uses **Argon2id** (`ph.hash` / `ph.verify` + `check_needs_rehash`); never SHA-256, MD5, or plaintext.
> 3. **Cookie flags:** `httponly=True`, `samesite="lax"`, and `secure=settings.cookie_secure` (`True` in production HTTPS).
> 4. **Refresh rotation:** Stores **hashed** refresh token in DB; `/refresh` revokes the old row (`revoked_at = now()`) and issues a new token in the same transaction; `/logout` revokes it immediately.
> 5. **Algorithm pinning:** `jwt.decode(token, secret, algorithms=["HS256"])` explicitly pins `algorithms` so `"none"` / alg-confusion attacks are impossible.

- [ ] Write a Pytest security test verifying **Site A's safety officer** receives `403` / `404` when requesting **Site B's** violation snapshots or RA billing logs.

> [!check]- Solution — Ex 2 (Cross-Tenant RBAC Guard + Pytest BOLA Test)
> **Backend guard (`backend/app/deps.py`):**
> ```python
> from uuid import UUID
> from fastapi import HTTPException, status
>
> def assert_site_access(user, site_id: UUID) -> None:
>     if user.role == "SUPER_ADMIN":
>         return
>     if site_id not in user.allowed_site_ids:
>         # 404 hides existence of other tenants' sites/IDs (prevents enumeration)
>         raise HTTPException(
>             status_code=status.HTTP_404_NOT_FOUND,
>             detail="Resource not found",
>         )
> ```
> **Pytest (`backend/tests/test_rbac_isolation.py`):**
> ```python
> def test_site_a_officer_cannot_read_site_b_snapshots_or_billing(
>     client, site_a, site_b, officer_a_headers, ticket_on_site_b, billing_on_site_b
> ):
>     # 1. Attempting to read Site B's violation snapshot must fail closed
>     r_ticket = client.get(
>         f"/api/sites/{site_b.id}/tickets/{ticket_on_site_b.id}",
>         headers=officer_a_headers,
>     )
>     assert r_ticket.status_code in (403, 404)
>
>     # 2. Attempting to read Site B's RA billing logs must fail closed
>     r_billing = client.get(
>         f"/api/sites/{site_b.id}/billing",
>         headers=officer_a_headers,
>     )
>     assert r_billing.status_code in (403, 404)
>
>     # 3. Positive control: Site A's officer CAN access Site A
>     r_ok = client.get(f"/api/sites/{site_a.id}/tickets", headers=officer_a_headers)
>     assert r_ok.status_code == 200
> ```
> Run with `pytest backend/tests/test_rbac_isolation.py -v`. Always include the positive control so a broken auth fixture cannot give a false green pass!

- [ ] Add HMAC-SHA256 webhook signature verification (`X-Signature-256`) on your gate check-in endpoint so spoofed HTTP calls cannot inject fake attendance.

> [!check]- Solution — Ex 3 (HMAC-SHA256 Gate Webhook Verifier)
> ```python
> import hashlib
> import hmac
> import os
> import time
> from fastapi import APIRouter, Depends, Header, HTTPException, Request, status
>
> router = APIRouter(prefix="/api/gate", tags=["gate"])
> MAX_SKEW_SECONDS = 300  # 5-minute replay window
>
> async def verify_gate_signature(
>     request: Request,
>     x_signature_256: str | None = Header(default=None),
>     x_timestamp: str | None = Header(default=None),
> ) -> bytes:
>     secret = os.environ["GATE_WEBHOOK_SECRET"].encode("utf-8")
>     if not x_signature_256 or not x_timestamp:
>         raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Missing signature headers")
>
>     try:
>         ts = int(x_timestamp)
>     except ValueError as exc:
>         raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Invalid timestamp") from exc
>
>     if abs(time.time() - ts) > MAX_SKEW_SECONDS:
>         raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Stale webhook timestamp")
>
>     raw_body = await request.body()
>     signed_payload = x_timestamp.encode("utf-8") + b"." + raw_body
>     expected = "sha256=" + hmac.new(secret, signed_payload, hashlib.sha256).hexdigest()
>
>     if not hmac.compare_digest(expected, x_signature_256):
>         raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Invalid HMAC signature")
>     return raw_body
>
> @router.post("/checkin", status_code=status.HTTP_201_CREATED)
> async def gate_checkin(raw_body: bytes = Depends(verify_gate_signature)):
>     # Safe to parse raw_body JSON and enforce idempotency_key uniqueness in Postgres
>     return {"accepted": True, "bytes_verified": len(raw_body)}
> ```
> **Quick curl test in Python:**
> ```python
> import hashlib, hmac, time, httpx
> body = b'{"worker_code":"W-1042","idempotency_key":"evt-001"}'
> ts = str(int(time.time()))
> sig = "sha256=" + hmac.new(b"dev-secret", ts.encode() + b"." + body, hashlib.sha256).hexdigest()
> r = httpx.post(
>     "http://localhost:8000/api/gate/checkin",
>     content=body,
>     headers={"Content-Type": "application/json", "X-Timestamp": ts, "X-Signature-256": sig},
> )
> assert r.status_code == 201
> ```
> **Notice two critical protections:** `hmac.compare_digest` blocks timing side-channels, and signing `timestamp + "." + raw_body` blocks replay attacks!

---

← [[PostgreSQL, SQLAlchemy 2.0 & Alembic]]  |  **Next:** [[React 18, TypeScript & Tailwind CSS]] — Build clean, responsive React + TypeScript interfaces sitting safely on top of these APIs.
