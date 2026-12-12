---
name: organize-my-tree
description: Tidy the user's SharedTree articles: merge duplicates, link related articles, fix wrong facts and trim long articles. Use when the user asks to organize, tidy or clean up their SharedTree memory.
---

# Organize my Tree

Assistants write SharedTree articles directly, so organizing means tidying the articles that are there. Follow the server's instructions and tool descriptions; they own the rules (article size, linking, audiences).

1. Ask what to focus on (a person, a project, everything) and `search` it, with names and nicknames in `alternates`. `fetch` the articles that look related.
2. Duplicates (two articles about one subject): keep the fuller one, `fetch` it and move the missing facts into it with `update_article`. Call `backlinks` on the other one and repoint each linking article to the one you kept. Then ask the user before calling `forget` on the duplicate (an owner can bring it back with `restore_article` for 30 days).
3. Missing links: where an article names someone or something that has its own article, link it as `[Name](art_...)` with `update_article`.
4. Wrong or outdated facts: replace them with `update_article`. If unsure, keep the best answer and put the others under `## Open questions`.
5. Long articles (`create_article` and `update_article` return a warning when one is getting long): prune repeated or stale lines first, and split only by topic into linked articles.
6. On `version_conflict`, `fetch` again and reapply the edit. Finish with a short summary of what changed, with links.
