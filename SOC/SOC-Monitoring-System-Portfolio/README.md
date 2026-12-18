# SentinelSOC — SOC Monitoring & Threat Detection System (Showcase)

> **Note:** This is the **public showcase repository** for **SentinelSOC**. The application source code is maintained in a private repository. Here you can explore the system architecture, visual walkthroughs, screenshots, security design, and simulated threat detection scenarios.

[![Platform](https://img.shields.io/badge/Platform-Windows%2011%20Standalone-0078D4?style=flat-square&logo=windows)](docs/FEATURES.md)
[![Backend](https://img.shields.io/badge/Backend-Python%20%7C%20Flask%20%7C%20SQLAlchemy-3776AB?style=flat-square&logo=python)](docs/ARCHITECTURE.md)
[![Frontend](https://img.shields.io/badge/Frontend-React%20%7C%20Vite%20%7C%20Recharts-61DAFB?style=flat-square&logo=react)](docs/ARCHITECTURE.md)
[![Detection](https://img.shields.io/badge/Detection-29%20YAML%20Rules%20%2B%20Isolation%20Forest-EF4444?style=flat-square)](docs/FEATURES.md)
[![Framework](https://img.shields.io/badge/MITRE-ATT%26CK%20Mapped-F59E0B?style=flat-square)](docs/FEATURES.md)
[![Tests](https://img.shields.io/badge/Automated%20Tests-47%20Pytest%20Passing-10B981?style=flat-square)](docs/FEATURES.md)

---

## Live Demo

- **Live Demo URL:** _Coming soon — deploy your private build and update this link (e.g., `https://your-demo-url.example.com`)_
- **Walkthrough Preview:**

![SentinelSOC Interactive Walkthrough](assets/demo/sentinelsoc-walkthrough.gif)

---

## Overview

**SentinelSOC** is a standalone **Security Information and Event Management (SIEM) & SOC Operations Platform** built for **Windows 11** and **SOC Analyst L1 operational readiness**. Unlike enterprise SIEM labs that require VirtualBox, VMware, Linux VMs, or Docker stacks, SentinelSOC runs natively with a single click while covering the complete analyst workflow from raw log ingestion to executive PDF reporting.

> **Synthetic Data Notice:** All demonstration logs and screenshots use 100% synthetic, clearly labeled attack simulation datasets created for detection validation and L1 analyst training.

---

## Architecture Pipeline

![SentinelSOC Architecture Pipeline](assets/diagrams/architecture-pipeline.svg)

```mermaid
flowchart LR
    A["Log Sources<br/>(10 Formats + Optional WinEvent)"] --> B["Secure Ingestion<br/>(Allowlist, Magic Bytes, SHA-256)"]
    B --> C["Parsing & Normalization<br/>(Canonical Schema + Raw Log)"]
    C --> D["SQLite + SQLAlchemy<br/>(15 Relational Tables)"]
    D --> E["Detection Engine<br/>(29 YAML Rules + Isolation Forest)"]
    E --> F["Alerts & Risk Scoring<br/>(Dedup + 6-Factor 0-100 Score)"]
    F --> G["L1 Investigation<br/>(8-Step Checklist + MITRE ATT&CK)"]
    G --> H["Incident Management<br/>(10-Stage Lifecycle + IOCs)"]
    H --> I["Reporting<br/>(ReportLab PDF / CSV / JSON)"]
```

👉 See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the full layered design, database entity model, and security controls.

---

## Key Capabilities

| Module | Highlights |
| :--- | :--- |
| **Authentication & RBAC** | `bcrypt` hashing, `Flask-JWT-Extended` access/refresh tokens, persistent `TokenBlocklist` logout revocation, 5-attempt lockout, password reset tokens, `Administrator` / `SOC Analyst` / `Viewer` roles, and immutable `AuditLog` trails. |
| **Live SOC Dashboard** | 10 live KPI cards, 8 Recharts visualizations, date/severity/search filters, pagination, and quick alert inspection calculated directly from SQLite. |
| **Log Ingestion & Normalization** | Drag-and-drop uploads + 10 format parsers (`windows_security`, `sysmon`, `windows_defender`, `linux_auth`, `linux_syslog`, `firewall`, `apache_access`, `nginx_access`, `json`, `csv`, XXE-safe XML via `defusedxml`), raw log preservation, SHA-256 deduplication, and line-level error diagnostics. |
| **Optional Windows Collector** | Native PowerShell `Get-WinEvent` integration (`System`, `Application`, `Security`, `Defender`, `Sysmon`, `PowerShell`) with clear least-privilege permission guidance. |
| **Security Event Explorer** | Full-text & field search, dynamic source/category/host facets, sorting, pagination, side-by-side raw vs. normalized Event Detail pages, and CSV/JSON exports. |
| **Detection Engine & ML Baseline** | 29 YAML-driven rules across 5 categories (`authentication`, `windows`, `network`, `web`, `file_activity`), Admin rule enable/disable, threshold tuning, sample rule testing, and Scikit-learn `IsolationForest` anomaly scoring with rule-based fallback. |
| **Explainable Risk Scoring** | Duplicate alert grouping (`dedup_key`) and a transparent 6-factor `0–100` score (Detection Severity, Rule Confidence, Event Frequency, 24h Cross-Rule Correlation, Source Reputation, Asset Importance). |
| **MITRE ATT&CK Mapping** | Valid Enterprise ATT&CK technique IDs mapped strictly to evidence-backed alerts with investigation guidance, mitigations, and official `attack.mitre.org` references. |
| **L1 Investigation & Incidents** | Guided 8-step analyst investigation checklist and full 10-stage incident lifecycle (`Detected` → `Validated` → `Triaged` → `Assigned` → `Investigation` → `Containment` → `Eradication` → `Recovery` → `Resolved` → `Closed`). |
| **Professional Reporting** | ReportLab PDF, CSV, and JSON exports across 6 report types (`Daily SOC`, `Weekly SOC`, `Alert Investigation`, `Incident`, `Detection Rule`, `False-Positive`). |

👉 Explore module details in [docs/FEATURES.md](docs/FEATURES.md) and simulated attack scenarios in [docs/PRACTICAL_SCENARIOS.md](docs/PRACTICAL_SCENARIOS.md).

---

## Screenshots

| SOC Operations Dashboard | Log Ingestion & Windows Collector |
| :---: | :---: |
| ![SOC Dashboard](assets/screenshots/02_dashboard_overview.png) | ![Log Ingestion](assets/screenshots/03_log_ingestion_upload.png) |

| Security Event Explorer | Raw vs. Normalized Event Detail |
| :---: | :---: |
| ![Event Explorer](assets/screenshots/05_event_explorer.png) | ![Event Detail](assets/screenshots/06_event_detail_raw_vs_norm.png) |

| Detection Rules & ML Baseline | Alerts & Explainable Risk Scoring |
| :---: | :---: |
| ![Detection Rules](assets/screenshots/07_detection_rules_management.png) | ![Alerts Management](assets/screenshots/09_alerts_triage_list.png) |

| L1 Investigation Workspace | 10-Stage Incident Management |
| :---: | :---: |
| ![Investigation Workspace](assets/screenshots/11_investigation_workspace.png) | ![Incident Management](assets/screenshots/12_incident_10_stage_lifecycle.png) |

| MITRE ATT&CK Coverage | Reporting & PDF Exports |
| :---: | :---: |
| ![MITRE ATT&CK](assets/screenshots/13_mitre_attack_mapping.png) | ![Reports](assets/screenshots/14_reports_and_pdf_export.png) |

---

## Tech Stack

- **Backend & API:** Python 3.13, Flask 3.1, SQLAlchemy 2.1, Alembic, Pydantic, Flask-JWT-Extended, Flask-Limiter, Flask-WTF
- **Security Hardening:** `bcrypt`, `bleach` HTML sanitization, `defusedxml` XXE prevention, SSRF validation, strict upload allowlisting, CSP & defensive HTTP headers
- **Detection & Analytics:** PyYAML (29 modular rules), Pandas, Scikit-learn (`IsolationForest`)
- **Reporting:** ReportLab (PDF), CSV (formula-injection safe), JSON
- **Database:** SQLite with foreign-key enforcement & Alembic migrations (15 relational tables)
- **Frontend:** React 18, Vite 5, React Router 6, Recharts, Lucide React, Axios

---

## Project Documentation (Showcase)

- [System Architecture & Security Design](docs/ARCHITECTURE.md)
- [Detailed Features & Modules](docs/FEATURES.md)
- [11 Synthetic Attack Scenarios & L1 Walkthrough](docs/PRACTICAL_SCENARIOS.md)

---

## Access & Licensing

This public repository is strictly for **portfolio presentation and architectural review**. Source code, detection rule implementations, and deployment scripts are hosted privately and are not publicly downloadable. For live demonstrations or technical walkthrough inquiries, please reach out directly.
