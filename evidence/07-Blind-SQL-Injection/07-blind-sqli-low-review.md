# DVWA — Blind SQL Injection (Low): Evidence Review

## Review outcome

**Practical Low-level boolean-based test: demonstrated by the saved evidence.** The four screenshots in `01-Low` form a coherent sequence: security level, baseline positive response, true-condition response, and false-condition response.

## Evidence inventory

| Evidence | What it shows | Review |
|---|---|---|
| `L01-low-security-confirmed.png` | DVWA Security page confirms the security level is `low`. | Present and legible |
| `L02-low-baseline-id-1-exists.png` | Blind SQL Injection page with User ID `1`; response says `User ID exists in the database.` | Present; establishes baseline |
| `L03-low-true-boolean-condition.png` | Request URL contains a true boolean condition (`1' AND '1'='1`); response remains `User ID exists in the database.` | Present; consistent with true condition |
| `L04-low-false-boolean-condition.png` | Request URL contains a false boolean condition (`1' AND '1'='2`); response says `User ID is MISSING from the database.` | Present; clear contrasting result |

## Finding

The contrasting application messages for the true and false conditions demonstrate boolean-based blind SQL injection behavior at Low security. The baseline screenshot also confirms that the ordinary test value returns an existing-user response.

## Gaps / next steps

- The `05-Source-Code-Analysis` folder is currently empty. Source-code evidence and its explanation have not yet been saved.
- No Low-level final report was present in the `06-Report` folder before this review. This review note is the first saved Low review record.
- Keep the four existing screenshots as the core practical evidence. No retake is indicated by this review.

## Status

**Low practical demonstration: evidence-complete.**  
**Low source-code analysis and consolidated write-up: pending.**  
**Overall Low level: not yet marked fully submission-ready until those documentation items are completed.**
