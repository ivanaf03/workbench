# 01 Brief: requirement -> filed issue

## Inputs
| Source | Location | Scope | Why |
|---|---|---|---|
| User | the requirement in chat | full | what to build |
| Placement | `../rumi-app/ai/shared/context/issue-placement.md` | full | which repo, labels |
| Writing | `../rumi-app/ai/shared/context/issue-writing.md` | full | issue form |

## Process
1. Interview the user (personal-rules **Bar and doubts**) until no question is open, even when the requirement looks precise. A vague requirement or new idea: superpowers:brainstorming drives the interview.
2. Draft the issue from the answers, with no decision of your own left unasked. Its **What** is written so it can serve as the plan (files, approach, decisions).
3. Checkpoint: show the draft and stop.
4. On approval: `gh issue create --assignee @me`.
5. `bin/run <repo> <N> stage=plan`. If the **What** is already the plan, write it to `runs/<repo>-<N>/plan.md` and go to `03-build.md`; otherwise `02-plan.md`.

## Audit
| Check | Pass |
|---|---|
| Criteria | each one observable, no "add tests" unless it names the regression it catches |
| Placement | repo and labels follow issue-placement.md |
| Cross-repo | split into a rumi-api and a rumi-app issue |

## Outputs
| Artifact | Location |
|---|---|
| Issue | GitHub, assigned to the user |
| State | `runs/<repo>-<N>/state.md` |
