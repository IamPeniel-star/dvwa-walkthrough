# Assignment 4 — DVWA: Chapters 1–5 Completion Status

**Review date:** 28 November 2026  
**Scope:** Local DVWA instance at `http://127.0.0.1:42001` in the Kali Linux VM.

## Completion decision

Chapters 1–5 are marked **PRACTICAL WORK COMPLETE**. This means the required chapter activities have been carried out and the available findings have been documented. It does not mean every screenshot independently proves every input, nor that the tests exhaust every possible payload.

| Chapter | Status | Basis and qualification |
|---|---|---|
| 1 — Setup | COMPLETE | DVWA dashboard/login and security-level setup evidence are stored in `01-Setup`. No separate chapter report is currently present. |
| 2 — Command Injection | COMPLETE | Report covers Low, Medium, High and Impossible, with source review and saved evidence. High-level `_dvwa` output is captured; the input field is blank in that capture, and the exact payload is documented from the operator's confirmation. |
| 3 — CSRF | COMPLETE | Use `03-csrf-reconciled-report.md` as the consolidated report, with the Medium Referer and High evidence addenda. The earlier anomalous High-level observation remains explicitly unverified; the controlled tokenless test is documented. Impossible-level tokenless replay has captured redirect evidence. |
| 4 — Reflected XSS | COMPLETE | Report covers all four levels. Low execution and Medium mixed-case filter bypass were demonstrated; tested High inputs did not execute; Impossible output encoding was observed. Conclusions are limited to tested payloads. |
| 5 — File Inclusion | COMPLETE | Report covers all four levels. Low and Medium local file inclusion were demonstrated; the tested High traversal request returned `ERROR: File not found!`; Impossible allowlist tests accepted permitted pages and rejected an unlisted filename. No successful High bypass is claimed. |

## Submission files to use

- Chapter 2: `02-Command-Injection/02-command-injection-final.md`
- Chapter 3: `03-CSRF/03-csrf-reconciled-report.md` plus the Medium and High addenda and evidence in both CSRF folders
- Chapter 4: `04-Reflected-XSS/04-reflected-xss-final.md`
- Chapter 5: `05-File-Inclusion/05-file-inclusion-final.md`

## Evidence handling notes

- Preserve all original screenshots and duplicate/older folders; do not delete them during submission preparation.
- Chapter 2's report accurately notes that the High-level output screenshot does not show the submitted input.
- Chapter 3 has more than one report version. The reconciled report is the most complete account of the later Medium and Impossible tests; do not submit conflicting report versions together.
- Chapter 4 contains some duplicate/overlapping screenshots, retained intentionally.
- Chapter 5's High result is a rejection of the tested traversal input, not proof that every possible bypass is blocked.

## Next assignment work

With Chapters 1–5 marked complete, proceed to Chapter 6 — SQL Injection, then Chapter 7 — Blind SQL Injection. Do not reopen Chapters 1–5 unless a reviewer identifies a specific evidence or reporting issue.
