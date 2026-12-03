# Security Assessment of Damn Vulnerable Web Application (DVWA)

**Assignment:** 4 — Web Application Security Testing  
**Environment:** Local Kali Linux virtual machine  
**Target:** `http://127.0.0.1:42001`  
**Assessment scope:** Setup and six vulnerability classes at Low, Medium, High and Impossible security levels  
**Report date:** 3 December 2026

---

## Abstract

This report presents a controlled security assessment of the Damn Vulnerable Web Application (DVWA), an intentionally insecure web application designed for security training. The assessment examined command injection, cross-site request forgery (CSRF), reflected cross-site scripting (XSS), file inclusion, SQL injection and blind SQL injection across DVWA's four security levels. Testing combined controlled browser requests, observation of application responses, review of relevant PHP source code and preservation of supporting evidence.

The results show that the tested Low and Medium configurations permit several forms of injection, including command execution, reflected script execution, local file inclusion and SQL injection. Boolean-based blind SQL injection was demonstrated at Low, Medium and High. The High-level results vary by vulnerability and tested input: some controls rejected the tested input, while other modules remained vulnerable or produced evidence insufficient to establish the claimed impact. The Impossible configuration exhibited stronger controls, including output encoding, allowlist validation, CSRF token checks, numeric validation and parameterized database access. These conclusions are limited to the requests and source code examined; they do not constitute exhaustive penetration testing.

## 1. Introduction

Web applications process untrusted input through multiple layers: request parsing, validation, application logic, operating-system interfaces and database queries. Weaknesses in these boundaries can allow an attacker to alter application behaviour, execute unintended commands, access local files, run scripts in a victim's browser or manipulate database queries.

DVWA provides deliberately vulnerable implementations of common web security flaws at configurable difficulty levels. This assessment uses those levels to compare the behaviour of the same vulnerability classes under progressively stronger application-side controls.

### 1.1 Objectives

The assessment had four objectives:

1. Establish and document the local DVWA testing environment.
2. Test six vulnerability classes at Low, Medium, High and Impossible.
3. Compare observed application behaviour with the relevant PHP implementation and security controls.
4. Form conclusions that are directly supported by the retained test results and source observations.

### 1.2 Scope

The assessment covers the following modules:

- Command Injection
- Cross-Site Request Forgery
- Reflected Cross-Site Scripting
- File Inclusion
- SQL Injection
- Blind SQL Injection

The work was performed only against the local DVWA instance identified in this report. It was not an assessment of an internet-facing production system.

## 2. Experimental Environment

The target was a local DVWA instance accessed at `http://127.0.0.1:42001` from a Kali Linux virtual machine. The application exposes four security settings: Low, Medium, High and Impossible. The selected level was changed between test cases as required by each module.

The retained setup evidence shows the DVWA dashboard and security-level configuration, together with supporting Nginx virtual-host configuration captures. The available records do not establish a complete installation history or a full versioned inventory of the operating system, web server, PHP runtime and database. Accordingly, this report does not infer software versions that were not recorded.

## 3. Methodology

For each module, testing followed a consistent sequence:

1. Confirm the active DVWA security level.
2. Submit a baseline input to establish normal application behaviour.
3. Submit a controlled test input relevant to the vulnerability.
4. Observe the browser output and, where relevant, the HTTP request and response.
5. Inspect the corresponding PHP source to understand input handling, query construction and defensive controls.
6. Compare the observed result with the source-level explanation.
7. Record the conclusion and any limitation where the evidence did not establish the expected outcome.

Screenshots and supporting source captures are referenced in the chapter reports. A source-code weakness is treated as evidence of risky implementation, not by itself as proof that a particular exploit succeeded. Likewise, an HTTP status code, redirect or blank response is not treated as proof of an application-state change without corroborating evidence.

## 4. Results

### 4.1 Command Injection

| Security level | Observed result | Interpretation |
|---|---|---|
| Low | Command injection was demonstrated in the lab. | User-controlled input reached an operating-system command context without effective protection in the tested path. |
| Medium | Command injection was demonstrated. | The tested input handling did not prevent command execution. |
| High | The retained output shows the identity `_dvwa`. The screenshot does not show the submitted input. | The output supports command execution under the user's contemporaneously confirmed test, but the exact payload is not independently visible in that screenshot. No elevated or root access is claimed. |
| Impossible | The tested injection string was rejected. | The tested input did not demonstrate command execution under this configuration. This is a conclusion about the tested input, not every possible payload. |

The chapter evidence also includes unsuccessful pipe-based tests. Lack of output from those tests is not interpreted as a successful bypass. The High-level result is qualified because the submitted input is absent from the decisive output capture.

### 4.2 Cross-Site Request Forgery (CSRF)

| Security level | Observed result | Interpretation |
|---|---|---|
| Low | The module's vulnerable password-change behaviour was exercised. | The Low implementation does not provide the same request-integrity controls as the stronger levels. |
| Medium | A password-change request without a Referer header changed the password; a separate credential check corroborated the state change. | The tested request succeeded without the Referer header. |
| High | An earlier anomalous observation was not reproduced conclusively in the controlled comparison. | The earlier result remains unverified and is not reported as a confirmed bypass. |
| Impossible | A tokenless replay produced a redirect response; source inspection showed token-validation logic. | The redirect alone does not prove the internal reason for the response or establish a successful state change. The source-level token check is relevant defensive evidence. |

The Medium result is the strongest practical CSRF finding because the request and resulting password state were checked. The High-level anomaly remains explicitly unresolved. The Impossible-level conclusion is limited to the tokenless replay and the inspected implementation.

### 4.3 Reflected Cross-Site Scripting (XSS)

| Security level | Observed result | Interpretation |
|---|---|---|
| Low | A browser alert executed from reflected input. | Reflected XSS was demonstrated in the tested path. |
| Medium | A lowercase script-tag filter was bypassed by a mixed-case test, producing an alert. | The inspected literal, case-sensitive replacement was insufficient for the tested input. |
| High | The tested basic and mixed-case inputs did not execute. | The recorded tests did not demonstrate execution. This does not prove universal resistance to all XSS payloads. |
| Impossible | The supplied markup was displayed as encoded text rather than executed. | The observed output is consistent with the inspected `htmlspecialchars()` output-encoding control. |

The results demonstrate why input filtering and context-appropriate output encoding are not interchangeable. The report makes no claim that the tested High-level inputs exhaust the available bypass space.

### 4.4 File Inclusion

| Security level | Observed result | Interpretation |
|---|---|---|
| Low | A traversal request targeting `/etc/passwd` returned file contents. | Local file inclusion was demonstrated. The inspected source assigns the supplied page parameter to the file path without an effective allowlist. |
| Medium | A request targeting `/etc/passwd` returned file contents. | The tested substring-removal logic did not prevent the observed inclusion. |
| High | A normal allowed page loaded; the tested traversal request returned `ERROR: File not found!`. | The tested traversal was rejected. No successful High-level bypass is established. |
| Impossible | Permitted pages loaded; tested unlisted and traversal-style values were rejected. | The observed behaviour is consistent with the explicit filename allowlist in the inspected source. |

The Impossible implementation permits a defined set of page names and rejects values outside that set before inclusion. The conclusion is limited to the permitted pages and rejected values actually tested.

### 4.5 SQL Injection

| Security level | Observed result | Interpretation |
|---|---|---|
| Low | The quoted tautology `1' OR '1'='1` returned five user records. | SQL injection was demonstrated. The inspected source concatenates user input into the query. |
| Medium | The unquoted numeric tautology `1 OR 1=1`, submitted through the POST request, returned all five displayed records. | SQL injection was demonstrated despite the presence of escaping logic. The decisive request and response support this finding. |
| High | The inspected source remains injection-prone, but the captured output shows only one admin record. | The evidence does not establish successful multi-row extraction. Source-level risk and demonstrated exploit impact are kept distinct. |
| Impossible | The tested tautology returned no user records. The inspected implementation uses numeric validation, integer conversion, prepared statements and integer binding. | Defensive controls were observed and the tested input did not demonstrate SQL injection. |

The Low and Medium findings are supported by successful multi-record results. At Medium, a separate quoted-input request returned HTTP 500 without a response body; that failure is not treated as proof of protection because the unquoted numeric tautology succeeded. At High, no multi-row extraction claim is made.

### 4.6 Blind SQL Injection

| Security level | Observed result | Interpretation |
|---|---|---|
| Low | True and false Boolean conditions produced different database-existence messages. | Boolean-based blind SQL injection was demonstrated. |
| Medium | POST requests using `1 AND 1=1` and `1 AND 1=2` produced different exists/missing messages. | Boolean-based blind SQL injection was demonstrated in the tested MySQL configuration. |
| High | True and false conditions supplied through the `id` cookie produced different exists/missing responses; the captures also show HTTP 200/404 contrast. | Boolean-based blind SQL injection was demonstrated through the cookie input. |
| Impossible | Numeric input continued to work; non-numeric and SQL-style strings were rejected by numeric validation. The source also uses integer conversion and parameter binding. | The tested SQL-style input was rejected before reaching the query. The practical test does not independently isolate the prepared statement because validation stopped the input earlier. |

The Impossible-level implementation includes CSRF token validation, numeric validation, integer conversion and parameterized database access. Earlier requests that failed CSRF validation are retained as inconclusive attempts and are not treated as SQL injection prevention evidence.

## 5. Cross-Module Discussion

The results show a consistent distinction between weak input handling and controls that enforce the expected data type, output context or permitted operation.

### 5.1 Input validation and command execution

Command Injection and File Inclusion demonstrate the risk of passing user-controlled values into operating-system or filesystem operations without strict validation. The observed Impossible-level rejection and File Inclusion allowlist illustrate stronger boundary controls for the tested inputs.

### 5.2 Output encoding and browser execution

The Reflected XSS results show that a narrow string-replacement filter can be bypassed by variations in input representation. The Impossible-level output encoding was consistent with preventing the browser from interpreting the supplied markup as executable content. Context-aware output encoding is therefore a more appropriate defensive principle than relying solely on blacklist filtering.

### 5.3 Database query construction

SQL Injection and Blind SQL Injection show that escaping alone may not ensure safe query construction, particularly where unquoted numeric input is concatenated into SQL. The Impossible-level source uses parameterized queries and integer binding. These controls separate query structure from supplied data and are preferable to constructing SQL statements through string concatenation.

### 5.4 Request integrity

The CSRF tests show that request-integrity conclusions require more than observing a redirect or response code. The Medium password-change test was corroborated by checking the resulting credentials. The High anomaly remains unverified, while the Impossible source includes token validation.

## 6. Limitations

The assessment has several limits:

1. Testing was performed against one local DVWA instance and only the inputs recorded in the chapter reports.
2. A complete environment manifest and installation log were not retained; software versions are therefore not asserted.
3. The Command Injection High output capture does not show the submitted input. Its exact payload is based on the user's contemporaneous confirmation.
4. The CSRF High anomaly was not established by a reproducible controlled test.
5. The SQL Injection High evidence does not demonstrate multi-row extraction, despite the source-level concern.
6. The Blind SQL Injection Impossible practical input was rejected by numeric validation before the prepared-statement behaviour could be independently isolated.
7. Rejection of a tested payload does not prove that every possible bypass is prevented.

These limitations are reflected in the findings rather than being replaced by assumptions.

## 7. Security Recommendations

Based on the observed implementation patterns, the following defensive measures are recommended:

- Avoid constructing operating-system commands from untrusted input. Prefer safe APIs and strict allowlists for permitted operations and arguments.
- Use an explicit allowlist of permitted files or page identifiers for file inclusion. Resolve and validate paths against a fixed trusted directory.
- Apply context-appropriate output encoding to reflected data. Do not rely on case-sensitive string replacement as an XSS defence.
- Use prepared statements and parameter binding for all database operations. Validate identifiers and numeric values against their expected types and ranges.
- Enforce CSRF tokens on state-changing requests and verify them server-side. Do not rely on the Referer header as the sole request-integrity control.
- Return controlled error messages to users while recording diagnostic details securely.
- Re-test after security changes using both positive controls and negative test cases.

## 8. Conclusion

The DVWA assessment demonstrated multiple web application vulnerabilities in the tested Low and Medium configurations, including command injection, reflected XSS, local file inclusion, SQL injection and Boolean-based blind SQL injection. The High configuration produced mixed results: Boolean-based blind SQL injection was demonstrated, while tested XSS and file-inclusion inputs were rejected; the SQL Injection source remained concerning but the captured output did not prove multi-row extraction. CSRF High-level behaviour remains unverified.

The Impossible configuration showed stronger controls across the tested modules, including output encoding, explicit file allowlisting, CSRF token validation, numeric input validation and parameterized database queries. The practical results support these observations for the inputs tested, but do not establish complete security against all possible attacks.

Overall, the assessment illustrates that effective web application security depends on enforcing trust boundaries at the point where data is interpreted: command execution, filesystem access, browser rendering, request processing and database querying. The strongest implementations in this assessment use explicit validation and structural controls rather than relying on superficial filtering.

## Appendix A. Detailed Chapter Reports and Evidence

The following chapter reports contain the detailed procedures, source observations and evidence references supporting this consolidated report:

- [Chapter 1 — DVWA Setup](01-setup-report.md)
- [Chapter 2 — Command Injection](02-command-injection.md)
- [Chapter 3 — CSRF](03-csrf-reconciled-report.md)
- [Chapter 4 — Reflected XSS](04-reflected-xss.md)
- [Chapter 5 — File Inclusion](05-file-inclusion.md)
- [Chapter 6 — SQL Injection](06-sql-injection-report.md)
- [Chapter 7 — Blind SQL Injection](07-blind-sql-injection.md)

Supporting screenshots are organized in the [evidence directory](../evidence/). The detailed reports are the technical appendices; this document is the primary integrated assignment report.
