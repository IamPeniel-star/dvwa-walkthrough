# CSRF Medium-Level Referer Test — Evidence Addendum

**Assignment:** 4 — DVWA  
**Chapter:** Cross-Site Request Forgery (CSRF)  
**Target:** `http://127.0.0.1:42001`  
**Security level:** Medium  
**Test date:** 27 November 2026

## Purpose

Test whether the Medium-level password-change action rejects a request when the browser sends no `Referer` header.

## Evidence and observations

1. `21-medium-csrf-legitimate-password-change-network-capture.png` records a successful baseline GET request with `password_new=pass`, `password_conf=pass`, and `Change=Change`. The page displayed `Password Changed.`.
2. `22-medium-csrf-request-referer-header.png` records the baseline request's `Referer` header pointing to `http://127.0.0.1:42001/vulnerabilities/csrf/`.
3. `24-medium-csrf-request-without-referer-header.png` records a subsequent GET request with the same password-change parameters. The visible Request Headers section contains no `Referer` header. The request returned HTTP `200 OK`.
4. The operator reported that the DVWA page displayed `Password Changed.` after this no-Referer request.
5. The operator then used DVWA's **Test Credentials** control and confirmed that the password `pass` worked.

## Finding

The Medium-level password-change action succeeded in a same-session request for which the captured request headers contained no `Referer` header. The resulting credential was independently confirmed using Test Credentials. This is evidence that the observed Medium-level Referer check did not prevent this no-Referer request from changing the password.

## Evidence limitations

- The screenshot of the no-Referer request visibly establishes the request parameters, absence of a Referer header, and HTTP `200 OK`; it does not itself show the `Password Changed.` message. That success message and the subsequent credential check were confirmed by the operator during the live test.
- This test demonstrates acceptance of a request without a Referer header in the authenticated local lab session. It does not by itself demonstrate a complete cross-origin attacker-controlled page or browser-based CSRF exploit.
- Do not interpret HTTP `200 OK` alone as proof of a password change; the success message and independent Test Credentials check are the corroborating observations.

## Conclusion

Record the Medium-level Referer control as ineffective against the tested no-Referer request. Preserve the distinction between the screenshot evidence and the operator-confirmed page result and credential verification.
