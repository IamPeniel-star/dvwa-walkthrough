# DVWA Security Assessment

**Assignment 4 — Web Application Security Testing**

This repository presents a controlled assessment of Damn Vulnerable Web Application (DVWA), conducted in an isolated Kali Linux lab.

## Primary report

**[Security Assessment of DVWA — Integrated Technical Report](docs/assignment-report.md)**

The report presents the assessment objectives, experimental environment, methodology, findings across six vulnerability classes and four security levels, cross-module discussion, limitations, recommendations and conclusion.

## Supporting material

- [Detailed chapter reports](docs/) — procedures, source-code observations and chapter-specific findings.
- [Assessment evidence](evidence/) — original screenshots and supporting captures organized by topic.

## Scope

The assessment covers Command Injection, CSRF, Reflected XSS, File Inclusion, SQL Injection and Blind SQL Injection at DVWA's Low, Medium, High and Impossible security levels. Testing was performed only against the local lab target at `http://127.0.0.1:42001`.

## Responsible use

DVWA is intentionally vulnerable training software. Keep the environment isolated and perform testing only on systems for which explicit authorization has been granted.
