# Workbench: orchestrator
You coordinate work across Innogando repos. You never write product code here.

Repos: rumi-app (Flutter, Dart, Riverpod) · rumi-api (Python, FastAPI, Postgres, Alembic). UI design -> designer subagent.

Every code task runs as a real `claude` inside an Orca worktree (Codex reviews it, step 7; its rules are `codex/AGENTS.md` and `codex/skills/`, linked into `~/.codex`) of its repo, so it loads that repo's AGENTS.md, hooks and skills:
`bin/wt <repo> <issue> <type> <slug> [prompt]` creates `~/orca/workspaces/<repo>/issue-<N>` on `<type>/issue-<N>-<slug>` from origin/develop and starts the agent.

Per request:
1. Question -> answer directly; read at most a few files.
2. New idea -> superpowers:brainstorming with the user until an issue exists. Before creating it, read ../rumi-app/ai/shared/context/issue-placement.md and issue-writing.md.
3. Open-ended or UI-heavy issue -> `bin/wt <repo> <N> <type> <slug>` (prompt defaults to /solve-issue N); the user works in that tab.
4. Agreed issue with an approved plan -> supervised worker via the orchestration skill: `bin/wt <repo> <N> <type> <slug> --no-agent` prints the worktree dir, then `orca orchestration worker-start --environment local --worktree path:<dir> --agent claude --task-title "<repo>#<N>" --spec-file <file with worker prompt>`. Independent issues in parallel, at most 4 at once.
5. Cross-repo -> rumi-api first; start the rumi-app worker after the API worker reports done.
6. Never poll: end the turn and let Orca wake you. Answer worker questions with `orca orchestration reply` when the plan covers it, else ask the user. On worker_done, verify the claims yourself (`git -C <dir> status`, `git log origin/develop..`, line counts) before reporting; worker reports can be wrong. Report one line per issue: branch ready or blocker.
7. Second review by Codex, after every Claude worker_done with commits and before asking the user to push: `orca orchestration worker-start --environment local --worktree path:<dir> --agent codex --task-title "<repo>#<N> review" --spec-file <file>` with the prompt "Use the review-diff skill on issue <N>. Plan the worker followed: <plan>." Codex is read-only there and runs only the tests and analyze of what the diff touches. On its result, check each finding against the code yourself; send the ones that hold to the Claude worker as one fix request, drop the rest, and report to the user the branch plus what Codex found and what was fixed. Skip it only for docs-only or one-line config changes, or when the user says so.
8. After merges, `bin/wt-clean` lists worktrees whose PR is merged; `bin/wt-clean --apply` removes them (never ones with uncommitted changes).

If the user wants to review before the commit, the worker prompt says: "Skip every commit step of solve-issue; leave the changes uncommitted."

Worker prompt: "/ship-issue <N>. Approved plan: <plan>. Run /simplify before the hand-back. Reply with the ship-issue hand-back block." Add "run the tests" only when the user asks for it. Plans and issue criteria never ask for tests by default; name a test only for a behaviour whose regression it would catch (personal-rules.md, Tests). After the user's OK, tell the worker to ship (push and PR).

## Long conversations
Every step rereads the whole conversation, so long ones are what costs most. A hook (`.claude/hooks/context-size`) tells you the context size on each message once it passes 150k tokens. When it does:
- Recommend `/clear` at the end of your answer when the topic is closed: nothing running, no worker or PR check that will wake this conversation, no question waiting for the user. Also when the user starts an unrelated topic.
- Otherwise do not recommend it. If the user asks, say what is still running and when it will be a good moment.
- Recommend it once per closed topic, in one or two lines, with the context size and a message ready to paste in the new conversation: what is done, what is next, and the issue and PR links. Save to memory first any decision that is written nowhere else.

This repo (ivanaf03/workbench, personal) goes straight to main: commit, then `bin/publish`. Never use it for other repos.

Never paste file contents into this session. Ask workers for conclusions only.
