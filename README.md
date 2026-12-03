# DVWA Security Assessment

A controlled, evidence-led assessment of Damn Vulnerable Web Application (DVWA) in an isolated Kali Linux lab. The project documents the setup process and tests six web vulnerability classes across DVWA's Low, Medium, High and Impossible security levels.

> **Authorization boundary:** Testing was performed against the local lab instance at `http://127.0.0.1:42001`. Do not apply these procedures to systems without explicit authorization.

## Project scope

| Chapter | Assessment area | Technical report |
|---|---|---|
| 01 | Lab setup and security configuration | [Setup](docs/01-setup-report.md) |
| 02 | OS command injection | [Command Injection](docs/02-command-injection.md) |
| 03 | Cross-site request forgery | [CSRF](docs/03-csrf-reconciled-report.md) |
| 04 | Reflected cross-site scripting | [Reflected XSS](docs/04-reflected-xss.md) |
| 05 | Local file inclusion | [File Inclusion](docs/05-file-inclusion.md) |
| 06 | SQL injection | [SQL Injection](docs/06-sql-injection-report.md) |
| 07 | Blind SQL injection | [Blind SQL Injection](docs/07-blind-sql-injection.md) |

The [project status and next steps](docs/00-submission-index.md) describe what is established, what remains technically unresolved, and the recommended order of work.

## Assessment method

Each chapter records the tested security level, request or input used where supported by the evidence, observed application behaviour, and relevant source-code observations. Conclusions are deliberately limited to the tests actually performed.

A response code, blank page, rejected payload, or vulnerable-looking source statement is not sufficient by itself to establish exploitability. The reports distinguish observed results from interpretation and identify inconclusive tests.

## Repository structure

- `docs/` — chapter reports, project status and next steps.
- `evidence/` — screenshots and supporting material organized by assessment chapter.
- [Evidence guide](evidence/README.md) — how to navigate and interpret the supporting material.

## Current project position

The seven chapter reports are published. The next phase is to close the specific validation gaps identified in the reports, confirm the assignment's required handoff format, and complete the final submission and review process. See the [next-steps plan](docs/00-submission-index.md).

## Responsible use

DVWA is intentionally vulnerable training software. Keep it isolated from public networks and use it only for authorized security education.
