# Detailed Features & 20-Page Console — AIR-SOAR

## 1. Authentication, RBAC & Auditability
- **Roles:**
  - `Administrator`: Full system administration, user lifecycle, integration configuration, playbook policies, runtime settings, and account containment approvals.
  - `Incident Responder`: Alert ingestion, IOC extraction, TI enrichment, playbook execution, evidence preservation/verification, response requests, and standard approvals.
  - `Viewer`: Strict read-only access across dashboards, incidents, IOCs, intelligence, evidence, timeline, reports, and audit logs.
- **Immutable Audit Trail:** Every login, failed attempt, logout, user edit, TI lookup, playbook run, approval decision, response action, and report export is logged with actor, timestamp, IP, and metadata.

## 2. Database-Backed SOC Dashboard
- **11 KPI Cards:** Total Incidents, New Incidents, Investigating, Critical Incidents, Pending Approvals, Completed Actions, Failed Actions, TI Lookups, High-Risk IOCs, Evidence Collected, and Average Response Time.
- **8 Recharts Visualizations:** Incidents Over Time, Severity Distribution, Response Action Distribution, Threat Intelligence Results, 10-Stage Incident Lifecycle, Extracted IOC Types, Response Outcomes, and Approval Queue Statistics.
- **Interactive Filtering:** Search, severity, lifecycle status, and date-range filters backed directly by SQLite queries.

## 3. Alert Intake & IOC Extraction
- **Multi-Format Ingestion:** JSON, CSV (`pandas`), Windows Event XML (`defusedxml`), manual form entry, and REST APIs with deterministic SHA-256 deduplication and import batch error reporting.
- **IOC Engine:** Extracts IPv4, IPv6, Domains, URLs, SHA-256, SHA-1, and MD5; supports defanged indicators (`hxxps://`, `[.]`); filters out filenames (`.exe`, `.ps1`, `.dll`, `.pdf`); and flags private IPs (`is_private_ip=True`) without treating them as malicious.

## 4. Threat Intelligence & Explainable Risk Scoring
- **Integrations:** VirusTotal v3, AbuseIPDB v2, optional URLhaus, and Offline Demo Mode (`[OFFLINE DEMO - SYNTHETIC]`) with SQLite TTL caching, rate limits, daily quota tracking, and explicit `No Detections` caveats.
- **0–100 Risk Engine:** Computes transparent scores across `Low (0–24)`, `Medium (25–49)`, `High (50–74)`, and `Critical (75–100)` using 8 weighted factors with tailored response recommendations.

## 5. Automated Playbooks, Evidence Vault & Response Automation
- **5 Investigation Playbooks:**
  1. `ip_investigation` — IP validation, public/private classification, alert correlation, TI lookup, risk & containment recommendation.
  2. `file_investigation` — Path confinement, metadata, local SHA-256/SHA-1/MD5, YARA/heuristic scan, hash-only lookup.
  3. `process_investigation` — Live Windows telemetry via `psutil` (PID, PPID, path, CPU, RAM, command line, protected-process flag).
  4. `brute_force` — Failed login burst correlation, targeted usernames, post-failure success detection, IP enrichment.
  5. `url_investigation` — URL/domain validation, SSRF safety checks, TI enrichment, alert correlation.
- **Evidence Vault:** SHA-256 checksums on collection, controlled file preservation, on-demand integrity & tamper verification, artifact download, and CSV/JSON chain-of-custody manifests.
- **Response Automation & Rollback:** `block_ip`, `quarantine_file`, `terminate_process`, `account_containment`, and `notify` with Dry-Run default, Approval Center review, and verified rollback.
- **Reporting:** ReportLab PDF (12 structured sections + title page), CSV, and JSON exports across 7 SOC report types.
