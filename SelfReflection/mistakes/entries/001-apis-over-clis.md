---
id: 001
title: Services as APIs instead of CLIs
date: 2026-02-14
category: architecture
severity: high
tags: [over-engineering, complexity-bias, wrong-abstraction-level]
principles: [cli-first]
patterns: [over-engineering]
---

# #001 — Services as APIs instead of CLIs

## What happened

Designed services (Context7, etc.) as HTTP API servers — Flask apps with endpoints, requiring running servers, port management, and HTTP client calls.

## Surface analysis

The services worked but required process management, port allocation, health checks, and HTTP error handling — all unnecessary overhead for a local-only system.

## Root cause (5 Whys)

1. **Why** did we build APIs? → Because "services communicate over APIs" felt like the standard approach.
2. **Why** did that feel standard? → Because web/cloud architecture patterns dominate our mental models.
3. **Why** did we apply cloud patterns? → Because we didn't stop to ask "who is the consumer?"
4. **Why** didn't we ask that? → Because we jumped to implementation before questioning assumptions.
5. **Why** did we jump? → **Complexity bias** — the complex solution felt more "real" than the simple one.

## Mental model failure

The default mental model was "services = servers." The correct model for a personal AI workspace is "services = programs." A CLI is a program. An API server is a program that never stops running and requires a network stack to talk to. When both the caller and the callee are on the same machine, the network stack is pure waste.

## Correct approach

Build services as CLI tools. A CLI is a function call: input in, output out, process exits. No server to run, no ports to manage, no health checks needed. Agents call CLIs the same way a shell script calls `grep` — simple, composable, unix-philosophy.

## Extracted principle

**CLI-first, not API-first.** If the only consumer is local, a CLI is always leaner than an API. Only graduate to an API when you have a real network boundary to cross.

## Related

- Principle: [cli-first](../principles/cli-first.md)
- Pattern: [over-engineering](../patterns/over-engineering.md)
