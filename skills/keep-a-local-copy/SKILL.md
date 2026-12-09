---
name: keep-a-local-copy
description: Download the user's SharedTree articles as local Markdown files and search them with grep. Use when the user wants a local copy, offline access, or to grep or search their SharedTree from the command line.
---

# Keep a local copy

Requires a shell and Node.js 20 or later. Use the published CLI; never hand-roll API calls.

1. Check sign-in: `npx @sharedtree/cli status`. If it reports no login, ask the user to run `npx @sharedtree/cli login` (it opens a browser to approve access; `--no-browser` prints the link instead). On a machine without a browser, the user can set `SHAREDTREE_TOKEN` to an access token (`st_pat_...`) created at sharedtree.com/connect instead.
2. Pull: `npx @sharedtree/cli pull ~/sharedtree` (or the folder the user prefers). It writes one Markdown file per article in `articles/`. Run with no folder inside an existing copy, `pull` updates that copy in place. Add `--json` for a machine-readable summary.
3. Search the copy with `grep -ri "<term>" ~/sharedtree` (or `rg`). Files are Markdown with links between articles. Don't edit them: the next pull overwrites changed files.
4. Pull again any time; only changes download, and anything deleted or forgotten in SharedTree is removed locally. `--full` downloads everything again.

Exit codes: 3 means sign in again, 4 means the token cannot read this Tree, 5 means pick another folder (it is not a SharedTree copy or holds another Tree), 6 means retry later.
