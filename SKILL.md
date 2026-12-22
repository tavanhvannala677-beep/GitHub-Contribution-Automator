---
name: github-commit-manager
description: Create a user-selected number of separate commits in the current GitHub repository and push them safely.
---

# GitHub Commit Manager

When invoked, display this menu:

1. Create exactly 10 individual commits
2. Create exactly 15 individual commits

Wait for th[text](<../../Downloads/My-Downloads/GitHub-Commit-Manager-SKILL (1).md>)e user's selection. Do not infer a selection.

## Option 1
Create exactly 10 separate commits. The first commit adds this Skill file. The remaining nine commits add one file each: `commit.md` through `commit9.md`.

## Option 2
Create exactly 15 separate commits. The first commit adds this Skill file. The remaining fourteen commits add one file each: `commit.md` through `commit14.md`.

## Commit requirements
- Every commit message must be exactly `commit`.
- Each generated `commit*.md` file must contain exactly the single word `commit` followed by a newline.
- Make one commit per file; do not combine the generated files into one commit.
- Push the resulting branch to its configured remote.
- Do not amend, rebase, force-push, alter author/committer dates, or modify unrelated files.
- Before writing, inspect repository, current branch, working-tree status, and remote. Stop if unrelated uncommitted changes exist, the repository/branch is ambiguous, or pushing would overwrite remote work.
- After pushing, verify the remote branch contains the expected number of newly created commits and report their hashes and the push result.
- Never claim success unless the push and verification both succeed.

## Contribution graph note
Multiple commits made on one calendar date do not create multiple green days. GitHub contribution eligibility also depends on account email, repository visibility/settings, and the default-branch or gh-pages rules. Do not manipulate commit dates to simulate activity.
