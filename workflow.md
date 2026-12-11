# Workflow (every repo, overrides repo AGENTS.md on push, PR and ask rules)
1. Create the issue from the requirements I give. Show me the draft before filing it.
2. Implement with `solve-issue`. Commit freely on the branch `<type>/issue-<N>-<slug>` (e.g. feat/issue-1000-do-something).
3. When done, tell me before pushing. I do the checks myself.
4. Never run tests, emulators or manual checks unless I ask.
5. After I approve: push and open the PR. Base is `develop` if it exists, otherwise the default branch.
6. Assign me on the PR and link the branch to the issue (`Closes #N`).
