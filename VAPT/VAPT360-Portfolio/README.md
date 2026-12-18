# VAPT360 — VAPT Assessment, Evidence & Reporting Automation Platform (Showcase)

> **Note:** This is the **public portfolio showcase** for **VAPT360**. The application source code is maintained in a private workspace. Here you can explore the system architecture, safety guardrails, UI screenshots, interactive workflow walkthrough, and simulated assessment scenarios.

[![Platform](https://img.shields.io/badge/Platform-Windows%2011%20Standalone-0078D4?style=flat-square&logo=windows)](docs/FEATURES.md)
[![Backend](https://img.shields.io/badge/Backend-Python%20%7C%20Flask%20%7C%20SQLAlchemy-3776AB?style=flat-square&logo=python)](docs/ARCHITECTURE.md)
[![Frontend](https://img.shields.io/badge/Frontend-React%2018%20%7C%20Vite%206%20%7C%20Recharts-61DAFB?style=flat-square&logo=react)](docs/ARCHITECTURE.md)
[![Risk](https://img.shields.io/badge/Risk%20Scoring-CVSS%203.1%20%26%204.0%20%7C%20CWE%20%7C%20CVE-EF4444?style=flat-square)](docs/FEATURES.md)
[![Security](https://img.shields.io/badge/Security-Argon2id%20%7C%20CSRF%20%7C%20SSRF%20Guard-06B6D4?style=flat-square)](docs/ARCHITECTURE.md)
[![Tests](https://img.shields.io/badge/Automated%20Tests-12%20Pytest%20%2B%203%20Vitest-10B981?style=flat-square)](docs/FEATURES.md)

---

## Walkthrough Preview

![VAPT360 Interactive Walkthrough](assets/demo/vapt360-walkthrough.gif)

---

## Overview

**VAPT360** is a centralized **Vulnerability Assessment & Penetration Testing (VAPT) Workstation** built for **Windows 11** without requiring Docker or virtual machines. It manages the complete authorized VAPT lifecycle from engagement authorization and strict target scoping through scanner integration, manual validation, SHA-256 evidence preservation, CVSS risk scoring, remediation tracking, retesting verification, and multi-format executive/technical reporting.

> **Synthetic Data Notice:** All demonstration engagements, targets, scanner exports, and screenshots use 100% synthetic, clearly labeled lab datasets (`ENG-DEMO-001` targeting local loopback `127.0.0.1:5050`).

---

## Architecture Pipeline

![VAPT360 Architecture Pipeline](assets/diagrams/architecture-pipeline.svg)

```mermaid
flowchart LR
    A["Engagement & ROE<br/>(Client + Auth Ref)"] --> B["Scope Safety Engine<br/>(DNS Boundary, CIDR, SSRF)"]
    B --> C["Asset Inventory & Scans<br/>(Nmap, Nuclei, ZAP, Nessus, OpenVAS, Burp)"]
    C --> D["Findings & Dedup<br/>(Unvalidated Until Proven)"]
    D --> E["Manual Validation<br/>(Controlled In-Scope Replay)"]
    E --> F["CVSS 3.1 / 4.0 + Evidence<br/>(SHA-256 Integrity Vault)"]
    F --> G["Remediation & Retest<br/>(Verification Gate)"]
    G --> H["Reports & Audit Trail<br/>(PDF, DOCX, XLSX, CSV, JSON)"]
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the layered design, 20-table relational schema overview, and security enforcement model.

---

## Key Capabilities

| Module | Highlights |
| :--- | :--- |
| **Authentication, RBAC & Audit** | Argon2id password hashing, sliding-window login rate limiting, JWT + persisted `UserSession` + `X-CSRF-Token` validation, 4 roles (`ADMIN`, `PENETRATION_TESTER`, `REVIEWER`, `VIEWER`), SQLite backup/restore, and immutable `AuditLog`. |
| **Operations Dashboard** | 13 live KPI cards and 8 interactive Recharts visualizations computed directly from SQLite, with engagement, date range, and keyword search filters. |
| **Engagements & Methodology** | Client organization management, 9-stage engagement status lifecycle, Rules of Engagement, 8-tab engagement workspace, and interactive OWASP WSTG, ASVS, API Top 10, and PTES checklists. |
| **Scope Safety Engine** | Fail-closed validation enforcing DNS label boundaries (no substring matching), IP/CIDR subnet containment, allowed ports, UTC windows, and private/loopback SSRF guards with dry-run previews. |
| **Asset Inventory** | Manual entry, CSV/JSON import with deduplication, and explicit `Discovered` / `Imported` / `Verified` / `Excluded` lifecycle tracking linked to findings. |
| **Scanners & 6-Format Parsers** | Real environment detection for Nmap, Nuclei, and OWASP ZAP, background scan jobs (`shell=False`, cancel/retry, logs), plus XXE-safe `defusedxml`/JSONL importers for Nmap, Nuclei, ZAP, Nessus, OpenVAS, and Burp Suite. |
| **Findings & Deduplication** | Fingerprint correlation across host, port, category, CWE, CVE, and title tokens; non-destructive duplicate merging; field-level `FindingHistory`; scanner vs. manual comparison. |
| **Manual Validation & Replay** | Hypothesis, preconditions, reproduction steps, HTTP request/response workspace, and scope-enforced HTTP replay with per-hop redirect validation. |
| **CVSS 3.1 / 4.0, CWE & CVE** | Official CVSS 3.1 and 4.0 base score calculation and vector explanation, CWE catalog, and cached CVE records with optional NVD API v2 lookup. |
| **Evidence Vault** | Untouched file storage with path-traversal protection, extension allowlisting, SHA-256 digest generation, on-demand integrity verification, and inline image/text previews. |
| **Remediation & Retesting** | Root cause, owner/target-date tracking, developer fix comments, and a hard verification gate blocking `Fixed` status until a Retest records verification notes. |
| **Professional Reporting** | Client-isolated live previews, reviewer approval, and exports in **PDF** (ReportLab), **DOCX**, **XLSX**, **CSV**, and **JSON** across 18 customizable sections. |

Explore full details in [docs/FEATURES.md](docs/FEATURES.md) and end-to-end walkthroughs in [docs/PRACTICAL_SCENARIOS.md](docs/PRACTICAL_SCENARIOS.md).

---

## Screenshots

| Login & Quick-Fill Lab Roles | Operations Dashboard (13 KPIs & 8 Charts) |
| :---: | :---: |
| ![Login Screen](assets/screenshots/01_login_screen.png) | ![Dashboard Overview](assets/screenshots/02_dashboard_overview.png) |

| Engagements & Clients | 8-Tab Engagement Workspace |
| :---: | :---: |
| ![Engagements](assets/screenshots/03_engagements_list.png) | ![Engagement Workspace](assets/screenshots/04_engagement_workspace.png) |

| Scope Management & Safety Engine | Asset Inventory & Verification |
| :---: | :---: |
| ![Scope Safety Engine](assets/screenshots/05_scope_safety_engine.png) | ![Asset Inventory](assets/screenshots/06_asset_inventory.png) |

| Scanners, Job Manager & Importers | Findings & Deduplication Engine |
| :---: | :---: |
| ![Scans and Tools](assets/screenshots/07_scans_and_tools.png) | ![Findings Management](assets/screenshots/08_findings_management.png) |

| Manual Validation & Controlled Replay | CVSS 3.1 / 4.0, CWE & CVE Risk |
| :---: | :---: |
| ![Manual Validation](assets/screenshots/09_manual_validation_replay.png) | ![CVSS CWE CVE](assets/screenshots/10_cvss_cwe_cve_risk.png) |

| SHA-256 Evidence Vault | Remediation & Retesting Gate |
| :---: | :---: |
| ![Evidence Vault](assets/screenshots/11_evidence_vault.png) | ![Remediation and Retest](assets/screenshots/12_remediation_and_retest.png) |

| Multi-Format Report Generator | Admin, Backups & Immutable Audit Log |
| :---: | :---: |
| ![Reports Generator](assets/screenshots/13_reports_generator.png) | ![Admin and Audit Logs](assets/screenshots/14_admin_and_audit_logs.png) |

---

## Tech Stack

- **Backend & API:** Python 3.13, Flask 3.1, SQLAlchemy 2.1, Alembic, Pydantic v2
- **Security Hardening:** `argon2-cffi`, `PyJWT`, `X-CSRF-Token`, sliding-window rate limiter, `defusedxml`, fail-closed SSRF/CIDR/DNS scope validation
- **Risk & Reporting:** `cvss` (CVSS 3.1 & 4.0), `ReportLab` (PDF), `python-docx` (DOCX), `openpyxl` (XLSX), CSV, JSON
- **Database:** Local SQLite with foreign-key enforcement, WAL mode, and Alembic migrations (20 relational tables)
- **Frontend:** React 18, Vite 6, React Router 6, Recharts, Lucide Icons, Axios
- **Testing:** `pytest` (12 automated backend integration suites) & `vitest` (3 frontend component suites)

---

## Project Documentation (Showcase)

- [System Architecture & Security Design](docs/ARCHITECTURE.md)
- [Detailed Features & Modules](docs/FEATURES.md)
- [Practical VAPT Lifecycle & Demo Scenarios](docs/PRACTICAL_SCENARIOS.md)

---

## Access & Licensing

This public directory is strictly for **portfolio presentation and architectural review**. Source code and local deployment scripts are maintained privately and are not included in this repository.
