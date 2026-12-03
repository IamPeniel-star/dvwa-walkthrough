# Chapter 1 — DVWA Setup and Environment

## Objective
Record the local Damn Vulnerable Web Application (DVWA) environment used for Assignment 4 and establish the baseline application/security configuration before the vulnerability exercises.

## Environment recorded in the saved evidence
- Application: Damn Vulnerable Web Application (DVWA)
- Target: `http://127.0.0.1:42001`
- Host/lab environment: Kali Linux virtual machine
- Account shown: DVWA `admin`
- Security setting shown in the primary setup captures: `Low`

## Evidence inventory
The dedicated GitHub Setup folder contains five screenshots:

1. [01-security-level-low.png](../evidence/01-Setup/01-security-level-low.png) — DVWA security page showing Low.
2. [02-dvwa-dashboard-admin-login-impossible.png](../evidence/01-Setup/02-dvwa-dashboard-admin-login-impossible.png) — authenticated DVWA dashboard/admin session with the Impossible security setting visible in the capture.
3. [03-dvwa-security-level-low-confirmed.png](../evidence/01-Setup/03-dvwa-security-level-low-confirmed.png) — security page confirming Low.
4. [10-nginx-vhost-directory-listing.png](../evidence/01-Setup/10-nginx-vhost-directory-listing.png) — supporting Nginx virtual-host configuration evidence.
5. [11-dvwa-nginx-vhost-configuration.png](../evidence/01-Setup/11-dvwa-nginx-vhost-configuration.png) — supporting Nginx virtual-host configuration evidence.

The first three are the primary dashboard/security-state captures. The two Nginx screenshots are retained as supporting environment evidence; they are not proof of a complete installation process.

## Evidence interpretation and limitation
The captures document the local application, an authenticated admin dashboard, the Low security setting, and supporting Nginx virtual-host configuration. The second screenshot's filename indicates an Impossible setting while the other two show Low; this is not necessarily a contradiction because security level was changed during the work. They should be understood as separate points in the setup/testing sequence, not as proof that the security level was simultaneously both Low and Impossible.

The available Setup folder does not contain a separate installation log, database-configuration record, or full environment specification. This report records only what the retained screenshots support. It does not claim a fresh installation or independently tested configuration beyond those records.

## Setup status
**Setup evidence documented.** Three primary setup screenshots and two supporting Nginx captures are preserved. No new practical setup exercise is required solely to create this report.
