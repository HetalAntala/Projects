# APIShield Pro — System Architecture & Security Model

![Layered System Architecture](../assets/diagrams/system-layers.svg)

## 1. Architectural Goals

**APIShield Pro** is built to solve three common weaknesses of ad-hoc API testing scripts and noisy web scanners:

1. **Unscoped Execution Risk:** Every outbound HTTP call — whether from the Request Builder, Auth Runner, BOLA/BFLA matrix, Input Prober, JWT Verifier, CORS/Headers Analyzer, Rate-Limit tester, Bounded Fuzzer, or Retest Executor — routes through a single backend **Scope Safety Gate** (`ScopeEnforcer`).
2. **False-Positive Findings & Evidence Tampering:** Automated test outputs are saved as `Unvalidated` observations/suggestions until a human tester or reviewer verifies differential payload evidence (`EVD-xxx`), while every captured HTTP exchange masks secrets *before* SHA-256 hashing and storage.
3. **Zero External Lab Dependencies:** Designed cleanly for Windows 11 (`127.0.0.1`) with local SQLite (`21` tables managed by Alembic), Flask REST APIs, a React + Vite frontend, and two isolated localhost comparison APIs (`5051` vulnerable vs. `5052` secure).

---

## 2. Backend Layer (`Python 3.13 + Flask 3.1 + SQLAlchemy 2.1`)

- **25 Blueprint Modules (`/api/*`)**: `/api/health`, `/api/auth`, `/api/users`, `/api/dashboard`, `/api/projects`, `/api/scope`, `/api/specifications`, `/api/endpoints`, `/api/requests`, `/api/responses`, `/api/authentication`, `/api/identities`, `/api/authorization-tests`, `/api/injection-tests`, `/api/jwt`, `/api/cors`, `/api/headers`, `/api/rate-limits`, `/api/fuzzing`, `/api/findings`, `/api/evidence`, `/api/test-cases`, `/api/reports`, `/api/retests`, `/api/audit`.
- **Database Schema (21 Relational Tables)**: Enforces SQLite foreign keys, check constraints, and Alembic schema versioning across `User`, `Role`, `UserSession`, `APIProject`, `ScopeRule`, `APISpecification`, `Endpoint`, `APIRequest`, `APIResponse`, `AuthenticationProfile`, `TestIdentity`, `TestCase`, `TestRun`, `FuzzingRun`, `TestResult`, `Finding`, `Evidence`, `Retest`, `Report`, `AuditLog`, and `RequestHistory`.
- **10-Step Scope Enforcement Pipeline (`scope_enforcer.py`)**:
  1. Verifies project authorization status (`Ready`, `Testing`, `Under Review`) and non-empty `authorization_reference`.
  2. Requires an active `ScopeRule` matching URL scheme (`http`/`https`), base URL, hostname, and port.
  3. Blocks embedded URL credentials (`user:pass@host`) and unsafe schemes (`file://`, `ftp://`).
  4. Resolves DNS prior to request execution and rejects loopback/RFC1918/link-local/cloud metadata (`169.254.169.254`) unless explicitly permitted via `allow_private_lab_targets=True` for local lab testing.
  5. Percent-decodes and normalizes dot-segments (`%2e%2e`) before evaluating `excluded_paths` and `excluded_endpoints`.
  6. Enforces allowed HTTP methods, testing time windows, per-project token-bucket rate limits, and disables unrestricted redirects (`allow_redirects=False` by default).

---

## 3. Security Hardening Controls

- **Platform Self-Protection**:
  - `bcrypt` password hashing + sliding-window `LoginRateLimiter` (`429 Too Many Requests` + `Retry-After` + `auth.login_rate_limited` audit event).
  - Tracked JWT sessions with `X-CSRF-Token` validation for cookie-authenticated mutations and strict backend RBAC (`ADMIN`, `API_TESTER`, `REVIEWER`, `VIEWER`).
  - Global security headers (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, `Permissions-Policy`, `Content-Security-Policy`, `Cache-Control: no-store`).
  - Upload extension allowlisting, `10 MB` global `MAX_CONTENT_LENGTH` cap, and strict `.resolve().relative_to()` path containment on specifications, evidence screenshots, and report downloads.
- **Secret Hygiene**:
  - Fernet authenticated encryption at rest for stored API credentials & synthetic test identities (`crypto.py`), returning masked previews (`tok_****abcd`) via APIs.
  - Mandatory redaction of `Authorization`, `Cookie`, `Set-Cookie`, `X-API-Key`, and JWT bearer tokens across logs, evidence bundles, audit exports, and PDF/DOCX/CSV/JSON reports.

---

## 4. Dual Demonstration Lab (`127.0.0.1:5051` & `:5052`)

- **Vulnerable Demo API (`5051`)**: Demonstrates broken auth, `alg=none` JWT bypass, excessive data exposure, BOLA/IDOR (`/api/orders/<id>`), mass assignment, BFLA (`/api/admin/users`), simulated SSTI/SQL error reflection (`/api/search`), absent rate limiting (`/api/limited`), and credentialed CORS reflection.
- **Hardened Secure API (`5052`)**: Enforces strict HS256 + `iss`/`aud`/`exp` validation, ownership/BOLA checks, role guards, DTO field allowlists, `422` validation, `429` + `Retry-After` rate limiting, strict CORS allowlists, and defense-in-depth headers.
