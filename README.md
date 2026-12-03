# DVWA Security Assessment & Walkthrough

Evidence-led walkthrough of DVWA setup and six vulnerability classes across Low, Medium, High and Impossible security levels.

> **Scope:** All practical testing documented here was performed against the local DVWA instance at http://127.0.0.1:42001 in a Kali Linux VM. This is an educational lab report, not guidance to test unauthorized systems.

## Chapters and evidence

| Chapter | Topic | Report | Evidence folder |
|---|---|---|---|
| 01 | Setup | [Setup report](docs/01-setup-report.md) | [01-Setup](evidence/01-Setup/) |
| 02 | Command Injection | [Report](docs/02-command-injection.md) | [02-Command-Injection](evidence/02-Command-Injection/) |
| 03 | CSRF | [Reconciled report](docs/03-csrf-reconciled-report.md) | [03-CSRF](evidence/03-CSRF/) |
| 04 | Reflected XSS | [Report](docs/04-reflected-xss.md) | [04-Reflected-XSS](evidence/04-Reflected-XSS/) |
| 05 | File Inclusion | [Report](docs/05-file-inclusion.md) | [05-File-Inclusion](evidence/05-File-Inclusion/) |
| 06 | SQL Injection | [Report](docs/06-sql-injection-report.md) | [06-SQL-Injection](evidence/06-SQL-Injection/) |
| 07 | Blind SQL Injection | [Report](docs/07-blind-sql-injection.md) | [07-Blind-SQL-Injection](evidence/07-Blind-SQL-Injection/) |

See the [submission index](docs/00-submission-index.md) and [evidence register](docs/08-evidence-register.md) for authoritative report order, inventory and limitations.

## Assessment approach

Reports distinguish observed behaviour from source-code interpretation and disclose evidence limitations. A blank response, HTTP status code, or source-code weakness is not automatically treated as proof of successful exploitation.

## Evidence organization

Screenshots and supporting material are committed as browsable chapter folders under [evidence/](evidence/). Cross-chapter and historical working material is retained in [00-General-and-Shared](evidence/00-General-and-Shared/). The [evidence manifest](evidence/MANIFEST.md) maps organized paths to original archive paths and records sizes and SHA-256 hashes.

A chapter-organized ZIP was prepared separately for handoff, but it is **not committed to this repository**. Use the chapter folders for the live GitHub evidence.

## Responsible use

Use DVWA only in an isolated lab or another environment for which you have explicit authorization.

Repository publication does not imply instructor acceptance or grading. Reports reflect the reviewed evidence as of 3 December 2026.
