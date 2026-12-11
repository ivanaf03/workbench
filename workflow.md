# Workflow (every repo, overrides repo AGENTS.md on push, PR and ask rules)
1. Create the issue from the requirements I give. Show me the draft before filing it. Every issue you file is assigned to me: `gh issue create --assignee @me`.
2. Implement with `solve-issue`. Commit freely on the branch `<type>/issue-<N>-<slug>` (e.g. feat/issue-1000-do-something).
3. When done, tell me before pushing. I do the checks myself.
4. Never run tests, emulators or manual checks unless I ask.
5. After I approve: push and open the PR. Base is `develop` if it exists, otherwise the default branch.
6. Every branch you push is linked to its issue and every PR is assigned to me:
   - Before the first push: `~/Desktop/Innogando/workbench/bin/link-branch <owner/repo> <N> <branch> <base>`, then `git push`. A branch can only be linked while it does not exist on the remote, and `Closes #N` does not link it when the base is `develop`. If the script says the branch exists, tell me to link it from the PR sidebar.
   - Make sure the issue is assigned to me: `gh issue edit <N> --add-assignee @me`.
   - `gh pr create ... --assignee @me` with `Closes #N` in the body.
