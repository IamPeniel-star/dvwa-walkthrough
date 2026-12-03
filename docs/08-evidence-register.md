# Assignment 4 — DVWA Evidence Register

**Prepared:** 3 December 2026  
**Repository:** https://github.com/IamPeniel-star/dvwa-walkthrough  
**Archive:** [Full evidence ZIP](../evidence/dvwa-assignment-4-full-evidence.zip)

This is a navigation and filename-integrity check, not a replacement for the seven chapter reports or a fresh visual review of every screenshot.

## Chapter evidence cross-check

| Chapter | Report | Referenced image files found in archive | Exceptions / qualification |
|---|---|---:|---|
| 1 — Setup | [Setup](01-setup-report.md) | 3/3 | Setup captures do not include an installation log or full environment manifest. |
| 2 — Command Injection | [Command Injection](02-command-injection.md) | 21/21 filename references in the current repository report | The older archived draft has a different filename reference; the current published report's 21 image references all match archive members. The screenshot showing `_dvwa` does not display the input; the payload is recorded from the user's confirmation. |
| 3 — CSRF | [Reconciled CSRF](03-csrf-reconciled-report.md) | 13/13 | High anomaly remains unverified; HTTP 302 alone is not proof of the internal cause. |
| 4 — Reflected XSS | [Reflected XSS](04-reflected-xss.md) | 25/25 | Conclusions are limited to tested inputs. |
| 5 — File Inclusion | [File Inclusion](05-file-inclusion.md) | 21/21 | No successful High bypass is claimed. |
| 6 — SQL Injection | [SQL Injection](06-sql-injection-report.md) | 31/31 after checking contextual references against the archive | High output does not prove multi-row extraction. |
| 7 — Blind SQL Injection | [Blind SQL Injection](07-blind-sql-injection.md) | 37/37 evidence-ID images | M05/M06 are baseline context, not the true/false injection pair; use M10/M11. I06/I07 are inconclusive CSRF-failure captures. |

## Archive facts

- 253 ZIP entries total: 252 materialized files plus root MANIFEST.md.
- 228 images and 24 supporting documents.
- Size: 37,083,249 bytes.
- SHA-256: `f7b4c8df0dc3fcf89e0e434dc297f5149c71824bffa1e1928643437aec638905`.
- Local ZIP integrity test passed.
- The archive stores the materialized files flat under evidence/; it does not recreate the Library chapter-folder hierarchy.
- **Manifest clarification:** the root manifest's introductory sentence says duplicate filenames are preserved in separate paths. The actual archive is flat and uses unique filenames (including suffixes where needed). Treat the manifest's per-file paths, sizes and hashes as the inventory; do not rely on that introductory sentence as a description of the folder layout.
- GitHub presence and committed size were previously checked. A fresh remote download and hash comparison have not been performed in this review.

## Submission status

- Seven chapter reports are published in the repository.
- The full evidence archive is committed and passed a local ZIP integrity check.
- The cover/evidence-register PDF generated for this handoff is supplementary; it does not combine or replace all seven chapter reports.
- Instructor-required final format, naming convention and destination are unknown/unverified.
- Instructor receipt, acceptance and grade are not evidenced. GitHub publication is not the same as instructor submission.

## Reviewer sequence

1. Read [the submission index](00-submission-index.md).
2. Read Chapters 1–7 in order.
3. Use the archive and the chapter reports' filenames/evidence IDs together with this register.
4. Confirm the instructor's required format and destination before representing the work as formally submitted.
