# Analysis

> CLI tools for querying, analyzing, and surfacing insights from the mistake corpus.

## Tools

| Tool | Purpose | Status |
|---|---|---|
| `mistakes-stats.sh` | Corpus overview: counts, categories, timeline | Planned |
| `mistakes-check.sh` | Check a decision against known anti-patterns | Planned |
| `mistakes-related.sh` | Find related entries by tags | Planned |

## Design

All analysis tools are CLIs (practicing what we preach). They read the markdown corpus and output structured insights.

Future: these become the interface for the mistake-analysis agent defined in `blueprints/`.
