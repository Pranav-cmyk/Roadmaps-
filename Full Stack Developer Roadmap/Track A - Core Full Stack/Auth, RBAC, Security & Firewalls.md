# Auth, RBAC, Security & Firewalls

Enterprise construction builders **will not touch** a site dashboard unless tenant data, worker identities, and billing webhooks are locked behind real security. SCARF already gets the auth foundation right: **Argon2 password hashing** + short-lived JWT access cookie + rotated DB-backed refresh cookie (`HttpOnly`, `SameSite=Lax`).

Think in **three layers of defense**:
1. **Authentication (Who are you?):** Argon2id hashed passwords (never SHA-256 or plaintext), `HttpOnly; Secure; SameSite` cookies (never `localStorage` tokens, which leak on any XSS!), and cryptographically random API keys / HMAC signatures for edge cameras & biometric gates.
2. **Authorization (What can you touch?):** Check **role + ownership on every query** (`trainer_id == user.id` in SCARF; `site_id IN user.allowed_sites` for Builder / Safety Officer / Subcontractor in Gaurav's Startup!).
3. **Network / Firewall Boundary:** Keep PostgreSQL internal to the Docker network (no public port `5432`!), expose only `80/443` through Nginx/TLS, rate-limit login & webhook routes, and isolate site camera VLANs from the public internet.

**Read / clone:** [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) · [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) · [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) · [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

### Watch & learn

1. **JWT + React + FastAPI:** Follow [FastAPI Part 10: Registration & Login with JWT (Corey Schafer)](https://www.youtube.com/watch?v=Go4wYJJhR3k) and [JWT Auth for React & FastAPI](https://www.youtube.com/watch?v=YpvcqxYiyNE) (plus [FastAPI JWT Authentication 2025](https://www.youtube.com/watch?v=I11jbMOCY0c)).
2. **Backend Security Full Course:** Watch [Cybersecurity for Back End Developers — Full Course (freeCodeCamp)](https://www.youtube.com/watch?v=aFfeYlz90vw) and [OWASP API Security Top 10 Course — freeCodeCamp](https://www.youtube.com/watch?v=YYe0FdfdgDU).
3. **Database-Layer Isolation:** Watch [PostgreSQL Row-Level Security (RLS) Deep Dive](https://www.youtube.com/watch?v=PdEutzhsrws) for tenant isolation.

### Try it

- [ ] Review `backend/app/security.py` and `routers/auth.py` in `scarf-platform` and confirm where `JWT_SECRET`, Argon2, and refresh token rotation are enforced.
- [ ] Write a Pytest security test verifying **Site A's safety officer** receives `403` / `404` when requesting **Site B's** violation snapshots or RA billing logs.
- [ ] Add HMAC-SHA256 webhook signature verification (`X-Signature-256`) on your gate check-in endpoint so spoofed HTTP calls cannot inject fake attendance.

---

← [[PostgreSQL, SQLAlchemy 2.0 & Alembic]]  |  **Next:** [[React 18, TypeScript & Tailwind CSS]] — Build clean, responsive React + TypeScript interfaces sitting safely on top of these APIs.
