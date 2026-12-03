# Assignment 4 — DVWA Repository Reconciliation Audit

**Audit date:** 3 December 2026  
**Repository:** https://github.com/Akinloye3264/dvwa_walkthrough  
**Branch inspected:** `main`

## Verified repository state

- Repository exists and is public.
- Default branch: `main`.
- GitHub tree contains 90 files across five chapter directories and their screenshot folders.
- Root README and the latest inspected commit are dated 11 September 2026.
- Latest commit inspected: `c300b48bd7772866adcbf49564328414136b097f` (`docs: add comprehensive README for DVWA Security Walkthrough`).
- The connected GitHub identity has read/pull permission but no push permission. No repository changes were made.

## Existing repository structure

1. `01-command-injection/`
2. `02-csrf/`
3. `03-file-inclusion/`
4. `04-sql-injection/`
5. `05-sqli-blind/`

Each chapter has a README and screenshots. The repository root README documents these five chapters.

## Reconciliation against the later Library work

The later Library project is organized as seven chapters:

1. Setup
2. Command Injection
3. CSRF
4. Reflected XSS
5. File Inclusion
6. SQL Injection
7. Blind SQL Injection

This is not a direct one-to-one numbering match with the September GitHub repository. The GitHub README currently omits the later standalone Reflected XSS chapter and Setup chapter, and it uses a different numbering/order for File Inclusion, SQL Injection, and Blind SQL Injection.

The later Library evidence includes updated testing and review notes that are not established as present in the September GitHub tree. The Library should therefore be treated as the current working source of truth until a controlled reconciliation is completed.

## Important content risks before publishing an update

- The September repository's CSRF README/screenshots describe an XSS-assisted token-stealing chain. The later reconciled CSRF report treats the earlier High-level anomalous observation as unverified and records a controlled tokenless comparison instead. These accounts must not be combined without reviewing the actual screenshots and source.
- The September File Inclusion README/tree includes High-level prefix/file-wrapper bypass claims. The later reviewed Library report does not claim a successful High-level bypass; it records the tested traversal rejection and the limited scope of that evidence. The later finding must not be silently overwritten by older claims.
- The September SQL Injection README/screenshots include High-level UNION/hash extraction material. The later Chapter 6 report says the captured High-level output did not prove multi-row extraction. This discrepancy requires evidence-led reconciliation.
- The repository has no standalone Reflected XSS or Setup chapter directory, while the later Library has both.
- The current Library inventory shows only three Setup screenshots and no separate Chapter 1 setup report.

## Recommended safe next steps

1. Keep the existing public repository unchanged until discrepancies are reconciled.
2. Compare each GitHub chapter README and screenshot against the current Library final report and evidence inventory.
3. Create a new, clearly numbered seven-chapter submission structure, preserving original screenshots and reports.
4. Resolve the CSRF, File Inclusion, and SQL Injection claim differences by checking the underlying captures, not by copying older prose.
5. Add the missing Setup and Reflected XSS chapters, then update the root README and evidence index.
6. Push only after repository write access is available or the user performs the verified push locally.
7. Post the updated repository to the assignment Slack channel after confirming the final commit is visible.

## Submission status

The September 11 Slack message posted this repository for Assignment 4. That proves an initial repository link was submitted, not that the later November/December practical work or revised evidence package has been submitted. No instructor acceptance is established by the evidence inspected here.
