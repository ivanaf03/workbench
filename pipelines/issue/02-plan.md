# 02 Plan: issue -> approved plan

## Inputs
| Source | Location | Scope | Why |
|---|---|---|---|
| Issue | `gh issue view <N> --repo Innogando/<repo>` | body | criteria |
| Code | Explore subagent in `../<repo>` | conclusions only, never file dumps | which files change |
| Tests rule | `personal-rules.md` | Tests | which tests, if any |

## Process
1. Write `runs/<repo>-<N>/plan.md`: files to change, approach, decisions, tests (the named behaviour, or "no new tests"). At most ~40 lines.
2. Checkpoint: give the path and a 3-line summary, not the file. The user approves or edits the file.
3. Open-ended or UI-heavy: `bin/wt <repo> <N> <type> <slug>` (the user works in that tab), `bin/run <repo> <N> stage=manual`, done.
4. Otherwise `bin/run <repo> <N> stage=build` and go to `03-build.md`.

## Audit
| Check | Pass |
|---|---|
| Coverage | every issue criterion maps to a plan step |
| Tests | each listed test names the regression it catches |
| Scope | nothing the issue does not ask for |

## Outputs
| Artifact | Location |
|---|---|
| Plan | `runs/<repo>-<N>/plan.md` |
