# Assignment 4 — Chapter 6: SQL Injection

**Application:** Damn Vulnerable Web Application (DVWA)  
**Target:** `http://127.0.0.1:42001` (local Kali Linux VM)  
**Module:** SQL Injection  
**Scope:** Low, Medium, High and Impossible security levels

## 1. Aim

Assess SQL Injection behaviour at each DVWA security level, compare the practical results, and inspect the relevant PHP source code and defensive controls.

## 2. Environment and method

Testing was performed against the local DVWA instance in a Kali Linux virtual machine using a web browser, developer tools and the relevant PHP source files. The security level was changed between tests. Baseline and test inputs were submitted, and the visible application/network responses were recorded.

Two tautology forms appear in the retained evidence:

- Quoted form: `1' OR '1'='1`
- Unquoted numeric form: `1 OR 1=1`

The report identifies the form supported by each result screenshot rather than treating the payloads as interchangeable.

## 3. Results by security level

### 3.1 Low — SQL Injection demonstrated

A baseline lookup for user ID `1` returned the corresponding record. The retained multi-record result screenshot visibly shows the quoted tautology form `1' OR '1'='1` and returns five records: admin, Gordon, Hack, Pablo and Bob.

The inspected source captures show user input incorporated directly into the SQL query without effective escaping or parameterized binding.

**Finding:** The multi-record response and direct query construction demonstrate SQL Injection at Low. The payload visible in the cited result screenshot is the quoted tautology form.

**Evidence:**
- [01-low-baseline-user-id-1.png](../evidence/00-General-and-Shared/01-low-baseline-user-id-1.png)
- [02-low-or-condition-returns-multiple-records.png](../evidence/00-General-and-Shared/02-low-or-condition-returns-multiple-records.png)
- [03-low-source-code-query-construction.png](../evidence/00-General-and-Shared/03-low-source-code-query-construction.png)
- [04-low-source-code-result-handling.png](../evidence/00-General-and-Shared/04-low-source-code-result-handling.png)

### 3.2 Medium — SQL Injection demonstrated

The Medium interface uses a User ID dropdown rather than a free-text field. The successful test was performed by editing and resending the relevant POST request through browser developer tools.

The unquoted numeric tautology `1 OR 1=1` returned all five displayed user records: admin, Gordon, Hack, Pablo and Bob. The decisive screenshot shows the POST body containing `id=1 OR 1=1` and the response listing all five records.

The source captures show `mysqli_real_escape_string()` being used, but query construction still permits the unquoted numeric expression to be interpreted as SQL. A separate quoted-input request produced HTTP 500 with no response body. That failed request is not evidence that Medium prevented SQL Injection, because the unquoted tautology test succeeded.

**Finding:** The unquoted tautology bypassed the intended single-user lookup at Medium in the tested local configuration.

**Evidence:**
- [05-medium-security-level-confirmed.png](../evidence/00-General-and-Shared/05-medium-security-level-confirmed.png)
- [06-medium-sql-injection-id-dropdown.png](../evidence/06-SQL-Injection/06-medium-sql-injection-id-dropdown.png)
- [07-medium-sql-injection-baseline-id-1.png](../evidence/06-SQL-Injection/07-medium-sql-injection-baseline-id-1.png)
- [08-medium-source-code-mysqli-escaping.png](../evidence/06-SQL-Injection/08-medium-source-code-mysqli-escaping.png)
- [09-medium-source-code-query-and-results.png](../evidence/00-General-and-Shared/09-medium-source-code-query-and-results.png)
- [10-medium-network-post-request-overview.png](../evidence/00-General-and-Shared/10-medium-network-post-request-overview.png)
- [11-sql-injection-medium-inspector-view.png](../evidence/06-SQL-Injection/11-sql-injection-medium-inspector-view.png)
- [12-sql-injection-medium-post-request-parameters.png](../evidence/06-SQL-Injection/12-sql-injection-medium-post-request-parameters.png)
- [13-sql-injection-medium-new-request-panel.png](../evidence/06-SQL-Injection/13-sql-injection-medium-new-request-panel.png)
- [14-sql-injection-medium-edit-and-resend-menu.png](../evidence/06-SQL-Injection/14-sql-injection-medium-edit-and-resend-menu.png)
- [15-sql-injection-medium-edit-resend-body.png](../evidence/06-SQL-Injection/15-sql-injection-medium-edit-resend-body.png)
- [16-sql-injection-medium-quote-test-http-500.png](../evidence/06-SQL-Injection/16-sql-injection-medium-quote-test-http-500.png)
- [17-sql-injection-medium-http-500-no-response-body.png](../evidence/06-SQL-Injection/17-sql-injection-medium-http-500-no-response-body.png)
- [29-medium-tautology-all-records-returned.png](../evidence/06-SQL-Injection/29-medium-tautology-all-records-returned.png)

### 3.3 High — injection-prone source; exploit outcome not established

At High, DVWA uses a separate Session Input popup. The captured POST request to `session-input.php` was accepted with HTTP 200, and the submitted value was reflected in the popup and subsequently shown on the main SQL Injection page. The captured page displayed only the admin record.

The source capture shows the ID embedded directly in a query of the form:

```sql
SELECT first_name,last_name FROM users WHERE user_id = '$id' LIMIT 1
```

This is unsafe query construction because input is embedded directly in SQL. However, the retained practical output does not demonstrate successful multi-record extraction or a successful tautology bypass.

**Finding:** The source is injection-prone, but the captured exploit outcome does not prove extraction of multiple records. Do not describe High as a demonstrated successful multi-row exploit on the basis of this evidence.

**Evidence:**
- [18-high-session-input-post-request.png](../evidence/00-General-and-Shared/18-high-session-input-post-request.png)
- [19-high-session-input-post-response.png](../evidence/00-General-and-Shared/19-high-session-input-post-response.png)
- [20-high-sqli-main-page-result.png](../evidence/06-SQL-Injection/20-high-sqli-main-page-result.png)
- [21-high-source-code-query.png](../evidence/00-General-and-Shared/21-high-source-code-query.png)
- [22-high-source-code-result-handling.png](../evidence/00-General-and-Shared/22-high-source-code-result-handling.png)
- [27-high-source-query-construction-and-execution.png](../evidence/00-General-and-Shared/27-high-source-query-construction-and-execution.png)
- [28-high-source-result-handling.png](../evidence/00-General-and-Shared/28-high-source-result-handling.png)
- [10-high-security-level.png](../evidence/00-General-and-Shared/10-high-security-level.png) — High security-level confirmation

### 3.4 Impossible — defensive controls observed

The Impossible setting was confirmed before testing. Submitting the tested tautology input did not produce user records in the captured page.

The source evidence shows:
- numeric input validation;
- conversion using `intval()`;
- prepared statements with a placeholder;
- integer parameter binding for the database query paths;
- Anti-CSRF token validation and token regeneration.

The primary SQL Injection mitigations are input-type validation and parameterized queries with typed binding. CSRF validation is a separate request/session protection and should not be confused with SQL Injection prevention.

**Finding:** The tested tautology did not return user records. The source shows numeric validation and prepared, typed query execution. The conclusion is limited to the tested input and inspected source; it is not a claim that every possible query path or attack class was exhaustively tested.

**Evidence:**
- [23-impossible-security-level-confirmed.png](../evidence/00-General-and-Shared/23-impossible-security-level-confirmed.png)
- [24-impossible-sql-injection-or-condition-no-records.png](../evidence/06-SQL-Injection/24-impossible-sql-injection-or-condition-no-records.png)
- [25-impossible-source-prepared-statement-and-input-validation.png](../evidence/06-SQL-Injection/25-impossible-source-prepared-statement-and-input-validation.png)
- [26-impossible-source-result-handling-and-token-regeneration.png](../evidence/00-General-and-Shared/26-impossible-source-result-handling-and-token-regeneration.png)

## 4. Comparative analysis

| Security level | Practical result | Source-code observation | Defensible conclusion |
|---|---|---|---|
| Low | Quoted tautology returned five records | Direct query concatenation; no effective protection shown | SQL Injection demonstrated |
| Medium | Unquoted numeric tautology returned all five records; separate quoted request returned HTTP 500 | Escaping present, but unquoted numeric expression remains injectable | SQL Injection demonstrated |
| High | Input accepted/reflected; only admin record shown | User input concatenated into SQL | Injection-prone source; successful multi-row extraction not demonstrated |
| Impossible | Tested tautology returned no user records | Numeric validation, integer conversion, prepared statements and typed binding | Defensive controls observed; conclusion limited to tested case |

## 5. Conclusion

The assessment demonstrates SQL Injection at Low and Medium. At Low, the retained result screenshot shows the quoted tautology `1' OR '1'='1` returning five records. At Medium, the decisive POST capture shows the unquoted numeric tautology `1 OR 1=1` returning all five displayed records despite the presence of escaping logic.

At High, the source remains injection-prone, but the captured output is limited to one admin record and does not establish successful multi-row extraction. At Impossible, the tested tautology returned no user records, while the inspected source shows numeric validation, integer conversion, prepared statements and typed binding.

The conclusions are limited to the local DVWA instance, captured source and inputs actually tested. An HTTP 500 response alone is not treated as proof of an effective security control.

## 6. Recommendations

- Use parameterized queries/prepared statements for every database query; do not build SQL by concatenating user input.
- Validate identifiers against their expected type and range, and convert them to integers before database use.
- Apply least-privilege database accounts and avoid exposing detailed database errors to users.
- Log unexpected database errors securely and return controlled error responses.
- Retain CSRF protections as a separate defence-in-depth measure; they do not replace SQL Injection prevention.
- Repeat security testing after code changes and preserve request, response and source-code evidence for each security level.

## 7. Evidence and scope notes

The cited screenshots are stored under `evidence/06-SQL-Injection/` and `evidence/00-General-and-Shared/`. The Medium success capture is available in the canonical Chapter 6 folder as [29-medium-tautology-all-records-returned.png](../evidence/06-SQL-Injection/29-medium-tautology-all-records-returned.png). The High security-level confirmation is retained in the shared evidence collection as [10-high-security-level.png](../evidence/00-General-and-Shared/10-high-security-level.png).

This report distinguishes the quoted Low-level result from the unquoted Medium-level result, does not claim High-level multi-row extraction, and does not treat an HTTP 500 response by itself as proof of an effective defence.
