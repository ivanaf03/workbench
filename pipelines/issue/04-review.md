# 04 Review: branch -> Codex findings fixed

Skip (go to step 6) only for docs-only or one-line config changes, or when the user says so.

## Inputs
| Source | Location | Scope | Why |
|---|---|---|---|
| State | `runs/<repo>-<N>/state.md` | full | dir, build dispatch |
| Code | `$dir` | only the lines each finding cites | verify findings |

## Process
1. `bin/spec <repo> <N> review | orca orchestration worker-start --environment local --worktree path:$dir --agent codex --task-title "<repo>#<N> review" --spec-file -`, then end the turn.
2. On the result, check each finding against the cited code yourself.
3. Write `runs/<repo>-<N>/review.md`: verdict, then one line per finding with `holds` or `dropped: <why>`.
4. Findings that hold: one `orca orchestration send --to dispatch:<build> --subject "review fixes" --body "<findings>"`, `bin/run <repo> <N> stage=fix`, end the turn.
5. Fix worker_done: verify as in 03-build step 7 and overwrite `handback.md` with the new block.
6. `bin/run <repo> <N> stage=ready`. Report one line: branch, what Codex found, what was fixed. Ask for the OK to ship.

## Audit
| Check | Pass |
|---|---|
| Evidence | every finding sent to the worker was confirmed in the code |
| One request | all fixes in a single send |

## Outputs
| Artifact | Location |
|---|---|
| Review | `runs/<repo>-<N>/review.md` |
| Hand-back | `runs/<repo>-<N>/handback.md`, updated after fixes |
