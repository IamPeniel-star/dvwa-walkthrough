# DVWA — Blind SQL Injection (Low): Completion Review

## Review date
3 December 2026

## Practical evidence
The Low practical demonstration is complete and the four existing screenshots are retained in `01-Low`:

- `L01-low-security-confirmed.png` — Low security setting
- `L02-low-baseline-id-1-exists.png` — baseline ID 1 returns the exists message
- `L03-low-true-boolean-condition.png` — true condition returns the exists message
- `L04-low-false-boolean-condition.png` — false condition returns the missing message

No retake is indicated by this review.

## Source-code evidence and analysis
The two source screenshots and source analysis have now been saved in `05-Source-Code-Analysis`:

- `L05-low-source-code-top.png`
- `L06-low-source-code-bottom.png`
- `low-blind-sqli-source-analysis.md`

The inspected `low.php` source reads the ID from the GET request, concatenates it directly into the SQL query, checks whether any row was returned, and reports only whether the ID exists. This source behaviour explains the Boolean response observed in the practical true/false tests.

## Completion decision

**Low practical demonstration: COMPLETE.**  
**Low source-code inspection: COMPLETE.**  
**Low documentation/evidence: COMPLETE for the work reviewed here.**

The Low-level findings are ready to be included in the consolidated Blind SQL Injection report. This completion decision is limited to the Low-level evidence and source code reviewed; it does not mark Medium, High, or Impossible complete.
