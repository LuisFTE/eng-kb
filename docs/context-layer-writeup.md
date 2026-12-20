# Knowledge-Graph Context Layer for Coding Agents

A self-maintaining, graph-structured context layer over a codebase, built to be consumed by AI coding agents at a fraction of the tokens — and readable by humans as always-current documentation.

> **Status:** reference implementation with generic examples. The interesting part is the design; this writeup documents the architecture and the decisions behind it. **License:** MIT.
>
> PDF version: [context-layer-writeup.pdf](context-layer-writeup.pdf)

## The problem

Coding agents are bottlenecked by context, not intelligence. Point one at a large multi-service codebase and you hit the same wall every time:

- **Dumping the repo into context is wasteful and shallow.** You pay for thousands of tokens of code the agent doesn't need, and still miss the relationships (who calls what, what breaks if this changes) that don't live in any single file.
- **RAG over raw code retrieves snippets, not structure.** It can find a function; it can't tell you the blast radius of changing it, or which service owns a failure you're staring at.
- **Documentation goes stale the moment it's written,** so agents (and humans) learn not to trust it.

The thing an agent actually needs is a **map** — entities, relationships, and just enough summary to decide where to look next — that stays honest as the code changes.

## The core idea: progressive disclosure over a knowledge graph

Model the system as a graph of typed entities (services, datastores, infrastructure, etc.), stored as Markdown in a git repo, and let the agent read only the depth a question requires. Three layers, shallow to deep:

1. **Nodes** — relationships + a short summary + provenance.
2. **Content files** — the typed detail behind a node.
3. **Source code** — reached only when the question demands it.

The agent answers at the shallowest layer that suffices and escalates on insufficiency. That escalation discipline is where the large token savings come from — most questions never reach the code.

## Architecture

### Layer 1 — Nodes

Each node carries:

- **Relationships** (graph edges) to other nodes — the structure RAG can't give you.
- **A summary** of its attached content file.
- **The git SHA** of the source at ingestion time, used for staleness checks.

Node types are deliberately not limited to services — there are nodes for datastores/tables, infrastructure, and anything else that makes up the system. The agent reads nodes first; if the summaries answer the question, it stops here.

### Layer 2 — Content files

Every content file is attached to a node. Files are typed by what they describe, so the agent can fetch exactly the facet it needs. For a service, that might be:

- **Main file** — primary behavior and responsibilities.
- **Schemas** — data shapes and contracts.
- **Failure modes** — how it breaks, what the symptoms look like.
- **Component files** — deeper implementations of sub-parts (queue consumers, writers, etc.).
- **Ops files** — where it's deployed, key metrics, alarms, dashboard links.

Content files also carry a **repo map**: file names + line numbers that point into the actual source.

### Layer 3 — Source code

If the question still isn't answered — or it's a precise code question — the agent uses the repo map to jump straight to the relevant source, reached via symlink or a code-host integration (e.g., an MCP server). No blind grepping through the whole tree.

## Why it saves tokens: grep + navigate

Two independent axes, both of which matter:

- **The node/content split cuts tokens-per-read.** The agent reads compact summaries first and only pulls heavy detail on escalation — roughly an order-of-magnitude reduction versus loading content or code up front.
- **Navigation cuts number-of-reads.** Relationships let the agent traverse precisely (and reason about blast radius) instead of re-searching from scratch.

In practice, effectiveness comes from **grep + navigate**, not pure node-to-node traversal. Grep finds the entry point and catches cross-cutting matches; relationships give precise traversal once there's a foothold. Grep stays cheap because it hits the compact node layer, not full content or source.

## Access & distribution

- **The graph is itself a git repo.** It lives on disk and is navigated lazily — not loaded into every session.
- **Entry point:** a small orientation node loads first (what this codebase is, what exists in the graph), and the agent greps/navigates outward from there.
- **Packaging (planned):** a thin global entry point (a skill or CLAUDE.md that holds *where* the graph is and *how* to traverse it, not the payload), and/or a plugin / MCP server so any agent can consume it.

## Staying fresh

- **Current approach (a skill):** check whether the stored commit SHA is still the newest. If not, look at the changes merged since that SHA and ingest a diff only if it affects behavior/logic.
- **Planned:** a webhook + update service that ingests each merge automatically, with guards against bloat — a size cap per content file and/or an LLM-as-judge step to skip irrelevant diffs.

## Self-healing

When the agent finds a gap in the graph while answering a question, it fills the gap and opens a PR. The graph improves through normal use instead of decaying — closer to infrastructure that repairs itself than docs that rot.

## Dual-use: documentation for humans

Because every node and content file is Markdown, and there's a visualizer UI ([eng-viz](https://github.com/LuisFTE/eng-viz)) to browse the graph, the same artifact doubles as human-readable, always-current system documentation — maintained by the same ingestion/update pipeline that serves the agent. Docs stop being a separate thing you forget to update.

## Composability

Multiple graphs can be loaded together to form a larger one (team → org scale), supported by the visualizer. The context layer federates instead of fragmenting.

## Design decisions & open questions

The parts I'd most want to talk through — where the real engineering tradeoffs live:

- **Provenance / confidence tagging per assertion** (code-derived vs. human-verified vs. AI-inferred), so the self-healing loop can't quietly harden AI inferences into "fact."
- **Deterministic prefilters before any LLM judge** for diff ingestion — use signature/schema/infra/alert changes to decide cheaply, and reserve the model for genuinely ambiguous cases. Bias toward ingest-on-doubt.
- **Compaction over truncation** when a file hits its size cap — push overflow down a layer rather than dropping detail.
- **Hybrid freshness** — webhook-driven updates for hot paths, lazy reconciliation for cold ones — plus propagating staleness along edges for cross-cutting changes.
- **Assertion-based verification** — turn checkable doc claims into tests (or link them to existing repo tests) so "the logic still matches the docs" is a deterministic check, not a circular LLM re-read.

## What this demonstrates

A context layer for agents that is **structured** (a graph, not a pile of chunks), **economical** (progressive disclosure, ~10x fewer tokens on typical questions), **honest** (provenance + freshness as first-class concerns), and **self-maintaining** (gaps become PRs). The bet: as coding agents get cheaper and more capable, the binding constraint becomes the quality and economy of the context you can feed them — and that context should be a living graph, not a snapshot.
