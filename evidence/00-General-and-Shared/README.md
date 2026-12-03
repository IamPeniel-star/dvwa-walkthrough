# Chapter 2 — Command Injection

## Objective

Assess how DVWA's Command Injection exercise handles user-supplied input at the Low, Medium, High and Impossible security levels. All tests were performed against the local DVWA instance at `http://127.0.0.1:42001`.

## Method

At each level, the security setting was selected in DVWA and the Command Injection page was used to submit a normal loopback address (`127.0.0.1`) as a baseline. The observed response was compared with the level's PHP source code where a source screenshot was available. Tests were limited to the local training application.

## Results by security level

### Low

**Observed behaviour.** The baseline ping to `127.0.0.1` returned ping output. Separate submissions returned the web-service account name `_dvwa`, its identity (`uid=118`, `gid=120`), and the working directory `/usr/share/dvwa/vulnerabilities/exec`. These outputs demonstrate that additional operating-system commands were executed by the application in the Low configuration.

**Interpretation.** The application passes user-controlled input into a shell command without an effective input restriction. This permits command chaining and exposes the privileges and filesystem context of the web-service account.

**Security impact.** If an attacker can control this input, they may execute operating-system commands with the permissions of the web server process. The demonstrated account is `_dvwa`, not root; the evidence does not demonstrate root access.

### Medium

**Source-code observation.** The captured `medium.php` source shows a blacklist that removes the strings `&&` and `;` from the submitted target before constructing the ping command. The source then executes the ping command with `shell_exec()`.

**Observed behaviour.** A normal loopback ping succeeded. A separate command-injection test returned `_dvwa` identity information, showing that command execution remained possible under the tested Medium configuration. The screenshots also include a pipe-based test with output, while a later no-space pipe test did not produce visible command output.

**Interpretation.** Removing only selected command separators is an incomplete defence. Other shell syntax may still be interpreted. The no-space pipe attempt must not be described as a successful bypass because its screenshot does not show the expected command output.

### High

**Source-code observation.** The captured `high.php` source trims the input and removes a list of characters, including shell metacharacters such as the pipe, ampersand, semicolon, backtick, hyphen, dollar sign and parentheses, before executing the ping command with `shell_exec()`.

**Observed behaviour.** The baseline loopback ping succeeded. A separate test returned `_dvwa` identity information. The no-space pipe test did not show command output and is recorded as an unsuccessful or inconclusive attempt, not a confirmed bypass.

**Interpretation.** The High implementation uses a broader blacklist than Medium, but filtering characters is still a fragile way to construct shell commands. The observed identity output establishes command execution in the tested High configuration; the no-space pipe screenshot does not establish that particular technique worked.

### Impossible

**Source-code observation.** The captured `impossible.php` source checks an anti-CSRF token with `checkToken()`, obtains the submitted value, applies `stripslashes()`, splits the input on periods, verifies that each of the four octets is numeric, and checks that exactly four octets are present. Only after validation does it reconstruct the address and execute the ping command.

**Observed behaviour.** A normal `127.0.0.1` submission returned ping output. The user confirmed that `127.0.0.1;whoami` was submitted and that DVWA returned `ERROR: You have entered an invalid IP.` The displayed input field is blank in the captured screenshot, so the exact payload is supported by the user's confirmation, while the visible screenshot independently records the validation error. No `whoami` output is shown.

**Interpretation.** The input is constrained to a four-octet numeric IPv4 address before it is used. The attempted payload is rejected as invalid input. This is evidence of validation rejecting the submitted string, not evidence that the injected command executed.

## Comparative summary

| Level | Defensive behaviour seen in source | Result supported by the evidence |
|---|---|---|
| Low | No effective input filtering shown in the existing evidence | Additional commands returned `_dvwa`, UID/GID and working-directory output |
| Medium | Removes `&&` and `;` | Additional command execution returned `_dvwa`; pipe test output is separately evidenced |
| High | Trims input and removes a broader set of shell metacharacters | Additional command execution returned `_dvwa`; no-space pipe attempt did not show output |
| Impossible | Token check and four numeric IPv4-octet validation | Normal ping worked; confirmed injection string was rejected with an invalid-IP error |

## Lessons and recommended remediation

1. Avoid passing user-controlled values to a shell. Use a language or library API for the required network operation rather than constructing a shell command.
2. If a process must be launched, pass a fixed executable and a structured argument array using a safe process API; do not concatenate user input into a shell command.
3. Validate input against the exact expected format. For an IPv4 address, use a well-tested IP-address parser rather than relying on a blacklist of dangerous characters.
4. Apply least privilege to the web-service account, restrict filesystem and process permissions, and monitor unexpected child-process execution.
5. Treat blacklist filtering as defence-in-depth at best, not as the primary protection against command injection.

## Evidence index

Evidence is stored under `Assignment 4 - DVWA/03-Command-Injection/` in the project Library. The current set includes security-level captures, baseline ping results, PHP source captures and command-output captures for Medium, High and Impossible. Earlier Low-level captures remain in the existing evidence collection. The contact-sheet entries for the no-space pipe tests are retained as separate observations; they do not show successful output.

## Limitations

The report records only behaviours visible in the supplied screenshots and confirmed by the user. It does not claim root-level execution, a successful no-space pipe bypass at Medium or High, or execution of `whoami` at Impossible. Where a screenshot does not expose the submitted input clearly, the report distinguishes the user's confirmation from what the screenshot itself visibly proves.
