---
name: import-my-memories
description: Copy what this assistant already knows about the user into SharedTree. Use when the user asks to import, move, sync or back up their memories or profile into SharedTree.
---

# Import my memories

1. Gather the durable facts you already know about the user from your own memory and this conversation: people and how they relate to the user, places, work and projects, preferences, routines, important dates and past decisions.
2. Leave out secrets, credentials, financial or government identifiers, and anything the user has asked you not to keep. When unsure whether something is sensitive, ask.
3. Group the facts by subject: one article per person, place, project, organization, event or topic. Write each fact with names, not pronouns.
4. For each subject, `search` its name (nicknames and other spellings in `alternates`). If an article fits, `fetch` it and add only what is missing with `update_article` (`append` under a heading such as "Facts", using the `baseVersion` fetch returned).
5. Create the rest with `create_article`, up to 20 per call. Link related articles as `[Name](art_...)`, or `[Name](new:<ref>)` for one created in the same call, and give each call a stable `idempotencyKey` so a retry never duplicates it. On `possible_duplicate`, update the article it names instead.
6. Tell the user how many articles you created and updated, with their links, and suggest the organize-my-tree skill afterwards.
