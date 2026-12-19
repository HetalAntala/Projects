# System Architecture & Security Design — AIR-SOAR

## 1. Architectural Layers

![AIR-SOAR Layered Architecture](../assets/diagrams/system-layers.svg)

AIR-SOAR is designed as an independent, Windows 11-native SOAR (Security Orchestration, Automation, and Response) platform structured across four cleanly decoupled layers:

1. **Presentation Layer (React 18 + Vite + Recharts + Lucide Icons)**
   - 20 dark-mode enterprise SOC views with role-aware navigation (`Administrator`, `Incident Responder`, `Viewer`).
   - Axios client with automatic bearer token injection, 401 session expiration handling, and live notifications popover.
2. **API Security & Policy Middleware (Flask REST API)**
   - `bcrypt` password hashing and JWT sessions backed by a persistent `TokenBlocklist` for immediate logout revocation.
   - Sliding-window rate limiting on login and TI endpoints (`429` + `Retry-After`).
   - Pydantic v2 schema validation, CSRF `Origin` validation, SSRF URL blocking (`localhost`, RFC1918, link-local), path traversal confinement (`safe_resolve_path`), XXE-safe XML parsing (`defusedxml`), and defensive HTTP headers (`CSP`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`).
3. **SOAR Automation & Intelligence Core (Python 3.13)**
   - **Alert Ingestion & Deduplication:** JSON, CSV (`pandas`), Windows Event XML, manual, and REST API normalization with deterministic SHA-256 fingerprinting.
   - **IOC Extraction Engine:** Regex + structural validation for IPv4, IPv6, Domains, URLs, SHA-256, SHA-1, and MD5 with defanged notation normalization and private-IP neutrality.
   - **Threat Intelligence Engine:** Optional VirusTotal v3, AbuseIPDB v2, and URLhaus integrations with SQLite TTL caching, timeouts, quota tracking, and an explicitly labeled Offline Demo Mode (`OFFLINE_DEMO_SYNTHETIC`).
   - **Explainable Risk Engine:** Bounded `0–100` scoring across 8 weighted factors with transparent rationale and non-definitive TI caveats.
   - **Automated Playbooks & Response Engine:** 5 fixed, non-shell investigation playbooks plus Dry-Run-by-default response handlers with human approval gates and SHA-256 verified rollback.
4. **Persistence & Controlled Vault (SQLite + SQLAlchemy + Alembic)**
   - 20 relational tables with foreign-key enforcement (`PRAGMA foreign_keys=ON`), Alembic migrations, and isolated storage directories (`uploads/`, `evidence/`, `quarantine/`, `exports/`).

---

## 2. Database Entity Overview (20 Relational Tables)

- **Identity & Access:** `roles`, `users`, `token_blocklist`, `audit_logs`, `notifications`
- **Ingestion & Incidents:** `alerts`, `incidents`, `incident_notes`, `incident_timeline_events`
- **Indicators & Intelligence:** `indicators`, `incident_indicators`, `threat_intel_results`
- **Automation & Response:** `investigations`, `playbooks`, `playbook_executions`, `response_actions`, `approvals`
- **Evidence & Operations:** `evidence`, `integration_settings`, `endpoint_inventory`

---

## 3. Containment Safety & Guardrails

- **No Arbitrary Shell Execution:** Playbooks and response handlers execute fixed, allowlisted Python routines only; alert payloads are never evaluated as shell commands.
- **Dry-Run Default (`DRY_RUN_DEFAULT=true`):** Response requests simulate impact safely unless escalated to **Manual Approval** and explicitly authorized.
- **Target Guardrails:**
  - `block_ip` rejects localhost, RFC1918 private networks, link-local ranges, and local management interfaces.
  - `terminate_process` rejects PID `<= 4`, the backend PID, and protected Windows system processes (`lsass.exe`, `svchost.exe`, `csrss.exe`, `services.exe`, `wininit.exe`, `explorer.exe`).
  - `quarantine_file` preserves an integrity-hashed evidence copy first, verifies the quarantined copy's SHA-256 checksum, and supports reversible restoration.
  - `account_containment` requires `Administrator` approval and generates review recommendations without automatically disabling Windows OS accounts.
- **Zero Automatic File Uploads:** Local files are hashed via `hashlib` for hash-only reputation lookups; raw files are never uploaded externally.
