---
name: github-commit-manager
description: Append one commit line to the existing selected Markdown files, create one GitHub commit per file, then pull origin/main into the connected Mac working copy.
---

# GitHub Commit Manager

When invoked, display this menu and wait for the user's selection:

1. Update the first 10 existing files: `commit.md` through `commit10.md`.
2. Update all 15 existing files: `commit.md` through `commit15.md`.

Do not infer a selection. Do not ask the user to repeat the file list or append behavior.

## Required file behavior

For the selected option:
- Option 1: update exactly `commit.md`, `commit2.md`, ..., `commit10.md`.
- Option 2: update exactly `commit.md`, `commit2.md`, ..., `commit15.md`.
- These files already exist in the repository root.
- For each file, fetch its current content and current blob SHA immediately before updating it.
- Append exactly one literal word `commit` as a new final line. Preserve every byte/character of the existing content; do not replace, truncate, or reformat it.
- If the existing content ends in a newline, append `commit\n`. Otherwise append `\ncommit\n`.
- Create exactly one separate GitHub commit per file, using the exact commit message `commit`.
- Update files sequentially, never in parallel. Use the current blob SHA returned by the fetch.
- Do not create files or folders. Do not modify any other file, including this Skill file, during a normal run.
- Do not remove prior content, including any legacy content in `commit.md`.

## GitHub procedure

1. Use the connected GitHub integration on repository `tavanhvannala677-beep/GitHub-Contribution-Automator`, branch `main`.
2. Confirm each target file exists before changing it. If a target is missing, stop and report; do not create it.
3. Fetch, append one final `commit` line, and update each target sequentially with message `commit`.
4. Record the commit SHA for each successful update.
5. Re-fetch every updated file and verify its final line is exactly `commit`. Confirm the expected number of separate commits was created.
6. Do not claim success for failed or unverified files. If an operation times out or partially fails, inspect the current GitHub state before retrying; never append twice to a file that already received this run's update.

## Pull the connected Mac working copy

After all selected GitHub file updates have succeeded and been verified:
1. Use Desktop Commander Remote on the connected Mac device.
2. The local repository path is `$HOME/Documents/GitHub-Contribution-Automator`.
3. Run:
   ```bash
   cd "$HOME/Documents/GitHub-Contribution-Automator" && git pull origin main
   ```
4. Then run `git status --short --branch` in that repository.
5. Report the Pull result and local status. If Desktop Commander is unavailable/offline, authentication is required, or Pull fails, do not claim it succeeded; report the exact issue and leave the successful GitHub commits intact.
6. Never run `git reset`, `git clean`, force-pull, or overwrite local changes. If Pull reports conflicts or local changes prevent it, stop and ask the user before resolving anything.

## Safety and reporting

- Do not amend, rebase, force-push, manipulate commit dates, or modify unrelated files.
- Do not claim a local Pull is automatic in the background. It is an explicit follow-up action performed through the connected Desktop Commander after the GitHub commits.
- Report the selected option, number of files updated and verified, number of separate commits, and whether Mac Pull succeeded.
- Contribution graph note: multiple commits on one date do not create multiple green contribution days. Eligibility also depends on GitHub account email, repository visibility/settings, and default-branch rules. Never manipulate dates to simulate activity.
