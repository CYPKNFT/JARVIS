# Mistake Learning System

> We learn from mistakes. This system captures errors, extracts principles, detects patterns, and feeds them back into decision-making so we never repeat them.

---

## Architecture

```
mistakes/
├── research/      Understand WHY      Theory, methodologies, prior art
├── entries/       Capture WHAT         Individual mistake records (atomic)
├── principles/    Extract HOW          Generalized lessons (emerge from entries)
├── patterns/      Detect THEMES        Named anti-patterns (emerge from principles)
└── analysis/      Surface INSIGHTS     CLI tools to query and analyze the corpus
```

## The Emergence Loop

```
Entries ──→ Principles ──→ Patterns ──→ Decision Guard ──→ Fewer Mistakes
  ↑                                           │
  └───────────────────────────────────────────┘
```

Each layer builds on the one below it. Intelligence compounds over time:

| Layer | What | Trigger |
|---|---|---|
| **Entries** | Raw mistake records | Something went wrong |
| **Principles** | Generalized lessons | 2+ entries share the same root cause |
| **Patterns** | Named anti-patterns | Related principles cluster into a theme |
| **Decision Guard** | Active protection | Lives in CLAUDE.md + memory, checked before decisions |

## How It Works

### Recording a mistake

Create a new file in `entries/` following the naming convention: `NNN-short-title.md`. Each entry is atomic and self-contained with structured frontmatter for tags, category, severity, and cross-references.

### Principle extraction

When you notice 2+ entries pointing to the same root lesson, create a principle in `principles/`. A principle links back to its supporting entries and gains confidence as more evidence accumulates.

### Pattern detection

When related principles cluster around a theme, name the anti-pattern in `patterns/`. Patterns provide decision heuristics — "before you do X, check Y."

### Decision guard

The sharpest principles and patterns get promoted to Claude memory and CLAUDE.md. This is the active layer — it shapes decisions before they're made, not after they fail.

## Agent Integration

The mistake learning agent (defined in `blueprints/`) operates on this system:
- Analyzes new entries for principle extraction
- Detects pattern clusters across principles
- Recommends decision guard updates
- Runs periodic retrospectives across the corpus

## Design Principles

**Atomic entries.** One mistake, one file. Never bundle. Atoms are searchable, linkable, and composable.

**Earned emergence.** Principles and patterns are not invented — they are extracted from evidence. No principle without 2+ supporting entries.

**Living system.** The decision guard evolves. Principles gain or lose confidence. Patterns get refined. Nothing is carved in stone.

**Research-backed.** The `research/` folder captures the theory and methodology that underpins how we analyze mistakes. The system itself is informed by prior art.
