---
name: ship-issue
description: Use when the user asks to take a requirement or an existing issue all the way to a pull request in one of the product repos ("haz la issue", "do #N", "ship #N", "lleva esto a PR", "/ship-issue"), or when a workbench worker is told to run it on an issue number.
argument-hint: "<issue number> [ship] | <requirements text>"
---

# Ship an issue

The user's own end-to-end flow: requirement → issue → `solve-issue` → user review → push → PR. It wraps the repo's `solve-issue` skill and overrides it where the two differ. These overrides win over `solve-issue`, `verify-before-push` and the repo `AGENTS.md`.

## The flow

| Step | You do | Then |
|---|---|---|
| 1. Issue | Argument is text: draft the issue with the repo's issue form (`ai/shared/context/issue-writing.md`, `issue-placement.md`). Argument is a number: read it. | Draft → show it, **stop** until the user approves, then `gh issue create --assignee @me`. Existing issue: `gh issue edit <N> --add-assignee @me`. |
| 2. Branch | `<type>/issue-<N>-<slug>` from `origin/develop` (default branch if no `develop`). Already on it in a worktree: keep it. | Link it to the issue right away: `bash ~/Desktop/Innogando/workbench/bin/link-branch <owner/repo> <N> <branch> $(git rev-parse HEAD)` (prints the branch if `bin/wt` already linked it). |
| 3. Plan | Issue drafted and approved in this session, or the prompt says "approved plan": its **What** is the plan, no stop. Otherwise: `solve-issue` Phase 2 plan, **stop** for approval. | — |
| 4. Implement | `solve-issue` Phase 3, steps 1, 2 and 4: atomic conventional commits, `Refs #<N>`, explicit `git add`. Commit freely. | — |
| 5. Hand back | Report the hand-back block below. **Stop.** | Wait for the user's OK. |
| 6. Ship | After the OK: push the branch, open the PR with the template below, link it to the issue with `link-pr`, then report the PR URL. | Merge only if the user asks (`merge-pr`). |

**`<N> ship`:** the user already approved the branch you are on. Skip steps 1 to 5 and run step 6 only. The prompt carries the build's hand-back block: use it for the PR body (Evidence, decisions) instead of re-reading the diff.

## What not to run

Before the hand-back, run once only the tests the change affects: the test files of each changed source file, the changed test files and the tests that import what changed (`flutter test <files>` / `pytest <files>`). A failure is fixed and committed. The full suite, coverage, emulators, manual checks, `verify-before-push` and `solve-issue` Phase 3 step 3 run only when the user asks in this session; CI runs the full suite. Pre-commit hooks run on each commit as they are; a hook failure is fixed and committed, not skipped.

Writing tests follows the **Tests** section of `~/Desktop/Innogando/workbench/personal-rules.md`: no trivial or duplicate tests, no UI tests, and "no new tests" is a valid plan.

Code generation (`build_runner`) and i18n sorting are part of producing the change: run them when the diff needs them.

## Hand-back block (step 5)

```
#<N> ready on <branch>, not pushed
Commits: <sha> <subject> (one per line)
Changed: <files, one line>
Done when: <each criterion: met / not met / needs CI>
Decisions: <non-obvious choices, one line each>
Tests: <files run>: <N passed | failures>. Full suite in CI
Blockers: <none | what>
```

## PR (step 6)

1. Confirm the link before the first push: `bash ~/Desktop/Innogando/workbench/bin/link-branch <owner/repo> <N> <branch> <develop|default>`. Already linked (step 2 or `bin/wt`): it prints the branch. Otherwise it creates the remote branch at the base, linked under the issue's Development. Exit 2 means the branch exists unlinked and cannot be linked by API: tell the user to link it from the PR sidebar. The remote branch sits at the commit the local branch started from: do not rebase onto a newer base before the first push. A rejected push: stop and tell the user; never force-push. `Closes #N` does not link it when the base is `develop`.
2. `git push -u origin <branch>`. If SSH fails with `publickey`, push over HTTPS: `git -c credential.helper= -c credential.helper='!gh auth git-credential' push https://github.com/<owner>/<repo>.git HEAD:refs/heads/<branch>`.
3. Body: the org template, headings kept in order: `gh api repos/<owner>/.github/contents/.github/PULL_REQUEST_TEMPLATE.md --jq .content | base64 -d`. Use the repo's own `.github/PULL_REQUEST_TEMPLATE.md` instead when it exists. Replace each comment with content and drop the comments.
   - **Linked issue:** `Closes https://github.com/<owner>/<repo>/issues/<N>`.
   - **Evidence:** facts a reviewer can check: hooks that ran on commit, measured numbers, commands with their result. Tests: "run in CI" with no local result.
   - **Checklist:** tick what applies; leave the rest unticked as written.
   - Last line: `🤖 Generated with [Claude Code](https://claude.com/claude-code)`.
4. `gh pr create --base <develop|default> --head <branch> --title "<conventional title>" --body-file <file> --assignee @me`.
5. Link the PR to the issue right away: `bash ~/Desktop/Innogando/workbench/bin/link-pr <owner/repo> <N> <PR>`. It prints `<owner/repo>#<N> <- PR #M` once GitHub shows the link. If it fails, tell the user `<issue URL> ← PR #M` so they link it from the issue's Development sidebar.
6. Report: PR URL, base, that the issue is assigned to the user, and that the branch and the PR are linked to it.

## Common mistakes

| Mistake | Instead |
|---|---|
| Adding a test per change, or to keep coverage up | Only tests that catch a nameable regression (personal-rules **Tests**). |
| Running the full suite "to be safe", or no tests at all | Only the affected test files, once. Report them in the hand-back and Evidence; the full suite runs in CI. |
| Pushing right after the last commit because `solve-issue` Phase 4 says so | Step 5 stops first. Push only after the user's OK. |
| Filing the issue straight from the requirement | Show the draft, wait, then file. |
| Counting on `Closes #N` or the linked branch to link the PR | Run `link-pr` after `gh pr create`. |
| `pr-description` format (What / How to test / Notes) | The org template above. |
| Reporting "uncommitted" or "tests pass" without checking | Read `git status` and `git log` before the hand-back; report only what ran. |
