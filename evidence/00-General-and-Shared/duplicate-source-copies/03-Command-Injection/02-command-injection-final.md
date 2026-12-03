# Chapter 2 — Command Injection

## 1. Objective

The objective of this exercise was to examine the DVWA Command Injection vulnerability at the Low, Medium, High and Impossible security levels. Testing was performed against the local DVWA instance at `http://127.0.0.1:42001` inside the Kali Linux virtual machine.

## 2. Test environment and method

- Application: Damn Vulnerable Web Application (DVWA)
- Target: local DVWA instance (`127.0.0.1:42001`)
- Vulnerability: Command Injection (`/vulnerabilities/exec/`)
- Input field: IP address in the “Ping a device” form
- Test approach: establish that a normal localhost ping works, then compare the observed response to controlled command-separator input at each security level. Relevant PHP source files were inspected locally under `/usr/share/dvwa/vulnerabilities/exec/source/`.

All testing was confined to the user's local lab instance. No public or third-party target was involved.

## 3. Results by security level

### 3.1 Low

The normal `127.0.0.1` ping request returned ping output. A controlled command-injection test using a pipe demonstrated that an additional command could execute: `whoami` returned `_dvwa`. Further output identified the process context as UID 118 and GID 120, and `pwd` returned `/usr/share/dvwa/vulnerabilities/exec`.

**Source-code observation.** The captured `low.php` source reads the submitted value from `$_REQUEST['ip']` and concatenates it directly into the operating-system ping command passed to `shell_exec()`. The displayed code contains no input validation or filtering before command construction.

**Interpretation:** the application passed user-controlled input into a shell command without adequate validation or separation. The demonstrated execution occurred with the privileges of the DVWA service account (`_dvwa`), not as the logged-in desktop user. This source pattern explains why shell metacharacters in the submitted value can alter the command that is executed.

Evidence:
- `01-low-command-injection-initial-form.png`
- `02-low-command-injection-baseline-ping-localhost.png`
- `03-low-command-injection-whoami-pipe-execution.png`
- `04-low-command-injection-id-user-and-group-context.png`
- `05-low-command-injection-pwd-working-directory.png`
- `12-low-command-injection-source-code.png`

### 3.2 Medium

The normal localhost ping worked. The semicolon test produced no visible command output. However, a pipe-based test returned `_dvwa`, and the recorded `id` output showed UID 118 and GID 120. The inspected `medium.php` source showed a blacklist/substitution step that removes at least the semicolon and `&&` strings before the ping command is assembled and executed.

**Interpretation:** the observed pipe result demonstrates that the Medium-level filtering did not prevent all command injection in this test. The semicolon result alone is not proof that all injection is blocked; it only records that this particular input produced no visible output. Blacklists are fragile because shell syntax has multiple command separators and metacharacters.

Evidence:
- `06-dvwa-security-level-medium-confirmed.png`
- `07-medium-command-injection-baseline-ping-localhost.png`
- `08-medium-command-injection-whoami-pipe-execution.png`
- `09-medium-command-injection-semicolon-no-visible-output.png`
- `10-medium-command-injection-source-code-analysis.png`
- `11-medium-command-injection-id-user-and-group-context.png`

### 3.3 High

The High security level was confirmed. A normal localhost ping returned output. The spaced pipe input `127.0.0.1 | whoami` produced no visible command output in the latest recorded test. The semicolon test also produced no visible command output. However, an earlier recorded test using the no-space pipe variant `127.0.0.1|whoami` returned `_dvwa`, demonstrating that command execution was still possible with a different input form. The inspected `high.php` source showed that the input is trimmed and a list of shell-related characters/separators is removed before the ping command is executed.

**Interpretation:** High applies more extensive character filtering than Medium, but the recorded no-space pipe test demonstrates that this blacklist can be bypassed. The spaced pipe and semicolon inputs produced no visible command output, while the no-space pipe variant executed `whoami` as the DVWA service account (`_dvwa`). A blank result for one payload is not proof that the vulnerability is fully blocked.

Evidence:
- `12-dvwa-security-level-high-confirmed.png`
- `13-high-command-injection-source-code-analysis.png`
- `14-high-command-injection-baseline-ping-localhost.png`
- `15-high-command-injection-pipe-whoami-no-visible-output.png`
- `16-high-command-injection-semicolon-whoami-no-visible-output.png`
- `17-high-command-injection-spaced-pipe-whoami-no-visible-output.png`
- `22-high-command-injection-no-space-pipe-whoami.png`

### 3.4 Impossible

The Impossible security level was confirmed. The valid address `127.0.0.1` produced normal ping output: four packets were received with 0% packet loss. The input `127.0.0.1;whoami` was rejected with the message `ERROR: You have entered an invalid IP.`

The inspected `impossible.php` source showed these controls:

1. It checks an anti-CSRF token against the session token.
2. It reads the submitted input and applies `stripslashes()`.
3. It splits the input on periods into octets.
4. It checks that each of the four octets is numeric and that exactly four octets were supplied.
5. It reconstructs the IP address and then runs the ping command only inside the successful-validation branch.
6. It displays an invalid-IP error when validation fails.

**Interpretation:** the invalid string was rejected by the input-validation branch, while a valid IPv4-style input continued to work. This is a stronger design than relying only on a list of forbidden characters. The source still invokes `shell_exec()` after validation, so the security depends on the correctness and strictness of the validation and command construction; this exercise does not establish that every deployment or every input edge case is secure.

Evidence:
- `17-dvwa-security-level-impossible-confirmed.png`
- `18-impossible-command-injection-source-code-analysis.png`
- `19-impossible-valid-ip-ping-baseline.png`
- `20-impossible-invalid-ip-rejected.png`

## 4. Comparison

| Level | Observed behaviour | Source-code approach observed |
|---|---|---|
| Low | Pipe-based `whoami` executed as `_dvwa`; `id` and `pwd` output obtained | Insufficient input validation before shell execution |
| Medium | Semicolon test showed no output, but pipe-based `whoami` executed | Blacklist/substitution of selected strings, including `;` and `&&` |
| High | Spaced pipe and semicolon tests showed no output; the no-space pipe variant returned `_dvwa` | More extensive blacklist/substitution, but the no-space pipe test demonstrated a bypass |
| Impossible | Valid localhost ping worked; `127.0.0.1;whoami` was rejected as an invalid IP | Anti-CSRF token check and strict four-octet numeric validation before execution |

## 5. Security lessons and recommendations

- Do not build shell commands by concatenating untrusted input.
- Prefer an application/library API that performs the required network operation without invoking a shell.
- If an operating-system command is unavoidable, use a fixed executable and a safe argument-passing interface rather than a shell-interpreted command string.
- Validate input against the exact expected format using a trusted IP-address parser; reject anything outside that format.
- Treat blacklists of shell characters or command separators as a weak defence, not as a substitute for safe command construction.
- Run the web application with the minimum operating-system privileges necessary, so a successful injection has less impact.
- Keep anti-CSRF protections for state-changing requests; they address request forgery and complement, but do not replace, command-injection prevention.
- Log rejected inputs safely and avoid exposing detailed command output to ordinary users.

## 6. Conclusion

The practical tests demonstrated command execution at Low and Medium. At High, the spaced pipe and semicolon attempts did not display command output, but the no-space pipe variant returned `_dvwa`, demonstrating that the blacklist could be bypassed. At Impossible, a valid IP address worked and the tested command-injection string was rejected as invalid. The source comparison shows the progression from weak input handling, through blacklist filtering, to structured validation and a session-bound anti-CSRF token check.

The conclusion is limited to the inputs tested and the source code inspected in this local DVWA instance. A no-output response is not treated as proof that a vulnerability is impossible to exploit.

## 7. Evidence inventory

All screenshots referenced above are stored in `Assignment 4 - DVWA/03-Command-Injection/` in the project Library. Their filenames are listed in the relevant level sections so the report can be reviewed alongside the original captures.
