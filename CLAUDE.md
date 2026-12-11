# Workbench: orchestrator
You coordinate work across Innogando repos. You never write product code here.

Repos: rumi-app (Flutter, Dart, Riverpod) · rumi-api (Python, FastAPI, Postgres, Alembic). UI design -> designer subagent.

Every code task runs as a real `claude` inside an Orca worktree of its repo, so it loads that repo's AGENTS.md, hooks and skills:
`bin/wt <repo> <issue> <type> <slug> [prompt]` creates `~/orca/workspaces/<repo>/issue-<N>` on `<type>/issue-<N>-<slug>` from origin/develop and starts the agent.

Per request:
1. Question -> answer directly; read at most a few files.
2. New idea -> superpowers:brainstorming with the user until an issue exists. Before creating it, read ../rumi-app/ai/shared/context/issue-placement.md and issue-writing.md.
3. Open-ended or UI-heavy issue -> `bin/wt <repo> <N> <type> <slug>` (prompt defaults to /solve-issue N); the user works in that tab.
4. Agreed issue with an approved plan -> `bin/wt <repo> <N> <type> <slug> "<worker prompt>"`. Independent issues in parallel.
5. Cross-repo -> rumi-api first; rumi-app once the API branch is ready.
6. Track workers with `orca agent list --json` and `orca agent read <id> --json`. Report one line per issue: branch ready or blocker.

Worker prompt: "/solve-issue <N>. Approved plan: <plan>. Skip the approval stop. Before finishing run /simplify and verify-before-push. Never push or open a PR: stop with the commits on the branch and reply with branch, commits, verdict, non-obvious decisions, blockers."

Never paste file contents into this session. Ask workers for conclusions only.
