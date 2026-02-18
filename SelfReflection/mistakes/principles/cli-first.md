---
id: cli-first
title: CLI-first, not API-first
confidence: hypothesis
supporting_entries: [001]
date_extracted: 2026-02-14
tags: [architecture, simplicity, unix-philosophy]
---

# CLI-first, not API-first

> If the only consumer is local, a CLI is always leaner than an API. Only graduate to an API when you have a real network boundary to cross.

## The Principle

Default to building tools as CLI programs. A CLI is a function call with a clean contract: arguments in, stdout out, exit code for status. No server lifecycle, no port management, no HTTP overhead.

**Promote to API only when:**
- The consumer is on a different machine
- Multiple consumers need concurrent access with shared state
- You need persistent connections (websockets, streaming)

**Stay as CLI when:**
- Caller and callee are on the same machine
- The operation is request-response (no shared state needed)
- The tool is called by scripts, agents, or other CLIs

## Supporting Evidence

| Entry | Summary |
|---|---|
| [#001](../entries/001-apis-over-clis.md) | Built Context7 and services as Flask APIs when CLIs would have been simpler |

## Confidence

**Hypothesis** — supported by 1 entry. Needs more evidence to become established.
Will be promoted to **Supported** when a second entry reinforces this lesson.
