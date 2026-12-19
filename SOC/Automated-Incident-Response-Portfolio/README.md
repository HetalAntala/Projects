# AIR-SOAR — Automated Incident Response & Threat Intelligence Platform (Showcase)

> **Note:** This is the **public showcase repository** for **AIR-SOAR**. The full application source code is maintained privately. Here you can explore the SOAR architecture, automated playbook workflows, screenshots, threat intelligence design, and containment safety guardrails.

[![Platform](https://img.shields.io/badge/Platform-Windows%2011%20Native-0078D4?style=flat-square&logo=windows)](docs/FEATURES.md)
[![Backend](https://img.shields.io/badge/Backend-Python%20%7C%20Flask%20%7C%20SQLAlchemy-3776AB?style=flat-square&logo=python)](docs/ARCHITECTURE.md)
[![Frontend](https://img.shields.io/badge/Frontend-React%20%7C%20Vite%20%7C%20Recharts-61DAFB?style=flat-square&logo=react)](docs/ARCHITECTURE.md)
[![Playbooks](https://img.shields.io/badge/SOAR-5%20Automated%20Playbooks-38BDF8?style=flat-square)](docs/FEATURES.md)
[![Safety](https://img.shields.io/badge/Response-Dry--Run%20%2B%20Human%20Approval-F59E0B?style=flat-square)](docs/ARCHITECTURE.md)
[![Tests](https://img.shields.io/badge/Automated%20Tests-48%20Pytest%20Passing-10B981?style=flat-square)](docs/FEATURES.md)

---

## Live Demo & Walkthrough

- **Live Demo URL:** _Private local Windows 11 deployment — contact for live walkthrough._
- **Interactive Console Preview:**

![AIR-SOAR Interactive Walkthrough](assets/demo/air-soar-walkthrough.gif)

---

## Overview

**AIR-SOAR** is an independent, **Windows 11-native SOAR (Security Orchestration, Automation, and Response) & Threat Intelligence Platform** designed to help SOC analysts automate repetitive Tier-1/Tier-2 investigation tasks while enforcing strict human-in-the-loop containment guardrails. It runs standalone without VirtualBox, VMware, Docker, Wazuh, or Splunk, and functions cleanly both with external threat intelligence API keys and in an explicitly labeled **Offline Demonstration Mode**.

> **Synthetic Data Notice:** All demonstration alerts, IPs (`198.51.100.x`, `203.0.113.x`), domains (`*.example.net`), hashes, and offline reputation results in these screenshots are 100% synthetic fixtures (`OFFLINE_DEMO_SYNTHETIC`).

---

## Architecture Pipeline

![AIR-SOAR Architecture Pipeline](assets/diagrams/architecture-pipeline.svg)

```mermaid
flowchart LR
    A["Alert Intake<br/>(JSON, CSV, WinEvent XML, API)"] --> B["IOC Extraction<br/>(IPv4/IPv6, Domain, URL, Hashes)"]
    B --> C["Threat Intelligence<br/>(VT v3, AbuseIPDB, URLhaus / Offline)"]
    C --> D["Risk Engine<br/>(8-Factor 0–100 Score)"]
    D --> E["Incident Lifecycle<br/>(10-Stage SOAR Workflow)"]
    E --> F["Investigation Playbooks<br/>(IP, File, Process, Brute-Force, URL)"]
    F --> G["Evidence Vault<br/>(SHA-256 + Tamper Check)"]
    G --> H["Human Approvals<br/>(Dry-Run Default + Rollback)"]
    H --> I["Reporting<br/>(12-Section PDF / CSV / JSON)"]
```

👉 See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the layered architecture, 20-table relational model, and containment safety boundaries.

---

## Key Capabilities

| Module | Highlights |
| :--- | :--- |
| **Authentication, RBAC & Audit** | `bcrypt` hashing, JWT bearer sessions with `TokenBlocklist` logout revocation, sliding-window rate limiting, `Administrator` / `Incident Responder` / `Viewer` roles, and immutable `AuditLog` trails. |
| **Real-Time SOC Dashboard** | 11 database-backed KPI cards, 8 Recharts visualizations, search/date/severity/status filters, recent incidents & response actions, and live notifications popover. |
| **Alert Intake & IOC Extraction** | Multi-format parser (JSON, CSV via `pandas`, XXE-safe Windows Event XML via `defusedxml`, manual, REST API) with SHA-256 deduplication, raw payload preservation, and IOC extraction (IPv4/IPv6/Domain/URL/Hashes) with private-IP neutrality. |
| **Threat Intelligence Engine** | VirusTotal v3, AbuseIPDB v2, optional URLhaus, SQLite TTL caching, quota/rate-limit awareness, SSRF blocking, and clearly labeled `[OFFLINE DEMO - SYNTHETIC]` / `Unavailable` offline states. |
| **Explainable Risk Scoring** | Bounded `0–100` score across `Low`, `Medium`, `High`, and `Critical` bands using 8 weighted factors with tailored recommendations and non-definitive TI caveats. |
| **10-Stage Incident Management** | Full lifecycle (`New` → `Validated` → `Triaged` → `Assigned` → `Investigating` → `Containment Pending` → `Contained` → `Recovery` → `Resolved` → `Closed`), analyst assignment, notes, alert correlation, and timeline. |
| **5 Automated Playbooks** | Safe, non-shell workflows for `ip_investigation`, `file_investigation` (`hashlib` + local YARA/heuristics, zero auto-upload), `process_investigation` (`psutil`), `brute_force`, and `url_investigation`. |
| **Human Approvals & Rollback** | Dry-Run enabled by default; `block_ip`, `quarantine_file`, `terminate_process`, `account_containment` (Admin-gated), and `notify` handlers with protected Windows process/private-IP guardrails and verified rollback. |
| **Evidence Vault & Reporting** | Controlled storage with SHA-256 integrity & tamper verification, chronological Incident Timeline, and ReportLab PDF (12 sections + title page), CSV, and JSON exports across 7 SOC report types. |

👉 Explore all modules in [docs/FEATURES.md](docs/FEATURES.md) and walkthrough scenarios in [docs/PRACTICAL_SCENARIOS.md](docs/PRACTICAL_SCENARIOS.md).

---

## Screenshots

| Login & RBAC Autofill | SOC Operations Dashboard |
| :---: | :---: |
| ![Login Screen](assets/screenshots/01_login_screen.png) | ![SOC Dashboard](assets/screenshots/02_dashboard_overview.png) |

| Alert Intake & Import History | Incident Management |
| :---: | :---: |
| ![Alert Intake](assets/screenshots/03_alert_intake.png) | ![Incident Management](assets/screenshots/04_incident_management.png) |

| Incident Details & Explainable Risk | IOC Investigation |
| :---: | :---: |
| ![Incident Details](assets/screenshots/05_incident_details_risk.png) | ![IOC Investigation](assets/screenshots/06_ioc_investigation.png) |

| Threat Intelligence Console | Automated Playbooks |
| :---: | :---: |
| ![Threat Intelligence](assets/screenshots/07_threat_intelligence.png) | ![Playbook Management](assets/screenshots/08_playbook_management.png) |

| Windows Process Telemetry (`psutil`) | Response Automation (Dry-Run Default) |
| :---: | :---: |
| ![Process Investigation](assets/screenshots/09_process_investigation.png) | ![Response Automation](assets/screenshots/10_response_automation.png) |

| Human Approval Center | SHA-256 Evidence Vault |
| :---: | :---: |
| ![Approval Center](assets/screenshots/11_approval_center.png) | ![Evidence Vault](assets/screenshots/12_evidence_vault.png) |

| Incident Timeline | ReportLab PDF / CSV / JSON Exports |
| :---: | :---: |
| ![Incident Timeline](assets/screenshots/13_incident_timeline.png) | ![Reports Export](assets/screenshots/14_reports_export.png) |

---

## Tech Stack

- **Backend & API:** Python 3.13, Flask 3.1, SQLAlchemy 2.1, Alembic, Pydantic v2, Flask-JWT-Extended, Pandas, psutil
- **Security Hardening:** `bcrypt`, `defusedxml` XXE prevention, CSRF `Origin` validation, SSRF IP/URL guard, path traversal confinement, sliding-window rate limiting, CSP & defensive HTTP headers
- **Threat Intelligence:** VirusTotal v3, AbuseIPDB v2, optional URLhaus, Offline Demo Mode
- **Reporting:** ReportLab (12-section PDF), CSV, JSON
- **Database:** SQLite with foreign-key enforcement & Alembic migrations (20 relational tables)
- **Frontend:** React 18, Vite 6, React Router 7, Recharts, Lucide React, Axios

---

## Project Documentation (Showcase)

- [System Architecture & Security Design](docs/ARCHITECTURE.md)
- [Detailed Features & Modules](docs/FEATURES.md)
- [Practical SOAR Scenarios & Playbook Walkthroughs](docs/PRACTICAL_SCENARIOS.md)

---

## Access & Licensing

This public repository is strictly for **portfolio presentation and architectural review**. Full application source code, local sample data, and deployment scripts are maintained in a private repository.
