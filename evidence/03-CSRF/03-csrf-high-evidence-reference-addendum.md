# CSRF — High-Level Evidence Reference Addendum

This addendum maps the High-level runtime comparison to the exact saved captures. It supplements, and does not replace, `03-csrf-final-report.md`.

| Test | Evidence file | What the capture supports |
|---|---|---|
| Valid-token control | `03-CSRF/High/01-high-password-change-request-with-token.png` | Request includes `user_token`; HTTP 200 response. |
| Valid-token success confirmation | `02-CSRF/16-csrf-high-valid-token-password-change.png` | Page displays `Password Changed.` |
| Valid-token request parameters | `03-CSRF/High/03-high-valid-token-control-request-parameters.png` | Network request parameter list includes the token and password fields. |
| Tokenless comparison | `03-CSRF/High/02-high-request-without-user-token.png` | Request URL contains `password_new`, `password_conf`, and `Change`, with no `user_token`; HTTP 200. |
| Tokenless request parameters | `03-CSRF/High/04-high-tokenless-request-parameters.png` | Captured request parameter view omits `user_token`. |
| Tokenless response | `03-CSRF/High/01-high-tokenless-response-top.png` and `02-high-tokenless-response-middle.png` | Response page returns to the DVWA page/form without the `Password Changed.` confirmation. |
| Tokenless response lower portion | `03-CSRF/High/03-high-tokenless-response-bottom.png` | Supporting lower-page capture. |
| Request headers | `03-CSRF/High/03-high-tokenless-request-headers.png` | Additional request-header capture; not required to establish the missing token parameter. |

## Interpretation

The valid-token control visibly includes the success confirmation. The controlled tokenless request visibly omits `user_token` and does not show the success confirmation. Both requests returned HTTP 200, so the status code alone must not be interpreted as proof of a successful password update.

The report's separate account-integrity check is retained as supporting context. The earlier anomalous High-level attempt remains unresolved and is not treated as a confirmed bypass.

## Evidence limitations

These are photographs/screenshots of the local DVWA browser and developer tools. The strongest claims are limited to the visible request parameters, response page, and success message. Do not infer a server-side state change from HTTP 200 alone.
