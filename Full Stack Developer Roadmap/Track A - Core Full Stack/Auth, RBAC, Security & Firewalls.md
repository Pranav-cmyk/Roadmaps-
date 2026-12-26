# Auth, RBAC, Security & Firewalls

SCARF uses **Argon2id** + short-lived JWT access cookie + rotated DB-backed refresh cookie (`HttpOnly`, `SameSite=Lax`). Apply three defense layers to both startups:
1. **AuthN:** Argon2id passwords (never SHA-256/plaintext), `HttpOnly; Secure; SameSite` cookies (never `localStorage`), HMAC signatures for gates/cameras.
2. **AuthZ:** Role + ownership on **every** query (`trainer_id == user.id`; `site_id IN user.allowed_sites`).
3. **Network:** PostgreSQL internal-only (no public `5432`), expose `80/443` via Nginx/TLS, rate-limit login/webhooks, isolate camera VLANs.

**Read / clone:** [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) · [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) · [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) · [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

### Daily milestones

- [ ] **Day 1 (~40 min) — Hashing & JWT Cookie Auth:** [FastAPI Part 10: Registration & Login with JWT (Corey Schafer)](https://www.youtube.com/watch?v=Go4wYJJhR3k) (~20 min) + [JWT Auth for React & FastAPI](https://www.youtube.com/watch?v=YpvcqxYiyNE) (~15 min; refresher: [FastAPI JWT Authentication 2025](https://www.youtube.com/watch?v=I11jbMOCY0c)) + OWASP Argon2id params (~5 min). *Focus:* rotated DB-backed `HttpOnly; SameSite=Lax` refresh cookies vs `localStorage`. *Done:* audit `security.py` & `routers/auth.py` (**Ex 1**).
- [ ] **Day 2 (~45 min) — API Security Top 10 & HMAC:** [OWASP API Security Top 10 Course — freeCodeCamp](https://www.youtube.com/watch?v=YYe0FdfdgDU) (BOLA/IDOR, auth, ~25 min) + [Cybersecurity for Back End Developers — Full Course (freeCodeCamp)](https://www.youtube.com/watch?v=aFfeYlz90vw) (secrets/input hardening, ~20 min). *Focus:* prevent cross-site BOLA/IDOR; `hmac.compare_digest`. *Done:* ship RBAC Pytest (**Ex 2**) & HMAC verifier (**Ex 3**).
- [ ] **Day 3 (~25 min) — Postgres RLS Defense-in-Depth:** [PostgreSQL Row-Level Security (RLS) Deep Dive](https://www.youtube.com/watch?v=PdEutzhsrws) (`ENABLE ROW LEVEL SECURITY`, `CREATE POLICY`). *Focus:* DB-layer fallback if `.where(site_id == ...)` is missed. *Done:* write 4-line `current_setting('app.site_id')` RLS policy.

### Try it

- [ ] Review `backend/app/security.py` and `routers/auth.py` in `scarf-platform` and confirm where `JWT_SECRET`, Argon2, and refresh token rotation are enforced.

> [!check]- Solution — Ex 1 (Security Audit Checklist)
> ```bash
> rg -n "argon2|JWT_SECRET|httponly|samesite|secure|refresh" backend/app/security.py backend/app/config.py backend/app/routers/auth.py
> ```
> 1. `JWT_SECRET` from env, ≥ 32 random bytes (`openssl rand -hex 32`).
> 2. **Argon2id** (`ph.hash` / `ph.verify` + `check_needs_rehash`).
> 3. Cookies: `httponly=True`, `samesite="lax"`, `secure=settings.cookie_secure`.
> 4. Hashed refresh token in DB; `/refresh` revokes old + issues new atomically; `/logout` revokes.
> 5. `jwt.decode(token, secret, algorithms=["HS256"])` pinned explicitly.

- [ ] Write a Pytest security test verifying **Site A's safety officer** receives `403` / `404` when requesting **Site B's** violation snapshots or RA billing logs.

> [!check]- Solution — Ex 2 (RBAC Guard + Pytest BOLA Test)
> ```python
> from uuid import UUID
> from fastapi import HTTPException, status
>
> def assert_site_access(user, site_id: UUID) -> None:
>     if user.role == "SUPER_ADMIN":
>         return
>     if site_id not in user.allowed_site_ids:
>         raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="Resource not found")
> ```
> ```python
> def test_site_a_officer_cannot_read_site_b_snapshots_or_billing(
>     client, site_a, site_b, officer_a_headers, ticket_on_site_b, billing_on_site_b
> ):
>     r_ticket = client.get(f"/api/sites/{site_b.id}/tickets/{ticket_on_site_b.id}", headers=officer_a_headers)
>     assert r_ticket.status_code in (403, 404)
>     r_billing = client.get(f"/api/sites/{site_b.id}/billing", headers=officer_a_headers)
>     assert r_billing.status_code in (403, 404)
>     r_ok = client.get(f"/api/sites/{site_a.id}/tickets", headers=officer_a_headers)
>     assert r_ok.status_code == 200
> ```
> Run: `pytest backend/tests/test_rbac_isolation.py -v`

- [ ] Add HMAC-SHA256 webhook signature verification (`X-Signature-256`) on your gate check-in endpoint so spoofed HTTP calls cannot inject fake attendance.

> [!check]- Solution — Ex 3 (HMAC-SHA256 Gate Webhook Verifier)
> ```python
> import hashlib, hmac, os, time
> from fastapi import APIRouter, Depends, Header, HTTPException, Request, status
>
> router = APIRouter(prefix="/api/gate", tags=["gate"])
> MAX_SKEW_SECONDS = 300
>
> async def verify_gate_signature(
>     request: Request,
>     x_signature_256: str | None = Header(default=None),
>     x_timestamp: str | None = Header(default=None),
> ) -> bytes:
>     secret = os.environ["GATE_WEBHOOK_SECRET"].encode("utf-8")
>     if not x_signature_256 or not x_timestamp:
>         raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Missing signature headers")
>     try:
>         ts = int(x_timestamp)
>     except ValueError as exc:
>         raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Invalid timestamp") from exc
>     if abs(time.time() - ts) > MAX_SKEW_SECONDS:
>         raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Stale webhook timestamp")
>     raw_body = await request.body()
>     signed_payload = x_timestamp.encode("utf-8") + b"." + raw_body
>     expected = "sha256=" + hmac.new(secret, signed_payload, hashlib.sha256).hexdigest()
>     if not hmac.compare_digest(expected, x_signature_256):
>         raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Invalid HMAC signature")
>     return raw_body
>
> @router.post("/checkin", status_code=status.HTTP_201_CREATED)
> async def gate_checkin(raw_body: bytes = Depends(verify_gate_signature)):
>     return {"accepted": True, "bytes_verified": len(raw_body)}
> ```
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
> `hmac.compare_digest` blocks timing attacks; signing `timestamp + "." + raw_body` blocks replays.

---

← [[PostgreSQL, SQLAlchemy 2.0 & Alembic]]  |  **Next:** [[React 18, TypeScript & Tailwind CSS]] — Build clean, responsive React + TypeScript interfaces sitting safely on top of these APIs.
