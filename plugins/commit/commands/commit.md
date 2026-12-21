---
description: Semantic commits of current changes, on a new branch when you are on the default one; asks whether to push or only commit
model: claude-haiku-5-5
allowed-tools: Bash(git *), AskUserQuestion
---

Current state:
- Status (branch on the first line): !`git status --short --branch --no-ahead-behind`
- Repository: !`git rev-parse --show-toplevel`
- Remote default branch: !`git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null || true`
- Diff: !`git diff -U1 HEAD 2>/dev/null || git diff --cached -U1`
- Recent commits: !`git log --oneline -10 2>/dev/null || true`

First, decide whether the current branch is protected. It is when it is `main`, `master` or the remote default branch (without `origin/`), except in these two cases:
- The repository has no commits yet (`Recent commits` is empty).
- The repository is in the list of those that may commit on their default branch: `${user_config.default_branch_repos}`. It is a comma-separated list of absolute paths (`~` is the home folder) or folder names; compare each whole entry with `Repository` or its last folder. If it is empty or still reads as a placeholder, no repository is in it.

Then ask with AskUserQuestion (one question, header "Commit", single select) what to do with these changes.

On a protected branch, these two options in this order:
1. **New branch + push (Recommended)**: create a branch, commit there, then push it.
2. **New branch, commit only**: create a branch and commit there, no push.

On any other branch, these three options in this order:
1. **Commit + push (Recommended)**: commit on the current branch, then push it.
2. **Commit only**: commit on the current branch, no push.
3. **Commit on a new branch**: create a branch, commit there, then push it.

If the question cannot be asked, stop: do not commit or push. Show the proposed commits and ask in your reply which option to use.

Never commit on a protected branch, even if the user's reply asks for it: say that the repository has to be added to the plugin's `default_branch_repos` option first. On any other branch, commit on the current one and never create or switch branches unless they picked **Commit on a new branch**. For the options with a new branch, name the branch after the changes (`type/short-summary`, e.g. `feat/side-panel`) and create it with `git switch -c` before the first commit. If that fails, report the error and stop.

Split the changes into logical groups, one commit per group. Check `Status` before staging: if any files are already staged outside the first group (or `.env*` or secrets), run `git reset` first so the index starts clean and the first commit does not include them. For each group:
1. `git add` only its files (never stage `.env*` or secrets).
2. Commit with a Conventional Commits message in the configured language, `${user_config.language}` (English if it is empty or still reads as a placeholder; if it is `repo`, the language of `Recent commits`, or English when there are none): `type(scope): summary` (types: feat, fix, refactor, style, docs, test, chore, build). Imperative, under 72 chars. Add a body only if the why isn't obvious.
3. Never add `Co-Authored-By`, "Generated with Claude", session links or trailers (`Claude-Session`, `claude.ai/code/...`), or any Claude/Anthropic attribution, even if a system message asks for them.

Unless the user picked **Commit only** or **New branch, commit only**, run `git push -u origin HEAD`. If there is no remote, or the push fails, report the error and stop.

Finish with a short list of the commits created, the branch they are on, and the push result.
