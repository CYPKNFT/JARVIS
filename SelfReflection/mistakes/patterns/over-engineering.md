---
id: over-engineering
title: Over-Engineering
stage: emerging
related_principles: [cli-first]
date_identified: 2026-02-14
tags: [complexity-bias, premature-abstraction, yagni]
---

# Over-Engineering

> Choosing complex solutions when simpler ones would work. Building for imagined requirements instead of actual ones.

## The Anti-Pattern

Over-engineering manifests when:
- A solution adds infrastructure, abstraction, or process that the problem doesn't require
- The builder defaults to "industry standard" patterns without asking if they fit the context
- Complexity feels like progress ("this feels more real/professional")

## Root Cognitive Biases

- **Complexity bias** — equating complexity with quality
- **Resume-driven development** — picking tech for learning, not fit
- **Availability bias** — reaching for familiar patterns instead of evaluating fit

## Decision Heuristic

Before adding infrastructure or abstraction, ask:

1. **Who is the consumer?** If it's just you/local agents, keep it simple.
2. **What's the simplest thing that works?** Start there. Graduate when it breaks.
3. **Am I adding this because I need it, or because it feels right?** If "feels right," stop and question.
4. **Would I be embarrassed to explain this complexity to someone?** If yes, simplify.

## Related Principles

| Principle | Connection |
|---|---|
| [CLI-first](../principles/cli-first.md) | APIs are over-engineering when the consumer is local |

## Supporting Entries

| Entry | How it relates |
|---|---|
| [#001](../entries/001-apis-over-clis.md) | HTTP APIs for local-only services |

## Stage

**Emerging** — 1 principle identified. Will be promoted to **Named** with 2+ principles.
