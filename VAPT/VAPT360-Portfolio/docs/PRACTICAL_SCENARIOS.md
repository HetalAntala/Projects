# VAPT360 — Practical Scenarios & End-to-End Walkthrough

All demonstrations run safely against synthetic datasets and a loopback-only demonstration application (`127.0.0.1:5050`).

## Scenario 1: Scope Guard & SSRF Prevention
- **Setup**: Engagement configured with domain `corp.example`, exclusion `hr.corp.example`, allowed ports `80,443`, excluded path `/payments`, and CIDR `203.0.113.0/24`.
- **Verified Behaviors**:
  - `https://app.corp.example/login` on port `443` → **Allowed**.
  - `https://evilcorp.example/` → **Blocked** (DNS boundary check prevents naive substring bypass).
  - `https://hr.corp.example/` → **Blocked** (`out_of_scope` precedence).
  - `https://app.corp.example/payments/checkout` → **Blocked** (excluded path prefix).
  - `https://app.corp.example:8443/` → **Blocked** (port outside allowlist).
  - `203.0.112.0/23` → **Blocked** (supernet expansion rejected).
  - `http://169.254.169.254/latest/meta-data/` → **Blocked** (SSRF guard).

## Scenario 2: Multi-Scanner Ingestion & Deduplication
- Imports sample outputs from Nmap, Nuclei, OWASP ZAP, Nessus, OpenVAS, and Burp Suite into `ENG-DEMO-001`.
- All scanner items enter strictly as `Unvalidated` and deduplication flags overlapping findings across tools for non-destructive manual merging.

## Scenario 3: Manual Validation, Evidence Hashing & Retest Closure
1. Tester replays `GET http://127.0.0.1:5050/api/debug/config` through the scope-enforced HTTP replay panel and confirms exposed synthetic debug metadata.
2. PoC request/response evidence is uploaded to the Evidence Vault with SHA-256 verification.
3. CVSS 3.1/4.0 score is calculated and assigned.
4. Attempting to mark the finding `Fixed` directly is rejected until a Retest is scheduled and completed with recorded verification notes.
5. Technical and Executive reports are previewed, approved by a `REVIEWER`, and exported to PDF, DOCX, XLSX, CSV, and JSON.
