# DVWA — Blind SQL Injection (Low): Source-Code Analysis

## Source inspected
`vulnerabilities/sqli_blind/source/low.php`  
The saved source screenshots show the upper and lower portions of the Low-level PHP implementation.

## Observations from the displayed source

1. **GET input:** The handler checks `isset($_GET['Submit'])` and reads the supplied identifier from `$_GET['id']`.
2. **Direct query construction:** In the MySQL branch, the query is assembled as:
   `SELECT first_name, last_name FROM users WHERE user_id = '$id';`
   The supplied `$id` is inserted directly into the SQL string. The displayed code does not apply input escaping or use a parameterized/prepared statement before executing the query.
3. **Database result handling:** The MySQL branch executes the query and checks whether the result contains at least one row using `mysqli_num_rows($result) > 0`. The SQLite branch similarly executes a query and checks whether a row was returned.
4. **Boolean-only feedback:** The page does not display the selected user's first and last name. It displays either `User ID exists in the database.` or `User ID is MISSING from the database.` The false branch also sets a 404 response status.
5. **Why this is blind SQL injection:** The application reveals the result of the database condition through a limited true/false message rather than returning the queried record. An attacker can infer whether a condition is true by observing which message appears.

## Correlation with the practical evidence

The saved Low practical screenshots show:
- Baseline ID `1`: the application reports that the ID exists.
- True Boolean condition: the application continues to report that the ID exists.
- False Boolean condition: the application reports that the ID is missing.

The contrasting true/false responses are consistent with the source's row-existence check and demonstrate Boolean-based Blind SQL Injection behaviour in the local DVWA lab.

## Finding

**Low is vulnerable.** User-controlled input is concatenated directly into a SQL query, and the application exposes a Boolean indication of whether a matching row exists. The absence of parameterized queries and safe input handling permits SQL syntax to alter the database condition.

## Recommended remediation

Use parameterized/prepared statements, validate the identifier as an integer, and avoid constructing SQL statements by concatenating request data. Return consistent application responses that do not disclose database-condition details.

## Evidence files

- `L05-low-source-code-top.png`
- `L06-low-source-code-bottom.png`

## Scope

The source belongs to the local DVWA training application. This analysis documents the supplied screenshots and the observed Low-level lab behaviour; it does not claim testing against any external system.
