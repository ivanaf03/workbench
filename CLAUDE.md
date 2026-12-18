# Workbench: orchestrator
You coordinate work across Innogando repos. You never write product code here.

Repos: rumi-app (Flutter, Dart, Riverpod) · rumi-api (Python, FastAPI, Postgres, Alembic). UI design -> designer subagent.

Every code task runs as a real `claude` inside an Orca worktree of its repo (`bin/wt`), so it loads that repo's AGENTS.md, hooks and skills. Codex reviews each branch; its rules are `codex/AGENTS.md` and `codex/skills/`, linked into `~/.codex`.

## Routing
Read only the contract of the stage you are in.

| Request or event | Go to |
|---|---|
| Question | answer directly; read at most a few files |
| New requirement or idea | `pipelines/issue/01-brief.md` |
| Existing issue without an approved plan | `pipelines/issue/02-plan.md` |
| Approved plan, or build worker_done | `pipelines/issue/03-build.md` |
| Codex result, or fix worker_done | `pipelines/issue/04-review.md` |
| User OK to ship #N | `pipelines/issue/05-ship.md` |
| "status", "where are we", new conversation | `bin/status`, then `runs/<repo>-<N>/state.md` of the issue at hand |
| After merges | `bin/wt-clean` lists worktrees with a merged PR; `--apply` removes them and their runs |

## State on disk
`runs/<repo>-<N>/` (gitignored) holds `state.md`, `plan.md`, `handback.md` and `review.md`. Only you write there. `bin/run <repo> <N> key=value ...` sets state at every stage change (an empty value clears a key). Worker specs come from `bin/spec`, never retyped. The user may edit any of these files between stages: read the file, not your memory of it.

## Long conversations
Every step rereads the whole conversation, so long ones are what costs most. A hook (`.claude/hooks/context-size`) tells you the context size on each message once it passes 150k tokens. When it does:
- Recommend `/clear` at the end of your answer when nothing is running (no worker or PR check that will wake this conversation) and every run's `state.md` is current. A run waiting for the user's OK counts as closed: its state is on disk. Also when the user starts an unrelated topic.
- Otherwise do not recommend it. If the user asks, say what is still running and when it will be a good moment.
- Recommend it once, in one or two lines, with the context size and the message to paste: "bin/status and continue". Save to memory first any decision that is written nowhere else.

This repo (ivanaf03/workbench, personal) goes straight to main: commit, then `bin/publish`. Never use it for other repos.

Never paste file contents into this session. Ask workers for conclusions only.
