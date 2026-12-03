# Assignment 4 — DVWA Submission Index and Final Readiness Review

**Review date:** 3 December 2026  
**Lab target:** http://127.0.0.1:42001 (local Kali Linux VM)  
**Scope:** Organize the seven DVWA chapters, identify the authoritative report for each, and distinguish practical completion from repository publication and external submission verification.

## Executive status

The seven chapter workstreams are documented in the Library and published in this repository. The full retained evidence collection has also been uploaded as a ZIP archive under evidence/. The archive upload is verified. A chapter-by-chapter filename cross-check is now published in [the evidence register](08-evidence-register.md). Screenshots remain bundled in the ZIP rather than individually browsable chapter folders. Instructor-specific export requirements, final destination, and acceptance/grade remain unverified.

## Authoritative chapter documents

| Chapter | Topic | GitHub report | Current status and qualification |
|---|---|---|---|
| 1 | Setup | [Setup report](01-setup-report.md) | Documented from three retained screenshots; no installation log or full environment manifest was found. |
| 2 | Command Injection | [Command Injection report](02-command-injection.md) | Practical work documented at all four levels. High-level _dvwa output screenshot does not show the input; exact input is recorded from the user's confirmation. No root access is claimed. |
| 3 | CSRF | [Reconciled CSRF report](03-csrf-reconciled-report.md) | Medium no-Referer request changed the password and credential check verified it; High earlier anomaly remains unverified; Impossible tokenless replay captured a 302 redirect. |
| 4 | Reflected XSS | [Reflected XSS report](04-reflected-xss.md) | Low execution and Medium mixed-case filter bypass demonstrated; tested High inputs did not execute; Impossible output encoding observed. Conclusions are limited to tested inputs. |
| 5 | File Inclusion | [File Inclusion report](05-file-inclusion.md) | Low and tested Medium LFI demonstrated; tested High traversal request rejected; Impossible allowlist accepted permitted pages and rejected tested unlisted/traversal values. No successful High bypass is claimed. |
| 6 | SQL Injection | [SQL Injection report](06-sql-injection-report.md) | Markdown report is published here; the original DOCX is retained in the evidence archive. Low/Medium tautology results demonstrated; High output does not prove multi-row extraction. |
| 7 | Blind SQL Injection | [Blind SQL Injection report](07-blind-sql-injection.md) | Low, Medium and High Boolean true/false behaviour demonstrated; Impossible numeric validation and defensive source controls documented. No automated password-hash extraction is claimed. |

## Evidence cross-check

A filename-level chapter cross-check and archive-layout clarification are available in [08-evidence-register.md](08-evidence-register.md). The register records exact-filename exceptions and the limits of the automated check; it is a navigation aid, not a visual re-review of every screenshot.

## Required reading order for the reviewer

1. This index.
2. The Setup report.
3. Chapters 2–7 using the linked GitHub reports above.
4. The corresponding evidence in [the complete evidence archive](../evidence/dvwa-assignment-4-full-evidence.zip), using the archive manifest and filenames cited in each report.

The ZIP contains the 252 files materialized from the Library package. Its current layout is flat under the archive's evidence/ directory; it does not reproduce the original Library chapter-folder hierarchy. See [Evidence package notes](../evidence/README.md). Filenames were made unique during packaging, and the manifest records the resulting archive paths, sizes, and SHA-256 hashes.

## Important reconciliation decisions

### Older GitHub repository versus current seven-chapter package

The public repository Akinloye3264/dvwa_walkthrough was linked in Slack on 11 September 2026. Its earlier chapter structure and claims predate this reconciled seven-chapter package. The current package additionally documents Setup and Reflected XSS. Earlier CSRF, File Inclusion, and SQL Injection claims were not copied forward where later evidence did not support them.

### Claims deliberately kept narrow

- Command Injection: no root access claim; blank input fields in some screenshots are acknowledged.
- CSRF: earlier anomalous High observation remains unverified; HTTP 302 alone is not treated as proof of the internal redirect cause.
- Reflected XSS: High/Impossible findings are limited to the recorded payloads and source captures.
- File Inclusion: no successful High bypass claim.
- SQL Injection: High-level captured output does not prove multi-row extraction.
- Blind SQL Injection: paired true/false responses demonstrate Boolean behaviour; they do not alone establish full credential extraction.
- Setup: screenshots support the local dashboard/security configuration only; no unsupported installation details are invented.

## Final pre-submission checklist

- [x] Seven chapter workstreams identified.
- [x] Primary report identified for each chapter.
- [x] Setup screenshots retained and a dedicated Setup report published.
- [x] Chapter 5 High-level evidence references reconciled to the retained source and rejection captures.
- [x] Chapter 6 SQL Injection evidence location reconciled; Markdown report published and original DOCX retained in the archive.
- [x] Chapter 7 Low, Medium, High and Impossible findings consolidated with evidence qualifications.
- [x] Conflicting older GitHub claims identified and kept separate from the reconciled findings.
- [x] Seven chapter reports and submission index published to IamPeniel-star/dvwa-walkthrough.
- [x] Complete 252-file evidence archive uploaded to evidence/dvwa-assignment-4-full-evidence.zip.
- [x] Archive manifest included with file sizes and SHA-256 hashes.
- [ ] Expand evidence into individually browsable chapter folders, if useful or required by the instructor; preserve the ZIP as the complete archive.
- [x] Create a supplementary submission cover and evidence-register PDF locally; it does not replace the seven chapter reports.
- [ ] Assemble a complete seven-chapter export in the instructor-required format.
- [x] Cross-check the published chapter report's screenshot/evidence filenames against the retained ZIP; the current Command Injection report's 21 image references match archive members. Chapter-level counts and qualifications are recorded in the evidence register.
- [ ] Visually inspect every cited screenshot in the final instructor-format export.
- [ ] Confirm the instructor's required naming convention and final submission destination.
- [x] Updated repository link posted in the assignment Slack channel: [Slack update](https://mensecconsulting.slack.com/archives/C0BM1E2MGJ1/p1796294699115429).
- [ ] Confirm instructor receipt/acceptance or grade; no acceptance is evidenced here.

## Final readiness decision

**Practical chapter work:** documented as complete for the reviewed test sets.  
**Library documentation:** seven-chapter package prepared and reconciled.  
**GitHub reports:** published.  
**Evidence archive:** uploaded and presence/size verified; individual screenshot browsing is not yet implemented.  
**External submission:** instructor format, destination, receipt, and grade remain unverified.

Repository publication and evidence upload must not be described as instructor submission or acceptance.

## Repository and Slack references

- Current repository: https://github.com/IamPeniel-star/dvwa-walkthrough
- Earlier repository: https://github.com/Akinloye3264/dvwa_walkthrough
- Earlier Slack post: https://mensecconsulting.slack.com/archives/C0BM1E2MGJ1/p1789136015105319
- Updated Slack post: https://mensecconsulting.slack.com/archives/C0BM1E2MGJ1/p1796294699115429

Preserve all original screenshots, duplicate-source files, and earlier reports. Do not delete evidence during any later restructuring.
