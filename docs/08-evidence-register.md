# Assignment 4 — DVWA Evidence Register

**Prepared:** 3 December 2026  
**Repository:** https://github.com/IamPeniel-star/dvwa-walkthrough

This register describes the live GitHub evidence folders. It is a navigation and filename-integrity check, not a replacement for the chapter reports or a fresh visual review of every screenshot.

## Live repository inventory

| Folder | Files | Images | Supporting docs |
|---|---:|---:|---:|
| 00-General-and-Shared | 49 | 36 | 13 |
| 01-Setup | 5 | 5 | 0 |
| 02-Command-Injection | 34 | 32 | 2 |
| 03-CSRF | 54 | 51 | 3 |
| 04-Reflected-XSS | 26 | 26 | 0 |
| 05-File-Inclusion | 27 | 27 | 0 |
| 06-SQL-Injection | 15 | 15 | 0 |
| 07-Blind-SQL-Injection | 41 | 36 | 5 |
| **Total in chapter/shared folders** | **251** | **202** | **49** |

The two additional files at the evidence root are `evidence/README.md` and `evidence/MANIFEST.md`. The seven final reports are stored under `docs/`.

## Report-to-evidence filename cross-check

| Chapter | Report | Image references found | Qualification |
|---|---|---:|---|
| 1 — Setup | [Setup](01-setup-report.md) | 3/3 primary screenshots | Two additional Nginx configuration captures are retained as supporting environment evidence. |
| 2 — Command Injection | [Command Injection](02-command-injection.md) | 21/21 | High `_dvwa` output screenshot does not show the submitted input; payload is based on user's confirmation. |
| 3 — CSRF | [CSRF](03-csrf-reconciled-report.md) | 13/13 | High anomaly unverified; 302 alone does not prove internal cause. |
| 4 — Reflected XSS | [XSS](04-reflected-xss.md) | 25/25 | Conclusions limited to tested inputs. |
| 5 — File Inclusion | [File Inclusion](05-file-inclusion.md) | 21/21 | No successful High bypass claimed. |
| 6 — SQL Injection | [SQL Injection](06-sql-injection-report.md) | 31/31 after contextual checks | High output does not prove multi-row extraction. |
| 7 — Blind SQL Injection | [Blind SQLi](07-blind-sql-injection.md) | 37/37 evidence-ID images | M10/M11 are the Medium true/false pair; I06/I07 are inconclusive CSRF-failure captures. |

Counts reflect prior filename-reference checks; the live folder inventory was re-counted from GitHub on 3 December 2026. A filename match does not prove screenshot readability or validate every visual interpretation.

## Archive provenance

- Original flat archive: 252 materialized files plus root manifest (253 ZIP entries).
- Chapter-organized archive: same 252 original files plus README and MANIFEST (254 ZIP entries).
- The organized ZIP passed a local ZIP integrity test; all 252 source files were hash-compared against the original archive.
- The organized ZIP is a separate handoff artifact and is **not committed to this GitHub repository**.
- Live GitHub chapter folders are the browsable evidence copy. `evidence/MANIFEST.md` maps organized paths to original archive paths and records sizes and SHA-256.
- Original flat archive SHA-256: `f7b4c8df0dc3fcf89e0e434dc297f5149c71824bffa1e1928643437aec638905`.
- Organized ZIP SHA-256: `e1b2bddd2bee9f3de99ce3c5202cfc0d992c1b76b0e8087d8a271ef2e8b61370`. This ZIP has not been uploaded to GitHub.

## Submission status

Seven reports and chapter evidence folders are published; the manifest is present. Instructor-required format, naming convention, destination, receipt, acceptance and grade remain unverified. GitHub publication is not instructor submission.
