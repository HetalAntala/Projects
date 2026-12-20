# APIShield Pro — API Security Testing & Vulnerability Validation Workbench (Showcase)

> **Note:** This is the **public portfolio showcase** for **APIShield Pro**. The full source code is maintained in a private workspace. Here you can explore the system architecture, safety guardrails, UI screenshots, interactive workflow walkthrough, and simulated assessment scenarios against dual isolated demonstration APIs.

[![Platform](https://img.shields.io/badge/Platform-Windows%2011%20Standalone-0078D4?style=flat-square&logo=windows)](docs/FEATURES.md)
[![Backend](https://img.shields.io/badge/Backend-Python%203.13%20%7C%20Flask%203.1%20%7C%20SQLAlchemy-3776AB?style=flat-square&logo=python)](docs/ARCHITECTURE.md)
[![Frontend](https://img.shields.io/badge/Frontend-React%2018%20%7C%20Vite%206%20%7C%20Recharts-61DAFB?style=flat-square&logo=react)](docs/ARCHITECTURE.md)
[![OWASP](https://img.shields.io/badge/Standard-OWASP%20API%20Top%2010%20%7C%20CVSS%203.1-EF4444?style=flat-square)](docs/FEATURES.md)
[![Security](https://img.shields.io/badge/Security-bcrypt%20%7C%20CSRF%20%7C%20SSRF%20%26%20Scope%20Gate-06B6D4?style=flat-square)](docs/ARCHITECTURE.md)
[![Tests](https://img.shields.io/badge/Automated%20Tests-52%20Pytest%20%2B%2020%20Vitest-10B981?style=flat-square)](docs/FEATURES.md)

---

## Walkthrough Preview

![APIShield Pro Interactive Walkthrough](assets/demo/apishield-pro-walkthrough.gif)

---

## Overview

**APIShield Pro** is a specialized **API Vulnerability Assessment & Penetration Testing (VAPT) Workbench** engineered for **Windows 11** without Docker, virtual machines, or external cloud dependencies. It guides security engineers from OpenAPI/Postman specification ingestion and fail-closed target scoping through authentication enforcement checks, multi-identity BOLA/IDOR & BFLA validation, non-destructive injection probing, JWT/CORS/rate-limit/fuzzing analysis, SHA-256 tamper-evident evidence capture, human-gated finding triage, formal retesting, and redacted 18-section reporting.

> **Synthetic Data Notice:** All demonstration projects, identities (`user_a`, `user_b`, `admin_synth`, `readonly_synth`), findings, and screenshots run 100% locally against paired demonstration APIs (**Vulnerable Demo API `127.0.0.1:5051`** vs. **Hardened Secure API `127.0.0.1:5052`**).

---

## Architecture Pipeline

![APIShield Pro Architecture Pipeline](assets/diagrams/architecture-pipeline.svg)

```mermaid
flowchart LR
    A["Projects & Importers<br/>(OpenAPI 3.x + Postman)"] --> B["Backend Scope Gate<br/>(10-Step SSRF & Host Guard)"]
    B --> C["Auth & BOLA Matrix<br/>(User A / B / Admin Diff)"]
    C --> D["Probes, JWT, CORS & Fuzz<br/>(Bounded Non-Destructive)"]
    D --> E["SHA-256 Evidence Vault<br/>(Auto Secret Redaction)"]
    E --> F["Findings Triage<br/>(OWASP API Top 10 + CVSS 3.1)"]
    F --> G["Retesting Gate<br/>(Old vs New Diff Verification)"]
    G --> H["18-Section Reports<br/>(PDF, DOCX, CSV, JSON)"]
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the layered system design (`assets/diagrams/system-layers.svg`), 21-table relational SQLite schema overview, and self-hardening controls.

---

## Key Capabilities

| Module | Highlights |
| :--- | :--- |
| **Auth, Hardening & Audit** | `bcrypt` hashing, sliding-window login `429` brute-force limiter, persisted `UserSession` + `X-CSRF-Token`, strict security headers (`CSP`, `nosniff`, `DENY`), 4 RBAC roles (`ADMIN`, `API_TESTER`, `REVIEWER`, `VIEWER`), path-traversal upload containment, and CSV/JSON audit export. |
| **Dashboard Overview** | Live SQLite-driven KPIs and interactive Recharts visualizations with project, date range, and keyword search filters. |
| **Projects & 10-Step Scope Gate** | Authorized engagement lifecycle (`Draft` -> `Testing` -> `Completed`) paired with backend DNS/IP SSRF prevention, normalized path exclusion checks, time windows, token-bucket rate limits, and dry-run URL validation. |
| **API Inventory & Endpoint Explorer** | OpenAPI 3.0/3.1 (JSON/YAML), Swagger 2.0, and Postman Collection v2.x parsers (stripping embedded JS scripts cleanly), priority classification (`administrative`, `user_specific`, `sensitive_data`, `file_upload`), and multi-filter explorer. |
| **3-Pane Request Builder** | cURL importer, saved/duplicated requests, scope-enforced replay, response size caps, secret scrubbing, and side-by-side baseline response comparison. |
| **Authentication & Multi-Identity BOLA/BFLA** | Fernet-encrypted credentials returning masked previews; tests missing/invalid/expired/malformed tokens and cross-user BOLA/IDOR & BFLA matrices with payload ownership proof verification (never trusting status codes alone). |
| **Security Testing, JWT & Fuzzing** | 12 non-destructive input validation categories keeping errors as unconfirmed `observation`s, offline + active `alg=none` JWT verification, CORS origin reflection & header checks, confirmation-gated rate-limit (`429`) detection, and bounded stoppable fuzzing with CSV/JSON export. |
| **Evidence Vault, Retesting & Reporting** | Canonical SHA-256 tamper verification with automatic credential redaction (`EVD-xxx`), OWASP API Top 10 (2023/2019) + CVSS v3.1 scoring, baseline-preserving retesting, and reviewer-approved 18-section **PDF**, **DOCX**, **CSV**, and **JSON** exports. |

Explore full details in [docs/FEATURES.md](docs/FEATURES.md) and end-to-end walkthroughs in [docs/PRACTICAL_SCENARIOS.md](docs/PRACTICAL_SCENARIOS.md).

---

## Screenshots

| Login & Quick Reference Credentials | Operations Dashboard (Live SQLite KPIs & Charts) |
| :---: | :---: |
| ![Login Screen](assets/screenshots/01_login_screen.png) | ![Dashboard Overview](assets/screenshots/02_dashboard_overview.png) |

| API Projects Registry | Backend Scope Gate & Dry-Run Validator |
| :---: | :---: |
| ![Projects List](assets/screenshots/03_projects_list.png) | ![Scope Safety Engine](assets/screenshots/04_scope_safety_engine.png) |

| OpenAPI & Postman Importer | Endpoint Explorer & Priority Triage |
| :---: | :---: |
| ![API Inventory](assets/screenshots/05_api_inventory.png) | ![Endpoint Explorer](assets/screenshots/06_endpoint_explorer.png) |

| 3-Pane Scoped HTTP Request Builder | Authentication Testing & Encrypted Identities |
| :---: | :---: |
| ![Request Builder](assets/screenshots/07_request_builder.png) | ![Authentication Testing](assets/screenshots/08_authentication_testing.png) |

| Multi-Identity BOLA / IDOR & BFLA Matrix | Security Testing (CORS, Headers & Input Probes) |
| :---: | :---: |
| ![Authorization BOLA BFLA](assets/screenshots/09_authorization_bola_bfla.png) | ![Security Testing](assets/screenshots/10_security_testing_cors_injection.png) |

| JWT Analyzer (Offline & `alg=none` Verify) | Rate-Limit & Bounded Fuzzing Engine |
| :---: | :---: |
| ![JWT Analyzer](assets/screenshots/11_jwt_analyzer.png) | ![Fuzzing and Rate Limits](assets/screenshots/12_fuzzing_rate_limits.png) |

| Findings Triage & Retesting Lifecycle | Redacted SHA-256 Evidence Vault |
| :---: | :---: |
| ![Findings and Retesting](assets/screenshots/13_findings_and_retesting.png) | ![Evidence Vault](assets/screenshots/14_evidence_sha256_vault.png) |

| 18-Section Multi-Format Report Generator | Admin, RBAC & Redacted Audit Logs |
| :---: | :---: |
| ![Reports Generator](assets/screenshots/15_reports_generator.png) | ![Settings and Audit Logs](assets/screenshots/16_settings_audit_logs.png) |

---

## Tech Stack

- **Backend & API:** Python 3.13, Flask 3.1 (25 Blueprints), SQLAlchemy 2.1, Alembic, Pydantic v2, HTTPX
- **Security Hardening:** `bcrypt`, Fernet credential encryption (`cryptography`), `PyJWT`, `X-CSRF-Token`, sliding-window login limiter (`429`), strict path-containment helpers, fail-closed SSRF/DNS/port scope validation
- **Specifications & Reporting:** `PyYAML` (`safe_load`), Postman v2 parser, `ReportLab` (PDF), `python-docx` (DOCX), CSV, JSON
- **Database:** Local SQLite with foreign-key enforcement, online backup SHA-256 checksums, and Alembic migrations (21 relational tables)
- **Frontend:** React 18, Vite 6, React Router 7, Recharts, Lucide Icons, Axios
- **Verification:** `pytest` (**52 automated integration & security tests**), `vitest` (**20 component & RBAC tests across 14 files**), plus live differential integration against paired Vulnerable (`:5051`) & Secure (`:5052`) demonstration APIs

---

## Project Documentation (Showcase)

- [System Architecture & Security Model](docs/ARCHITECTURE.md)
- [Detailed Features & Capabilities](docs/FEATURES.md)
- [Practical API VAPT Scenarios](docs/PRACTICAL_SCENARIOS.md)

---

## Access & Licensing

This public directory is strictly for **portfolio presentation and architectural review**. Full application source code, database migrations, and local launcher scripts are maintained privately and are not included in this showcase directory.
