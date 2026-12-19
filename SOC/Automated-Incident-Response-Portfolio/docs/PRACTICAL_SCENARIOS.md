# Practical SOAR Scenarios & Playbook Walkthroughs

> **Synthetic Data Notice:** All IP addresses (`198.51.100.x`, `203.0.113.x`), domains (`*.example.net`), hashes, and alert payloads in these scenarios are 100% synthetic RFC5737/RFC2606 demonstration fixtures labeled `OFFLINE_DEMO_SYNTHETIC`.

---

## Scenario 1: Brute-Force Authentication Burst (`brute_force`)
- **Sample Input:** `brute_force_alert.json` & `windows_security_4625_sample.xml` (`203.0.113.55` targeting `admin_lab`, 14 failed attempts followed by success).
- **IOC Extraction:** `203.0.113.55` (`ipv4`, external) and `10.10.1.20` (`ipv4`, `is_private_ip=True`).
- **TI & Risk Assessment:** Offline Demo flags `203.0.113.55` as `Suspicious` (65%); post-failure login success + high event volume elevates incident risk to **High/Critical**.
- **Containment & Approval:** Dry-Run `block_ip` simulated by default; escalated to **Approval Center** for human review; `account_containment` recommendation gated to **Administrator** approval.

## Scenario 2: Suspicious External C2 IP (`ip_investigation`)
- **Sample Input:** `suspicious_ip_alert.json` & `port_scanning_alert.json` (`203.0.113.45`, `198.51.100.12`).
- **Workflow:** Validates external vs internal scope, correlates firewall alerts, enriches via VT/AbuseIPDB or Offline Demo, preserves `ip_reputation` evidence, and recommends Dry-Run firewall blocking (while blocking any attempt to target private/localhost IPs).

## Scenario 3: Suspicious File & Hash Investigation (`file_investigation`)
- **Sample Input:** `malicious_file_hash_alert.json` (synthetic SHA-256 `aaaa...aaaa`) or local test `.ps1` file.
- **Workflow:** Computes SHA-256/SHA-1/MD5 locally via `hashlib`, executes local YARA/heuristic string scan (`-EncodedCommand`), checks hash-only reputation (never uploading raw files), preserves pre-quarantine evidence, isolates into `data/quarantine/` upon approval, and verifies SHA-256 restoration on **Rollback**.

## Scenario 4: Encoded PowerShell & Process Lineage (`process_investigation`)
- **Sample Input:** `suspicious_process_alert.json`, `suspicious_powershell_alert.json`, plus live Windows `psutil` telemetry.
- **Workflow:** Collects PID, PPID, executable path, start time, CPU, RAM, and command line; flags `C:\Users\Public\` or `-EncodedCommand` indicators; enforces critical Windows process protection (`lsass.exe`, `svchost.exe`, `csrss.exe`).

## Scenario 5: Suspicious Web Staging URL & Domain (`url_investigation`)
- **Sample Input:** `suspicious_domain_alert.json` & `suspicious_web_request_alert.json` (`https://demo-c2.example.net/stage`).
- **Workflow:** Validates syntax + SSRF safety, queries VT / optional URLhaus (or Offline Demo), correlates proxy/DNS alerts, scores risk, and generates a 12-section ReportLab **Incident Investigation Report (PDF)**.
