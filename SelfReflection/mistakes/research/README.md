# Research

> Theory, methodologies, and prior art that underpin the Mistake Learning System.

## Foundation

This system draws from several disciplines:

### Post-Mortem Culture (Software Engineering)
- **Blameless post-mortems** — focus on systemic causes, not individual blame
- Google's SRE practice: every incident produces a post-mortem, every post-mortem produces action items
- The goal is not punishment but **systemic improvement**

### Root Cause Analysis
- **5 Whys** — keep asking "why" until you reach the structural cause, not the surface symptom
- **Fishbone diagrams** — categorize causes (method, mindset, tooling, environment, knowledge gap)
- The mistake is never the first "what happened" — it's the deepest "why did we think this was right?"

### Learning from Failure (Engineering & Aviation)
- **Black box thinking** (Matthew Syed) — industries that learn from failure outperform those that hide it
- **Swiss cheese model** — failures require multiple aligned gaps. Single mistakes rarely cause disasters; systems of mistakes do. This is why **patterns** matter more than individual entries
- **Pre-mortem** (Gary Klein) — imagine the project has failed, then work backwards to find why. Complements post-mortems

### Cognitive Biases in Technical Decisions
- **Complexity bias** — we default to complex solutions when simple ones suffice (directly caused Mistake #001)
- **Resume-driven development** — choosing technology for personal growth rather than project fit
- **Sunk cost fallacy** — continuing with a bad approach because of time already invested
- **Availability bias** — reaching for familiar patterns (e.g., "I know APIs") instead of evaluating fit

### Feedback Loops & Systems Thinking
- **Double-loop learning** (Chris Argyris) — don't just fix the error, question the mental model that produced it
- **OODA loop** — Observe, Orient, Decide, Act. Mistakes are failures in Orient (wrong mental model) more than Act (wrong execution)
- Single-loop: "the API was wrong, use a CLI" → fixes one instance
- Double-loop: "why did I default to APIs?" → fixes the thinking pattern

## Methodology

### Entry Analysis Framework

When recording a mistake, analyze it at three levels:

1. **Surface:** What went wrong? (the visible symptom)
2. **Structural:** What decision or assumption caused it? (the root cause)
3. **Mental Model:** What way of thinking made that decision feel correct? (the deepest layer)

The principle should address level 2. The pattern should address level 3.

### Principle Confidence Scale

| Level | Evidence | Meaning |
|---|---|---|
| Hypothesis | 1 entry | Plausible lesson, needs more data |
| Supported | 2-3 entries | Recurring lesson, worth acting on |
| Established | 4+ entries | Reliable principle, promote to decision guard |

### Pattern Maturity

| Stage | Description |
|---|---|
| Emerging | 2 related principles noticed |
| Named | Anti-pattern has a clear name and description |
| Actionable | Comes with a decision heuristic ("before X, check Y") |
| Integrated | Embedded in CLAUDE.md / memory as an active guard |

## Future Research Areas

- Quantifying the cost of repeated mistakes (wasted time, rework)
- Predictive patterns: can we detect a mistake *before* it's made?
- Cross-domain mistake transfer: do mistakes in one area predict mistakes in another?
- Optimal review cadence: how often should we retrospect on the corpus?
