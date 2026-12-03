# DVWA — Blind SQL Injection: Medium

## Evidence captured and saved

This folder records the Medium-level work completed so far. The original uploaded screenshots were preserved; renamed copies are used for the organized evidence set.

| Evidence file | What it documents |
|---|---|
| `M03-medium-security-confirmed.png` | DVWA security level set to Medium |
| `M04-medium-baseline-user-id-4-exists.png` | Normal valid User ID baseline response |
| `M05-medium-burp-request.png` | Burp Suite request capture for the Medium page |
| `M06-medium-burp-response.png` | Burp Suite response capture |
| `M07-medium-false-condition-user-id-10-missing.png` | Invalid/nonexistent ID returns the missing-user message |
| `M08-medium-source-code-top.png` | Upper portion of `vulnerabilities/sqli_blind/source/medium.php` |
| `M09-medium-source-code-bottom.png` | Lower portion of the Medium source code, including result handling and feedback |
| `M10-medium-true-condition-exists.png` | Burp Repeater true Boolean condition: `id=1 AND 1=1`; response says the User ID exists |
| `M11-medium-false-condition-missing.png` | Burp Repeater false Boolean condition: `id=1 AND 1=2`; response says the User ID is missing |

## Technical observations

- The Medium page submits the User ID through a POST request.
- The input is handled as an integer using `mysqli_real_escape_string` in the displayed MySQL branch, and the query is constructed without surrounding quotes: `... WHERE user_id = $id`.
- The response is Boolean: it reports whether a matching row exists, rather than displaying the user's first and last name.
- The true and false Repeater tests produce different application messages, confirming the Boolean response behavior for these test conditions.
- The source code also shows a SQLite branch using the query API and a row-existence check.

## Status

- Low: previously documented in `01-Low` with security setting, baseline, true-condition and false-condition evidence.
- Medium: evidence captured and organized here. The core true/false Boolean checks and source inspection are recorded. Review the saved screenshots as a set before marking the level fully submission-ready.
- High and Impossible: not yet completed in this sequence.

## Remaining Medium review

1. Confirm the saved request/response captures visibly show the exact POST body and the matching Boolean result.
2. Confirm whether the assignment requires an explicit Medium-level source comparison or a written explanation of the integer conversion and query construction.
3. Only after that review, proceed to High.

## Scope and safety

Testing was performed against the local DVWA lab at `127.0.0.1:42001`.
