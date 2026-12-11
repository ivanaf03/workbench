# Workflow (every repo, overrides repo AGENTS.md on push, PR and ask rules)
1. Create the issue from the requirements I give. Show me the draft before filing it. Every issue you file is assigned to me: `gh issue create --assignee @me`.
2. Implement with `solve-issue`. Commit freely on the branch `<type>/issue-<N>-<slug>` (e.g. feat/issue-1000-do-something).
3. When done, tell me before pushing. I do the checks myself.
4. Never run tests, emulators or manual checks unless I ask.
5. After I approve: push and open the PR. Base is `develop` if it exists, otherwise the default branch.
6. Every branch you push is linked to its issue and every PR is assigned to me:
   - Before the first push: `gh issue develop <N> --name <branch> --base <base>`, then `git push`. If the branch already exists on the remote, skip it; the PR's `Closes #N` links it.
   - Make sure the issue is assigned to me: `gh issue edit <N> --add-assignee @me`.
   - `gh pr create ... --assignee @me` with `Closes #N` in the body.
