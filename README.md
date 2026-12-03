# DVWA Security Assessment & Walkthrough

A structured, evidence-led walkthrough of the Damn Vulnerable Web Application (DVWA), covering setup and six vulnerability classes across Low, Medium, High, and Impossible security levels.

> **Scope and authorization:** All practical testing documented here was performed against a local DVWA instance at http://127.0.0.1:42001 in a Kali Linux virtual machine. This repository is an educational lab report, not guidance to test systems without explicit authorization.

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

Each chapter distinguishes observed behaviour from source-code interpretation, records results by security level, discloses evidence limitations and unverified observations, and provides defensive recommendations. A blank response, HTTP status code, or source-code weakness is not automatically treated as proof of successful exploitation.

## Evidence package

The complete retained evidence collection is committed as [the full evidence ZIP](evidence/dvwa-assignment-4-full-evidence.zip). It contains 252 files materialized from the Assignment 4 Library package (228 images and 24 supporting documents), plus a root manifest with file sizes and SHA-256 hashes.

**Packaging detail:** the archive stores the materialized files together under its evidence directory rather than recreating the original chapter-folder hierarchy. Filenames are unique within the archive, and the manifest records every archive path, size, and hash. The ZIP is a complete downloadable evidence bundle, but screenshots are not yet individually browsable as chapter folders in GitHub. See [Evidence package notes](evidence/README.md) and the [chapter evidence register](docs/08-evidence-register.md) for filename-level cross-checks and known limitations.

The ZIP's presence in GitHub has been verified. Its upload does not, by itself, verify that every screenshot cited by every report is readable in a final exported submission.

## Responsible use

Use DVWA only in an isolated lab or another environment for which you have explicit authorization. Do not use these exercises against public targets or systems belonging to others.

## Status

The reports reflect the reviewed local test evidence as of **3 December 2026**. Repository publication and evidence upload do not imply instructor acceptance or grading.
