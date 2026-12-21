---
name: review-diff
description: Use when asked to review the branch a Claude worker just finished in an Orca worktree ("review-diff <issue>", "revisa la rama", "second review"), before the user pushes it.
---

# Review a finished branch

You are the second reviewer. Claude wrote this branch; you catch what it missed. Read-only: never edit, stage, commit, push, open PRs or post on GitHub.

## Input

The issue number. You are already in its worktree (`git branch --show-current` is `<type>/issue-<N>-<slug>`).

## Steps

1. Spec: `gh issue view <N>` (acceptance criteria / Done when). The plan the worker followed, if given, is in the prompt.
2. Diff: `git log --oneline origin/develop..HEAD` and `git diff origin/develop...HEAD`. Read the touched files around each hunk, and the callers of anything whose signature or behaviour changed (LSP, `rg`).
3. Check, in this order:
   - **Correctness:** does each criterion hold? Edge cases, null/empty, errors, async races, state that is not reset, platforms (web/mobile) the change affects.
   - **Regressions:** other callers or screens that change behaviour without the issue asking for it.
   - **Rules:** `personal-rules.md` and the repo `AGENTS.md` / `ai/` conventions. Tests rule in particular: flag trivial, duplicate or UI tests, and a bug fix without the regression test its issue asks for.
   - **Security:** secrets, auth, injection, data of other tenants.
4. Verify, only for what the diff touches:
   - Flutter: `dart analyze <touched lib/ and test/ paths>`. If generated files are missing, run `dart run build_runner build --delete-conflicting-outputs` first.
   - Python: `ruff check <paths>`.
   - No tests: the build already ran the affected ones and CI runs the suite. Read the tests instead: can each one fail?
   - Never emulators or devices.
   - If a command cannot run here (missing tool, sandbox), say so; do not guess its result.
5. Every finding must be backed by a quoted line, a command result or a concrete failing scenario. Drop anything you cannot back. No style nits the linters already enforce.

## Output (your whole final answer)

```
review-diff #<N> on <branch> @ <short sha>
Verdict: ship | fix first
Findings (most severe first, or "none"):
- <path>:<line> — <critical|important|minor> — <what is wrong> — <evidence or scenario>
Criteria: <each criterion: met / not met / cannot tell, one line each>
Ran: <commands and their result, one line each>
```
