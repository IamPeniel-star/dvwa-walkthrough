# DVWA — Blind SQL Injection (Medium): Completion Review

## Review date
3 December 2026

## Evidence inventory reviewed

| Evidence | What it shows | Review |
|---|---|---|
| `M01-medium-security-confirmed.png` and duplicate `M01-medium-security-confirmed(1).png` | Medium security setting | Duplicate captures retained; use the clearest copy in the final report |
| `M02-medium-user-id-dropdown.png` and `M02-medium-dropdown-input-options.png` | Medium page input/dropdown interface | Supporting interface evidence; not injection proof |
| `M03-medium-security-confirmed.png` | Medium security confirmation | Present |
| `M04-medium-baseline-user-id-4-exists.png` | Baseline ID 4 returns the exists message | Present |
| `M05-medium-burp-request.png` | Normal POST request with an empty ID field | Supporting request capture only; not a Boolean injection test |
| `M06-medium-burp-response.png` | Response to the normal POST request; exists message | Supporting baseline capture |
| `M07-medium-false-condition-user-id-10-missing.png` | A non-existing ID returns the missing message | Supporting negative/baseline case |
| `M08-medium-source-code-top.png` | `medium.php` MySQL branch and query construction | Present and legible |
| `M09-medium-source-code-bottom.png` | Remaining database handling and Boolean feedback | Present and legible |
| `M10-medium-true-condition-exists.png` | POST body `id=1 AND 1=1`; response says ID exists | Clear true-condition evidence |
| `M11-medium-false-condition-missing.png` | POST body `id=1 AND 1=2`; response says ID is missing | Clear false-condition evidence |

## Source-code observations

The displayed MySQL branch reads the identifier from `$_POST['id']`, applies `mysqli_real_escape_string`, then builds a query using the resulting value without surrounding SQL quotes: `WHERE user_id = $id`. The response logic checks whether the query returned any rows and displays an exists/missing message. The SQLite branch also constructs a query using the supplied identifier.

Escaping the value does not make this query safe in the demonstrated numeric context: the true and false Boolean expressions are submitted as POST data and produce different application responses. The source screenshots and the practical results are consistent with the observed behaviour.

## Practical review outcome

**Medium Boolean-based SQL injection: demonstrated.** The strongest evidence is the paired Burp Repeater captures M10 and M11. The normal POST request/response pair M05/M06 is only a baseline capture and should not be mislabeled as an injection test.

## Documentation decision

The Medium evidence set is sufficient for the practical true/false demonstration and source-code explanation. The original progress note's request for review is now satisfied. Keep the duplicate M01/M02 files but avoid inserting redundant copies into the final report.

**Medium practical demonstration: COMPLETE.**  
**Medium source-code review: COMPLETE.**  
**Medium evidence review: COMPLETE.**
