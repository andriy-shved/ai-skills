---
name: cleanup-ai-branches
description: Audit AI-created Git branches in the current repository against main and, when requested, remove branches whose changes are already incorporated, both locally and on the remote.
---

# Clean up AI-created Git branches

1. Identify the current repository, its local `main`, and the remote that owns `main` (usually `origin`). Fetch that remote and use `git ls-remote --heads` for its live branch inventory. Check local branches and all linked worktrees. If you cannot verify remote state, report the blocker before deleting anything.
2. Identify AI-created branches using established naming conventions or provenance such as associated agent runs or PRs. Treat `codex/*` and `ccr-*` as common conventions. Preserve branches with unclear ownership and report them separately.
3. Check each existing local and remote tip independently. Use `git merge-base --is-ancestor` against the relevant `main`, and require remote `main` to contain the work before removing a remote branch. If both copies exist, verify both against their respective baselines before removing either. For squash or rebase cases, compare the branch's changes with current main. Patch equivalence alone can miss later reverts. A clean trial merge whose tree equals main's tree is useful evidence. Preserve branches with any unique changes, conflicts, or uncertain equivalence. Summarize what remains.
4. Delete only when the user requested deletion. Skip branches checked out in any worktree. Delete local branches with `git branch -d` when Git accepts the deletion, and recheck the tip before any deletion that bypasses Git's merge check. For remote deletion, use `git push --force-with-lease=refs/heads/<branch>:<verified-tip> <remote> :refs/heads/<branch>` so a changed tip is preserved. If a lease fails, recheck before retrying. Leave main and unrelated branches alone.
5. Verify the result using the local branch list and live remote heads. Report which branches were deleted locally, which were deleted remotely, and which were kept or could not be verified.
