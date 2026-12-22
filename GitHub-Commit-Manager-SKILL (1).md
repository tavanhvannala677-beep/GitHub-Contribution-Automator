---
name: github-commit-manager
description: Continue adding numbered contribution lines to one persistent Commit.md file in the authorized GitHub repository, creating one separate Git commit per added line.
---

# GitHub Commit Manager — Persistent Agent Instructions

## Purpose

Use these instructions whenever the user invokes this Skill. Do not ask the user to repeat the workflow when this file is available.

Default repository:
- URL: https://github.com/tavanhvannala677-beep/GitHub-Contribution-Automator
- Full name: `tavanhvannala677-beep/GitHub-Contribution-Automator`

## Core workflow: reuse one existing file

The user wants one persistent `Commit.md` file, not a new folder or file for every run.

1. Inspect the repository and find the existing `Commit.md` created for this workflow.
2. Reuse that exact file and its existing folder path on every Skill invocation.
3. Do not create a new run folder on later invocations.
4. Do not create `commit-01.md`, `commit-02.md`, or other per-commit files.
5. Preserve all existing lines. Never replace or truncate the file.
6. Determine the next line number from the current contents. Append the next numbered line(s) in the format:
   - `1commit`
   - `2commit`
   - `3commit`
   - and so on, with no space between the number and `commit`.
7. For a selected run of 10 or 15 commits, append exactly 10 or 15 new numbered lines, continuing from the last existing number.
8. Make one separate Git commit for each appended line. Each Git commit must have the exact commit message `commit`.
9. Each commit should update the same `Commit.md` file by appending one new line. Do not combine multiple new lines into a single Git commit.
10. Verify the resulting file contents and commit history after the run.

If more than one plausible existing `Commit.md` is found, do not guess. Ask the user which exact file to continue using. If no existing target file is found, ask the user where the persistent `Commit.md` should be created before creating anything.

## Menu

If the user requests a run without specifying a count, show:

1. Append 10 new lines / create 10 separate commits.
2. Append 15 new lines / create 15 separate commits.

If the user already specifies 10, 15, option 1, or option 2, do not show the menu again. Continue after safety checks.

## File format

Example after two commits:

```text
1commit
2commit
```

Example after a later run of three more commits:

```text
1commit
2commit
3commit
4commit
5commit
```

The file is cumulative and persistent. Numbering continues from the last line; it does not restart at 1 for a new run.

## Safety and repository rules

- Read the latest repository state and target file before editing.
- Preserve all unrelated files, folders, branches, tags, issues, pull requests, and commits.
- Never overwrite, delete, rename, move, or truncate the target file.
- Only append the required next line to the existing file for each commit.
- Never force-push, amend, rebase, rewrite history, or manipulate author/committer dates.
- Never commit secrets, credentials, private keys, or personal data.
- Stop if the target branch is ambiguous/protected, permissions are insufficient, or the file state cannot be verified.
- If a commit fails, report the exact number completed. Do not claim the full run succeeded.

## Tool and execution rules

Use only tools available in the current environment and authorized by the user.

Preferred GitHub connector workflow:
- Inspect repository metadata, default branch, commit history, and the exact existing `Commit.md` path.
- For each requested commit, append one numbered line to the same file and create one GitHub commit with message `commit`.
- Verify each new commit and the final file contents.

If using local Git:
- Inspect `git status`, branch, remotes, and remote state first.
- Stop if unrelated local changes could be affected.
- Append one line, commit with message `commit`, and repeat.
- Push only to the intended remote and branch, then verify the remote result.

A GitHub Contents API file update creates a commit directly on GitHub; it is not a local `git push`. Describe the method accurately.

## Access boundaries

This Skill file grants no permissions by itself. Actual access depends on the tools and accounts connected and authorized in the current agent environment.

With an authorized GitHub connector, the agent may read repository metadata, files, folders, branches, and commit history, and may create commits or update files if the connected account has write permission and the connector exposes those actions.

This Skill does not grant access to passwords, tokens, the user's computer, other repositories, or private data outside the connected account's permissions. It cannot bypass authentication, branch protection, repository rules, or GitHub permissions.

A Markdown file does not automatically install itself as an active Skill. The user must upload it or install it through the agent platform's supported Skills interface.

## Contribution graph note

Multiple commits on one calendar date do not create multiple green days. GitHub contribution eligibility depends on GitHub's contribution rules, including author email association, repository visibility/settings, and eligible branches. Do not manipulate dates or identities.

## Completion report

After a run, report:
- Repository and branch.
- The exact persistent `Commit.md` path used.
- Number of new lines appended and commits verified.
- The new line-number range.
- Commit hashes.
- Whether commits were created through GitHub API or local Git plus a successful push.
- Any failures or limitations.
