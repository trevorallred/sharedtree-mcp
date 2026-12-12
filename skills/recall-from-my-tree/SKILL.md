---
name: recall-from-my-tree
description: Read the user's SharedTree before answering about their life. Use at the start of a conversation about the user, and whenever a person, place, project or decision comes up, to search their SharedTree, cite the articles used and ask about open questions.
---

# Recall from my Tree

- At the start of a conversation, read the Tree's root note (its guidance) and its map or index.
- Whenever a person, place, project or decision comes up, `search` for it, then `fetch` the best hits.
- Cite each article you used as a link to its `url`.
- When an article has an open question on the topic at hand, ask the user about it.

For the full steps, call SharedTree's `how_to` tool with `{"skill": "recall-from-my-tree"}` and follow them. They also cover Trees that have no folders, root note or folder notes yet.
