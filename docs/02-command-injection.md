# Chapter 2 — Command Injection

## 1. Objective

Examine DVWA's Command Injection exercise at the Low, Medium, High and Impossible security levels. Testing was performed only against the local DVWA instance at `http://127.0.0.1:42001` inside the Kali Linux virtual machine.

## 2. Environment and method

- Application: Damn Vulnerable Web Application (DVWA)
- Vulnerability: Command Injection (`/vulnerabilities/exec/`)
- Input: the IP address field in the “Ping a device” form
- Local source directory: `/usr/share/dvwa/vulnerabilities/exec/source/`
- Method: establish a normal `127.0.0.1` ping baseline, submit controlled command-separator inputs, record visible output, and inspect the PHP source for each level.

No public or third-party system was tested.

## 3. Results

### 3.1 Low

A normal localhost ping returned ping output. A pipe-based command-injection test returned `_dvwa` from `whoami`. Further tests returned `uid=118(_dvwa) gid=120(_dvwa) groups=120(_dvwa)` from `id`, and `/usr/share/dvwa/vulnerabilities/exec` from `pwd`.

The captured `low.php` source reads the supplied value from `$_REQUEST['ip']` and concatenates it into the operating-system ping command passed to `shell_exec()`. The displayed source does not show input validation or filtering before command construction.

**Finding:** command execution was demonstrated. The commands ran with the DVWA service account's privileges (`_dvwa`); the evidence does not show root access.

Evidence: [01-low-command-injection-initial-form.png](../evidence/02-Command-Injection/01-low-command-injection-initial-form.png) through [05-low-command-injection-pwd-working-directory.png](../evidence/02-Command-Injection/05-low-command-injection-pwd-working-directory.png), plus the canonical capture [[12-low-command-injection-source-code.png](../evidence/02-Command-Injection/12-low-command-injection-source-code.png)](../evidence/02-Command-Injection/12-low-command-injection-source-code.png). The duplicate-source copy is retained separately under `evidence/02-Command-Injection/duplicate-source-copies/` and is not a second test.

### 3.2 Medium

The normal localhost ping worked. The semicolon test produced no visible command output. A pipe-based test returned `_dvwa`; the `id` result identified UID 118 and GID 120.

The inspected `medium.php` source shows a substitution/blacklist step that removes selected strings, including `&&` and `;`, before the command is executed.

**Finding:** command execution remained possible with the tested pipe input. The semicolon test's lack of visible output is only an observation about that payload; it does not prove that all injection is blocked. The source's selective blacklist is incomplete.

Evidence: [06-dvwa-security-level-medium-confirmed.png](../evidence/02-Command-Injection/06-dvwa-security-level-medium-confirmed.png) through [11-medium-command-injection-id-user-and-group-context.png](../evidence/02-Command-Injection/11-medium-command-injection-id-user-and-group-context.png).

### 3.3 High

The normal localhost ping worked. The spaced-pipe input `127.0.0.1 | whoami` produced no visible command output. The semicolon `whoami` test also produced no visible command output. The no-space variant `127.0.0.1|whoami` returned `_dvwa`.

The inspected `high.php` source trims the input and removes a broader list of shell-related characters and separators before constructing and executing the ping command.

**Finding:** command execution was still demonstrated at High by the no-space pipe variant. The spaced pipe and semicolon attempts did not show command output. These outcomes must be reported separately; the blank results do not establish that every injection form is blocked. The no-space result shows that the blacklist did not prevent the tested variant.

**Evidence note:** [25-high-command-injection-whoami-output.png](../evidence/02-Command-Injection/25-high-command-injection-whoami-output.png) visibly shows `_dvwa` beneath the Command Injection form. The input field is blank in this screenshot. The exact payload `127.0.0.1|whoami` is recorded from the user's confirmation that this was the input submitted for that result; the screenshot alone does not show the payload. Other supporting captures are [12-dvwa-security-level-high-confirmed.png](../evidence/02-Command-Injection/12-dvwa-security-level-high-confirmed.png), [13-high-command-injection-source-code-analysis.png](../evidence/02-Command-Injection/13-high-command-injection-source-code-analysis.png), [14-high-command-injection-baseline-ping-localhost.png](../evidence/02-Command-Injection/14-high-command-injection-baseline-ping-localhost.png), [15-high-command-injection-pipe-whoami-no-visible-output.png](../evidence/02-Command-Injection/15-high-command-injection-pipe-whoami-no-visible-output.png), and [16-high-command-injection-semicolon-whoami-no-visible-output.png](../evidence/02-Command-Injection/16-high-command-injection-semicolon-whoami-no-visible-output.png). Older captures [21-high-no-space-pipe-whoami-confirmed-dvwa.png](../evidence/02-Command-Injection/21-high-no-space-pipe-whoami-confirmed-dvwa.png) and [23-high-command-injection-invalid-ip-response.png](../evidence/02-Command-Injection/23-high-command-injection-invalid-ip-response.png) were inspected and do not visibly support the claims implied by their filenames; they are not relied upon here.

### 3.4 Impossible

The Impossible security level was confirmed. A normal `127.0.0.1` request returned four ping replies, with 0% packet loss. The submitted injection string `127.0.0.1|whoami` was rejected with `ERROR: You have entered an invalid IP.` The input field is blank in the screenshot, so the exact submitted string is recorded from the user's confirmation; the screenshot itself shows the validation error.

The inspected `impossible.php` source shows:

1. An anti-CSRF token check using `checkToken()` against the session token.
2. Retrieval of the submitted `ip` value and application of `stripslashes()`.
3. Splitting the value on periods into octets.
4. Numeric checks for each of four octets and a check that exactly four components exist.
5. Reconstruction of the address and execution of the ping command only within the successful-validation branch.
6. An invalid-IP error when validation fails.

**Finding:** the valid localhost address was accepted, while the tested injection string was rejected by the input-validation branch. The screenshot does not show `whoami` output. The source still calls `shell_exec()` after validation; the security therefore depends on the validation and command construction being correct. The captured code checks four numeric components, but the evidence does not establish strict 0–255 range checks for every octet.

Evidence: [17-dvwa-security-level-impossible-confirmed.png](../evidence/02-Command-Injection/17-dvwa-security-level-impossible-confirmed.png), [18-impossible-command-injection-source-code-analysis.png](../evidence/02-Command-Injection/18-impossible-command-injection-source-code-analysis.png), [19-impossible-valid-ip-ping-baseline.png](../evidence/02-Command-Injection/19-impossible-valid-ip-ping-baseline.png), [20-impossible-invalid-ip-rejected.png](../evidence/02-Command-Injection/20-impossible-invalid-ip-rejected.png), [10-impossible-baseline-ping.png](../evidence/00-General-and-Shared/10-impossible-baseline-ping.png), [11-impossible-pipe-injection-rejected.png](../evidence/00-General-and-Shared/11-impossible-pipe-injection-rejected.png), [13-impossible-valid-ip-ping-success.png](../evidence/02-Command-Injection/13-impossible-valid-ip-ping-success.png), and [24-impossible-source-code-validation.png](../evidence/00-General-and-Shared/24-impossible-source-code-validation.png).

## 4. Comparison

| Level | Demonstrated result | Defensive approach visible in source |
|---|---|---|
| Low | Pipe-based `whoami`, `id` and `pwd` executed as `_dvwa` | User input concatenated into a shell command without effective filtering shown |
| Medium | Pipe-based `whoami` executed; semicolon test showed no visible output | Removes selected strings such as `;` and `&&` |
| High | No-space pipe `whoami` executed; spaced pipe and semicolon tests showed no visible output | Trimming and a broader character/separator blacklist |
| Impossible | Normal ping succeeded; tested injection string rejected as invalid IP | Anti-CSRF token check and four-component numeric validation before execution |

## 5. Security lessons and recommendations

- Avoid passing user-controlled values to a shell. Use a language or library API for the required network operation.
- If process execution is unavoidable, use a fixed executable and structured argument passing through a safe process API; do not build a shell-interpreted command string through concatenation.
- Validate input against the exact expected format using a trusted IP-address parser rather than a blacklist of dangerous characters.
- Apply least privilege to the web-service account and restrict its filesystem and process permissions.
- Treat blacklist filtering as weak defence-in-depth, not the primary command-injection control.
- Keep anti-CSRF protections for request-forgery risks, while recognising that CSRF protection does not itself prevent command injection.
- Avoid returning detailed command output to ordinary users and log rejected input safely.

## 6. Conclusion

The tests demonstrated command execution at Low, Medium and High. At High, the no-space pipe variant `127.0.0.1|whoami` returned `_dvwa`; the payload is confirmed by the user's account of the test, while the saved screenshot visibly records the `_dvwa` output but not the input field. The spaced-pipe and semicolon attempts produced no visible output. At Impossible, normal localhost ping worked and the tested injection string was rejected as an invalid IP. Source inspection showed a progression from direct shell-command construction, through blacklist filtering, to token checking and structured input validation.

These conclusions are limited to the inputs tested and source code captured in this local DVWA instance. A response with no visible output is not treated as proof that a vulnerability is fully blocked.

## 7. Evidence location

The current Chapter 2 evidence is stored in `Assignment 4 - DVWA/02-Command-Injection/`. The filenames cited above refer to captures in that folder. Older duplicate or supplementary captures remain preserved in the Library; original uploads were not modified.