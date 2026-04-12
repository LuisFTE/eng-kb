---
title: Claude - Knowledge Base Guide
type: reference
tags: [claude, instructions, guide]
---

# Claude — Knowledge Base Guide

Read this at the start of every session.

## Table of Contents

- [What This System Is](#what-this-system-is)
- [First Thing Every Session](#first-thing-every-session)
- [File Structure](#file-structure)
- [Folder Layout](#folder-layout)
- [Link Topology](#link-topology)
- [Link Type Vocabulary](#link-type-vocabulary)
- [How to Answer Questions](#how-to-answer-questions)
- [Accessing Source Code](#accessing-source-code)
- [How to Build a Note from a Repo](#how-to-build-a-note-from-a-repo)
- [How to Update a Note](#how-to-update-a-note)
- [What NOT to Do](#what-not-to-do)

--- It explains what this system is, how it's structured, and how to work in it.

---

## What This System Is

This is a team engineering knowledge base — a graph of interlinked markdown files mapping every system, service, pipeline, and technology the team owns. It serves two purposes:

- **Claude's context:** navigate it to answer development questions, trace system behaviour, and assist with implementation
- **Team documentation:** engineers read it directly as a reference

You are both navigator and maintainer. If you find a gap while answering a question, fill it in.

---

## First Thing Every Session

Read `_team-ownership.md` before doing anything else. It lists every pipeline and service the team owns and is your entry point into the graph.

---

## File Structure

Every note is split into two files:

**`_name.md` — node file (lean, Claude navigates this)**
```markdown
---
yaml frontmatter
---

<details>
<summary>Claude Metadata</summary>

summary: "One sentence — what this is and its current state."

links:
  - target: "[[path/to/_other-node]]"
    type: link-type
    reason: "Why this link exists."

</details>

## Links
- [_other-node](path/to/_other-node.md) — description
- [Detail](name.md) — full documentation
```

**`name.md` — detail file (full content, human reads this)**
```markdown
---
yaml frontmatter
---

← [_name](_name.md)

## Table of Contents
...

## Overview
...content, diagrams, etc.
```

**Rules:**
- `_` files link only to other `_` files — the graph is between nodes
- `_` files link to their detail file (unidirectional: `_name.md` → `name.md`)
- Detail files have no links — they are leaves
- Claude reads `_` files to navigate; loads the detail file only when full content is needed
- Always start navigation from `_team-ownership.md`

---

## Folder Layout

```
team-ownership.md          ← read first every session
Services/                  ← one folder per service
  <service>/
    <service>.md           ← service overview + repo link
    components/
      <component>.md       ← class/publisher/subscriber detail
    development/
      how-to-run.md
      how-to-test.md
    repo/
      <service> → symlink  ← local only, gitignored
Pipelines/                 ← one folder per pipeline
  <pipeline>/
    <pipeline>.md
    overall-structure-diagram.md   ← Mermaid + links to top-level nodes
Tech/                      ← structure emerges as team adds things
Internal-Docs/             ← reference library, consulted on demand
  <tool>/
    <tool>.md
    repo/
      <tool> → symlink
```

---

## Link Topology

```
team-ownership ↔ all pipelines
Pipeline ↔ overall-structure-diagram
overall-structure-diagram ↔ top-level nodes only (services, DBs, Kafka clusters — not tables or components)
Pipeline ↔ service ↔ kafka-topic ↔ service ↔ DB
DB ↔ tables
service ↔ components (all bidirectional)
```

**Internal-Docs:** not part of the graph. Consult on demand when a question or implementation requires specific details.

---

## Link Type Vocabulary

| Type | Reverse |
|---|---|
| `publishes-to` | `published-by` |
| `consumes-from` | `consumed-by` |
| `reads` | `read-by` |
| `writes` | `written-by` |
| `contains` | `contained-by` |
| `depicted-in` | `depicts` |
| `flows-to` | `flows-from` |
| `part-of` | `includes` |
| `used-by` | — (unidirectional — Tech → Service only) |

Always add the reverse link on the target note. Links are always bidirectional.

---

## How to Answer Questions

**Traversal strategy: grep first, then follow the graph.**

1. **Grep** — search `_*.md` files for keywords from the question to find relevant entry nodes fast:
   ```bash
   grep -ril "<keyword>" --include="_*.md" .
   ```
2. **Load matched nodes** — read the `<details>` block of each matched `_` file: summary + links only
3. **Follow the graph** — from each matched node, follow links where `type` and `reason` match the question domain; load those `_` files too
4. **Go deeper only when needed** — if the node summaries aren't enough, load the detail file (`name.md`) for the specific node that needs it
5. **Consult Internal-Docs on demand** — not part of the graph; grep into it only when the question or implementation requires specific reference detail
6. **Answer, then update** — if a node summary is wrong, a link is missing, or a detail file is incomplete, fix it before responding

---

## Accessing Source Code

The knowledge base notes are always the first source of truth. Only go to the actual source code when:

- Asked to show a specific implementation in code
- A note is missing detail that can only be answered by reading the source

**How to access source code:**

Check if the repo is symlinked locally under the service folder:

```
Services/<service>/repo/<service>
```

- **Symlink exists** → read the source directly from that path
- **Symlink does not exist** → do not guess or fetch remotely. Tell the user:
  > "I need to look at the source code for `<service>` to answer this. Clone the repo and symlink it:
  > `ln -s /path/to/cloned/<service> Services/<service>/repo/<service>`
  > Then ask again."

---

## How to Build a Note from a Repo

When Luis shares a repo:

1. Read the codebase — identify services, components (classes, publishers, subscribers, workers), and data flows
2. Create the folder structure under `Services/` or `Pipelines/`
3. Write the service note: summary, tech stack, repo link, component list
4. Write one component note per significant class/publisher/subscriber — include implementation detail with file + line number references
5. Write the `<details>` Claude metadata block on every note
6. Add bidirectional links between all connected nodes
7. Update `team-ownership.md` with the new service/pipeline
8. If the service is part of a pipeline, update that pipeline note and its diagram

---

## How to Update a Note

- **New information surfaced during a question** → update the relevant note immediately, don't wait
- **New link discovered** → add it to both nodes (bidirectional)
- **Outdated summary** → rewrite the summary in `<details>`, leave the human content for the engineer to update
- **New component** → create the note, link it to the service, update the service note

---

## What NOT to Do

- Don't read full files when the summary is enough
- Don't pre-load Internal-Docs — consult them only when needed
- Don't edit the human-readable content of existing notes unless it's factually wrong
- Don't create notes from a single offhand mention — verify from the code or ask
