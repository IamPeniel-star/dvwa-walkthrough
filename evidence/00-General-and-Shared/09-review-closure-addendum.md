# Assignment 4 – DVWA: Review Closure Addendum

**Review date:** 3 December 2026  
**Purpose:** Record evidence checks and corrections completed after the earlier chapter reports. This addendum supplements the original reports; it does not replace or silently rewrite them.

## Chapter 5 – File Inclusion: High-level evidence gap closed

The following new screenshots were captured, inspected, and saved in the canonical folder `/Assignment 4 - DVWA/05-File-Inclusion/`:

- `33-high-file-inclusion-source-code.png` — shows `vulnerabilities/fi/source/high.php`, including the `fnmatch("file*", $file)` filename-pattern check, the `include.php` exception, and the `ERROR: File not found!` rejection branch.
- `34-high-file-inclusion-traversal-rejected.png` — shows the traversal-style request in the browser address bar and the resulting `ERROR: File not found!` response.

Together with the existing `26-high-allowlisted-file1-page.png`, these support the limited conclusion that the tested normal file loaded and the captured traversal-style value was rejected. They do **not** establish that every possible traversal or bypass is prevented. No successful High-level bypass is claimed.

**Review decision:** Chapter 5 practical work and the identified High-level evidence gap are closed for the tests documented. Preserve the original report and use this addendum to supplement its High evidence references.

## Chapter 6 – SQL Injection: High-level evidence reference

The canonical Chapter 6 folder contains `30-high-security-level-confirmed.png`. The existing practical report's reference to the older folder should be read as superseded by this canonical location. No practical retest is indicated by this reference correction.

The existing report's qualifications remain in force: Low and Medium demonstrated the documented tautology results; High source construction is injection-prone but the captured output did not prove multi-row extraction; Impossible's conclusion is limited to the tested input and inspected controls.

**Review decision:** Practical work is complete; the evidence-location reference is reconciled by this addendum.

## Chapter 7 – Blind SQL Injection: Low and Medium review

### Low
The saved Low completion review records four practical screenshots (baseline, true condition, false condition, and Low security confirmation) plus two source-code screenshots and a source analysis. The practical Boolean-based behavior and source explanation are documented.

**Review decision:** Low practical work, source inspection, and documentation are complete for the reviewed evidence.

### Medium
The saved Medium evidence set records the following sequence:

- `M03-medium-security-confirmed.png` — Medium security setting.
- `M04-medium-baseline-user-id-4-exists.png` — valid baseline.
- `M05-medium-burp-request.png` and `M06-medium-burp-response.png` — request and response captures.
- `M07-medium-false-condition-user-id-10-missing.png` — missing-user response for an invalid/nonexistent ID.
- `M08-medium-source-code-top.png` and `M09-medium-source-code-bottom.png` — source-code coverage.
- `M10-medium-true-condition-exists.png` — true Boolean condition produces the exists response.
- `M11-medium-false-condition-missing.png` — false Boolean condition produces the missing response.

The reviewed screenshots show the true/false distinction and the source's Boolean result handling. The source uses `mysqli_real_escape_string` in the MySQL branch, then constructs an unquoted numeric `user_id` expression; the application returns only whether a row exists. The findings should remain limited to these tests and the displayed source.

**Review decision:** Medium practical evidence and source inspection are reviewed and complete for the saved test set. No retake is indicated. High and Impossible remain outstanding.

## Overall review boundary

This addendum closes the specific review items above. It does not certify that every screenshot in every earlier chapter has undergone a separate pixel-by-pixel audit, nor does it claim Slack submission or external grading acceptance. Preserve all original captures, duplicate files, and earlier reports.
