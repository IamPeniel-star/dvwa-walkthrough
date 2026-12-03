# Chapter 2 — Command Injection Evidence

This folder contains the retained Chapter 2 screenshots and supporting working notes for the local DVWA Command Injection exercise.

## Evidence scope

The captures cover Low, Medium, High and Impossible security levels, including baseline ping results, command-output observations, source-code captures and validation behaviour.

The authoritative consolidated report is [../../docs/02-command-injection.md](../../docs/02-command-injection.md). Use that report for the final interpretation of the evidence. In particular:

- Low, Medium and High command execution is documented; the demonstrated process identity is `_dvwa`, not root.
- The High-level `_dvwa` output screenshot does not show the submitted input field. The exact payload is attributed to the user's confirmation, not inferred from the screenshot.
- No-space and spaced-pipe attempts with no visible output are not described as successful.
- At Impossible, the tested injection string was rejected as an invalid IP; no injected command output is shown.

## Folder contents

- PNG files: screenshots retained for the chapter.
- `02-command-injection-draft-17-56.md` and `02-command-injection-draft-18-18.md`: historical working drafts, not the authoritative final report.
- `duplicate-source-copies/`: preserved duplicate-source material; do not treat it as a separate test result.

Do not delete or overwrite original captures during later cleanup.
