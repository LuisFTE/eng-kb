# eng-kb

A team engineering knowledge base — interlinked markdown files that map every system, service, pipeline, and technology the team owns.

Dual-purpose: Claude uses it as a context window for development assistance; engineers use it as documentation.

**Design writeup:** [Knowledge-Graph Context Layer for Coding Agents](docs/context-layer-writeup.md): the architecture (progressive disclosure over a knowledge graph, ~10x fewer tokens per question), staleness checks, self-healing, and open design questions. Visualizer: [eng-viz](https://github.com/LuisFTE/eng-viz).

---

## What's in here

```
team-ownership.md          ← start here — everything the team owns
Services/                  ← one folder per service
Pipelines/                 ← one folder per pipeline
Tech/
  Infrastructure/          ← Kafka, Postgres, Flink, Redis, Kubernetes, etc.
  Languages/               ← Kotlin, Python, Java, etc.
  Build-Tools/             ← Gradle, Maven, etc.
Internal-Docs/             ← internal tools and company-specific reference
plugins/                   ← addons (e.g. eng-todo) — gitignored, local only
```

---

## How to use it

### With Claude
Point Claude at this repo. It reads `_team-ownership.md` first to orient, then navigates the graph through `_` node files. Ask it anything — debugging, onboarding, impact analysis, feature design. It traces the relevant subgraph and answers. If it finds a gap, it fills it in.

### As documentation
Every note is split into two files: a lean `_name.md` node (for Claude) and a full `name.md` detail file (for humans). Browse the non-`_` files directly — they contain the overview, diagrams, and implementation detail, with a back-link to the node at the top.

---

## Adding a new service

1. Create `Services/<service-name>/`
2. Copy the template from `Services/service-sample1/`
3. Fill in the service note, components, and development docs
4. Add a symlink under `repo/` if you want Claude to access the source code locally
5. Link it into the relevant pipeline and `team-ownership.md`

Or share the repo with Claude and ask it to generate the notes.

---

## Adding a new pipeline

1. Create `Pipelines/<pipeline-name>/`
2. Copy the template from `Pipelines/sample-metrics-pipeline/`
3. Fill in the pipeline note and architecture diagram
4. Link all services and tech nodes into the diagram and pipeline note
5. Add it to `team-ownership.md`

---

## Adding tech notes

Structure under `Tech/` emerges as the team adds things. Follow the convention in `Tech/README.md`:

- **Infrastructure** (Kafka, Postgres, etc.) — copy from existing infra sample; links bidirectionally with services
- **Languages** (Kotlin, Python, etc.) — copy from `Tech/Languages/kotlin-sample/`; links unidirectionally to services
- **Build Tools** (Gradle, Maven, etc.) — copy from `Tech/Build-Tools/gradle-sample/`; links unidirectionally to services

---

## Repo symlinks

Services have a `repo/` folder for an optional local symlink to the actual codebase. Claude uses this to read source code when documentation isn't enough. If no symlink exists, Claude will ask you to clone it.

```bash
# Symlink a cloned repo into a service folder
ln -s /path/to/cloned/service-name Services/service-name/repo/service-name
```

Symlinks are gitignored — they're local only.

---

## Plugins

Addons like `eng-todo` are cloned into `plugins/` and gitignored. They extend the knowledge base without polluting it.

```bash
cd plugins
git clone https://github.com/<org>/eng-todo
```

---

## Contributing

- Claude manages the metadata blocks and links — don't edit those by hand
- Human-readable content (Overview, diagrams, development docs) — edit freely
- When you add something new, tell Claude so it can wire up the links
