# 11 Synthetic Attack Scenarios & L1 SOC Walkthrough

> **Synthetic Data Notice:** Every demonstration dataset in SentinelSOC contains **100% synthetic, clearly labeled demonstration telemetry** designed for SOC Analyst L1 training, rule validation, and portfolio walkthroughs.

---

## Simulated Threat Scenarios

| # | Scenario | Telemetry Format | Expected Rules Triggered | L1 Objective |
| :---: | :--- | :--- | :--- | :--- |
| 1 | **Normal Windows Authentication** | `windows_security` | None (`0` alerts) | Establish benign baseline & verify zero false positives |
| 2 | **Failed Login Attempts** | `windows_security` | `AUTH-001` | Identify repeated failed logons & verify source IP |
| 3 | **Brute-Force & Password Spray** | `windows_security` | `AUTH-001`, `AUTH-002`, `AUTH-003`, `AUTH-004`, `AUTH-005` | Detect brute-force, spray, & success-after-failures |
| 4 | **Sysmon Process & LOLBin Drops** | `sysmon` | `WIN-003`, `WIN-004`, `FILE-001`, `FILE-002` | Inspect parent-child execution (`WINWORD.EXE -> cmd.exe`) & `certutil` |
| 5 | **Suspicious & Encoded PowerShell** | `sysmon` | `WIN-001`, `WIN-002` | Decode/review obfuscated PowerShell command lines |
| 6 | **Linux SSH Brute Force & Login** | `linux_auth` | `AUTH-001`, `AUTH-003` | Triage cross-platform SSH authentication abuse |
| 7 | **Firewall Drops & Threat IP** | `firewall` | `NET-003`, `NET-005`, `NET-006` | Correlate blocked perimeter connections & threat IPs |
| 8 | **Port Scan Activity** | `firewall` | `NET-001`, `NET-005` | Detect multi-port reconnaissance sweeps |
| 9 | **Apache Enumeration & Traversal** | `apache_access` | `WEB-003`, `WEB-004`, `WEB-006` | Spot directory scanning & path traversal probes |
| 10 | **SQL Injection Indicators** | `apache_access` | `WEB-001`, `WEB-004` | Inspect HTTP query payload injection signatures |
| 11 | **Cross-Site Scripting (XSS)** | `nginx_access` | `WEB-002` | Identify reflected/script payload indicators in web logs |

---

## Standard 6-Step L1 Analyst Demonstration Flow

1. **SOC Dashboard Overview**: Review the 10 database-backed KPIs and 8 Recharts telemetry panels.
2. **Benign Baseline Verification**: Ingest normal Windows authentication logs (`0` alerts) and inspect raw vs. normalized JSON in **Event Explorer**.
3. **Multi-Stage Attack Ingestion**: Ingest brute-force/password-spray and Sysmon LOLBin datasets and observe immediate automated rule matches.
4. **Risk-Based Alert Prioritization**: Open **Alerts**, inspect `dedup_key` grouping, and review the 6-factor `0–100` **Explainable Risk Assessment**.
5. **8-Step L1 Investigation**: Open the **L1 Investigation Workspace**, correlate raw vs. normalized command lines and MITRE ATT&CK guidance, complete the 8-step checklist, and escalate to an incident.
6. **10-Stage Incident & PDF Reporting**: Progress the incident through containment/resolution, attach IOCs, verify **MITRE ATT&CK** coverage, and export a **ReportLab PDF** incident report.
