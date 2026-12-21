# Workflow (every repo, overrides repo AGENTS.md on push, PR and ask rules)
1. Create the issue from the requirements I give. Show me the draft before filing it. Every issue you file is assigned to me: `gh issue create --assignee @me`.
2. Implement with `solve-issue`. Commit freely on the branch `<type>/issue-<N>-<slug>` (e.g. feat/issue-1000-do-something). Link the branch to its issue (Development) as soon as you create it: `~/Desktop/Innogando/workbench/bin/link-branch <owner/repo> <N> <branch> $(git rev-parse HEAD)`, run on the fresh branch before any commit. `bin/wt` does it for you.
3. When done, tell me before pushing. I do the checks myself.
4. Run only the tests the change affects: the test files of each changed source file, the changed test files and the tests that import what changed. Run them once, before the hand-back (`flutter test <files>` / `pytest <files>`), and report only the failures. Never the full suite, coverage, emulators or manual checks unless I ask.
5. After I approve: push and open the PR. Base is `develop` if it exists, otherwise the default branch.
6. Every branch you push is linked to its issue and every PR is assigned to me:
   - Before the first push, run `link-branch` again (same arguments): it prints the branch if it is already linked, or links it now. Then `git push`. A branch can only be linked while it does not exist on the remote, and `Closes #N` does not link it when the base is `develop`. If the script says the branch exists unlinked, tell me to link it from the PR sidebar.
   - The linked branch exists on the remote at the commit the local branch started from, so the first push fast-forwards. Do not rebase the branch onto a newer base before that push. If the push is rejected, stop and tell me; never force-push.
   - Make sure the issue is assigned to me: `gh issue edit <N> --add-assignee @me`.
   - `gh pr create ... --assignee @me` with `Closes #N` in the body.
7. A linked branch is not a linked PR. Right after opening the PR, link it to its issue yourself: `~/Desktop/Innogando/workbench/bin/link-pr <owner/repo> <N> <PR>`. It links it (safe to repeat), checks that GitHub shows it and prints `<owner/repo>#<N> <- PR #M`. Never report a PR as linked without that line. If the script fails, tell me `<issue URL> ← PR #M` so I link it from the issue's Development sidebar.
