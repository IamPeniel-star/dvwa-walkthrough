# Assessment Evidence

This directory contains the screenshots and supporting material used by the DVWA assessment reports.

## Navigate by chapter

- [01 — Setup](01-Setup/)
- [02 — Command Injection](02-Command-Injection/)
- [03 — CSRF](03-CSRF/)
- [04 — Reflected XSS](04-Reflected-XSS/)
- [05 — File Inclusion](05-File-Inclusion/)
- [06 — SQL Injection](06-SQL-Injection/)
- [07 — Blind SQL Injection](07-Blind-SQL-Injection/)
- [00 — General and Shared](00-General-and-Shared/)

## How to use the evidence

1. Start with the relevant [chapter report](../docs/).
2. Follow the evidence references in that report to inspect the original capture.
3. Compare the exact input, request context and observed result before accepting the report's interpretation.
4. Treat supporting source-code captures as implementation context, not as proof that a particular exploit succeeded.

Some captures document unsuccessful, inconclusive or baseline tests. Their presence does not imply successful exploitation. The reports state the limits of each conclusion.

The [manifest](MANIFEST.md) preserves source-archive provenance for the organized evidence package. It is not a substitute for the chapter reports or their interpretation.

## Handling and safety

Keep the lab isolated and do not publish real credentials, session tokens or other secrets in screenshots. Preserve original captures when making edited or annotated copies, and clearly distinguish any derived image from the original.
