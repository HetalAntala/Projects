# VAPT360 — System Architecture & Security Design

![VAPT360 Layered System Architecture](assets/diagrams/system-layers.svg)

## 1. Architectural Overview
VAPT360 is engineered as a standalone Windows 11 VAPT workstation combining a React single-page application with a hardened Flask REST API and a local SQLite relational database.

### Design Principles
- **Fail-Closed Scope Enforcement**: Active scanning and controlled HTTP replay validate targets against engagement scope, engagement status (`Ready`, `In Progress`, `Retesting`), authorization references, DNS label boundaries, IPv4/IPv6/CIDR containment, port allowlists, UTC time windows, and SSRF guards before execution.
- **Evidence & Audit Integrity**: Uploaded evidence artifacts are stored untouched with SHA-256 digests computed at ingest and re-verified on demand; audit records (`AuditLog`) are append-only and reject modification or deletion requests (`403`).
- **Conservative Validation Defaults**: All imported or scanner-discovered findings enter as `Unvalidated`, and findings cannot transition to `Fixed` without a recorded `Retest` verification result.
- **Zero Container/VM Dependency**: Runs natively using a Python virtual environment, SQLite, and a pre-built Vite static bundle served directly by Flask.

---

## 2. Relational Database Model (20 Tables)
- **Identity & Governance**: `Role`, `User`, `UserSession`, `AuditLog`
- **Engagement & Scoping**: `Client`, `Engagement`, `ScopeTarget`, `Asset`
- **Scanning & Ingestion**: `ToolIntegration`, `ScanJob`, `ScanResult`
- **Vulnerability & Risk**: `Finding`, `FindingHistory`, `Evidence`, `CVERecord`, `CWERecord`
- **Remediation & Delivery**: `Remediation`, `Retest`, `Report`, `Comment`

---

## 3. Security Controls Matrix

| Control Area | Implementation |
| :--- | :--- |
| **Password Security** | Argon2id (`argon2-cffi`) with length and complexity validation |
| **Session & CSRF** | Signed JWT + persisted `UserSession` revocation + `X-CSRF-Token` on all mutating calls |
| **RBAC Enforcement** | Backend decorator checks for `ADMIN`, `PENETRATION_TESTER`, `REVIEWER`, `VIEWER` |
| **Rate Limiting** | Sliding-window in-memory limiter on authentication attempts (`429` with retry window) |
| **XML Safety** | `defusedxml` blocks XXE and external entity expansion across Nmap, ZAP, Nessus, OpenVAS, and Burp parsers |
| **Command Safety** | `subprocess.Popen(..., shell=False)` with strictly allowlisted scan profile flags |
| **SSRF Protection** | Blocks RFC1918, loopback, link-local (`169.254.0.0/16`), multicast, and CGNAT targets unless explicitly authorized |
| **Upload Safety** | `secure_filename`, UUID prefixes, resolved-path containment, size caps, and extension allowlists |
