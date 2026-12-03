# DVWA File Inclusion — Lab Report

## Objective
Assess the DVWA File Inclusion module at the available security levels, observe normal page inclusion, test local file inclusion/path traversal in the lab, and inspect the corresponding PHP source controls.

## Environment
- Application: Damn Vulnerable Web Application (DVWA)
- Lab URL: `http://127.0.0.1:42001`
- Module: Vulnerability: File Inclusion (`/vulnerabilities/fi/`)
- Target: Local DVWA instance in the Kali Linux virtual machine

## Method and findings

### Low
- The normal `file1.php`, `file2.php`, and `file3.php` pages were opened as baseline content.
- A path-traversal request targeting `/etc/passwd` returned file contents in the browser. This demonstrates local file inclusion at Low.
- The Low source was inspected. It assigns the `page` GET parameter directly to `$file`, without an allowlist or path validation in the displayed source.

Evidence: [01-file-inclusion-low-security-confirmed.png](../evidence/05-File-Inclusion/01-file-inclusion-low-security-confirmed.png), [02-file-inclusion-low-baseline.png](../evidence/05-File-Inclusion/02-file-inclusion-low-baseline.png), [03-file-inclusion-low-file1-baseline.png](../evidence/05-File-Inclusion/03-file-inclusion-low-file1-baseline.png), [04-file-inclusion-low-file2-baseline.png](../evidence/05-File-Inclusion/04-file-inclusion-low-file2-baseline.png), [05-file-inclusion-low-file3-baseline.png](../evidence/05-File-Inclusion/05-file-inclusion-low-file3-baseline.png), [06-file-inclusion-low-path-traversal-etc-passwd.png](../evidence/05-File-Inclusion/06-file-inclusion-low-path-traversal-etc-passwd.png), [15-file-inclusion-low-source-code.png](../evidence/05-File-Inclusion/15-file-inclusion-low-source-code.png), [16-file-inclusion-low-complete-source.png](../evidence/05-File-Inclusion/16-file-inclusion-low-complete-source.png), [17-low-file1-normal-inclusion.png](../evidence/05-File-Inclusion/17-low-file1-normal-inclusion.png), [18-low-local-file-inclusion-etc-passwd.png](../evidence/05-File-Inclusion/18-low-local-file-inclusion-etc-passwd.png), [19-low-file-inclusion-source-code-terminal.png](../evidence/05-File-Inclusion/19-low-file-inclusion-source-code-terminal.png).

### Medium
- The Medium source was inspected.
- The displayed code removes selected URL/path substrings from the supplied page value using `str_replace`; it does not implement a strict allowlist of known page names.
- A request targeting `/etc/passwd` returned file contents in the browser, demonstrating that the tested Medium-level input handling did not prevent the observed local file inclusion.
- The Medium security level was confirmed in the DVWA settings page.

Evidence: [20-medium-file-inclusion-source-code-terminal.png](../evidence/05-File-Inclusion/20-medium-file-inclusion-source-code-terminal.png), [21-medium-security-level-confirmed.png](../evidence/05-File-Inclusion/21-medium-security-level-confirmed.png), [22-medium-local-file-inclusion-passwd-output.png](../evidence/05-File-Inclusion/22-medium-local-file-inclusion-passwd-output.png).

### High
- The High security level was confirmed.
- The High source was inspected. It checks the supplied filename with a `fnmatch` condition and permits `include.php` as a special case. The check is a filename-pattern check rather than a canonical-path containment check.
- A normal `file1.php` page was shown loading at High. A traversal-style request returned `ERROR: File not found!` in the captured browser result.
- The evidence available for High does not establish a successful bypass; therefore no successful High-level exploitation is claimed.

Evidence: [26-high-allowlisted-file1-page.png](../evidence/05-File-Inclusion/26-high-allowlisted-file1-page.png) (normal allowed page), [33-high-file-inclusion-source-code.png](../evidence/05-File-Inclusion/33-high-file-inclusion-source-code.png) (source inspection), and [34-high-file-inclusion-traversal-rejected.png](../evidence/05-File-Inclusion/34-high-file-inclusion-traversal-rejected.png) (tested traversal rejection).

### Impossible
- The Impossible security level was confirmed.
- The source defines an explicit allowlist containing exactly `include.php`, `file1.php`, `file2.php`, and `file3.php`. If the supplied page value is not in that array, the application displays `ERROR: File not found!` and exits before including a page.
- The normal `file1.php` baseline page loaded successfully.
- The allowed `file2.php` and `file3.php` pages loaded successfully and displayed their expected content.
- The unlisted value `notallowed.php` was rejected with `ERROR: File not found!`.
- The previously captured traversal attempt also returned `ERROR: File not found!`.
- These tests support the conclusion that the tested unlisted and traversal-style values were rejected by the Impossible-level allowlist. They do not prove that every possible attack class is prevented.

Evidence: [27-impossible-security-level-confirmed.png](../evidence/05-File-Inclusion/27-impossible-security-level-confirmed.png), [28-impossible-file1-baseline-response.png](../evidence/05-File-Inclusion/28-impossible-file1-baseline-response.png), [29-impossible-file-inclusion-source-code.png](../evidence/05-File-Inclusion/29-impossible-file-inclusion-source-code.png), [30-impossible-file2-allowlisted-page.png](../evidence/05-File-Inclusion/30-impossible-file2-allowlisted-page.png), [31-impossible-file3-allowlisted-page.png](../evidence/05-File-Inclusion/31-impossible-file3-allowlisted-page.png) (or its duplicate-safe `(1)` copy), and [32-impossible-unlisted-filename-rejected.png](../evidence/05-File-Inclusion/32-impossible-unlisted-filename-rejected.png).

## Conclusion
The lab demonstrated local file inclusion at Low and in the tested Medium scenario. The tested High traversal request was rejected, and the available High evidence does not show a successful bypass. At Impossible, the source uses a strict allowlist of four permitted page names; the three tested legitimate pages loaded, while an unlisted filename and the captured traversal-style request were rejected.

## Defensive recommendations
- Use a strict server-side allowlist of permitted page identifiers, mapped to fixed files.
- Do not concatenate user-controlled input into filesystem paths or include statements.
- If paths must be resolved, canonicalize them and verify they remain within an intended directory.
- Keep application files and sensitive operating-system files outside web-accessible directories, and run the web process with least privilege.
- Log rejected path inputs and return generic errors without exposing filesystem details.

## Evidence limitations / submission note
The findings above deliberately do not claim a successful High-level bypass. The Impossible-level conclusion is limited to the tested allowlist cases and source shown in the screenshots. The complete screenshot collection is retained in the repository evidence archive; see [the evidence package notes](../evidence/README.md).