---
name: commit-push
description: Commit and push all local changes in this repository.
---

Commit and push all local changes in this repository. Follow these steps:

1. Run `git status` and `git diff` to understand what changed.
2. Stage modified and untracked files, excluding files that look like secrets or generated noise.
3. Write a concise, imperative, one-line commit message that accurately summarizes the changes.
4. Commit with that message and append this co-author trailer:
   `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>`
5. Push to `origin`.
6. Report the commit hash and list of committed files.
