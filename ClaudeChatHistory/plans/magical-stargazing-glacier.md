# Plan: Reorganize OfflineMPCs — Separate Repos from Custom Files

## Context

OfflineMPCs currently lives inside GitHubVault and mixes 57 cloned repos with your custom-built system (tools, skills, databases). The goal:
- **Repos** → proper homes in GitHubVault by topic
- **OfflineMPCs** → promoted to sister folder at `~/Desktop/Workspace/OfflineMPCs/` with only your custom files + symlinks back to repos

## What stays in OfflineMPCs (YOUR files)

| Item | Size | Description |
|---|---|---|
| `skills/` | 256 KB | 11 SKILL.md files (no .git, 100% yours) |
| `tools/` | 76 KB | 5 CLI scripts: index-docs, search, db, pm, msg |
| `manifests/` | 132 KB | 3 JSON registries |
| `data/` | 1.9 GB | docs-index.db, chromadb/, projects.db, messages.db |
| `tests/` | 44 KB | Test suite |
| `local-software/` | 68 KB | Docker Compose configs (no .git, yours) |
| `.venv/` | 282 MB | Python venv |
| Top-level scripts | ~30 KB | README, TESTING, setup.sh, setup-pc.ps1, clone-*.sh |

## Where repos move to in GitHubVault

### NEW: `GitHubVault/AI/MachineLearning/` (11 repos)

From `OfflineMPCs/docs/ai-ml/` (7):
| Repo | Upstream |
|---|---|
| anthropic-sdk-python | anthropics/anthropic-sdk-python |
| chromadb | chroma-core/chroma |
| llama.cpp | ggml-org/llama.cpp |
| ollama | ollama/ollama |
| openai-python | openai/openai-python |
| qdrant | qdrant/qdrant |
| vllm | vllm-project/vllm |

From `OfflineMPCs/docs/python/` (2 — ML-specific libs):
| Repo | Upstream |
|---|---|
| pytorch | pytorch/pytorch |
| transformers | huggingface/transformers |

Relocated from elsewhere in GitHubVault (2):
| Repo | Current Location |
|---|---|
| MLFromScratch | `AI/MLFromScratch/` → `AI/MachineLearning/MLFromScratch` |
| diffusers | `Lists/HfDiffusers` → `AI/MachineLearning/diffusers` |

### NEW: `GitHubVault/Docs/` (37 repos)

Language/framework/infra reference docs — NOT ML-specific.

**`Docs/python/`** (10 repos):
cpython, django, fastapi, flask, numpy, pandas, pydantic, pytest, requests, sqlalchemy

**`Docs/javascript/`** (13 repos):
drizzle-orm, express, hono, next.js, node, prisma, react, shadcn-ui, svelte, tailwindcss, trpc, vue, zod

**`Docs/rust/`** (6 repos):
axum, clap, rust, rust-book, serde, tokio

**`Docs/go/`** (4 repos):
fiber, gin, go, gorm

**`Docs/infra/`** (4 repos):
docker-docs, kubernetes-website, nginx, terraform

### NEW: `GitHubVault/MCPServers/` (11 repos)

All from `OfflineMPCs/mcp-phonebooks/`:
official-servers, github-mcp, playwright-mcp, notion-mcp, atlassian-mcp, markdownify-mcp, docker-mcp, context7-mcp, exa-mcp, firecrawl-mcp, supabase-mcp

### Already in place (stay, no changes)

| Repo | Location |
|---|---|
| docling | `AI/LLMFrameworks/Docling` |
| langchain | `AI/LLMFrameworks/LangChain` |
| llama_index | `AI/LLMFrameworks/LlamaIndex` |

## Target Directory Structure

```
~/Desktop/Workspace/
├── GitHubVault/
│   ├── AI/
│   │   ├── GenerativeImage/          (unchanged)
│   │   ├── LLMFrameworks/            (unchanged — Docling, LangChain, LlamaIndex, CrewAI)
│   │   ├── LLMs/                     (unchanged — DeepSeek, Qwen3, etc.)
│   │   ├── MachineLearning/          << NEW
│   │   │   ├── anthropic-sdk-python/
│   │   │   ├── chromadb/
│   │   │   ├── diffusers/            (moved from Lists/)
│   │   │   ├── llama.cpp/
│   │   │   ├── MLFromScratch/        (moved from AI/MLFromScratch/)
│   │   │   ├── ollama/
│   │   │   ├── openai-python/
│   │   │   ├── pytorch/
│   │   │   ├── qdrant/
│   │   │   ├── transformers/
│   │   │   └── vllm/
│   │   ├── TTS/                      (unchanged)
│   │   └── UI/                       (unchanged)
│   ├── Applications/                 (unchanged)
│   ├── Docs/                         << NEW
│   │   ├── go/                       (4 repos)
│   │   ├── infra/                    (4 repos)
│   │   ├── javascript/               (13 repos)
│   │   ├── python/                   (10 repos)
│   │   └── rust/                     (6 repos)
│   ├── Lists/                        (AwesomList, Free-For-Dev — diffusers removed)
│   ├── MCPServers/                   << NEW
│   │   ├── atlassian-mcp/
│   │   ├── context7-mcp/
│   │   ├── ... (11 total)
│   │   └── supabase-mcp/
│   ├── Science/                      (unchanged)
│   ├── Support/                      (unchanged)
│   └── ReadMe.md                     (updated)
│
├── OfflineMPCs/                      << PROMOTED to Workspace level
│   ├── skills/
│   ├── tools/
│   ├── manifests/
│   ├── data/
│   ├── tests/
│   ├── local-software/
│   ├── .venv/
│   ├── docs/                         << SYMLINKS inside (per category)
│   │   ├── ai-ml/
│   │   │   ├── anthropic-sdk-python -> ../../GitHubVault/AI/MachineLearning/anthropic-sdk-python
│   │   │   ├── chromadb -> ../../GitHubVault/AI/MachineLearning/chromadb
│   │   │   ├── diffusers -> ../../GitHubVault/AI/MachineLearning/diffusers
│   │   │   ├── docling -> ../../GitHubVault/AI/LLMFrameworks/Docling
│   │   │   ├── llama.cpp -> ../../GitHubVault/AI/MachineLearning/llama.cpp
│   │   │   ├── ollama -> ../../GitHubVault/AI/MachineLearning/ollama
│   │   │   ├── openai-python -> ../../GitHubVault/AI/MachineLearning/openai-python
│   │   │   ├── qdrant -> ../../GitHubVault/AI/MachineLearning/qdrant
│   │   │   └── vllm -> ../../GitHubVault/AI/MachineLearning/vllm
│   │   ├── go/ -> ../../GitHubVault/Docs/go
│   │   ├── infra/ -> ../../GitHubVault/Docs/infra
│   │   ├── javascript/ -> ../../GitHubVault/Docs/javascript
│   │   ├── python/
│   │   │   ├── (10 symlinks to GitHubVault/Docs/python/*)
│   │   │   ├── langchain -> ../../GitHubVault/AI/LLMFrameworks/LangChain
│   │   │   ├── llama_index -> ../../GitHubVault/AI/LLMFrameworks/LlamaIndex
│   │   │   ├── pytorch -> ../../GitHubVault/AI/MachineLearning/pytorch
│   │   │   └── transformers -> ../../GitHubVault/AI/MachineLearning/transformers
│   │   └── rust/ -> ../../GitHubVault/Docs/rust
│   ├── mcp-phonebooks/ -> ../GitHubVault/MCPServers
│   ├── README.md, TESTING.md, setup.sh, clone-*.sh
│   └── ...
```

## Execution Steps

### Step 1: Create new GitHubVault categories
```
mkdir -p GitHubVault/AI/MachineLearning
mkdir -p GitHubVault/Docs
mkdir -p GitHubVault/MCPServers
```

### Step 2: Move 37 doc repos to GitHubVault/Docs/
Move entire category folders (go, infra, javascript, rust) as-is.
For python: move 10 of 14 (excluding langchain, llama_index, pytorch, transformers — they go elsewhere).

### Step 3: Move 9 AI/ML repos to GitHubVault/AI/MachineLearning/
- 7 from OfflineMPCs/docs/ai-ml/
- pytorch + transformers from OfflineMPCs/docs/python/

### Step 4: Relocate existing GitHubVault repos
- `AI/MLFromScratch/` → `AI/MachineLearning/MLFromScratch`
- `Lists/HfDiffusers` → `AI/MachineLearning/diffusers`

### Step 5: Move 11 MCP phonebooks to GitHubVault/MCPServers/

### Step 6: Move OfflineMPCs up to Workspace level
- `GitHubVault/OfflineMPCs/` → `Workspace/OfflineMPCs/`

### Step 7: Rebuild symlink structure
- `OfflineMPCs/docs/` becomes a directory of symlinks back to GitHubVault
- `OfflineMPCs/mcp-phonebooks/` → symlink to `GitHubVault/MCPServers/`
- Must preserve the exact same internal path structure so the FTS5 index paths still resolve

### Step 8: Update hardcoded paths in tools
All 5 tools + clone scripts reference:
`/Users/lucassaintlaurent/Desktop/Workspace/GitHubVault/OfflineMPCs/`
→ change to: `/Users/lucassaintlaurent/Desktop/Workspace/OfflineMPCs/`

### Step 9: Update GitHubVault/ReadMe.md
Add Docs, MCPServers, MachineLearning sections. Remove OfflineMPCs entry. Remove diffusers from Lists.

### Step 10: Verify
- `index-docs stats` (should still show 163,973 chunks)
- `index-docs search "fastapi routes"` (FTS5 paths resolve through symlinks)
- Run test suite
- Spot check: `ls -la OfflineMPCs/docs/python/django` (should resolve to GitHubVault)

## Risks & Mitigations
- **FTS5 index stores relative paths** like `ai-ml/docling/docs/...` — as long as symlinks preserve this structure under `docs/`, no re-index needed
- **ChromaDB** same — paths stored as metadata, symlinks are transparent
- **Hardcoded paths** will break tools until step 8 — do steps 6-8 together
- **The 4 existing symlinks** (docling→AI/LLMFrameworks, etc.) currently use absolute paths — need to be re-created with paths relative to the new OfflineMPCs location
