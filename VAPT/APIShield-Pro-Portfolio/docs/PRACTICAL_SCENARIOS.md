# APIShield Pro — Practical Assessment Scenarios (Synthetic Demo Lab)

All scenarios run offline using synthetic identities (`user_a`, `user_b`, `admin_synth`, `readonly_synth`) against the local **Vulnerable Demo API (`http://127.0.0.1:5051`)** and **Secure Reference API (`http://127.0.0.1:5052`)**.

---

## Scenario 1: Scope Validation & SSRF Prevention
- **Setup**: Project status `Testing`, Auth Ref `AUTH-DEMO-5051`, active `ScopeRule` allowing `127.0.0.1:5051` with `allow_private_lab_targets=true`.
- **Execution**: Validate `GET http://127.0.0.1:5051/api/orders/101` (`ALLOWED`) vs. `GET http://169.254.169.254/latest/meta-data` (`BLOCKED: ssrf_always_blocked_ip`).
- **Takeaway**: Cloud metadata and out-of-scope targets are rejected fail-closed at the backend before any network connection opens.

## Scenario 2: Cross-User BOLA / IDOR Validation (API1:2023)
- **Vulnerable (`5051`)**: Matrix executes `GET /api/orders/101` using `User A` (owner `["101","102"]`) and `User B` (owner `["201"]`). `User B` unexpectedly receives HTTP `200` containing `"owner": "user_a"` and billing fields -> APIShield Pro flags `fail` and generates an **Unvalidated** finding suggestion.
- **Secure (`5052`)**: Identical matrix yields `200` for `User A` and `403 Forbidden` for `User B` (`fail = 0`).

## Scenario 3: Broken Function-Level Authorization (API5:2023)
- **Vulnerable (`5051`)**: Matrix tests `GET /api/admin/users` as `Administrator` and `Read-only`. `Read-only` succeeds with full user list (`200 OK`) -> `fail = 1`.
- **Secure (`5052`)**: Rejects `Read-only` with `403 Forbidden` (`fail = 0`).

## Scenario 4: Broken Authentication & JWT `alg=none` Bypass (API2:2023)
- **Authentication Suite**: Tests `/api/profile` with `valid_baseline`, `missing_auth`, `invalid_token`, and `expired_token`. Vulnerable `:5051` returns `user_a` profile + exposed `internal_password_hash` across all 3 invalid cases (`fail = 3`); Secure `:5052` enforces `401` (`pass = 5`).
- **JWT Analyzer**: Offline inspection flags missing `exp`, `iss`, and `aud` claims (`configuration_warning`); scoped active verification sends modified `alg=none` token and confirms bypass (`verified_issue`) on `:5051`, while `:5052` rejects cleanly.

## Scenario 5: Non-Destructive Injection Triage, CORS & Rate-Limit Verification
- **Input Validation (`/api/search?q=...`)**: SQL quote payload triggers an unhandled `500 sqlite3.OperationalError` (`observation` — requires manual check, never blindly confirmed), while `{{7*7}}` evaluates to `49` (`warning`) on `:5051`. Hardened `:5052` returns `422 Unprocessable Entity` (`pass`).
- **CORS (`/api/admin/users`)**: Vulnerable `:5051` reflects arbitrary `Origin: https://evil.apishield.local` with `Access-Control-Allow-Credentials: true` (`fail`); `:5052` omits untrusted origins (`pass`).
- **Rate Limiting (`/api/limited`)**: Confirmed 7-request burst detects missing throttling on `:5051` (`detected_429 = false`) vs. enforced HTTP `429` + `Retry-After: 30` on `:5052`.

## Scenario 6: Redacted Evidence, Findings Review, Retesting & 18-Section Reports
- Captures HTTP exchange with synthetic Bearer tokens (`[REDACTED]` prior to SHA-256 hashing -> `EVD-001` verified valid).
- Confirms finding triage with CVSS v3.1 & OWASP API1/API2 mapping.
- Schedules retest preserving `:5051` vulnerable baseline, runs verification retest (`status = Retesting` requiring explicit human review), and exports redacted **PDF (`RPT-001`), DOCX, CSV, and JSON** reports.
