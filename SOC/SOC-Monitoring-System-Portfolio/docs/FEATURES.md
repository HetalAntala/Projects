# SentinelSOC — Detailed Features & Capabilities

## 1. Authentication, RBAC & Audit Logging
- **Roles**:
  - `Administrator`: Full platform control, user management, rule toggling/tuning, audit log review, and system security settings.
  - `SOC Analyst`: Log ingestion, event analysis, alert triage, L1 investigation checklist, incident lifecycle management, and reporting.
  - `Viewer`: Read-only access to dashboards, alerts, and reports without modification privileges.
- **Security Controls**: 5-attempt lockout, persistent JWT logout revocation (`TokenBlocklist`), password reset token workflow, and immutable `AuditLog` entries for authentication, rule changes, exports, and incident actions.

---

## 2. Live SOC Operations Dashboard
- **10 Live KPI Cards** and **8 Interactive Recharts Visualizations** computed directly from SQLite.
- Filtering by **date range**, **severity**, and **search keywords**, plus pagination and an **Alert Quick-Inspect** modal.

---

## 3. Multi-Format Log Ingestion & Optional Windows Collector
- **10 Supported Parsers**:
  - `windows_security`, `sysmon`, `windows_defender` (including XXE-safe XML via `defusedxml`)
  - `linux_auth`, `linux_syslog`
  - `firewall`, `apache_access`, `nginx_access`
  - `json`, `csv`
- **Data Integrity**: Original raw payload preserved alongside canonical fields, SHA-256 intra-batch & database deduplication, asset auto-discovery, synthetic dataset tagging, and line-level malformed record reporting.
- **Optional Native Windows Event Collector**: Built-in PowerShell `Get-WinEvent` integration for `System`, `Application`, `Security`, `Defender`, `Sysmon`, and `PowerShell` channels with Event ID filtering and explicit least-privilege guidance (standard log uploads never require Administrator rights).

---

## 4. Security Event Explorer & Raw-vs-Normalized Detail
- Full-text & field search, dynamic source/category/hostname/date facets, allowlisted sorting, pagination, and authenticated CSV/JSON exports.
- Dedicated **Event Detail** view displaying canonical fields, command lines, raw payload, and normalized JSON side-by-side so analysts can always verify ground truth.

---

## 5. Modular Detection Engine & ML Anomaly Baseline
- **29 YAML Detection Rules** across **5 Categories**:
  - `authentication`
  - `windows`
  - `network`
  - `web`
  - `file_activity`
- **Analyst & Admin Controls**: Inspect MITRE mappings and false-positive guidance, enable/disable rules, tune thresholds, and run interactive sample rule tests directly in the UI.
- **Optional ML Anomaly Baseline**: Scikit-learn `IsolationForest` scorer with deterministic heuristic fallback for entity behavior anomaly analysis.

---

## 6. Alert Management & Explainable 0–100 Risk Scoring
- Automatic alert generation during ingestion plus on-demand detection scans.
- **Alert Deduplication**: Groups recurring alerts via `dedup_key` with duplicate counters (`×N`) to prevent alert fatigue.
- **Explainable 6-Factor Risk Score (0–100)**:
  1. Detection Severity
  2. Rule Confidence
  3. Event Frequency / Recurrence
  4. 24h Cross-Rule Correlation
  5. Source Reputation
  6. Asset Importance
  - Calibrated across **Low (0–24)**, **Medium (25–49)**, **High (50–74)**, and **Critical (75–100)** with full factor breakdown bars.

---

## 7. L1 Investigation Workspace & 10-Stage Incident Management
- **L1 Investigation Workspace**: Combines raw/normalized events, related alerts, contextual events, asset criticality, rule false-positive guidance, MITRE ATT&CK guidance, and a persistent **8-step analyst investigation checklist**.
- **10-Stage Incident Lifecycle**:
  `Detected` → `Validated` → `Triaged` → `Assigned` → `Investigation` → `Containment` → `Eradication` → `Recovery` → `Resolved` → `Closed`
  - Includes multi-alert escalation, IOC tracking, timeline history, analyst notes, evidence linking, and resolution summaries.

---

## 8. MITRE ATT&CK Mapping & Professional Reporting
- **MITRE ATT&CK View**: Valid Enterprise ATT&CK technique IDs mapped to evidence-backed alerts, tactic filter chips, "Only observed in alerts" toggle, mitigations, and official `attack.mitre.org` links.
- **6 Report Types** exportable in **ReportLab PDF**, **CSV**, and **JSON** with live preview:
  1. Daily SOC Report
  2. Weekly SOC Report
  3. Alert Investigation Report
  4. Incident Report
  5. Detection Rule Report
  6. False-Positive Report
