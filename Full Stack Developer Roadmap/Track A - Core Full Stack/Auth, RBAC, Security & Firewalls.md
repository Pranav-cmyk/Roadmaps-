# Auth, RBAC, Security & Firewalls

*1-Week Module · Track A · Goal: Enforce Argon2id + HttpOnly JWT cookies, cross-site RBAC isolation tests, HMAC gate webhooks, and Postgres RLS.*

## 1. Introduction

**SCARF** uses **Argon2id** password hashing, a short-lived JWT access cookie, and a rotated DB-backed refresh cookie (`HttpOnly`, `SameSite=Lax`). Both startups rely on the exact same three defense layers so stolen passwords, spoofed gate calls, or cross-site snooping get blocked immediately:

1. **AuthN (Authentication — who are you?):** Argon2id passwords (never SHA-256 or plaintext), `HttpOnly; Secure; SameSite` cookies (never `localStorage`), and HMAC signatures for gates/cameras.
2. **AuthZ (Authorization — what can you touch?):** Role + ownership checked on **every** query (`trainer_id == user.id`; `site_id IN user.allowed_sites`).
3. **Network:** PostgreSQL internal-only (no public port `5432`), expose `80/443` via Nginx/TLS, rate-limit login/webhooks, and isolate camera VLANs.

**Read / clone:** [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) · [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) · [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) · [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

## 2. Quickstart — Jump Straight to What We're Building

One tiny guard blocks Site A from ever touching Site B's tickets or billing logs:

```python
def assert_site_access(user, site_id) -> None:
    if user.role != "SUPER_ADMIN" and site_id not in user.allowed_site_ids:
        raise HTTPException(status_code=404, detail="Resource not found")
```

Expected outcome: requesting another site's ID returns `404 Not Found` (doesn't even leak whether the record exists).

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~40 min) — Argon2id Hashing & JWT Cookie Auth

- [ ] Watch [FastAPI Part 10: Registration & Login with JWT (Corey Schafer)](https://www.youtube.com/watch?v=Go4wYJJhR3k) (~0:00–0:20).
- [ ] Watch [JWT Auth for React & FastAPI](https://www.youtube.com/watch?v=YpvcqxYiyNE) (~0:00–0:15; refresher: [FastAPI JWT Authentication 2025](https://www.youtube.com/watch?v=I11jbMOCY0c)).
- [ ] Skim OWASP Argon2id (memory-hard hashing) params (~5 min), focusing on rotated DB-backed `HttpOnly; SameSite=Lax` refresh cookies vs `localStorage`.

> **Why it matters:** Storing tokens in `HttpOnly` cookies instead of `localStorage` keeps a single frontend bug from handing out account takeovers.

**Try it:**

- [ ] Review `backend/app/security.py` and `routers/auth.py` in `scarf-platform` and confirm where `JWT_SECRET`, Argon2 (password hash), and refresh token rotation are enforced.

*Run this 5-point audit across SCARF's own auth files:*

> [!check]- Solution — Ex 1 (Security Audit Checklist)
> ```bash
> rg -n "argon2|JWT_SECRET|httponly|samesite|secure|refresh" backend/app/security.py backend/app/config.py backend/app/routers/auth.py
> ```
> 1. `JWT_SECRET` from env, ≥ 32 random bytes (`openssl rand -hex 32`).
> 2. **Argon2id** (`ph.hash` / `ph.verify` + `check_needs_rehash`).
> 3. Cookies: `httponly=True`, `samesite="lax"`, `secure=settings.cookie_secure`.
> 4. Hashed refresh token in DB; `/refresh` revokes old + issues new atomically; `/logout` revokes.
> 5. `jwt.decode(token, secret, algorithms=["HS256"])` pinned explicitly.

#### Day 2 (~45 min) — OWASP API Security Top 10 & BOLA Test

- [ ] Watch [OWASP API Security Top 10 Course — freeCodeCamp](https://www.youtube.com/watch?v=YYe0FdfdgDU) **(Part 1: ~0:00–0:25 — BOLA/IDOR (reading another tenant's records), auth)**.
- [ ] Watch [Cybersecurity for Back End Developers — Full Course (freeCodeCamp)](https://www.youtube.com/watch?v=aFfeYlz90vw) **(Part 1: ~0:00–0:20 — secrets/input hardening)**.
- [ ] Focus on blocking cross-site BOLA/IDOR before writing any dashboard endpoints.

> **Why it matters:** BOLA is the #1 real-world API breach — one missing tenant check exposes every other customer's records.

**Try it:**

- [ ] Write a Pytest security test verifying **Site A's safety officer** receives `403` (Forbidden) / `404` (Not Found) when requesting **Site B's** violation snapshots or RA billing (Running Account) logs.

*Prove cross-site isolation automatically with this fast Pytest guard:*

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

#### Day 3 (~35 min) — HMAC Gate Webhook Verification

- [ ] Watch [OWASP API Security Top 10 Course — freeCodeCamp](https://www.youtube.com/watch?v=YYe0FdfdgDU) **(Part 2: ~0:25–0:45 — signed webhooks & replay protection)**.
- [ ] Practice verifying webhook signatures with `hmac.compare_digest` (constant-time compare) and `X-Timestamp`.

> **Why it matters:** Unsigned gate webhooks let anyone on the network curl fake worker check-ins straight into payroll.

**Try it:**

- [ ] Add HMAC-SHA256 webhook signature verification (`X-Signature-256`) on your gate check-in endpoint so spoofed HTTP calls cannot inject fake attendance.

*Lock down `POST /api/gate/checkin` against spoofed payloads and replay attacks:*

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

#### Day 4 (~25 min) — Postgres RLS Defense-in-Depth

- [ ] Watch [PostgreSQL Row-Level Security (RLS) Deep Dive](https://www.youtube.com/watch?v=PdEutzhsrws) (`ENABLE ROW LEVEL SECURITY`, `CREATE POLICY` — ~0:00–0:25).
- [ ] Treat RLS (DB-enforced row filter) as a safety net in case a route forgets `.where(site_id == ...)`.
- [ ] Write a 4-line `current_setting('app.site_id')` RLS policy.

> **Why it matters:** Even a tired developer forgetting one `WHERE` clause cannot leak Site B's rows when PostgreSQL enforces isolation itself.

#### Day 5 (~20 min) — Security Sanity Check

- [ ] Confirm `pytest backend/tests/test_rbac_isolation.py -v` passes and `.env` is gitignored.
- [ ] Verify no `localStorage.setItem("token", ...)` exists anywhere in your frontend code.

> **Why it matters:** Catching auth and secret leaks now keeps both SCARF and Con-Fin-Ops safe when real beta users log in.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `RBAC` | Role-Based Access Control — permissions based on user role + assigned site |
| `AuthN` / `AuthZ` | Authentication (verify identity) / Authorization (verify allowed actions) |
| `Argon2id` | Slow, memory-hard password hash safe against GPU brute-force cracking |
| `SHA-256` | Fast cryptographic hash — unsafe for passwords, safe inside HMAC signatures |
| `JWT` | JSON Web Token — signed compact token carrying user ID and expiry |
| `HS256` | Signing algorithm (HMAC + SHA-256) pinned so attackers cannot swap algorithms |
| `HttpOnly` | Cookie flag hiding the token from JavaScript (blocks XSS theft) |
| `Secure` | Cookie flag sending the cookie only over encrypted HTTPS |
| `SameSite=Lax` | Cookie flag blocking cross-site background POSTs (reduces CSRF risk) |
| `CSRF` | Cross-Site Request Forgery — tricking a logged-in browser into submitting requests |
| `localStorage` | Browser key-value store readable by any injected JS (unsafe for session tokens) |
| `refresh token rotation` | Replacing a refresh token every time it is used so stolen copies expire fast |
| `HMAC` / `X-Signature-256` | Keyed hash header proving a webhook genuinely came from your gate/camera |
| `hmac.compare_digest` | Constant-time equality check preventing timing-attack secret guessing |
| `replay attack` | Re-sending a captured valid webhook later (blocked by checking `X-Timestamp`) |
| `TLS` / `HTTPS` | Transport Layer Security — encryption protecting traffic in transit |
| `VLAN` | Virtual Local Area Network — separate isolated network segment for cameras |
| `OWASP` | Open Web Application Security Project — industry web/API security standards |
| `BOLA` / `IDOR` | Broken Object-Level AuthZ / Insecure Direct Object Reference (reading another user's ID) |
| `RLS` | Row-Level Security — PostgreSQL policy enforcing tenant filtering inside the DB |
| `200` / `201` | HTTP OK / Created |
| `401` / `403` / `404` | HTTP Unauthorized (not logged in) / Forbidden (denied) / Not Found (hides existence) |
| `RA billing` | Running Account billing — verified contractor payment logs |
| `Pytest` | Python automated test runner |
| `Nginx` | Reverse proxy handling HTTPS, headers, and rate limiting at the edge |

## 5. Next Module

← [[PostgreSQL, SQLAlchemy 2.0 & Alembic]]  |  **Next:** [[React 18, TypeScript & Tailwind CSS]] — Build clean, responsive React + TypeScript interfaces sitting safely on top of these APIs.
