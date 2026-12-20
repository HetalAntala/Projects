# APIShield Pro — Detailed Features & Capabilities

## 1. Authentication, RBAC & Workbench Governance
- **4-Role Access Control**: `ADMIN`, `API_TESTER`, `REVIEWER`, and `VIEWER` enforced server-side on every REST endpoint.
- **Database-Driven Dashboard**: Live SQLite KPIs (projects, endpoints, completed tests, critical/high/medium/low findings, false positives, pending validation, generated reports) paired with interactive Recharts breakdowns and project/date/search filters.
- **Immutable Audit Logs**: Every login, failed brute-force lockout, scope check, test execution, finding confirmation, retest verification, and report generation records an `AuditLog` event exportable in redacted CSV or JSON.

## 2. Project & Scope Governance
- **10-Tab Project Workspace**: Overview, Scope, API Specifications, Endpoints, Authentication, Test Runs, Findings, Evidence, Reports, and Activity.
- **Interactive Scope Validator**: Dry-run `POST /api/scope/validate` previews DNS resolution, IP checks, exclusion matches, and pass/block reasons before sending traffic.

## 3. Specification Import & Endpoint Discovery
- **OpenAPI 3.0/3.1 (JSON/YAML) & Swagger 2.0**: Safe `yaml.safe_load`, local `$ref` cycle expansion, schema & security extraction, and original file preservation.
- **Postman Collection v2.x**: Folder hierarchy tags, variable substitution, and automatic stripping/warning of embedded `prerequest`/`test` scripts (zero arbitrary script execution).
- **Priority Triage Classifier**: Categorizes endpoints (`administrative`, `file_upload`, `user_specific`, `sensitive_data`, `authenticated`, `public`) solely as testing priority hints.

## 4. 3-Pane HTTP Request Builder & Response Analyzer
- Supports `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, and `OPTIONS` with JSON, Form URL-encoded, Multipart, and Raw payloads.
- Safe `shlex`-based cURL command importer, request saving/duplication, historical replay inside active scope, response size limits, stack-trace/secret observations, and side-by-side baseline response comparison.

## 5. Authentication & Multi-Identity BOLA / BFLA Testing
- **Auth Scenarios**: `valid_baseline`, `missing_auth`, `invalid_token`, `expired_token`, `malformed_token`, `missing_api_key`, `invalid_api_key`, and `token_reuse`.
- **Differential Authorization Matrix**: Configure `User A`, `User B`, `Administrator`, and `Read-Only` test identities; verify BOLA/IDOR and BFLA using ownership markers and baseline response diffs instead of naive status-code comparisons, with a non-destructive safeguard for mutating HTTP methods.

## 6. Injection Probing, JWT, CORS, Security Headers, Rate-Limit & Fuzzing
- **12 Non-Destructive Input Categories**: `sqli_indicator`, `nosqli_indicator`, `cmdi_indicator`, `path_traversal`, `xss_indicator`, `ssti_indicator`, `xxe_config`, `unsafe_upload`, `mass_assignment`, `parameter_pollution`, `unexpected_type`, and `long_input`. Error messages remain unconfirmed `observation`s pending manual review.
- **JWT Analyzer**: Separates passive `token_observation` and `configuration_warning` from actively verified `verified_issue` (`alg=none` or invalid signature acceptance).
- **CORS & Security Headers**: Checks credentialed arbitrary origin reflection and preflight posture plus 7 key HTTP security headers without over-classifying informational gaps.
- **Rate-Limit & Bounded Fuzzing**: Explicit `confirm_active_test` gates, `429` + `Retry-After` detection, capped request budgets, cooperative stop control, status grouping, and CSV/JSON export.

## 7. Evidence Vault, Findings, Reporting & Retesting
- **SHA-256 Evidence Management**: Masks sensitive headers/cookies/tokens prior to SHA-256 hashing and supports on-demand integrity verification (`EVD-xxx`).
- **OWASP API Top 10 & CVSS v3.1**: Configurable 2023/2019 catalogs, CVSS v3.1 base calculator, and strict triage lifecycle (`Unvalidated` -> `Needs Review` -> `Confirmed` / `False Positive`).
- **Retesting & 18-Section Reports**: Preserves original snapshots, captures fresh retest evidence, prevents automatic `Fixed` closures on HTTP `200`, and generates redacted **PDF**, **DOCX**, **CSV**, and **JSON** deliverables.
