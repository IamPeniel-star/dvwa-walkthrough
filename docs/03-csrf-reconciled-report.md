# DVWA — CSRF Testing Report

**Assignment:** 4 — Damn Vulnerable Web Application (DVWA)  
**Chapter:** Cross-Site Request Forgery (CSRF)  
**Target:** `http://127.0.0.1:42001`  
**Account used:** DVWA `admin` session  
**Test date:** 27 November 2026  
**Scope:** Local DVWA instance only

## 1. Objective

Compare the CSRF behaviour at DVWA security levels Low, Medium, High, and Impossible by exercising the password-change function, inspecting relevant source code, and checking account access after tests.

## 2. Method

The password-change form and relevant source were inspected at each level where evidence was available. Legitimate password-change requests and controlled request variations were tested. The Test Credentials control was used to independently verify account passwords after sensitive tests. No external systems were targeted.

## 3. Results by security level

### 3.1 Low

**Observed evidence**
- The Low-level password-change form was captured.
- A password-change confirmation was captured.
- Test Credentials was used to validate the account after the change.

**Finding**

The observed Low-level flow allowed a password change without an effective CSRF defence being demonstrated in this lab.

**Evidence location:** `/Assignment 4 - DVWA/02-CSRF/`

### 3.2 Medium

**Source-code observation**

The Medium source checks whether the HTTP `Referer` contains the server name before proceeding with the password update. It also checks that the new-password fields match.

**Runtime observations**
- A normal GET request with a same-origin Referer changed the password and displayed `Password Changed.`; the request used `password_new=pass`, `password_conf=pass`, and `Change=Change`.
- A second GET request with the same password parameters was entered directly in a new browser tab. Its captured request headers contained no `Referer` header (`Sec-Fetch-Site: none`). The page displayed `Password Changed.`.
- Test Credentials independently accepted the changed password `pass`.
- The original lab password was subsequently restored through the password-change form, and Test Credentials displayed `Valid password for 'admin'` for the restored credential.

**Finding**

The source contains a Referer-based check, but the controlled runtime request without a Referer still changed the password. This demonstrates that the Referer check did not block the tested request. This is a demonstrated Referer-check bypass in the local lab; it does not by itself prove every possible cross-origin attack path.

**Evidence location:** `/Assignment 4 - DVWA/02-CSRF/`

Relevant evidence:
- [08-csrf-medium-source-code.png](../evidence/03-CSRF/08-csrf-medium-source-code.png)
- [21-medium-csrf-legitimate-password-change-network-capture.png](../evidence/03-CSRF/21-medium-csrf-legitimate-password-change-network-capture.png)
- [22-medium-csrf-request-referer-header.png](../evidence/03-CSRF/22-medium-csrf-request-referer-header.png)
- [24-medium-csrf-request-without-referer-header.png](../evidence/03-CSRF/24-medium-csrf-request-without-referer-header.png)
- [25-medium-csrf-original-password-restoration-verified.png](../evidence/03-CSRF/25-medium-csrf-original-password-restoration-verified.png)

[23-medium-csrf-edit-resend-referer-header-control.png](../evidence/03-CSRF/23-medium-csrf-edit-resend-referer-header-control.png) records the unsuccessful attempt to alter the Referer header through Firefox's Edit and Resend interface; it is contextual evidence, not proof of the bypass.

### 3.3 High

**Source-code observation**
- The form includes a hidden `user_token`.
- The High source calls `checkToken()` with the submitted token and the session token.
- The token-check function compares the submitted token with the session token and redirects when validation fails.

**Runtime observations**
- A legitimate GET request containing `password_new`, `password_conf`, `Change`, and `user_token` returned `200 OK` and displayed `Password Changed.`.
- A controlled request with `password_new`, `password_conf`, and `Change`, but without `user_token`, returned a page without the `Password Changed.` confirmation.
- Test Credentials accepted the restored lab password after the tokenless comparison.

**Earlier anomalous observation**

An earlier exploratory attempt appeared to change the password to a temporary test value after a URL edit that was believed to have removed the token. The exact original request was not retained in a way that allowed it to be reconciled with the source-code check. The later controlled comparison did not reproduce that outcome. This earlier observation remains an unresolved anomaly, not a confirmed High-level CSRF bypass.

**Finding**

The controlled High-level comparison is consistent with token validation rejecting a request without `user_token`. The earlier anomaly remains unverified.

**Evidence locations:** `/Assignment 4 - DVWA/02-CSRF/` and `/Assignment 4 - DVWA/03-CSRF/High/`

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
- A legitimate password-change request using the then-current password in all three fields displayed `Password Changed.`. In the captured test, the current password was `word` and the new password was `test`.
- Test Credentials independently accepted `test` for the `admin` account.
- The original lab password was then restored using `test` as the current password. Test Credentials subsequently confirmed that the original lab password worked again.
- A separate tokenless URL replay was then performed without `user_token`, using the original lab password in the three password parameters.
- Firefox's Network panel captured the tokenless request as HTTP `302 Found`. Its response included `Location: index.php`. The browser then followed with a separate request to `index.php`, which returned `200 OK`.
- The browser displayed the clean CSRF page after the redirect. No password-change success message was observed for this tokenless replay.
- The original lab password had already been restored and verified before this final tokenless replay; no password change was intended in the replay.

**Finding**

The source code implements multiple protections. The final controlled tokenless replay is supported by direct Network evidence: the request returned `302 Found` with `Location: index.php`, followed by a `200 OK` request to the clean page. This behaviour is consistent with the missing/invalid token being rejected by the token-validation logic. The redirect alone does not prove the precise internal reason for the redirect, so the conclusion is based on the combination of the source-code validation and the captured tokenless request/response sequence.

**Evidence location:** `/Assignment 4 - DVWA/03-CSRF/Impossible/`

Relevant evidence:
- [07-impossible-csrf-form-network-ready.png](../evidence/03-CSRF/07-impossible-csrf-form-network-ready.png)
- [08-impossible-csrf-valid-password-change-network-result.png](../evidence/03-CSRF/08-impossible-csrf-valid-password-change-network-result.png)
- [09-impossible-csrf-test-credentials-popup.png](../evidence/03-CSRF/09-impossible-csrf-test-credentials-popup.png)
- [10-impossible-csrf-tokenless-replay-network-redirect.png](../evidence/03-CSRF/10-impossible-csrf-tokenless-replay-network-redirect.png)
- [11-impossible-csrf-tokenless-302-location-header.png](../evidence/03-CSRF/11-impossible-csrf-tokenless-302-location-header.png)
- [01-csrf-impossible-source-validation.png](../evidence/03-CSRF/01-csrf-impossible-source-validation.png)
- [02-csrf-impossible-source-update-and-token-rotation.png](../evidence/03-CSRF/02-csrf-impossible-source-update-and-token-rotation.png)

## 4. Overall comparison

| Level | Protection observed in source/runtime | Runtime conclusion |
|---|---|---|
| Low | No effective CSRF defence demonstrated | Password change observed |
| Medium | HTTP Referer validation in source | Request without Referer changed password; credential check confirmed it; original password restored and verified |
| High | Session-based CSRF token validation | Controlled tokenless comparison did not show a successful change |
| Impossible | CSRF token, current-password verification, matching new-password fields, prepared statements, token regeneration | Tokenless request returned `302 Found` with `Location: index.php`, followed by `200 OK`; consistent with token-validation rejection |

## 5. Account integrity

After the Medium-level Referer test, the original lab password was restored and Test Credentials displayed `Valid password for 'admin'`. At Impossible, the temporary test password `test` was independently verified, then replaced with the original lab password and verified again. The final tokenless replay was performed after restoration. No account lockout or loss of access was reported.

## 6. Limitations and evidence quality

1. The earlier High-level tokenless result could not be reconciled with retained request details and remains unverified.
2. The controlled High-level tokenless test has clearer evidence: the request parameters omit `user_token`, the response page lacks the success confirmation, and the account check succeeds with the restored password.
3. At Impossible, the final tokenless replay's `302 Found` response and `Location: index.php` header are now captured directly. This establishes the redirect sequence; attribution of the redirect to token validation is supported by the inspected source, not by the status code alone.
4. At Medium, the no-Referer request and successful password change are supported by the user's observation and independent Test Credentials confirmation. The screenshot captures the request headers without a Referer; the success message was confirmed by the user, and the account check screenshot verifies the changed credential. The no-Referer request screenshot itself does not show the page's success message.
5. HTTP `200 OK` alone is not evidence that a password update succeeded. A success message and independent credential check provide stronger confirmation.

## 7. Conclusion

The lab demonstrated different CSRF protections across DVWA's security levels. Low permitted the observed password-change flow without effective protection; Medium used a Referer check that did not block the tested request without a Referer; High used a session-based CSRF token; and Impossible combined token validation with current-password verification, matching new-password checks, prepared SQL statements, and token regeneration.

The Medium-level runtime test demonstrates that the Referer-based check was bypassed in the tested local scenario: a request with no Referer changed the password, Test Credentials accepted the new password, and the original lab password was restored and verified. At High, the controlled tokenless comparison did not show a successful change. At Impossible, the final tokenless replay returned `302 Found` with `Location: index.php`, followed by a `200 OK` request to the clean page. Together with the source-code token check, this supports rejection of the tokenless request.

**Status:** Findings consolidated. Preserve the evidence in both `02-CSRF` and `03-CSRF` folders; do not delete the originals. Submit this reconciled report with both evidence folders and the evidence addenda.