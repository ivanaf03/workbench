# 05 Ship: user OK -> PR linked to its issue

Starts only on the user's explicit OK for this issue.

## Inputs
| Source | Location | Scope | Why |
|---|---|---|---|
| State | `runs/<repo>-<N>/state.md` | full | dir |
| Hand-back | `runs/<repo>-<N>/handback.md` | do not read: `bin/spec` passes it | PR body |

## Process
1. Ship is mechanical, so a fresh cheap worker does it instead of reopening the build worker's long session:
   `bin/spec <repo> <N> ship | orca orchestration worker-start --environment local --worktree path:$dir --agent claude --model sonnet --effort low --task-title "<repo>#<N> ship" --spec-file -`
2. `bin/run <repo> <N> stage=ship`, end the turn.
3. worker_done: `bin/run <repo> <N> stage=done pr=<M>`. Report the PR URL and the `<owner/repo>#<N> <- PR #M` line.

## Audit
| Check | Pass |
|---|---|
| Link | the worker's report has the `<- PR #M` line; otherwise tell the user `<issue URL> ← PR #M` to link it by hand |
| Push | rejected push: `blocker=` and tell the user, never force-push |

## Outputs
| Artifact | Location |
|---|---|
| PR | GitHub, assigned to the user, linked to the issue |
