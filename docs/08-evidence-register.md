# Assignment 4 — DVWA Evidence Register

**Prepared:** 3 December 2026  
**Repository:** https://github.com/IamPeniel-star/dvwa-walkthrough  
**Branch:** `main`  
**Audited commit:** `0def355cca5c4f12746401eeac15b04f04c37a9d`

This register describes the live GitHub evidence folders at the audited commit. Counts below were recomputed from the complete recursive Git tree, not copied from the previous register.

## 1. Live repository inventory

| Folder | Files | Images | Supporting docs |
|---|---:|---:|---:|
| 00-General-and-Shared | 48 | 36 | 12 |
| 01-Setup | 5 | 5 | 0 |
| 02-Command-Injection | 37 | 32 | 5 |
| 03-CSRF | 54 | 51 | 3 |
| 04-Reflected-XSS | 28 | 26 | 2 |
| 05-File-Inclusion | 27 | 27 | 0 |
| 06-SQL-Injection | 15 | 15 | 0 |
| 07-Blind-SQL-Injection | 41 | 36 | 5 |
| **Total in chapter/shared folders** | **255** | **228** | **27** |

The evidence root also contains `evidence/README.md` and `evidence/MANIFEST.md`. The seven final chapter reports and this register are stored under `docs/`.

The counts above include duplicate-source copies and supporting notes where present. They are file counts, not counts of unique practical tests.

## 2. Report-to-evidence reference cross-check

All local Markdown links in the seven chapter reports were resolved against the complete live repository tree at the audited commit.

| Chapter | Report | Image links | Supporting-document links | Total local links |
|---|---|---:|---:|---:|
| 1 — Setup | [Setup](01-setup-report.md) | 5 | 0 | 5 |
| 2 — Command Injection | [Command Injection](02-command-injection.md) | 22 | 0 | 22 |
| 3 — CSRF | [CSRF](03-csrf-reconciled-report.md) | 13 | 0 | 13 |
| 4 — Reflected XSS | [XSS](04-reflected-xss.md) | 27 | 0 | 27 |
| 5 — File Inclusion | [File Inclusion](05-file-inclusion.md) | 23 | 1 | 24 |
| 6 — SQL Injection | [SQL Injection](06-sql-injection-report.md) | 32 | 0 | 32 |
| 7 — Blind SQL Injection | [Blind SQLi](07-blind-sql-injection.md) | 35 | 5 | 40 |
| **Total** | **7 reports** | **157** | **6** | **163** |

**Result:** 163 of 163 local report links resolved; zero broken local links were found. URL-encoded parentheses in filenames were decoded during validation.

A working link proves that the referenced file exists at that path. It does not, by itself, prove that the screenshot supports the nearby claim.

## 3. Visual evidence review

A visual triage pass was performed across the 228 image files in the organized evidence archive using chapter contact sheets. The decisive evidence was also opened at full resolution for spot checks, including:

- Command Injection High: the `_dvwa` result is visible, but the input field is blank. The report correctly records that the payload comes from the user's confirmation rather than the screenshot.
- CSRF Medium: the request capture visibly shows the password-change parameters and no Referer header; the separate result capture shows `Password Changed.`; the credential-check and restoration captures provide corroboration.
- Reflected XSS: Low and Medium alert captures visibly show JavaScript alert dialogs; the report limits the conclusions to tested inputs.
- File Inclusion High: the traversal capture visibly shows `ERROR: File not found!`.
- SQL Injection Low: the cited result screenshot visibly shows the quoted tautology and five returned records.
- SQL Injection Medium: the decisive POST capture visibly shows `id=1 OR 1=1` and five returned records.
- Blind SQL Injection Medium and High: the paired true/false captures show the differing existence responses.

The contact-sheet pass checks that images are present, recognizable and broadly consistent with their filenames. It is not equivalent to individually zooming every source-code line or every pixel of all 228 images. Some source-code screenshots are dense and should be enlarged when assessed.

**Sensitive-content note:** One older, non-cited CSRF capture in the preserved archive visibly includes a test-password-like value in the browser URL. It is not used as a decisive reference in the reconciled CSRF report. Treat it as a legacy capture, not as a credential to reuse; if it was ever a real password, rotate it. The original evidence is preserved rather than silently altered.

## 4. Evidence interpretation safeguards

- Command Injection High: the output screenshot shows `_dvwa`, but not the submitted input; no root access is claimed.
- CSRF High: the earlier anomalous result remains unverified; the controlled tokenless comparison did not establish a successful password change.
- CSRF Impossible: the 302 redirect is considered alongside the inspected token-validation source; the status code alone is not treated as proof of the internal cause.
- Reflected XSS High: tested inputs did not execute; this is not a claim that all payloads are blocked.
- File Inclusion High: the tested traversal was rejected; no successful bypass is claimed.
- SQL Injection High: source construction is unsafe, but multi-row extraction is not demonstrated by the captured output.
- Blind SQL Injection Medium: M10/M11 are the primary true/false injection pair; M05/M06 are baseline request/response captures.
- Blind SQL Injection Impossible: I06/I07 are inconclusive because the request failed CSRF validation before testing SQL Injection. I08 is the relevant SQL-style input rejection capture.

## 5. Archive provenance

- Original flat archive: 252 materialized files plus root manifest (253 ZIP entries).
- Chapter-organized archive: the same 252 original files plus README and MANIFEST (254 ZIP entries).
- The organized ZIP passed a local ZIP integrity test; all 252 source files were hash-compared against the original archive.
- The organized ZIP is a separate handoff artifact and is **not committed** to this GitHub repository.
- Live GitHub chapter folders are the browsable evidence copy. `evidence/MANIFEST.md` maps organized paths to original archive paths and records sizes and SHA-256.
- Original flat archive SHA-256: `f7b4c8df0dc3fcf89e0e434dc297f5149c71824bffa1e1928643437aec638905`.
- Organized ZIP SHA-256: `e1b2bddd2bee9f3de99ce3c5202cfc0d992c1b76b0e8087d8a271ef2e8b61370`.

The organized ZIP predates the latest small GitHub documentation changes. The 228 image files were visually triaged from that archive; the live GitHub tree was separately checked for path existence and report-link integrity.

## 6. Submission status

Seven reports and chapter evidence folders are published. The evidence register and report links are reconciled at the audited commit. The instructor-required export format, naming convention, destination, receipt, acceptance and grade remain unverified. GitHub publication is not instructor submission.
