---
name: list-local-changes
description: List local Git changes as clickable repository-relative paths, with highlighted HTML previews and brief summaries for modified files. Use when asked what changed locally or to show a formatted diff, including Ukrainian requests such as «покажи список локальних змін».
---

# List local changes

Inspect the current Git repository with `git status --porcelain=v1 -z --untracked-files=all`. Use both staged and unstaged status. Compare the final tracked working-tree content against `HEAD`, and include untracked and staged-new files under Added. Handle rename records as a single change and show both paths. If the user asks for changes made during the chat, use the initial status and edits made during the chat to distinguish earlier work.

Use headings for Added, Modified, and Deleted, omitting empty groups. Use bullet lists. Show the repository-relative path as the label and an absolute local path as its link target. Follow the user's language.

- **Added** — one clickable path per bullet.
- **Modified** — clickable path, clickable 🔍 icon leading to the file's HTML preview, then a short description of the actual change. Use the same format for renamed files and mention the old path.
- **Deleted** — one path per bullet. If the path no longer exists, link its label to a formatted snapshot from Git when available and identify it as the previous version. A deleted file gets no preview icon.

Generate one self-contained HTML file per modified file. Use a directory named `.html-diff-review` for generated previews. Prefer a writable location outside the inspected worktree when links will remain accessible. Inside a repository, ensure `/.html-diff-review/` is ignored by Git (use an existing ignore rule or the local Git exclude file), and omit the directory from the report. Keep generated previews out of commits. Verify that the final links point to files that still exist after generation.

For Markdown, render headings, tables, lists, inline code, and links as HTML. Preserve surrounding content and highlight added content in green and removed content in red with strikethrough. Keep highlights inside the rendered structure, such as changed table rows, so the document stays readable. Resolve relative links against the original Markdown file. For other text formats, use escaped, preformatted text with the same highlighting. Escape repository-controlled HTML instead of executing it. For binary files, show an HTML status summary without a textual diff.

Use read-only Git operations. Do not stage, commit, push, or edit the files being reported.
