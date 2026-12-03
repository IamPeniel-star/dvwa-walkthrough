# Assignment 4 — DVWA Submission Index and Final Readiness Review

**Review date:** 3 December 2026  
**Lab target:** `http://127.0.0.1:42001` (local Kali Linux VM)  
**Repository:** https://github.com/IamPeniel-star/dvwa-walkthrough

## Executive status

Seven chapter reports and chapter evidence folders are published. The live evidence tree contains 254 chapter/shared files: 227 images and 27 supporting documents. All 163 local evidence/document links in the seven reports resolve against the complete GitHub tree. Visual triage and technical qualifications are documented in the [evidence register](08-evidence-register.md).

The chapter-organized ZIP is a separate handoff/archive artifact and is **not** committed to this repository. It contains the preserved original image set, including one uncited legacy CSRF capture removed from the current branch for URL credential hygiene. Instructor-specific export requirements, destination, receipt, acceptance and grade remain unverified.

## Authoritative chapter documents

| Chapter | Topic | Report | Status / qualification |
|---|---|---|---|
| 1 | Setup | [Setup](01-setup-report.md) | Three primary dashboard/security screenshots and two supporting Nginx configuration captures. No installation log or full environment manifest. |
| 2 | Command Injection | [Command Injection](02-command-injection.md) | Execution documented at Low, Medium and High; tested injection rejected at Impossible. High output screenshot does not show the input; payload is based on user's confirmation. No root access claim. |
| 3 | CSRF | [Reconciled CSRF](03-csrf-reconciled-report.md) | Medium no-Referer request changed password; High anomaly unverified; Impossible tokenless replay captured a 302 redirect. |
| 4 | Reflected XSS | [Reflected XSS](04-reflected-xss.md) | Low execution and Medium mixed-case bypass demonstrated; tested High inputs did not execute; Impossible output encoding observed. |
| 5 | File Inclusion | [File Inclusion](05-file-inclusion.md) | Low and tested Medium LFI demonstrated; tested High traversal rejected; no successful High bypass claim. |
| 6 | SQL Injection | [SQL Injection](06-sql-injection-report.md) | Low quoted tautology and Medium unquoted numeric tautology returned multiple records; High output does not prove multi-row extraction. |
| 7 | Blind SQL Injection | [Blind SQL Injection](07-blind-sql-injection.md) | Boolean true/false behaviour demonstrated at Low/Medium/High; Impossible controls documented. No automated hash extraction claim. |

## Reviewer sequence

1. Read this index.
2. Read the Setup report.
3. Read Chapters 2–7.
4. Open the corresponding evidence folder and use the [manifest](../evidence/MANIFEST.md) for archive provenance.
5. Consult the [evidence register](08-evidence-register.md) for the current file inventory, link audit, visual review notes and interpretation safeguards.

## Reconciliation decisions

An earlier repository, `Akinloye3264/dvwa_walkthrough`, predates this seven-chapter package. Its claims were not copied forward where later retained evidence did not support them. The current reports and evidence folders in this repository are authoritative; older working material retained in `evidence/00-General-and-Shared/` is archival context only.

Claims remain deliberately narrow: no root access; CSRF High anomaly unverified; XSS conclusions limited to tested inputs; no successful File Inclusion High bypass; SQLi High multi-row extraction unproven; Blind SQLi evidence does not establish full credential extraction.

## Final pre-submission checklist

- [x] Seven chapter reports identified and published.
- [x] Chapter evidence folders individually browsable.
- [x] Live inventory recounted from the complete GitHub tree: 254 chapter/shared files, comprising 227 images and 27 supporting documents.
- [x] All 163 local Markdown links in the seven reports resolved against the live repository tree; zero broken local links.
- [x] Visual triage performed across all 228 images in the preserved archive; decisive evidence spot-checked at full resolution. Limitations are documented in the evidence register.
- [x] Chapter 6 report formatting cleaned and Low/Medium payload descriptions aligned to what the screenshots actually show.
- [x] Uncited legacy CSRF capture with a test-password-like URL value removed from the current branch; original retained in the local archive.
- [x] Technical qualifications and inconclusive tests preserved.
- [x] Historical repository claims kept separate; original evidence archive preserved.
- [ ] Confirm instructor naming convention and submission destination.
- [ ] Confirm instructor receipt/acceptance or grade.

**Readiness:** The practical chapter work is documented for the reviewed test sets. Repository structure, evidence inventory, report links and visual triage have been checked. The repository is the previously used submission format in the assignment workflow; the remaining external checks are confirmation that the posted repository link is the correct current one and that the instructor has received/accepted it. The organized ZIP remains a separate preserved archive, not a substitute for the current GitHub repository.

Repository publication is not the same as instructor submission or acceptance. Preserve original screenshots, duplicate-source files and historical notes.
