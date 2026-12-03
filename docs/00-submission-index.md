# Assignment 4 — DVWA Submission Index and Final Readiness Review

**Review date:** 3 December 2026  
**Lab target:** http://127.0.0.1:42001 (local Kali Linux VM)

## Executive status

Seven chapter reports and chapter evidence folders are published. Evidence is browsable under `evidence/01-Setup/` through `evidence/07-Blind-SQL-Injection/`; cross-chapter and historical working material is retained under `evidence/00-General-and-Shared/`. The organized ZIP prepared for handoff is **not committed** to this repository. See the [evidence register](08-evidence-register.md). Instructor-specific export requirements, destination and acceptance/grade remain unverified.

## Authoritative chapter documents

| Chapter | Topic | Report | Status / qualification |
|---|---|---|---|
| 1 | Setup | [Setup](01-setup-report.md) | Three dashboard/security screenshots; two additional Nginx configuration captures retained as supporting environment evidence. No installation log or full environment manifest. |
| 2 | Command Injection | [Command Injection](02-command-injection.md) | Execution documented at all four levels. High output screenshot does not show the input; payload is based on user's confirmation. No root access claim. |
| 3 | CSRF | [Reconciled CSRF](03-csrf-reconciled-report.md) | Medium no-Referer request changed password; High anomaly unverified; Impossible tokenless replay captured a 302 redirect. |
| 4 | Reflected XSS | [Reflected XSS](04-reflected-xss.md) | Low execution and Medium mixed-case bypass demonstrated; tested High inputs did not execute; Impossible output encoding observed. |
| 5 | File Inclusion | [File Inclusion](05-file-inclusion.md) | Low and tested Medium LFI demonstrated; tested High traversal rejected; no successful High bypass claim. |
| 6 | SQL Injection | [SQL Injection](06-sql-injection-report.md) | Low/Medium tautology demonstrated; High output does not prove multi-row extraction. Original DOCX retained in evidence collection. |
| 7 | Blind SQL Injection | [Blind SQL Injection](07-blind-sql-injection.md) | Boolean true/false behaviour demonstrated at Low/Medium/High; Impossible controls documented. No automated hash extraction claim. |

## Reviewer sequence

1. Read this index.
2. Read the Setup report.
3. Read Chapters 2–7.
4. Open the corresponding numbered evidence folder and use the [manifest](../evidence/MANIFEST.md) for provenance.

## Reconciliation decisions

An earlier repository, `Akinloye3264/dvwa_walkthrough`, predates this seven-chapter package. Its claims were not copied forward where later retained evidence did not support them. The current reports and evidence folders in this repository are authoritative; older working material retained in `evidence/00-General-and-Shared/` is archival context only.

Claims remain deliberately narrow: no root access; CSRF High anomaly unverified; XSS conclusions limited to tested inputs; no successful File Inclusion High bypass; SQLi High multi-row extraction unproven; Blind SQLi evidence does not establish full credential extraction.

## Final pre-submission checklist

- [x] Seven chapter reports identified and published.
- [x] Chapter evidence folders individually browsable.
- [x] Setup evidence inventory reconciled: three primary screenshots and two supporting Nginx captures.
- [x] Chapter 5–7 findings retain evidence qualifications.
- [x] Historical repository claims kept separate.
- [x] Evidence manifest retained.
- [x] Screenshot references in all seven reports converted to direct repository links and checked against the live GitHub tree; no broken local evidence links remain.
- [ ] Complete seven-chapter export in instructor-required format.
- [ ] Complete a final visual readability pass on every cited screenshot in the instructor-ready export.
- [ ] Confirm instructor naming convention and submission destination.
- [ ] Confirm instructor receipt/acceptance or grade.

**Readiness:** Practical chapter work is documented for the reviewed test sets. GitHub reports and evidence folders are published. The organized ZIP is a separate handoff artifact, not a repository file. Instructor submission and acceptance remain unverified.

Repository publication is not the same as instructor submission or acceptance. Preserve original screenshots, duplicate-source files and historical notes.
