# SharedTree MCP server

SharedTree is one memory for all your AI assistants. Tell one assistant something worth keeping, and every assistant you connect can recall it later. Assistants write it into readable articles, one per person, place, project or topic, that you can review, edit, export or delete at [sharedtree.com](https://sharedtree.com).

This repository describes the hosted MCP server. The server itself is operated by SharedTree; there is nothing to install.

## Server

- **URL:** `https://mcp.sharedtree.com/mcp`
- **Transport:** Streamable HTTP (stateless)
- **Auth:** OAuth 2.1 with dynamic client registration and PKCE. Clients discover the authorization server from `https://mcp.sharedtree.com/.well-known/oauth-protected-resource`. Command-line clients can use a personal access token (`st_pat_…`) created at sharedtree.com instead.

## Tools

| Tool | What it does |
| --- | --- |
| `search` | Find articles in your Tree |
| `fetch` | Read one article in full, or an earlier version of it with `version` (owners only) |
| `backlinks` | List the articles that link to an article |
| `create_article` | Add new articles |
| `update_article` | Edit an article with small changes (earlier versions stay in its history) |
| `forget` | Delete an article (after confirming with you); an owner can restore it for 30 days |
| `list_forgotten`, `restore_article` | List recently forgotten articles and bring one back. With `version`, `restore_article` reverts an article to that earlier version, saved as a new version so the revert can be undone (owners only) |
| `trees` | List your Trees and which one new articles go in |
| `propose_guidance` | Save your guidance (instructions for all your assistants): the assistant shows you the change, then saves it directly. You can see and restore every version on Account → Guidance at [sharedtree.com](https://sharedtree.com/account#guidance) |
| `propose_tree_settings` | Propose a change to a Tree's name or purpose; nothing changes until you approve it on the website |
| `how_to` | The full steps of a SharedTree skill: recall, writing, splitting a Tree, organizing, audit |
| `accept_invitation` | Accept or decline an invitation link someone sent you, as you, with no website sign-in. A link to connect with a person connects your accounts and puts any package it carries in your inbox; a link to join a Tree, or to share or follow one, is accepted on the website |
| `export` | Export your Tree |
| `import` | Bring in what someone sent you (a Markdown file, a ZIP of Markdown files, a SharedTree export ZIP, or a package in your inbox): preview its items first, then keep only the ones you choose, each in the Tree you pick. Nothing is saved until you confirm |
| `ping` | Check the connection |

Connecting with people, listed to everyone:

| Tool | What it does |
| --- | --- |
| `people` | Your People: connections, who waits on you to accept a request to connect, everyone you know on SharedTree, and the people in your Trees you haven't invited yet (`find`); ask someone you know to connect (`request`); accept, ignore, end, block or unblock (`change`) |
| `invite` | Make a link to connect with a person, optionally carrying a package; this works for everyone. Links to share, follow or connect a whole Tree need sharing on for that Tree |
| `send_to_person` | Send a connected person a package (curated excerpts) or a question |
| `inbox` | What connected people sent you, and recording what you kept |
| `sent` | What you sent, and what each recipient did with it |
| `changes`, `checkpoints` | What changed in a Tree since you last sent someone something |

Sharing, listed when sharing is on for one of your Trees:

| Tool | What it does |
| --- | --- |
| `invitations` | List, cancel or renew your links |
| `invite_person` | Make someone a member of a whole Tree |
| `connections` | Review and decide connections between Trees |
| `share_article`, `shared_updates` | Publish one article to a connected Tree; read what connected Trees changed |
| `person_identities`, `propose_person_identity`, `dismiss_person_identity` | Confirm which account is the person an article is about |

When people wait on you to connect, or packages wait in your inbox, `search` and `fetch` results say so. The server is the source of truth for its tools.

Full reference: [sharedtree.com/docs/api](https://sharedtree.com/docs/api) · OpenAPI: [sharedtree.com/openapi.json](https://sharedtree.com/openapi.json)

## Plugin and skills

This repository is also an installable plugin: `.mcp.json` connects the server, and `skills/` adds workflows that call SharedTree's tools:

- **recall-from-my-tree**: read your Tree at the start of a conversation and whenever a person, place, project or decision comes up, and cite the articles used
- **write-to-my-tree**: save facts without duplicates, with sources, Pacific time unless your guidance names another zone, and no secrets
- **split-my-tree**: move part of your Tree into a new Tree for another audience, such as a household Tree shared with a spouse
- **organize-my-tree**: file articles into folders, draft a root note, merge duplicates, add links, fix wrong facts
- **audit-my-tree**: a read-only health check: stale hubs, duplicates, conflicts, orphans, broken links, misplaced content, suspected secrets
- **import-my-memories**: copy what an assistant already knows about you into SharedTree
- **keep-a-local-copy**: download your Tree as Markdown with `@sharedtree/cli` and grep it

The skills only orchestrate; the server owns the rules and instructions. The first five load their full steps from the server's `how_to` tool, which clients without skills use too.

Install in Claude Code:

```
/plugin install sharedtree --marketplace trevorallred/sharedtree-mcp
```

## Set up

Add `https://mcp.sharedtree.com/mcp` as a custom connector in your assistant, then sign in to SharedTree and approve access. Step-by-step guides for Claude, ChatGPT, Grok, Cursor, Claude Code and other clients: [sharedtree.com/connect](https://sharedtree.com/connect).

## Try it

1. Connect the server and sign in. Sign-up is open (Google or an emailed code).
2. In a new chat: "Remember that my test cabin at Bear Lake sleeps eight."
3. In another new chat: "How many people can my cabin sleep?" The assistant should answer eight.

## Local copy

Keep a Markdown copy of your Tree on your computer: `npx @sharedtree/cli login`, then `npx @sharedtree/cli pull`.

## Privacy and support

- Privacy policy: [sharedtree.com/privacy](https://sharedtree.com/privacy)
- Terms of service: [sharedtree.com/terms](https://sharedtree.com/terms)
- Support: [sharedtree.com/support](https://sharedtree.com/support), or open an issue in this repository.
