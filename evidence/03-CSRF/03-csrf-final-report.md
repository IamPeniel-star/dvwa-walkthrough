# DVWA — CSRF Testing Report

**Assignment:** 4 — Damn Vulnerable Web Application (DVWA)  
**Chapter:** Cross-Site Request Forgery (CSRF)  
**Target:** `http://127.0.0.1:42001`  
**Account used:** DVWA `admin` session  
**Test date:** 27 November 2026  
**Scope:** Local DVWA instance only

## 1. Objective

Compare the CSRF behaviour at DVWA security levels Low, Medium, High, and Impossible by exercising the password-change function, inspecting relevant source code, and checking whether the account remained accessible after tests.

## 2. Method

For each level, the password-change form and relevant source were inspected where available. Legitimate password-change flows were tested using the current lab password. Where a tokenless comparison was attempted, the request and resulting page were inspected. The Test Credentials control was used to verify account access after sensitive tests.

No external systems were targeted.

## 3. Results by security level

### 3.1 Low

**Observed evidence**
- The Low-level password-change form was captured.
- A password-change confirmation was captured.
- Test Credentials was used to validate the account after the change.

**Finding**
The observed Low-level flow allowed a password change without an effective CSRF defence being demonstrated in the lab.

**Evidence folder:** `02-CSRF/`

### 3.2 Medium

**Source-code observation**
The Medium source checks whether the HTTP `Referer` contains the server name before proceeding with the password update. It also checks that the new password fields match.

**Runtime observation**
- The Medium-level form and source were captured.
- A legitimate password change produced a success confirmation.
- Test Credentials accepted the changed password.

**Finding**
The implementation relies on Referer validation rather than the dedicated session-token mechanism observed at High and Impossible. The legitimate flow was verified; a separate controlled forged-request rejection test is not documented in the available evidence.

**Evidence folder:** `02-CSRF/`

### 3.3 High

**Source-code observation**
- The form includes a hidden `user_token`.
- The High source calls `checkToken()` with the submitted token and the session token.
- The token-check function compares the submitted token with the session token and redirects when validation fails.

**Runtime observations**
- A legitimate GET request containing `password_new`, `password_conf`, `Change`, and `user_token` returned `200 OK` and displayed `Password Changed.`
- A controlled request with `password_new`, `password_conf`, and `Change`, but without `user_token`, returned a page without the `Password Changed.` confirmation.
- Test Credentials accepted the restored lab password after the tokenless comparison.

**Earlier anomalous observation**
An earlier exploratory attempt appeared to change the password to a temporary test value after a URL edit that was believed to have removed the token. The exact original request was not retained in a way that allowed it to be reconciled with the source-code check. The later controlled comparison did not reproduce that outcome. Therefore, this earlier observation is recorded as an unresolved anomaly, not as a confirmed High-level CSRF bypass.

**Finding**
The controlled High-level comparison is consistent with token validation rejecting a request without `user_token`. The earlier anomaly remains unverified.

**Evidence folders:** `02-CSRF/` and `03-CSRF/High/`

### 3.4 Impossible

**Source-code observation**
The Impossible source:
- validates the submitted CSRF token against the session token;
- retrieves the current password and verifies it against the logged-in user's stored password;
- requires the two new-password values to match;
- uses prepared statements and bound parameters for the database lookup and update; and
- calls `generateSessionToken()` after processing.

**Runtime observations**
- The form requires Current password, New password, and Confirm new password.
- A legitimate request using the current password in all three fields displayed `Password Changed.`
- Test Credentials accepted the account password afterward.
- A tokenless URL replay was attempted by removing the final `user_token` parameter from a copied request URL. Firefox returned to the clean CSRF page and the URL query string was no longer visible. The original replay's complete request/response details were not captured clearly enough to prove from the Network record alone exactly how the server handled it.
- Test Credentials accepted the restored password after the attempt.

**Finding**
The source code clearly implements multiple protections. The legitimate password-change path was verified. The tokenless replay's redirect/reset behaviour is consistent with token validation, but the available runtime capture is insufficient to claim a fully verified tokenless rejection at the HTTP request level.

**Evidence folder:** `03-CSRF/Impossible/`

## 4. Overall comparison

| Level | Protection observed in source/runtime | Runtime conclusion |
|---|---|---|
| Low | No effective CSRF defence demonstrated | Password change observed |
| Medium | HTTP Referer validation | Legitimate password change verified |
| High | Session-based CSRF token validation | Controlled tokenless comparison did not show a successful change |
| Impossible | CSRF token, current-password verification, matching new-password fields, prepared statements, token regeneration | Legitimate change verified; tokenless replay redirect observed, but exact request/response evidence is incomplete |

## 5. Account integrity

The Test Credentials control accepted the restored lab password after the controlled High-level tokenless comparison and after the Impossible-level tokenless replay attempt. The legitimate Impossible-level same-password test also succeeded. No account lockout or loss of access was observed.

The temporary test password used during the earlier anomalous High-level attempt was subsequently replaced with the original lab password, and that restored password was accepted by Test Credentials.

## 6. Limitations and evidence quality

1. The earlier High-level tokenless result could not be reconciled with the retained request details. It is explicitly treated as unverified.
2. The controlled High-level tokenless test has clearer evidence: the request parameters omit `user_token`, the response page lacks the success confirmation, and the account check succeeds with the restored password.
3. For Impossible, the browser visibly returned to a clean URL after the tokenless replay, but the original replay's request and response were not captured in sufficient detail to make a definitive HTTP-level rejection claim.
4. The Medium-level evidence demonstrates Referer validation in source and a successful legitimate change; it does not document a complete forged-request test.
5. HTTP `200 OK` alone is not evidence that a password update succeeded. A success message and independent credential check provide stronger confirmation.

## 7. Conclusion

The lab demonstrated increasing CSRF protections across DVWA's security levels. Low permitted the observed password-change flow without effective protection; Medium used Referer validation; High used a session-based CSRF token; and Impossible combined token validation with current-password verification, matching new-password checks, prepared SQL statements, and token regeneration.

The strongest verified runtime comparison is at High: a valid-token request succeeded, while the controlled tokenless request did not display a password-change success confirmation and the account remained accessible with the restored password. At Impossible, source-code protections and the legitimate change flow are verified, while the tokenless replay's exact server response remains a documented evidence limitation.

**Status:** Findings consolidated. Before submission, reconcile the two CSRF evidence folders (`02-CSRF` and `03-CSRF`) and ensure the screenshots accompany this report.
