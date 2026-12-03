# Assignment 4 — DVWA Submission Index and Final Readiness Review

**Review date:** 3 December 2026  
**Lab target:** `http://127.0.0.1:42001` (local Kali Linux VM)  
**Scope:** Organize the seven DVWA chapters, identify the authoritative report for each, and distinguish practical completion from repository/submission verification.

## Executive status

The seven chapter workstreams are accounted for in the Library. Practical testing and evidence are documented across the six vulnerability chapters; Setup has three retained screenshots and now has a dedicated report. This is a prepared submission package, but it is **not yet verified as uploaded to the final GitHub repository or accepted/graded by the instructor**.

## Authoritative chapter documents

| Chapter | Topic | Primary report / evidence location | Current status and qualification |
|---|---|---|---|
| 1 | Setup | `01-Setup/01-setup-report.md` and three setup screenshots | Documented from saved screenshots; no installation log or full environment manifest was found. |
| 2 | Command Injection | `02-Command-Injection/02-command-injection-final.md` | Practical work documented at all four levels. High-level `_dvwa` output screenshot does not show the input; exact input is recorded from the user's confirmation. No root access is claimed. |
| 3 | CSRF | `03-CSRF/03-csrf-reconciled-report.md` plus Medium/High addenda; supporting captures in `02-CSRF/` and `03-CSRF/` | Reconciled report is authoritative. Medium no-Referer request changed password and credential check verified it; High earlier anomaly remains unverified; Impossible tokenless replay captured a 302 redirect. |
| 4 | Reflected XSS | `04-Reflected-XSS/04-reflected-xss-final.md` | Low execution and Medium mixed-case filter bypass demonstrated; tested High inputs did not execute; Impossible output encoding observed. Conclusions limited to tested inputs. |
| 5 | File Inclusion | `05-File-Inclusion/05-file-inclusion-final.md` plus `09-review-closure-addendum.md` | Low and tested Medium LFI demonstrated; tested High traversal request rejected; Impossible allowlist accepted permitted pages and rejected tested unlisted/traversal values. No successful High bypass is claimed. |
| 6 | SQL Injection | `06-SQL-Injection/Chapter_6_SQL_Injection_Report.docx` | Practical work documented. Low/Medium tautology results demonstrated; High source is injection-prone but captured output does not prove multi-row extraction; Impossible conclusions limited to tested input/source evidence. |
| 7 | Blind SQL Injection | `07-Blind-SQL-Injection/06-Report/Chapter_7_Blind_SQL_Injection_Consolidated_Report.md` | Low, Medium and High Boolean true/false behaviour demonstrated; Impossible numeric validation and defensive source controls documented. Do not overstate the evidence as automated password-hash extraction. |

## Required reading order for the reviewer

1. This index.
2. `01-Setup/01-setup-report.md`.
3. Chapters 2–7 using the primary reports in the table above.
4. `09-review-closure-addendum.md` for later evidence corrections and cross-chapter review notes.
5. The corresponding chapter evidence folders. Use only the evidence references cited in each report; duplicates and older captures are retained, not silently deleted.

## Important reconciliation decisions

### Older GitHub repository versus current seven-chapter package

The public repository `Akinloye3264/dvwa_walkthrough` was linked in Slack on 11 September 2026. The inspected repository has five chapter directories: Command Injection, CSRF, File Inclusion, SQL Injection, and Blind SQL Injection. Its README/claims predate the current seven-chapter Library package and its chapter order differs.

The current Library package additionally documents Setup and Reflected XSS. The older repository's CSRF, File Inclusion, and SQL Injection claims also conflict with later reconciled evidence in places. Therefore, do not submit the old repository unchanged and do not copy its stronger claims into the new reports without matching evidence.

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
- [x] Primary report identified for each vulnerability chapter.
- [x] Setup screenshots retained and a dedicated setup report added.
- [x] Chapter 5 High-level evidence gap supplemented by source and rejection captures.
- [x] Chapter 6 SQL Injection evidence location reconciled in the review addendum.
- [x] Chapter 7 Low and Medium evidence reviews completed; High and Impossible included in consolidated report.
- [x] Conflicting older GitHub claims identified and flagged for reconciliation.
- [ ] Export/assemble a clean seven-chapter submission bundle (PDF or instructor-required format).
- [ ] Verify every screenshot referenced by each report is present and readable in the exported bundle.
- [ ] Confirm instructor's required format, naming convention, and final submission destination.
- [x] Publish the seven chapter reports and submission index to the intended GitHub repository (`IamPeniel-star/dvwa-walkthrough`).
- [ ] Upload the retained screenshot evidence into the repository's `evidence/` folders; screenshots are not included in this initial publication.
- [ ] Post the updated repository link in the assignment Slack channel and retain the post permalink.
- [ ] Confirm instructor receipt/acceptance or grade; no acceptance is evidenced here.

## Final readiness decision

**Practical chapter work: documented as complete for the reviewed test sets.**  
**Library documentation: seven-chapter index and Setup report prepared.**  
**GitHub documentation publication: complete.** The seven chapter reports and index are committed to the new repository. Screenshot evidence upload, any instructor-required export, the updated Slack post, and instructor acceptance/grade remain unverified or pending.

## Repository and Slack references

- Existing repository: `https://github.com/Akinloye3264/dvwa_walkthrough`
- Existing Slack post: `https://mensecconsulting.slack.com/archives/C0BM1E2MGJ1/p1789136015105319`

This index supplements the original chapter reports. Preserve all original screenshots, duplicate files, and earlier reports; do not delete evidence during packaging.