# System Architecture — SentinelSOC

## 1. Design Goals

- **Standalone Windows 11 Execution**: Runs locally using Python (Flask + SQLAlchemy + SQLite) and React (Vite) with zero requirement for VMs, Docker, Splunk, or Wazuh.
- **Layered Separation of Concerns**: Clean boundaries between presentation, API routing, authentication/RBAC, ingestion, parsing, normalization, detection, risk scoring, alert/incident workflows, investigation, reporting, and persistence.
- **Transparency & Auditability**: Preserves original raw log payloads alongside normalized fields, records analyst actions in an immutable audit trail, explains multi-factor risk scores, and clearly labels synthetic/demo datasets.

---

## 2. End-to-End Data & Workflow Pipeline

![Pipeline Diagram](../assets/diagrams/architecture-pipeline.svg)

```mermaid
flowchart TB
    A["Log Sources<br/>Uploaded Files · Synthetic Samples · Optional Windows Collector"] --> B["Log Ingestion<br/>Allowlisted Extensions · Size & Content Checks · SHA-256"]
    B --> C["Parsing & Normalization<br/>10 Format Parsers · Canonical Schema · Raw Log Preservation"]
    C --> D["Security Event Database<br/>SQLite + SQLAlchemy · 15 Relational Tables · Indexed FKs"]
    D --> E["Detection Engine<br/>29 YAML Rules (5 Categories) + Optional Isolation Forest"]
    E --> F["Alert Generation & Risk Scoring<br/>dedup_key Grouping · 6-Factor 0–100 Explainable Score"]
    F --> G["L1 Investigation Workspace<br/>8-Step Checklist · Raw vs. Normalized · MITRE ATT&CK"]
    G --> H["Incident Management<br/>10-Stage Lifecycle · IOCs · Timeline · Evidence"]
    H --> I["Reporting<br/>ReportLab PDF · CSV · JSON (6 Report Types)"]
```

---

## 3. Layered System Architecture

![System Layers Diagram](../assets/diagrams/system-layers.svg)

| Layer | Responsibility | Key Technologies |
| :--- | :--- | :--- |
| **Presentation Layer** | Dark-theme SOC UI, responsive navigation, charts, RBAC-aware controls | React 18, Vite 5, Recharts, Lucide Icons |
| **REST API Layer** | Versioned JSON endpoints (`/api/v1/...`), schema validation, rate limiting | Flask 3.1, Pydantic, Flask-Limiter |
| **Auth & Security Layer** | JWT access/refresh tokens, `TokenBlocklist`, bcrypt, RBAC, CSRF, XSS/SSRF protection, audit logs | Flask-JWT-Extended, bcrypt, bleach, defusedxml |
| **Log Ingestion Layer** | Secure upload validation, upload history, optional native Windows Event Log collector | PowerShell `Get-WinEvent`, SHA-256 |
| **Parsing & Normalization** | 10 format parsers converting logs into a canonical schema with raw payload retention | Custom Python parsers + XXE-safe XML |
| **Detection Engine** | Modular category evaluators, 29 YAML rules, optional ML anomaly baseline | PyYAML, Scikit-learn `IsolationForest`, Pandas |
| **Alert & Risk Layer** | Alert creation, deduplication, 6-factor 0–100 risk scoring, MITRE ATT&CK mapping | Deterministic scoring + Enterprise ATT&CK catalog |
| **Investigation & Incident** | 8-step L1 analyst checklist, notes, evidence linking, 10-stage incident lifecycle | SQLAlchemy transactional workflows |
| **Reporting Layer** | Daily/Weekly SOC, Alert, Incident, Rule, and False-Positive reports | ReportLab PDF, formula-safe CSV, JSON |
| **Database Layer** | Relational persistence with foreign-key enforcement and Alembic migrations | SQLite, SQLAlchemy 2.1, Alembic |

---

## 4. Core Relational Entities (15 Tables)

```mermaid
erDiagram
    Role ||--o{ User : "assigned_to"
    User ||--o{ AuditLog : "performs"
    User ||--o{ TokenBlocklist : "revokes"
    User ||--o{ PasswordResetToken : "requests"
    LogSource ||--o{ UploadedFile : "tracks"
    UploadedFile ||--o{ SecurityEvent : "ingests"
    Asset ||--o{ SecurityEvent : "relates_to"
    DetectionRule ||--o{ Alert : "triggers"
    Alert }o--o{ SecurityEvent : "linked_via_alert_events"
    Incident ||--o{ Alert : "escalates"
    Incident ||--o{ InvestigationNote : "documents"
    Incident ||--o{ Evidence : "attaches"
```

---

## 5. Security Controls Built Into the Platform

- **Authentication & Session Safety**: `bcrypt` password hashing, short-lived JWT access tokens + refresh tokens, persistent `TokenBlocklist` logout revocation, 5-attempt account lockout, and time-limited password reset tokens.
- **Server-Side RBAC**: `Administrator`, `SOC Analyst`, and `Viewer` permissions enforced on every protected API endpoint.
- **Injection & Parsing Hardening**: Parameterized SQLAlchemy queries (SQLi prevention), `bleach` HTML sanitization (XSS prevention), `defusedxml` (XXE prevention), CSV formula-injection neutralization, and SSRF URL validation.
- **Upload Security**: Extension allowlisting, filename sanitization, magic-byte/binary checks, payload size enforcement (`413` handling), and storage outside the web root.
- **Defensive HTTP Headers & Rate Limiting**: `Content-Security-Policy`, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Cache-Control`, `X-Permitted-Cross-Domain-Policies`, and `Flask-Limiter` rate controls.
