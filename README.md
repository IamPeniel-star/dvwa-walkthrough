# DVWA Security Assessment & Walkthrough

A structured, evidence-led walkthrough of the Damn Vulnerable Web Application (DVWA), covering setup and six vulnerability classes across the application's Low, Medium, High, and Impossible security levels.

> **Scope and authorization:** All practical testing documented here was performed against a local DVWA instance at `http://127.0.0.1:42001` in a Kali Linux virtual machine. This repository is an educational lab report, not guidance to test systems without explicit authorization.

## Contents

| Chapter | Topic | Report |
|---|---|---|
| 01 | Lab setup and environment | [Setup report](docs/01-setup-report.md) |
| 02 | Command Injection | [Chapter report](docs/02-command-injection.md) |
| 03 | Cross-Site Request Forgery (CSRF) | [Reconciled report](docs/03-csrf-reconciled-report.md) |
| 04 | Reflected Cross-Site Scripting (XSS) | [Chapter report](docs/04-reflected-xss.md) |
| 05 | File Inclusion | [Chapter report](docs/05-file-inclusion.md) |
| 06 | SQL Injection | [Chapter report](docs/06-sql-injection-report.md) |
| 07 | Blind SQL Injection | [Chapter report](docs/07-blind-sql-injection.md) |

The [submission index](docs/00-submission-index.md) identifies the authoritative report for each chapter, explains evidence qualifications, and records remaining external submission checks.

## Assessment approach

Each chapter distinguishes:
- **Observed behaviour** from source-code interpretation.
- Results at each security level.
- Evidence limitations and unverified observations.
- Defensive recommendations and security lessons.

A blank response, HTTP status code, or source-code weakness is not automatically treated as proof of successful exploitation. Findings are limited to the inputs and screenshots recorded in the reports.

## Evidence status

The chapter reports identify the original screenshot filenames and distinguish primary proof from contextual or inconclusive captures. The source screenshots are preserved in the working Library package but are **not included in this initial GitHub publication**. The repository currently contains the reports and submission index only; do not interpret a filename reference as an uploaded image. Evidence files should be added under `evidence/` in chapter/security-level folders before treating this repository as a complete evidence archive.

## Responsible use

Use DVWA only in an isolated lab or another environment for which you have explicit authorization. Do not use these exercises against public targets or systems belonging to others.

## Status

The reports reflect the reviewed local test evidence as of **3 December 2026**. Repository publication does not imply instructor acceptance or grading.
