<PARSED TEXT FOR PAGE: 1 / 3>

                               ASSIGNMENT 4 – DVWA
                             CHAPTER 6: SQL INJECTION
                                         Practical Assessment Report



1. Aim
To assess SQL Injection in DVWA at the Low, Medium, High and Impossible security levels, compare observed
behaviour, and review the relevant source code and defensive controls.



2. Environment and method
The practical work was performed against the local DVWA instance at 127.0.0.1 in a Kali Linux virtual machine
using a web browser and its developer tools. The assessment used the DVWA SQL Injection module, changed
the configured security level, submitted baseline and test inputs, observed page/network behaviour, and
reviewed the relevant PHP source code.

The principal tautology input recorded in the evidence was 1 OR 1=1. A quoted variant, 1' OR '1'='1, was also
used in the investigation. This report distinguishes observed output from conclusions drawn from source code.



3. Results by security level

3.1 Low
A baseline lookup using user ID 1 returned its corresponding record. The tautology condition then caused the
page to return multiple user records rather than only the requested record. Source-code captures show direct
incorporation of input into the SQL query without effective escaping or parameterized binding. The multi-record
response and query construction together demonstrate successful SQL Injection at Low.

Evidence: [01-low-baseline-user-id-1.png](../evidence/00-General-and-Shared/01-low-baseline-user-id-1.png); [02-low-or-condition-returns-multiple-records.png](../evidence/00-General-and-Shared/02-low-or-condition-returns-multiple-records.png); [03-low-source-code-query-construction.png](../evidence/00-General-and-Shared/03-low-source-code-query-construction.png); [04-low-source-code-result-handling.png](../evidence/00-General-and-Shared/04-low-source-code-result-handling.png).

3.2 Medium
The Medium interface uses a User ID dropdown rather than a free-text field. The successful test was therefore
performed by editing and resending the relevant POST request through browser developer tools. The unquoted
input 1 OR 1=1 returned all five displayed user records: admin, Gordon, Hack, Pablo and Bob. This directly
demonstrates that the tautology condition bypassed the intended single-user lookup at this level.

The source captures show mysqli_real_escape_string() being used, but query construction still permits the
unquoted numeric expression to be interpreted as SQL. A separate quoted-input request produced HTTP 500
with no response body. That error is an unsuccessful request, not evidence that Medium prevented SQL
Injection, because the unquoted tautology test succeeded.

Evidence: [05-medium-security-level-confirmed.png](../evidence/00-General-and-Shared/05-medium-security-level-confirmed.png); [06-medium-sql-injection-id-dropdown.png](../evidence/06-SQL-Injection/06-medium-sql-injection-id-dropdown.png); [07-medium-sql-injection-baseline-id-1.png](../evidence/06-SQL-Injection/07-medium-sql-injection-baseline-id-1.png); [08-medium-source-code-mysqli-escaping.png](../evidence/06-SQL-Injection/08-medium-source-code-mysqli-escaping.png); [09-medium-source-code-query-and-results.png](../evidence/00-General-and-Shared/09-medium-source-code-query-and-results.png); [10-medium-network-post-request-overview.png](../evidence/00-General-and-Shared/10-medium-network-post-request-overview.png); [11-sql-injection-medium-inspector-view.png](../evidence/06-SQL-Injection/11-sql-injection-medium-inspector-view.png); [12-sql-injection-medium-post-request-parameters.png](../evidence/06-SQL-Injection/12-sql-injection-medium-post-request-parameters.png); [13-sql-injection-medium-new-request-panel.png](../evidence/06-SQL-Injection/13-sql-injection-medium-new-request-panel.png); [14-sql-injection-medium-edit-and-resend-menu.png](../evidence/06-SQL-Injection/14-sql-injection-medium-edit-and-resend-menu.png); [15-sql-injection-medium-edit-resend-body.png](../evidence/06-SQL-Injection/15-sql-injection-medium-edit-resend-body.png); [16-sql-injection-medium-quote-test-http-500.png](../evidence/06-SQL-Injection/16-sql-injection-medium-quote-test-http-500.png); [17-sql-injection-medium-http-500-no-response-body.png](../evidence/06-SQL-Injection/17-sql-injection-medium-http-500-no-response-body.png); [29-medium-tautology-all-records-returned.png](../evidence/06-SQL-Injection/29-medium-tautology-all-records-returned.png).

<PARSED TEXT FOR PAGE: 2 / 3>

3.3 High
At High, DVWA uses a separate Session Input popup. The captured POST request to session-input.php was
accepted with HTTP 200, and the submitted value was reflected in the popup and subsequently shown on the
main SQL Injection page. The page displayed only the admin record. The source capture shows the ID
embedded directly in a query of the form:

SELECT first_name,last_name FROM users WHERE user_id = '$id' LIMIT 1

This construction is unsafe because input is embedded directly in SQL. However, the captured result does not
demonstrate successful multi-record extraction or a successful tautology bypass: only one admin row is visible.
The defensible conclusion is that the source shows injection-prone query construction and the input is
accepted/reflected, while the captured exploit outcome does not prove extraction of multiple records.

Evidence: [18-high-session-input-post-request.png](../evidence/00-General-and-Shared/18-high-session-input-post-request.png); [19-high-session-input-post-response.png](../evidence/00-General-and-Shared/19-high-session-input-post-response.png); [20-high-sqli-main-page-result.png](../evidence/06-SQL-Injection/20-high-sqli-main-page-result.png); [21-high-source-code-query.png](../evidence/00-General-and-Shared/21-high-source-code-query.png); [22-high-source-code-result-handling.png](../evidence/00-General-and-Shared/22-high-source-code-result-handling.png); [27-high-source-query-construction-and-execution.png](../evidence/00-General-and-Shared/27-high-source-query-construction-and-execution.png); [28-high-source-result-handling.png](../evidence/00-General-and-Shared/28-high-source-result-handling.png). The High security-level confirmation is retained in the shared evidence folder as [10-high-security-level.png](../evidence/00-General-and-Shared/10-high-security-level.png).

3.4 Impossible
The Impossible setting was confirmed before testing. Submitting the same tautology payload did not produce
user records in the captured page. The source evidence shows numeric input validation, conversion with
intval(), prepared statements using a placeholder, and integer parameter binding for the database query paths.
These controls prevent supplied text from being interpreted as SQL syntax.

The source also shows Anti-CSRF token validation and token regeneration. These are additional
request/session protections, but they should not be confused with the primary SQL Injection mitigations: input
type validation and parameterized queries with typed binding.

Evidence: [23-impossible-security-level-confirmed.png](../evidence/00-General-and-Shared/23-impossible-security-level-confirmed.png); [24-impossible-sql-injection-or-condition-no-records.png](../evidence/06-SQL-Injection/24-impossible-sql-injection-or-condition-no-records.png); [25-impossible-source-prepared-statement-and-input-validation.png](../evidence/06-SQL-Injection/25-impossible-source-prepared-statement-and-input-validation.png); [26-impossible-source-result-handling-and-token-regeneration.png](../evidence/00-General-and-Shared/26-impossible-source-result-handling-and-token-regeneration.png).



4. Comparative analysis
Level                                Observed result                       Source-code observation
Low                                  Tautology returned multiple           Direct query concatenation; no
                                     records.                              effective input protection.
Medium                               Unquoted tautology returned all       Escaping is present, but query
                                     five records; quoted variant          remains bypassable by the
                                     returned HTTP 500.                    unquoted numeric expression.
High                                 Input accepted/reflected; only        Input concatenated into SQL;
                                     admin row shown in captured           captured test did not prove multi-
                                     result.                               row extraction.
Impossible                           Tautology produced no user            Numeric validation, integer
                                     records.                              conversion, prepared statements
                                                                           and typed binding.



5. Conclusion
The assessment demonstrates that SQL Injection exposure depends on how input is validated and incorporated
into database queries. Low was successfully exploited to retrieve multiple records. Medium was also
successfully bypassed using the unquoted tautology payload despite the presence of escaping logic; the quoted
request's HTTP 500 response does not negate that successful result. At High, the source remains injection-
prone, but the captured output is limited to one admin record and should not be overstated as successful multi-

<PARSED TEXT FOR PAGE: 3 / 3>

record extraction. At Impossible, numeric validation and parameterized, typed database binding provide the
principal SQL Injection defences, and the captured payload did not return records.



6. Recommendations
   Use parameterized queries/prepared statements for every database query; do not build SQL by
    concatenating user input.
   Validate identifiers against their expected type and range, and convert them to integers before database
    use.
   Apply least-privilege database accounts and avoid exposing detailed database errors to users.
   Log unexpected database errors securely and return controlled error responses.
   Retain CSRF protections as a separate defence-in-depth measure; they do not replace SQL Injection
    prevention.
   Repeat security testing after code changes and preserve request, response and source-code evidence for
    each security level.



7. Evidence register and scope note
The cited screenshots are stored in the live repository under `evidence/06-SQL-Injection/` and `evidence/00-General-and-Shared/`. The Medium success capture is available in the canonical Chapter 6 folder as [29-medium-tautology-all-records-returned.png](../evidence/06-SQL-Injection/29-medium-tautology-all-records-returned.png); its recovered source copy remains preserved in the historical evidence collection. The High security-level confirmation used during this review is retained in the shared evidence collection as [10-high-security-level.png](../evidence/00-General-and-Shared/10-high-security-level.png) (the older report filename `01-high-security-level-confirmed.png` is not a Chapter 6 file).

This report is based on the currently inventoried screenshots and source-code observations. It does not claim
that the High-level test extracted multiple records, and it does not treat an HTTP 500 response by itself as proof
of an effective security control.