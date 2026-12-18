# VAPT360 — Detailed Features & Modules

## 1. Authentication, RBAC & Audit Trail
- **Roles**:
  - `ADMIN`: Full platform administration, user management, tool path configuration, SQLite backups/restores, and audit review.
  - `PENETRATION_TESTER`: Engagement creation, scope rules, asset management, active/imported scans, manual validation, evidence uploads, and report generation.
  - `REVIEWER`: Finding review, remediation/retest review, audit viewing, and report approval.
  - `VIEWER`: Read-only access across authorized engagements, findings, and reports.
- **Audit Logging**: Captures login success/failure, user updates, scope rules, blocked out-of-scope attempts, scans, findings, evidence uploads/checks, retests, reports, and database backups.

## 2. Operations Dashboard
- **13 Live KPIs**: Total/Active/Completed Assessments, Total Assets, Total Vulnerabilities, Critical/High/Medium/Low counts, Pending Validation, Fixed, Regressed, and Reports Generated.
- **8 Interactive Charts**: Severity breakdown, Findings over time, Assessment status, Top categories, Validation/Risk distribution, Remediation progress, Findings by asset, and Scanner sources.

## 3. Engagements & Methodology Checklists
- Supports 7 assessment types and a 9-stage status lifecycle.
- 8-tab engagement workspace (`Overview`, `Scope`, `Assets`, `Scans`, `Findings`, `Evidence`, `Reports`, `Activity`).
- Built-in checklists for **OWASP WSTG v4.2**, **OWASP ASVS v4.0**, **OWASP API Security Top 10 (2023)**, and **PTES**.

## 4. Scope Safety Engine & Asset Inventory
- Supports `Domain`, `Subdomain`, `IPv4`, `IPv6`, `CIDR`, `URL`, `Hostname`, and `Port` rules with `in_scope` / `out_of_scope` precedence.
- Dry-run preview and authorization confirmation before any active CLI scan.
- Asset CSV/JSON import with automatic deduplication and explicit `Discovered`, `Imported`, `Verified`, and `Excluded` states.

## 5. Scanners & 6-Format Report Ingestion
- Live detection of installed binaries (`nmap`, `nuclei`, `owasp_zap`) without fabricating unavailable tools.
- Safe background job execution (`Queued` → `Running` → `Completed`/`Failed`/`Cancelled`) with log capture, cancellation, retry, and scan comparison.
- Report importers for **Nmap XML**, **Nuclei JSONL/JSON**, **OWASP ZAP XML/JSON**, **Nessus `.nessus`/CSV**, **OpenVAS XML**, and **Burp Suite XML**.

## 6. Findings, Validation, CVSS, Evidence & Retesting
- Deterministic finding fingerprinting, similarity scoring, and non-destructive duplicate merging.
- Manual validation workspace with controlled, scope-gated HTTP replay (including per-hop redirect validation).
- Official **CVSS 3.1** and **CVSS 4.0** scoring, CWE catalog, and cached CVE records.
- SHA-256 immutable Evidence Vault with tamper verification and inline previews.
- Retest workflow (`Pending Retest`, `Fixed`, `Partially Fixed`, `Unresolved`, `Regressed`) guarding finding closure.

## 7. Multi-Format Report Generator
- Client-isolated live previews, reviewer approval, and exports in **PDF** (ReportLab), **DOCX**, **XLSX**, **CSV**, and **JSON** across 18 customizable sections.
