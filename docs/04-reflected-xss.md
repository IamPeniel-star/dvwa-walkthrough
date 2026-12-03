# DVWA — Reflected Cross-Site Scripting (XSS)

## Objective
Assess how DVWA handles reflected user input at the Low, Medium, High, and Impossible security levels.

## Environment
- Application: Damn Vulnerable Web Application (DVWA)
- Target: Local DVWA instance (`http://127.0.0.1:42001`)
- Vulnerability: Reflected Cross-Site Scripting (XSS)

## Results

| Security level | Evidence reviewed | Observed result |
|---|---|---|
| Low | Security-level confirmation, reflected result page, and browser alert | The browser alert displaying `xss` confirms JavaScript execution. |
| Medium | Security-level confirmation, lowercase-tag-filter result, source code, and mixed-case execution alert | The inspected source uses a literal lowercase `<script>` replacement. The mixed-case test triggered an alert, demonstrating a case-sensitive filter bypass in this test. |
| High | Security-level confirmation, source code, HTML-rendering test, and filtered basic/mixed-case test results | The inspected source uses a regular-expression replacement. The tested inputs did not execute; the mixed-case result displayed `Hello >` without an alert. This limited test does not prove that every possible payload is blocked. |
| Impossible | Security-level confirmation, source code, HTML-encoded output, and encoded script-tag test | The inspected source applies `htmlspecialchars()` to the supplied value. The captured markup is displayed as text, consistent with output encoding preventing execution. |

## Source-code observations

### Medium
The inspected `medium.php` source removes the literal lowercase `<script>` string using `str_replace`. The mixed-case test demonstrated that this narrow, case-sensitive replacement can be bypassed in the lab.

### High
The inspected `high.php` source uses a regular-expression replacement to filter script-like tags. In the recorded tests, the page displayed filtered text and no alert appeared. This report records only the tested inputs and does not claim the filter is universally effective.

### Impossible
The inspected `impossible.php` source checks the anti-CSRF token, applies `htmlspecialchars()` to the supplied `name` value, and then includes the value in the response. The captured output showed the test markup displayed as text, consistent with output encoding.

## Evidence inventory

Evidence is stored under `/Assignment 4 - DVWA/04-Reflected-XSS/`.

### Low
- [01-reflected-xss-low-security-level.png](../evidence/04-Reflected-XSS/01-reflected-xss-low-security-level.png) — security-level confirmation.
- [01-low-security-level-confirmed.png](../evidence/04-Reflected-XSS/01-low-security-level-confirmed.png) — duplicate copy of the same capture; retained.
- [03-low-reflected-xss-alert.png](../evidence/04-Reflected-XSS/03-low-reflected-xss-alert.png) — browser alert displaying `xss`.
- [04-low-reflected-xss-result-page.png](../evidence/04-Reflected-XSS/04-low-reflected-xss-result-page.png) — reflected XSS result page.

### Medium
- [01-medium-security-level-confirmed.png](../evidence/04-Reflected-XSS/01-medium-security-level-confirmed.png) — security-level confirmation.
- [02-medium-security-level-confirmed.png](../evidence/04-Reflected-XSS/02-medium-security-level-confirmed.png) — second security-level capture; retained.
- [01-medium-script-tag-filtered.png](../evidence/04-Reflected-XSS/01-medium-script-tag-filtered.png) — lowercase-tag filter result (`Hello alert('xss')`).
- [02-medium-script-tag-filtered.png](../evidence/04-Reflected-XSS/02-medium-script-tag-filtered.png) — second/overlapping lowercase-tag filter result; retained.
- [03-medium-source-code.png](../evidence/04-Reflected-XSS/03-medium-source-code.png) — inspected Medium PHP source.
- [03-medium-mixed-case-script-alert.png](../evidence/04-Reflected-XSS/03-medium-mixed-case-script-alert.png) — browser alert displaying `xss` after the mixed-case test.
- [04-medium-reflected-xss-result-page.png](../evidence/04-Reflected-XSS/04-medium-reflected-xss-result-page.png) — reflected XSS result page.
- [04-medium-mixed-case-script-execution.png](../evidence/04-Reflected-XSS/04-medium-mixed-case-script-execution.png) — second mixed-case execution capture; retained.
- [05-medium-mixed-case-resulting-page.png](../evidence/04-Reflected-XSS/05-medium-mixed-case-resulting-page.png) — page after the mixed-case execution test.

### High
- [01-high-security-level-confirmed.png](../evidence/04-Reflected-XSS/01-high-security-level-confirmed.png) — security-level confirmation.
- [01-high-security-level-confirmed(1).png](../evidence/04-Reflected-XSS/01-high-security-level-confirmed%281%29.png) — second security-level capture; retained. The canonical Chapter 4 reference is [[01-high-security-level-confirmed.png](../evidence/04-Reflected-XSS/01-high-security-level-confirmed.png)](../evidence/04-Reflected-XSS/01-high-security-level-confirmed.png); a duplicate-source copy is retained under `duplicate-source-copies/High/`.
- [02-high-reflected-xss-source.png](../evidence/04-Reflected-XSS/02-high-reflected-xss-source.png) — High source-code capture.
- [02-high-mixed-case-test-no-execution.png](../evidence/04-Reflected-XSS/02-high-mixed-case-test-no-execution.png) — mixed-case test result with no alert.
- [03-high-html-rendering.png](../evidence/04-Reflected-XSS/03-high-html-rendering.png) — HTML-rendering test result.
- [04-high-basic-script-filtered.png](../evidence/04-Reflected-XSS/04-high-basic-script-filtered.png) — basic script test result; no alert visible.
- [05-high-mixed-case-script-filtered.png](../evidence/04-Reflected-XSS/05-high-mixed-case-script-filtered.png) — mixed-case test result; no alert visible.
- [06-high-source-code-confirmed.png](../evidence/04-Reflected-XSS/06-high-source-code-confirmed.png) — additional High source-code capture.

### Impossible
- [01-impossible-source-code.png](../evidence/04-Reflected-XSS/01-impossible-source-code.png) — Impossible source-code capture, including token check and `htmlspecialchars()`.
- [02-impossible-security-level-confirmed.png](../evidence/04-Reflected-XSS/02-impossible-security-level-confirmed.png) — security-level confirmation.
- [03-impossible-html-encoded-output.png](../evidence/04-Reflected-XSS/03-impossible-html-encoded-output.png) — HTML markup displayed as text.
- [04-impossible-script-tag-encoded.png](../evidence/04-Reflected-XSS/04-impossible-script-tag-encoded.png) — script markup displayed as text.

## Evidence notes
- The Low security-level confirmation is present; the earlier missing-evidence note was incorrect.
- Several captures have overlapping numbering or similar content. They have been retained rather than deleted.
- The screenshots support the specific tests described above; they do not establish exhaustive testing of all payloads.

## Conclusion
The recorded tests demonstrate reflected JavaScript execution at Low and a case-sensitive filter bypass at Medium. The tested High-level inputs did not execute. At Impossible, the tested markup was displayed as encoded text. These findings are limited to the payloads, source snippets, and screenshots reviewed.

## Submission checks
- Confirm the screenshots remain readable when opened individually.
- Keep this report with the evidence folders.
- Do not interpret the High-level test results as proof that all possible XSS payloads are blocked.