# AI Workspace

> Everything related to building, running, and documenting agentic AI systems lives here.

---

## At a Glance

```
AI/
├── blueprints/   Build agents        Define, scaffold, and script new agents
├── SelfReflection/  Learn & improve  Mistakes, and future reflection systems
├── platform/     Run agents          Infra, tool adapters, CI/CD pipelines
├── repos/        Ship projects       Library repos and feature codebases
└── docs/         Share knowledge      Architecture, proposals, runbooks
```

---

## Directory Breakdown

### `blueprints/` — How you build

Everything needed to define and stand up a new agent.

- **Agent definitions** — orchestration and domain-specific agent specs
- **Scaffolding templates** — starter skeletons so new agents are consistent from day one
- **Scripts** — CLI helpers that automate the boring parts of setup

> One question: *"I need to create something."* One folder: `blueprints/`.

### `platform/` — How you run

Everything needed to deploy and operate what you've built.

- **Infrastructure** — IaC templates (Terraform, Pulumi, k8s manifests)
- **Tool adapters** — vector DB, LLM API wrappers, execution sandboxes
- **Workflows** — CI/CD pipelines and orchestration definitions

> One question: *"I need to deploy or connect something."* One folder: `platform/`.

### `repos/` — What you ship

Actual codebases and curated libraries.

| Repo | What it is |
|---|---|
| `AwesomeClaudeCode/` | Curated patterns and resources for Claude Code |

> New projects and libraries get added here. This is where real code lives.

### `SelfReflection/` — How you improve

Systems for learning from experience and getting better over time.

- **`mistakes/`** — the Mistake Learning System: entries, principles, anti-patterns, analysis tools, and research

> One question: *"How do we get smarter over time?"* One folder: `SelfReflection/`.

### `docs/` — What you know

Decisions, context, and onboarding material that spans the whole workspace.

- Architecture diagrams and design records
- The original workspace proposal (`BEGINNING_PROPOSAL.md`)
- Runbooks and onboarding guides

---

## Workspace Context

This `AI/` directory sits inside a larger workspace organized by domain:

```
Workspace/
├── AI/        Agentic AI development (you are here)
└── Tools/     Standalone utilities (Dictation, etc.)
```

The workspace is **category-based** — work is grouped by what it *is*, not by when it was created. When a new domain emerges, it gets its own top-level folder.

---

## Design Principles

**Group by concern.** Folders collect things you reach for at the same time. Building an agent? `blueprints/`. Deploying it? `platform/`. Both are needed, but at different moments.

**Earn your folder.** Structure grows with content, not ahead of it. An empty folder is noise. A folder with real files is navigation.

**Readable without opening a file.** The sidebar alone should tell you where to go. If you have to read a README to find the right folder, the naming failed. 

