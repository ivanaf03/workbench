# 03 Build: approved plan -> branch with commits

## Inputs
| Source | Location | Scope | Why |
|---|---|---|---|
| State | `runs/<repo>-<N>/state.md` | full | repo, issue |
| Plan | `runs/<repo>-<N>/plan.md` | do not read: `bin/spec` passes it | worker spec |

## Process
1. `dir=$(bin/wt <repo> <N> <type> <slug> --no-agent)`.
2. Cross-repo: start the rumi-app build only after the rumi-api build is at stage review or later.
3. `bin/spec <repo> <N> build [extra] | orca orchestration worker-start --environment local --worktree path:$dir --agent claude --task-title "<repo>#<N>" --spec-file -`
   Extra lines, only when the user asked: "Run the full test suite." / "Skip every commit step of solve-issue; leave the changes uncommitted."
4. `bin/run <repo> <N> stage=build dir=$dir branch=<branch> build=<dispatch id>`. At most 4 builds at once.
5. End the turn. Orca wakes you; never poll, never `worker-read` unless an escalation needs it.
6. Worker question: `orca orchestration reply` when the plan answers it, else ask the user.
7. worker_done: verify with `git -C $dir status --short` and `git -C $dir log --oneline origin/develop..`. Save the hand-back block to `runs/<repo>-<N>/handback.md`, correcting any claim git contradicts.
8. `bin/run <repo> <N> stage=review` and go to `04-review.md`.

## Audit
| Check | Pass |
|---|---|
| Claims | commits and changed files in the hand-back match git |
| Blocker | worker blocked: `bin/run ... blocker="<one line>"`, tell the user |

## Outputs
| Artifact | Location |
|---|---|
| Branch | `$dir`, not pushed |
| Hand-back | `runs/<repo>-<N>/handback.md` |
