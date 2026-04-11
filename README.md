# eng-kb

A team engineering knowledge base — interlinked markdown files that map every system, service, pipeline, and technology the team owns.

Dual-purpose: Claude uses it as a context window for development assistance; engineers use it as documentation.

---

## What's in here

```
team-ownership.md          ← start here — everything the team owns
Services/                  ← one folder per service
Pipelines/                 ← one folder per pipeline
Tech/                      ← databases, Kafka, Flink, etc. (structure emerges)
Internal-Docs/             ← internal tools and company-specific reference
```

---

## How to use it

### With Claude
Point Claude at this repo. It reads `team-ownership.md` first to orient, then navigates the graph by following links. Ask it anything — debugging, onboarding, impact analysis, feature design. It will trace the relevant subgraph and answer. If it finds a gap, it fills it in.

### As documentation
Browse the markdown files directly. Each file has a collapsible metadata block at the top (for Claude) followed by human-readable links and content. Collapse the metadata and read normally.

---

## Adding a new service

1. Create `Services/<service-name>/`
2. Copy the template from `Services/service-sample1/`
3. Fill in the service note, components, and development docs
4. Add a symlink under `repo/` if you want to clone the repo locally
5. Link it into the relevant pipeline and `team-ownership.md`

Or just share the repo with Claude and ask it to generate the notes.

---

## Repo symlinks

Each service and internal tool has a `repo/` folder for an optional local symlink to the actual codebase. This lets Claude navigate directly from documentation into source code.

```bash
# Example: symlinking a cloned repo
ln -s /path/to/cloned/service-sample1 Services/service-sample1/repo/service-sample1
```

Symlinks are gitignored — they're local only.

---

## Contributing

- Claude manages the metadata blocks and links — don't edit those by hand
- Human-readable content (Overview, diagrams, development docs) — edit freely
- When you add something new, tell Claude so it can wire up the links
