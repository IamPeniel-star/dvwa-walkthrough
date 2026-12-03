# Assignment 4 — Chapter 7: Blind SQL Injection

## Scope and environment

Testing was performed in the user's local DVWA lab at `127.0.0.1:42001`, using the four DVWA security levels: Low, Medium, High, and Impossible. Evidence is retained in the `07-Blind-SQL-Injection` Library folder.

## Executive summary

The reviewed evidence demonstrates Boolean-based Blind SQL Injection at Low, Medium, and High. The Impossible implementation introduces multiple defensive controls: CSRF token validation, numeric validation, integer conversion, prepared statements, and integer parameter binding. The Impossible practical tests show that ordinary numeric input continues to work while non-numeric and SQL-style strings do not reach the database query because the numeric validation gate rejects them.

## Level-by-level results

### 1. Low — vulnerable

**Practical evidence:** `L01`–`L04` show the Low security setting, baseline ID `1` returning an exists message, a true Boolean condition returning exists, and a false Boolean condition returning missing.

**Source evidence:** `L05`–`L06` and `low-blind-sqli-source-analysis.md` show GET input concatenated directly into the SQL query and a row-existence check that exposes Boolean feedback.

**Finding:** Boolean-based Blind SQL Injection is demonstrated. Low practical testing, source inspection, and evidence review are complete.

### 2. Medium — vulnerable

**Practical evidence:** `M10` shows POST body `id=1 AND 1=1` returning `User ID exists in the database.`; `M11` shows `id=1 AND 1=2` returning `User ID is MISSING from the database.`. `M04`, `M06`, and `M07` provide baseline/negative context.

**Source evidence:** `M08`–`M09` show `medium.php` reading POST input, applying `mysqli_real_escape_string` in the MySQL branch, then constructing a query with the value unquoted in `WHERE user_id = $id`. The response checks row existence and displays a Boolean message.

**Finding:** The paired true/false tests demonstrate Boolean-based SQL injection in the tested MySQL lab configuration. The Medium review is complete. Note that `M05`/`M06` are a normal POST baseline pair, not the true/false injection pair; use `M10`/`M11` as the primary proof.

### 3. High — vulnerable

**Practical evidence:** `H01` confirms High security. `H02` documents the cookie-input popup and baseline. `H03` records the baseline exists message. `H06` and `H07` show true and false Boolean conditions supplied through the `id` cookie, with corresponding exists/missing messages. `H08` records HTTP 404 for the false condition; `H09` records HTTP 200 for the true condition.

**Source evidence:** `H04`–`H05` show `high.php` reading `$_COOKIE['id']` and concatenating it into the SQL query. The implementation uses `LIMIT 1` and returns different feedback for row existence; the false branch sets a 404 status and may introduce a random delay.

**Finding:** Boolean-based SQL injection is demonstrated through the cookie input in the tested MySQL configuration. The true/false response contrast and HTTP 200/404 contrast are documented. High practical testing and screenshot review are complete; the consolidated report contains the High-level findings and their practical/source evidence references. No separate missing High-level narrative is implied.

### 4. Impossible — defensive controls observed

**Practical evidence:** `I01` confirms Impossible security. `I02` records baseline ID `1` returning exists. `I05` records non-numeric `ABC` returning missing. `I08` records SQL-style input returning missing after a fresh, valid CSRF-token submission. `I09` confirms that valid numeric ID `1` still returns exists. `I06`–`I07` preserve an earlier invalid-CSRF attempt and its 302 redirect; these are retained as an inconclusive attempt, not as SQL-injection prevention evidence.

**Source evidence:** `I03`–`I04` show `impossible.php` checking the anti-CSRF token, validating numeric input with `is_numeric`, converting it with `intval`, preparing the MySQL query, binding the ID as `PDO::PARAM_INT`, and executing the statement. The SQLite branch also uses parameter binding with an integer type. The query uses `LIMIT 1`.

**Finding:** The normal numeric ID works. Non-numeric and SQL-style string inputs are rejected by the numeric-validation gate, so they do not reach the database query. The source also shows prepared statements and integer binding. Be precise: the practical SQL-style input test demonstrates rejection by numeric validation; it does not independently isolate or prove the prepared statement's behaviour because that payload is stopped before query execution. The Impossible source and practical review are complete for the tested cases.

## Evidence inventory summary

- Low: `L01`–`L06` plus the saved Low source analysis.
- Medium: `M01`–`M11` (with duplicate M01/M02 captures retained; use the clearest non-duplicate evidence in the final submission).
- High: `H01`–`H09`.
- Impossible: `I01`–`I09` (I06/I07 are explicitly inconclusive CSRF-failure evidence).


## Direct evidence links (ID-to-file map)

The short evidence IDs used in the analysis above map to these exact files in the live GitHub repository. Open each linked file to inspect the original capture.

### Low
- L01 — [Low security confirmed](../evidence/07-Blind-SQL-Injection/L01-low-security-confirmed.png)
- L02 — [Baseline ID 1 exists](../evidence/07-Blind-SQL-Injection/L02-low-baseline-id-1-exists.png)
- L03 — [True Boolean condition](../evidence/07-Blind-SQL-Injection/L03-low-true-boolean-condition.png)
- L04 — [False Boolean condition](../evidence/07-Blind-SQL-Injection/L04-low-false-boolean-condition.png)
- L05 — [Low source code, top](../evidence/07-Blind-SQL-Injection/L05-low-source-code-top.png)
- L06 — [Low source code, bottom](../evidence/07-Blind-SQL-Injection/L06-low-source-code-bottom.png)
- Supporting source analysis — [Low Blind SQLi source analysis](../evidence/07-Blind-SQL-Injection/low-blind-sqli-source-analysis.md)

### Medium
- M01 — [Medium security confirmed](../evidence/07-Blind-SQL-Injection/M01-medium-security-confirmed.png)
- M02 — [Medium user-ID dropdown](../evidence/07-Blind-SQL-Injection/M02-medium-user-id-dropdown.png)
- M03 — [Additional Medium security confirmation](../evidence/07-Blind-SQL-Injection/M03-medium-security-confirmed.png)
- M04 — [Baseline ID 4 exists](../evidence/07-Blind-SQL-Injection/M04-medium-baseline-user-id-4-exists.png)
- M05 — [Baseline Burp request](../evidence/07-Blind-SQL-Injection/M05-medium-burp-request.png)
- M06 — [Baseline Burp response](../evidence/07-Blind-SQL-Injection/M06-medium-burp-response.png)
- M07 — [False condition, ID 10 missing](../evidence/07-Blind-SQL-Injection/M07-medium-false-condition-user-id-10-missing.png)
- M08 — [Medium source code, top](../evidence/07-Blind-SQL-Injection/M08-medium-source-code-top.png)
- M09 — [Medium source code, bottom](../evidence/07-Blind-SQL-Injection/M09-medium-source-code-bottom.png)
- M10 — [True condition exists](../evidence/07-Blind-SQL-Injection/M10-medium-true-condition-exists.png)
- M11 — [False condition missing](../evidence/07-Blind-SQL-Injection/M11-medium-false-condition-missing.png)
- Historical working notes — [Low review](../evidence/07-Blind-SQL-Injection/07-blind-sqli-low-review.md), [Medium progress](../evidence/07-Blind-SQL-Injection/07-blind-sqli-medium-progress.md), [Low completion review](../evidence/07-Blind-SQL-Injection/08-blind-sqli-low-completion-review.md), [Medium completion review](../evidence/07-Blind-SQL-Injection/09-blind-sqli-medium-completion-review.md)

### High
- H01 — [High security confirmed](../evidence/07-Blind-SQL-Injection/H01-high-security-confirmed.png)
- H02 — [Cookie input and baseline](../evidence/07-Blind-SQL-Injection/H02-high-cookie-input-and-baseline.png)
- H03 — [Baseline ID exists](../evidence/07-Blind-SQL-Injection/H03-high-baseline-user-id-exists.png)
- H04 — [High source code, part 1](../evidence/07-Blind-SQL-Injection/H04-high-source-code-part1.png)
- H05 — [High source code, part 2](../evidence/07-Blind-SQL-Injection/H05-high-source-code-part2.png)
- H06 — [True Boolean condition](../evidence/07-Blind-SQL-Injection/H06-high-boolean-true-burp.png)
- H07 — [False Boolean condition](../evidence/07-Blind-SQL-Injection/H07-high-boolean-false-burp.png)
- H08 — [False condition HTTP 404](../evidence/07-Blind-SQL-Injection/H08-high-false-condition-http-404.png)
- H09 — [True condition HTTP 200](../evidence/07-Blind-SQL-Injection/H09-high-true-condition-http-200.png)

### Impossible
- I01 — [Impossible security confirmed](../evidence/07-Blind-SQL-Injection/I01-impossible-security-confirmed.png)
- I02 — [Baseline numeric ID 1](../evidence/07-Blind-SQL-Injection/I02-impossible-baseline-user-id-1.png)
- I03 — [Impossible source code, part 1](../evidence/07-Blind-SQL-Injection/I03-impossible-source-code-part1.png)
- I04 — [Impossible source code, part 2](../evidence/07-Blind-SQL-Injection/I04-impossible-source-code-part2.png)
- I05 — [Non-numeric input rejected](../evidence/07-Blind-SQL-Injection/I05-impossible-nonnumeric-input-abc.png)
- I06 — [Earlier injection attempt blocked by CSRF error](../evidence/03-CSRF/I06-injection-attempt-csrf-error-response.png) — inconclusive for SQL Injection
- I07 — [Earlier tokenless attempt redirected](../evidence/07-Blind-SQL-Injection/I07-injection-attempt-302-redirect.png) — inconclusive for SQL Injection
- I08 — [Injection-style input rejected](../evidence/07-Blind-SQL-Injection/I08-impossible-injection-style-input-rejected.png)
- I09 — [Valid numeric ID 1 works](../evidence/07-Blind-SQL-Injection/I09-impossible-valid-numeric-id-1.png)

Duplicate M01/M02 captures are retained with alternate filenames. The links above select one canonical capture per ID. I06 belongs to the CSRF evidence folder, not the Blind SQL Injection folder; the cross-folder link is intentional because that attempt failed CSRF validation before it could test SQL Injection.

## Overall conclusion

The local DVWA lab demonstrates Boolean-based Blind SQL Injection at Low, Medium, and High. The High implementation changes the input channel to a cookie and changes response behaviour, but the tested MySQL query remains injectable. Impossible adds layered controls that prevent the tested injection-style string from reaching SQL execution and uses prepared statements with integer binding.

## Completion status and remaining packaging checks

- Low: practical, source review, and evidence review complete.
- Medium: practical, source review, and evidence review complete.
- High: practical and evidence review complete; the consolidated report includes the High-level results and evidence references.
- Impossible: practical and source review complete; inconclusive CSRF screenshots correctly labeled.
- Chapter 7: technical review is complete for the captured evidence. Before calling the assignment submission-ready, verify that the required final document format, title/cover details, and any instructor-specific submission requirements are satisfied. No evidence here establishes those external submission requirements.

## Evidence integrity notes

Do not claim that the earlier Impossible injection attempt (I06/I07) tested SQL protections: it failed CSRF validation. Do not describe M05/M06 as an injection test: they show a normal POST baseline. Do not claim the Impossible prepared statement was independently challenged by a payload that passed numeric validation; the SQL-style string was rejected before the query. These distinctions preserve what the screenshots actually demonstrate.