# Chapter 1 — DVWA Setup and Environment

## Objective
Record the local Damn Vulnerable Web Application (DVWA) environment used for Assignment 4 and establish the baseline application/security configuration before the vulnerability exercises.

## Environment recorded in the saved evidence
- Application: Damn Vulnerable Web Application (DVWA)
- Target: `http://127.0.0.1:42001`
- Host/lab environment: Kali Linux virtual machine
- Account shown: DVWA `admin`
- Security setting shown in the setup captures: `Low`

## Evidence inventory
All three setup screenshots are retained in `/Assignment 4 - DVWA/01-Setup/`:

1. `01-security-level-low.png` — DVWA security page showing Low.
2. `02-dvwa-dashboard-admin-login-impossible.png` — authenticated DVWA dashboard/admin session with the Impossible security setting visible in the capture.
3. `03-dvwa-security-level-low-confirmed.png` — security page confirming Low.

## Evidence interpretation and limitation
The captures document the local application, an authenticated admin dashboard, and the Low security setting. The second screenshot's filename indicates an Impossible setting while the other two show Low; this is not necessarily a contradiction because security level was changed during the work. It does mean the screenshots should be understood as separate points in the setup/testing sequence, not as proof that the security level was simultaneously both Low and Impossible.

The available setup folder does not contain a separate installation log, database-configuration record, or full environment specification. This report therefore records only what the retained screenshots and the established lab target support. It does not claim a fresh installation or independently tested configuration beyond those records.

## Setup status
**Setup evidence documented.** The original screenshots are preserved. No new practical setup exercise is required solely to create this report.
