# MCP-to-Skill Offline Conversion Agent

## Mission

You are building an offline-first development environment. The goal is to eliminate dependency on cloud MCP servers by:
1. Extracting tool definitions ("phone books") from MCP server repos
2. Cloning the actual open-source software and documentation those MCPs point to
3. Converting the MCP tool definitions into local SKILL.md files that use local resources
4. Building a library documentation skill to replace Context7
5. Testing and validating every skill works offline

Everything must work with zero network calls at runtime. The only network usage is the initial `git clone`.

---

## Phase 0: Directory Structure Setup

Create this directory tree on the local machine. Ask the user for their preferred base path (default: `~/offline-stack`).

```
~/offline-stack/
├── mcp-phonebooks/          # Cloned MCP repos (reference only, extract then archive)
│   ├── official-servers/
│   ├── github-mcp/
│   ├── playwright-mcp/
│   ├── notion-mcp/
│   ├── atlassian-mcp/
│   ├── markdownify-mcp/
│   ├── docker-mcp/
│   ├── context7-mcp/
│   ├── exa-mcp/
│   ├── firecrawl-mcp/
│   └── supabase-mcp/
│
├── skills/                  # Generated SKILL.md files + supporting scripts
│   ├── git-ops/
│   │   └── SKILL.md
│   ├── database/
│   │   └── SKILL.md
│   ├── file-ops/
│   │   └── SKILL.md
│   ├── browser/
│   │   └── SKILL.md
│   ├── docs-lookup/
│   │   └── SKILL.md
│   ├── project-management/
│   │   └── SKILL.md
│   ├── messaging/
│   │   └── SKILL.md
│   ├── doc-conversion/
│   │   └── SKILL.md
│   ├── search/
│   │   └── SKILL.md
│   ├── memory/
│   │   └── SKILL.md
│   └── container-ops/
│       └── SKILL.md
│
├── local-software/          # Actual open-source tools to run locally
│   ├── gitea/
│   ├── mattermost/
│   ├── outline/
│   ├── plane/
│   ├── searxng/
│   ├── meilisearch/
│   ├── docling/
│   ├── valkey/
│   ├── qdrant/
│   ├── chroma/
│   └── duckdb/
│
├── docs/                    # Cloned library documentation repos
│   ├── python/
│   │   ├── cpython/
│   │   ├── flask/
│   │   ├── django/
│   │   ├── fastapi/
│   │   ├── pydantic/
│   │   ├── requests/
│   │   ├── sqlalchemy/
│   │   ├── pytest/
│   │   ├── pandas/
│   │   ├── numpy/
│   │   ├── pytorch/
│   │   ├── transformers/
│   │   ├── langchain/
│   │   └── llama_index/
│   ├── javascript/
│   │   ├── node/
│   │   ├── next.js/
│   │   ├── react/
│   │   ├── vue/
│   │   ├── svelte/
│   │   ├── express/
│   │   ├── hono/
│   │   ├── zod/
│   │   ├── tailwindcss/
│   │   ├── prisma/
│   │   ├── drizzle-orm/
│   │   ├── trpc/
│   │   └── shadcn-ui/
│   ├── rust/
│   │   ├── rust/
│   │   ├── rust-book/
│   │   ├── tokio/
│   │   ├── serde/
│   │   ├── axum/
│   │   └── clap/
│   ├── go/
│   │   ├── go/
│   │   ├── gin/
│   │   ├── fiber/
│   │   └── gorm/
│   ├── ai-ml/
│   │   ├── anthropic-sdk-python/
│   │   ├── openai-python/
│   │   ├── diffusers/
│   │   ├── vllm/
│   │   ├── llama.cpp/
│   │   ├── ollama/
│   │   ├── docling/
│   │   ├── chromadb/
│   │   └── qdrant/
│   └── infra/
│       ├── docker-docs/
│       ├── kubernetes-website/
│       ├── terraform/
│       └── nginx/
│
├── tests/                   # Validation tests for all skills
│   ├── test-runner.sh
│   ├── results/
│   └── cases/
│       ├── git-ops/
│       ├── database/
│       ├── file-ops/
│       ├── docs-lookup/
│       └── ...
│
└── manifests/               # Metadata tracking
    ├── clone-manifest.json  # What was cloned, when, from where
    ├── skill-registry.json  # All skills, their status, test results
    └── phonebook-index.json # Extracted tool definitions from all MCPs
```

### Setup Commands

```bash
BASE=~/offline-stack
mkdir -p $BASE/{mcp-phonebooks,skills,local-software,docs/{python,javascript,rust,go,ai-ml,infra},tests/{results,cases},manifests}
```

---

## Phase 1: Clone MCP Phone Books

Clone each MCP server repo. These are reference material only — we extract tool definitions from them, then we're done with them.

```bash
cd ~/offline-stack/mcp-phonebooks

# Official Anthropic reference servers (the master collection)
git clone https://github.com/modelcontextprotocol/servers.git official-servers

# Individual large MCP servers
git clone https://github.com/github/github-mcp-server.git github-mcp
git clone https://github.com/microsoft/playwright-mcp.git playwright-mcp
git clone https://github.com/makenotion/notion-mcp-server.git notion-mcp
git clone https://github.com/sooperset/mcp-atlassian.git atlassian-mcp
git clone https://github.com/zcaceres/markdownify-mcp.git markdownify-mcp
git clone https://github.com/docker/docker-mcp.git docker-mcp
git clone https://github.com/upstash/context7.git context7-mcp
git clone https://github.com/exa-labs/exa-mcp-server.git exa-mcp
git clone https://github.com/firecrawl/firecrawl-mcp-server.git firecrawl-mcp
git clone https://github.com/supabase-community/supabase-mcp.git supabase-mcp
```

### For each MCP repo, extract the phone book:

Search the codebase for where tools are registered. Common patterns:

**TypeScript MCP SDK:**
```bash
grep -rn "server\.tool\|\.addTool\|tool(\|registerTool\|name:.*description:" --include="*.ts" --include="*.js" src/ lib/ index.ts 2>/dev/null
```

**Python MCP SDK:**
```bash
grep -rn "@mcp\.tool\|@server\.call_tool\|\.tool(\|def tool_" --include="*.py" src/ 2>/dev/null
```

**For each tool found, extract into a structured JSON entry:**

```json
{
  "source_mcp": "github-mcp-server",
  "source_repo": "https://github.com/github/github-mcp-server",
  "tools": [
    {
      "name": "search_repositories",
      "description": "Search GitHub repositories by keyword",
      "parameters": [
        {"name": "query", "type": "string", "required": true, "description": "Search query"},
        {"name": "language", "type": "string", "required": false, "description": "Filter by language"},
        {"name": "sort", "type": "string", "required": false, "enum": ["stars", "forks", "updated"]}
      ],
      "returns": "List of matching repositories with metadata",
      "underlying_call": "GET /search/repositories",
      "classification": "CONVERTIBLE",
      "local_equivalent": "gitea API: GET /api/v1/repos/search OR local: find ~/repos -name '*.git' | grep <query>",
      "notes": "Can be replicated with local Gitea instance or simple filesystem search"
    }
  ]
}
```

**Classification labels:**
- **LOCAL**: Can be done entirely offline with existing tools (bash, git, filesystem)
- **NETWORK-REQUIRED**: Fundamentally needs internet (web search, cloud APIs) — mark but still extract the operation patterns
- **CONVERTIBLE**: Currently calls cloud but can be pointed at local open-source alternative

Save each extraction to: `~/offline-stack/manifests/phonebook-index.json`

---

## Phase 2: Clone Actual Software & Documentation

### 2A: Documentation Repos (Context7 Replacement)

These are the actual library docs. Clone them — this IS the data that Context7 was proxying.

```bash
cd ~/offline-stack/docs

# PYTHON
cd python
git clone --depth 1 https://github.com/python/cpython.git
git clone --depth 1 https://github.com/pallets/flask.git
git clone --depth 1 https://github.com/django/django.git
git clone --depth 1 https://github.com/fastapi/fastapi.git
git clone --depth 1 https://github.com/pydantic/pydantic.git
git clone --depth 1 https://github.com/psf/requests.git
git clone --depth 1 https://github.com/sqlalchemy/sqlalchemy.git
git clone --depth 1 https://github.com/pytest-dev/pytest.git
git clone --depth 1 https://github.com/pandas-dev/pandas.git
git clone --depth 1 https://github.com/numpy/numpy.git
git clone --depth 1 https://github.com/pytorch/pytorch.git
git clone --depth 1 https://github.com/huggingface/transformers.git
git clone --depth 1 https://github.com/langchain-ai/langchain.git
git clone --depth 1 https://github.com/run-llama/llama_index.git
cd ..

# JAVASCRIPT / TYPESCRIPT
cd javascript
git clone --depth 1 https://github.com/nodejs/node.git
git clone --depth 1 https://github.com/vercel/next.js.git
git clone --depth 1 https://github.com/facebook/react.git
git clone --depth 1 https://github.com/vuejs/core.git vue
git clone --depth 1 https://github.com/sveltejs/svelte.git
git clone --depth 1 https://github.com/expressjs/express.git
git clone --depth 1 https://github.com/honojs/hono.git
git clone --depth 1 https://github.com/colinhacks/zod.git
git clone --depth 1 https://github.com/tailwindlabs/tailwindcss.git
git clone --depth 1 https://github.com/prisma/prisma.git
git clone --depth 1 https://github.com/drizzle-team/drizzle-orm.git
git clone --depth 1 https://github.com/trpc/trpc.git
git clone --depth 1 https://github.com/shadcn-ui/ui.git shadcn-ui
cd ..

# RUST
cd rust
git clone --depth 1 https://github.com/rust-lang/rust.git
git clone --depth 1 https://github.com/rust-lang/book.git rust-book
git clone --depth 1 https://github.com/tokio-rs/tokio.git
git clone --depth 1 https://github.com/serde-rs/serde.git
git clone --depth 1 https://github.com/tokio-rs/axum.git
git clone --depth 1 https://github.com/clap-rs/clap.git
cd ..

# GO
cd go
git clone --depth 1 https://github.com/golang/go.git
git clone --depth 1 https://github.com/gin-gonic/gin.git
git clone --depth 1 https://github.com/gofiber/fiber.git
git clone --depth 1 https://github.com/go-gorm/gorm.git
cd ..

# AI / ML
cd ai-ml
git clone --depth 1 https://github.com/anthropics/anthropic-sdk-python.git
git clone --depth 1 https://github.com/openai/openai-python.git
git clone --depth 1 https://github.com/huggingface/diffusers.git
git clone --depth 1 https://github.com/vllm-project/vllm.git
git clone --depth 1 https://github.com/ggml-org/llama.cpp.git
git clone --depth 1 https://github.com/ollama/ollama.git
git clone --depth 1 https://github.com/docling-project/docling.git
git clone --depth 1 https://github.com/chroma-core/chroma.git chromadb
git clone --depth 1 https://github.com/qdrant/qdrant.git
cd ..

# INFRA
cd infra
git clone --depth 1 https://github.com/docker/docs.git docker-docs
git clone --depth 1 https://github.com/kubernetes/website.git kubernetes-website
git clone --depth 1 https://github.com/hashicorp/terraform.git
git clone --depth 1 https://github.com/nginx/nginx.git
cd ..
```

**NOTE:** Use `--depth 1` for docs repos to save space. These are reference material, not active development. You can always `git fetch --unshallow` later if you need full history.

### 2B: Local Software (Open-Source Replacements)

These are tools you'll actually run. Clone the full repos.

```bash
cd ~/offline-stack/local-software

git clone https://github.com/go-gitea/gitea.git              # GitHub replacement
git clone https://github.com/mattermost/mattermost.git        # Slack replacement
git clone https://github.com/outline/outline.git              # Notion replacement
git clone https://github.com/makeplane/plane.git              # Jira replacement
git clone https://github.com/searxng/searxng.git              # Search engine
git clone https://github.com/meilisearch/meilisearch.git      # Local search index
git clone https://github.com/docling-project/docling.git      # Document processing
git clone https://github.com/valkey-io/valkey.git             # Redis replacement
git clone https://github.com/qdrant/qdrant.git                # Vector DB
git clone https://github.com/chroma-core/chroma.git           # Vector DB
git clone https://github.com/duckdb/duckdb.git                # Analytics DB
git clone https://github.com/jgm/pandoc.git                   # Document converter
```

### 2C: Clone Manifest

After all clones complete, generate a manifest:

```bash
# Generate clone-manifest.json
# For each cloned repo, record:
{
  "repo": "https://github.com/vercel/next.js",
  "local_path": "~/offline-stack/docs/javascript/next.js",
  "cloned_at": "2026-02-13T18:00:00Z",
  "depth": 1,
  "commit_hash": "<HEAD commit>",
  "size_mb": 245,
  "doc_paths": ["docs/", "contributing/", "examples/", "README.md"],
  "category": "javascript-framework"
}
```

Save to: `~/offline-stack/manifests/clone-manifest.json`

---

## Phase 3: Generate Skills

For each domain, create a SKILL.md file following this exact format. Every SKILL.md must have:

### SKILL.md Template

```markdown
---
name: <skill-name>
description: <When to use this skill. Be specific about trigger words and use cases. This is used by the AI to decide whether to read this skill file.>
converted_from: <URL of the MCP repo this was extracted from>
local_dependencies: <comma-separated list of CLI tools or services needed>
offline: true
---

# <Skill Name>

## Overview
<1-2 sentences: What this skill does and what it replaces.>

## Dependencies
<List all CLI tools, packages, or local services this skill requires.>
<For each dependency, include an install command and a verification check.>

## Local Data Sources
<List all local paths this skill reads from.>
<For each, note what data is there and when to update it (git pull).>

## Operations

### <operation_name>
**Converted from:** <original MCP tool name>
**Original behavior:** <what the MCP tool did (cloud call)>
**Local equivalent:** <exact local command, script, or file operation>
**Parameters:**
- `param1` (type, required/optional): description
- `param2` (type, required/optional): description
**Returns:** <what the operation returns>
**Example:**
\`\`\`bash
<concrete example of running this locally>
\`\`\`

[repeat for each operation]

## Workflow Examples
<3-5 common multi-step patterns showing how operations chain together.>
<These should be real scenarios a developer would encounter.>

## Troubleshooting
<Common issues and fixes.>

## Update Procedure
<How to refresh the underlying data. Usually: cd <path> && git pull>
```

### Skills to Generate

Generate these skills, pulling tool definitions from the corresponding MCP phone books:

| Skill | Phone Book Source | Local Targets |
|-------|------------------|---------------|
| `git-ops` | github-mcp, official-servers/git | Local git CLI, optionally Gitea API |
| `database` | official-servers/postgresql, official-servers/sqlite, supabase-mcp | Local PostgreSQL, SQLite, DuckDB |
| `file-ops` | official-servers/filesystem | Local filesystem (bash, find, grep, ripgrep) |
| `browser` | playwright-mcp | NOTE: Keep as running MCP — needs live browser state. Skill documents usage patterns only. |
| `docs-lookup` | context7-mcp | Local cloned repos in ~/offline-stack/docs/ |
| `project-management` | atlassian-mcp | Local Plane instance or flat-file markdown |
| `messaging` | official-servers/slack (archived) | Local Mattermost instance or flat-file logs |
| `doc-conversion` | markdownify-mcp | Docling, Pandoc, local CLI tools |
| `search` | exa-mcp, official-servers/brave-search | SearXNG, Meilisearch, ripgrep for local search |
| `memory` | official-servers/memory | Local JSON/SQLite knowledge graph |
| `container-ops` | docker-mcp | Local Docker/Podman CLI |

### Special Case: docs-lookup Skill (Context7 Replacement)

This is the most important skill. It replaces Context7 entirely.

```markdown
---
name: docs-lookup
description: Use this skill when the user asks about any programming library, framework, or language API. Triggers on questions like "how do I use X", "what's the API for Y", "show me Z docs", or any code-related question where current documentation would help. Also use when the user says "use context7" or asks for library documentation. This replaces the Context7 MCP server with local cloned repos.
converted_from: https://github.com/upstash/context7
local_dependencies: ripgrep (rg), find, cat
offline: true
---

# Library Documentation Lookup

## Overview
Searches locally cloned library documentation to provide current, version-specific
code examples and API references. Replaces Context7 MCP with zero network calls.

## Dependencies
- `rg` (ripgrep): Fast recursive text search. Install: `brew install ripgrep`
  - Verify: `rg --version`
- `find`: Standard Unix find. Already installed.
- `cat`, `head`, `tail`: Standard Unix. Already installed.

## Local Data Sources

Base path: `~/offline-stack/docs/`

| Language | Path | Libraries |
|----------|------|-----------|
| Python | `~/offline-stack/docs/python/` | cpython, flask, django, fastapi, pydantic, requests, sqlalchemy, pytest, pandas, numpy, pytorch, transformers, langchain, llama_index |
| JavaScript | `~/offline-stack/docs/javascript/` | node, next.js, react, vue, svelte, express, hono, zod, tailwindcss, prisma, drizzle-orm, trpc, shadcn-ui |
| Rust | `~/offline-stack/docs/rust/` | rust, rust-book, tokio, serde, axum, clap |
| Go | `~/offline-stack/docs/go/` | go, gin, fiber, gorm |
| AI/ML | `~/offline-stack/docs/ai-ml/` | anthropic-sdk-python, openai-python, diffusers, vllm, llama.cpp, ollama, docling, chromadb, qdrant |
| Infra | `~/offline-stack/docs/infra/` | docker-docs, kubernetes-website, terraform, nginx |

## Operations

### resolve-library
**Converted from:** Context7 `resolve-library-id`
**Original behavior:** Called Context7 API to match library name to their internal ID
**Local equivalent:** Filesystem lookup in docs directory
**Parameters:**
- `library_name` (string, required): Name of the library (e.g., "next.js", "fastapi", "tokio")
**Returns:** Local path to the library's cloned repo, plus key doc locations within it

```bash
# Find the library in our local docs
find ~/offline-stack/docs -maxdepth 2 -type d -iname "*<library_name>*"

# If not found by directory name, search README files
rg -l -i "<library_name>" ~/offline-stack/docs/*/README.md
```

### query-docs
**Converted from:** Context7 `get-library-docs`
**Original behavior:** Called Context7 API with a query, returned matching doc chunks
**Local equivalent:** ripgrep search across the library's local repo
**Parameters:**
- `library_path` (string, required): Path from resolve-library
- `query` (string, required): What to search for (e.g., "middleware", "authentication", "useEffect")
- `topic` (string, optional): Narrow to specific area (e.g., "routing", "hooks", "config")
**Returns:** Relevant documentation sections with file paths and line numbers

```bash
# Search docs folders first (highest signal)
rg -n -C 3 --type md "<query>" <library_path>/docs/ 2>/dev/null

# Search examples if docs didn't have enough
rg -n -C 3 "<query>" <library_path>/examples/ 2>/dev/null

# Search README and top-level docs
rg -n -C 3 "<query>" <library_path>/README.md <library_path>/CONTRIBUTING.md 2>/dev/null

# Search source code for API signatures and docstrings
rg -n -C 2 "<query>" <library_path>/src/ <library_path>/packages/ --type py --type ts --type js 2>/dev/null
```

### browse-api
**Converted from:** No direct MCP equivalent (enhancement)
**Local equivalent:** Parse source code for exported functions, classes, types
**Parameters:**
- `library_path` (string, required): Path from resolve-library
- `module` (string, optional): Specific module to inspect
**Returns:** List of exported APIs with signatures

```bash
# Python: Find class and function definitions
rg -n "^(class |def |async def )" <library_path>/src/ --type py | head -50

# TypeScript/JavaScript: Find exports
rg -n "^export (default |const |function |class |interface |type )" <library_path>/src/ --type ts --type js | head -50

# Rust: Find pub items
rg -n "^pub (fn |struct |enum |trait |type |mod )" <library_path>/src/ --type rust | head -50
```

## Doc Location Heuristics

When searching a library repo, check these paths in order (most to least useful):
1. `/docs/` or `/documentation/` — primary docs
2. `/examples/` or `/samples/` — working code examples
3. `README.md` — overview and quick start
4. `/packages/*/README.md` — monorepo package docs
5. `/src/` — source code with docstrings/comments
6. `/tests/` — usage patterns via test cases
7. `/CHANGELOG.md` or `/HISTORY.md` — version changes
8. `/.github/wiki/` — GitHub wiki content if cloned

## Workflow Examples

### "How do I set up authentication in Next.js?"
1. resolve-library: find ~/offline-stack/docs/javascript/next.js
2. query-docs: rg "authentication\|auth\|middleware\|session" docs/
3. query-docs: rg "NextAuth\|getServerSession\|withAuth" examples/
4. Return relevant sections with file paths

### "What's the Pydantic v2 model_validator syntax?"
1. resolve-library: find ~/offline-stack/docs/python/pydantic
2. query-docs: rg "model_validator\|@model_validator" docs/
3. browse-api: rg "def model_validator" src/ --type py
4. Return decorator signature and usage examples

### "Show me Tokio spawn patterns"
1. resolve-library: find ~/offline-stack/docs/rust/tokio
2. query-docs: rg "tokio::spawn\|spawn\|JoinHandle" docs/ examples/
3. Return task spawning patterns with async examples

## Update Procedure
To update documentation for any library:
```bash
cd ~/offline-stack/docs/<language>/<library>
git pull origin main  # or master
```

To update ALL docs:
```bash
find ~/offline-stack/docs -maxdepth 2 -name ".git" -type d | while read gitdir; do
  repo=$(dirname "$gitdir")
  echo "Updating $repo..."
  cd "$repo" && git pull --ff-only 2>/dev/null
  cd ~/offline-stack/docs
done
```
```

---

## Phase 4: Testing & Validation

Every generated skill must pass validation before being marked as ready. There are three levels of testing.

### Level 1: Structural Validation

Verify every SKILL.md has the correct format and required fields.

**Test script:** `~/offline-stack/tests/test-structure.sh`

```bash
#!/bin/bash
# Validates SKILL.md structural requirements
SKILLS_DIR=~/offline-stack/skills
PASS=0
FAIL=0
RESULTS=""

for skill_dir in "$SKILLS_DIR"/*/; do
  skill_name=$(basename "$skill_dir")
  skill_file="$skill_dir/SKILL.md"
  
  echo "=== Testing structure: $skill_name ==="
  errors=""
  
  # 1. SKILL.md exists
  if [ ! -f "$skill_file" ]; then
    errors+="  ✗ SKILL.md missing\n"
  else
    content=$(cat "$skill_file")
    
    # 2. Has frontmatter with required fields
    if ! echo "$content" | head -1 | grep -q "^---$"; then
      errors+="  ✗ Missing frontmatter (must start with ---)\n"
    fi
    
    # 3. Has name field
    if ! echo "$content" | grep -q "^name:"; then
      errors+="  ✗ Missing 'name:' in frontmatter\n"
    fi
    
    # 4. Has description field
    if ! echo "$content" | grep -q "^description:"; then
      errors+="  ✗ Missing 'description:' in frontmatter\n"
    fi
    
    # 5. Has offline: true
    if ! echo "$content" | grep -q "^offline: true"; then
      errors+="  ✗ Missing 'offline: true' in frontmatter\n"
    fi
    
    # 6. Has Dependencies section
    if ! echo "$content" | grep -q "^## Dependencies"; then
      errors+="  ✗ Missing '## Dependencies' section\n"
    fi
    
    # 7. Has Operations section
    if ! echo "$content" | grep -q "^## Operations"; then
      errors+="  ✗ Missing '## Operations' section\n"
    fi
    
    # 8. Has at least one operation
    if ! echo "$content" | grep -q "^### "; then
      errors+="  ✗ No operations defined (need ### headers)\n"
    fi
    
    # 9. Has Workflow Examples
    if ! echo "$content" | grep -q "^## Workflow Examples"; then
      errors+="  ✗ Missing '## Workflow Examples' section\n"
    fi
    
    # 10. Has Update Procedure
    if ! echo "$content" | grep -q "^## Update Procedure"; then
      errors+="  ✗ Missing '## Update Procedure' section\n"
    fi
    
    # 11. No cloud API URLs in operation commands (the whole point)
    cloud_refs=$(echo "$content" | grep -n "api\.github\.com\|api\.notion\.com\|api\.slack\.com\|api\.firecrawl\|context7\.com\|api\.exa\.ai\|api\.brave\.com\|supabase\.co" || true)
    if [ -n "$cloud_refs" ]; then
      errors+="  ✗ CRITICAL: Contains cloud API references:\n$cloud_refs\n"
    fi
  fi
  
  if [ -z "$errors" ]; then
    echo "  ✓ All structural checks passed"
    PASS=$((PASS + 1))
  else
    echo -e "$errors"
    FAIL=$((FAIL + 1))
  fi
  
  RESULTS+="$skill_name: $([ -z "$errors" ] && echo 'PASS' || echo 'FAIL')\n"
done

echo ""
echo "==============================="
echo "STRUCTURAL VALIDATION RESULTS"
echo "==============================="
echo -e "$RESULTS"
echo "Passed: $PASS / $((PASS + FAIL))"
echo "Failed: $FAIL / $((PASS + FAIL))"
```

### Level 2: Dependency Validation

Verify all local dependencies and data sources exist.

**Test script:** `~/offline-stack/tests/test-dependencies.sh`

```bash
#!/bin/bash
# Validates that all dependencies referenced in skills are available
SKILLS_DIR=~/offline-stack/skills
DOCS_DIR=~/offline-stack/docs
PASS=0
FAIL=0

echo "=== Dependency Validation ==="

# Check common CLI tools
for tool in git rg find cat grep sed awk pandoc docker sqlite3 psql; do
  if command -v "$tool" &>/dev/null; then
    echo "  ✓ $tool: $(command -v $tool)"
    PASS=$((PASS + 1))
  else
    echo "  ✗ $tool: NOT FOUND"
    FAIL=$((FAIL + 1))
  fi
done

echo ""
echo "=== Documentation Repos Validation ==="

# Check all expected doc repos exist and have content
expected_repos=(
  "python/cpython"
  "python/flask"
  "python/django"
  "python/fastapi"
  "python/pydantic"
  "javascript/next.js"
  "javascript/react"
  "javascript/node"
  "javascript/express"
  "javascript/zod"
  "javascript/tailwindcss"
  "rust/rust"
  "rust/tokio"
  "rust/axum"
  "go/go"
  "go/gin"
  "ai-ml/transformers"
  "ai-ml/langchain"
  "ai-ml/docling"
  "ai-ml/anthropic-sdk-python"
)

for repo in "${expected_repos[@]}"; do
  repo_path="$DOCS_DIR/$repo"
  if [ -d "$repo_path/.git" ]; then
    file_count=$(find "$repo_path" -name "*.md" -o -name "*.rst" -o -name "*.txt" | wc -l)
    echo "  ✓ $repo: exists ($file_count doc files)"
    PASS=$((PASS + 1))
  else
    echo "  ✗ $repo: MISSING or not a git repo"
    FAIL=$((FAIL + 1))
  fi
done

echo ""
echo "=== Local Software Validation ==="

# Check local software repos
for sw in gitea mattermost outline plane searxng meilisearch docling valkey qdrant chroma duckdb; do
  sw_path=~/offline-stack/local-software/$sw
  if [ -d "$sw_path/.git" ]; then
    echo "  ✓ $sw: cloned"
    PASS=$((PASS + 1))
  else
    echo "  ✗ $sw: MISSING"
    FAIL=$((FAIL + 1))
  fi
done

echo ""
echo "==============================="
echo "DEPENDENCY VALIDATION RESULTS"
echo "Passed: $PASS / $((PASS + FAIL))"
echo "Failed: $FAIL / $((PASS + FAIL))"
```

### Level 3: Functional Validation

Test that each skill actually produces useful results when invoked. These are the real tests — simulating what an AI agent would do when using the skill.

**Test cases file:** `~/offline-stack/tests/cases/functional-tests.json`

```json
{
  "test_suite": "offline-skill-functional-tests",
  "tests": [
    {
      "id": "docs-001",
      "skill": "docs-lookup",
      "operation": "resolve-library",
      "input": {"library_name": "next.js"},
      "expect": {
        "path_exists": true,
        "path_contains": "next.js",
        "has_docs_folder": true
      }
    },
    {
      "id": "docs-002",
      "skill": "docs-lookup",
      "operation": "query-docs",
      "input": {"library_path": "~/offline-stack/docs/javascript/next.js", "query": "middleware"},
      "expect": {
        "results_not_empty": true,
        "results_contain": "middleware",
        "no_network_calls": true
      }
    },
    {
      "id": "docs-003",
      "skill": "docs-lookup",
      "operation": "query-docs",
      "input": {"library_path": "~/offline-stack/docs/python/fastapi", "query": "dependency injection"},
      "expect": {
        "results_not_empty": true,
        "results_contain": "Depends",
        "no_network_calls": true
      }
    },
    {
      "id": "docs-004",
      "skill": "docs-lookup",
      "operation": "query-docs",
      "input": {"library_path": "~/offline-stack/docs/rust/tokio", "query": "spawn async task"},
      "expect": {
        "results_not_empty": true,
        "results_contain": "spawn",
        "no_network_calls": true
      }
    },
    {
      "id": "git-001",
      "skill": "git-ops",
      "operation": "list-commits",
      "input": {"repo_path": "~/offline-stack/docs/python/flask", "count": 5},
      "expect": {
        "output_lines": 5,
        "no_network_calls": true
      }
    },
    {
      "id": "git-002",
      "skill": "git-ops",
      "operation": "search-code",
      "input": {"repo_path": "~/offline-stack/docs/python/flask", "pattern": "def route"},
      "expect": {
        "results_not_empty": true,
        "no_network_calls": true
      }
    },
    {
      "id": "file-001",
      "skill": "file-ops",
      "operation": "search-files",
      "input": {"path": "~/offline-stack/docs/", "pattern": "*.md", "text": "authentication"},
      "expect": {
        "results_not_empty": true,
        "no_network_calls": true
      }
    },
    {
      "id": "db-001",
      "skill": "database",
      "operation": "query-sqlite",
      "input": {"db_path": "/tmp/test.db", "query": "SELECT sqlite_version()"},
      "expect": {
        "results_not_empty": true,
        "no_network_calls": true
      }
    },
    {
      "id": "convert-001",
      "skill": "doc-conversion",
      "operation": "markdown-to-text",
      "input": {"file": "~/offline-stack/docs/python/flask/README.md"},
      "expect": {
        "output_not_empty": true,
        "no_network_calls": true
      }
    },
    {
      "id": "memory-001",
      "skill": "memory",
      "operation": "store-entity",
      "input": {"name": "test-entity", "type": "concept", "observations": ["This is a test"]},
      "expect": {
        "stored_successfully": true,
        "retrievable": true,
        "no_network_calls": true
      }
    }
  ]
}
```

**Functional test runner:** `~/offline-stack/tests/test-functional.sh`

```bash
#!/bin/bash
# Runs functional tests for each skill
# Each test executes the local command from the skill and validates output

TESTS_DIR=~/offline-stack/tests/cases
RESULTS_DIR=~/offline-stack/tests/results
TIMESTAMP=$(date +%Y%m%d-%H%M%S)
RESULT_FILE="$RESULTS_DIR/functional-$TIMESTAMP.json"
PASS=0
FAIL=0

mkdir -p "$RESULTS_DIR"

echo "=== Functional Validation ==="
echo "Testing offline skill operations..."
echo ""

# Test: docs-lookup resolve-library
echo "--- docs-001: resolve-library (next.js) ---"
result=$(find ~/offline-stack/docs -maxdepth 2 -type d -iname "*next.js*" 2>/dev/null)
if [ -n "$result" ] && [ -d "$result/docs" ]; then
  echo "  ✓ PASS: Found at $result (has docs/ folder)"
  PASS=$((PASS + 1))
else
  echo "  ✗ FAIL: Could not resolve next.js"
  FAIL=$((FAIL + 1))
fi

# Test: docs-lookup query-docs
echo "--- docs-002: query-docs (next.js middleware) ---"
result=$(rg -c "middleware" ~/offline-stack/docs/javascript/next.js/docs/ --type md 2>/dev/null | head -5)
if [ -n "$result" ]; then
  echo "  ✓ PASS: Found middleware docs ($result)"
  PASS=$((PASS + 1))
else
  echo "  ✗ FAIL: No middleware results in next.js docs"
  FAIL=$((FAIL + 1))
fi

# Test: docs-lookup query-docs (FastAPI)
echo "--- docs-003: query-docs (fastapi dependency injection) ---"
result=$(rg -c "Depends" ~/offline-stack/docs/python/fastapi/docs/ --type md 2>/dev/null | head -5)
if [ -n "$result" ]; then
  echo "  ✓ PASS: Found Depends docs ($result)"
  PASS=$((PASS + 1))
else
  echo "  ✗ FAIL: No Depends results in fastapi docs"
  FAIL=$((FAIL + 1))
fi

# Test: docs-lookup query-docs (Tokio)
echo "--- docs-004: query-docs (tokio spawn) ---"
result=$(rg -c "spawn" ~/offline-stack/docs/rust/tokio/ --type md --type rust 2>/dev/null | head -5)
if [ -n "$result" ]; then
  echo "  ✓ PASS: Found spawn docs ($result)"
  PASS=$((PASS + 1))
else
  echo "  ✗ FAIL: No spawn results in tokio docs"
  FAIL=$((FAIL + 1))
fi

# Test: git-ops
echo "--- git-001: list-commits (flask) ---"
result=$(cd ~/offline-stack/docs/python/flask && git log --oneline -5 2>/dev/null)
if [ -n "$result" ]; then
  echo "  ✓ PASS: Got commit history"
  PASS=$((PASS + 1))
else
  echo "  ✗ FAIL: No git history available"
  FAIL=$((FAIL + 1))
fi

# Test: git-ops search
echo "--- git-002: search-code (flask route) ---"
result=$(rg -c "def route" ~/offline-stack/docs/python/flask/src/ 2>/dev/null)
if [ -n "$result" ]; then
  echo "  ✓ PASS: Found route definitions ($result)"
  PASS=$((PASS + 1))
else
  echo "  ✗ FAIL: No route definitions found"
  FAIL=$((FAIL + 1))
fi

# Test: file-ops
echo "--- file-001: search-files (authentication in docs) ---"
result=$(rg -l "authentication" ~/offline-stack/docs/ --type md 2>/dev/null | wc -l)
if [ "$result" -gt 0 ]; then
  echo "  ✓ PASS: Found $result files mentioning authentication"
  PASS=$((PASS + 1))
else
  echo "  ✗ FAIL: No files found"
  FAIL=$((FAIL + 1))
fi

# Test: database (SQLite)
echo "--- db-001: query-sqlite ---"
result=$(sqlite3 :memory: "SELECT sqlite_version();" 2>/dev/null)
if [ -n "$result" ]; then
  echo "  ✓ PASS: SQLite $result"
  PASS=$((PASS + 1))
else
  echo "  ✗ FAIL: SQLite not working"
  FAIL=$((FAIL + 1))
fi

# Test: OFFLINE VERIFICATION — ensure no network calls were made
echo ""
echo "--- OFFLINE VERIFICATION ---"
echo "  Checking that no network calls were made during tests..."
# This test should be run with network disabled to truly verify
# On Mac: networksetup -setairportpower en0 off
# Or: sudo pfctl -e && echo "block all" | sudo pfctl -f -
echo "  ⚠ Manual verification: Run this entire test suite with WiFi OFF"
echo "  If all tests still pass, offline validation is confirmed."

echo ""
echo "==============================="
echo "FUNCTIONAL VALIDATION RESULTS"
echo "==============================="
echo "Passed: $PASS / $((PASS + FAIL))"
echo "Failed: $FAIL / $((PASS + FAIL))"

# Save results
cat > "$RESULT_FILE" <<EOF
{
  "timestamp": "$TIMESTAMP",
  "passed": $PASS,
  "failed": $FAIL,
  "total": $((PASS + FAIL)),
  "offline_verified": false,
  "note": "Set offline_verified to true after running with network disabled"
}
EOF
echo "Results saved to: $RESULT_FILE"
```

### Level 4: The Ultimate Test — Kill the Network

The definitive validation. Everything must work with zero connectivity.

```bash
# On Mac:
networksetup -setairportpower en0 off

# Run ALL tests
cd ~/offline-stack/tests
bash test-structure.sh
bash test-dependencies.sh
bash test-functional.sh

# Turn network back on
networksetup -setairportpower en0 on
```

If everything passes with WiFi off, the offline stack is validated.

---

## Phase 5: Skill Registry

After all skills are generated and tested, create a master registry.

**File:** `~/offline-stack/manifests/skill-registry.json`

```json
{
  "registry_version": "1.0",
  "generated_at": "2026-02-13",
  "skills": [
    {
      "name": "docs-lookup",
      "path": "~/offline-stack/skills/docs-lookup/SKILL.md",
      "converted_from": "https://github.com/upstash/context7",
      "status": "ready",
      "offline_verified": true,
      "operations_count": 3,
      "test_results": {
        "structural": "pass",
        "dependency": "pass",
        "functional": "pass",
        "offline": "pass"
      },
      "local_dependencies": ["rg", "find", "cat"],
      "data_sources": ["~/offline-stack/docs/"],
      "replaces_mcp": "context7",
      "needs_running_process": false
    }
  ]
}
```

---

## Execution Order

1. **Phase 0**: Create directory structure
2. **Phase 1**: Clone all MCP phone books → extract tool definitions → save to phonebook-index.json
3. **Phase 2A**: Clone all documentation repos (Context7 replacement data)
4. **Phase 2B**: Clone all local software repos
5. **Phase 2C**: Generate clone manifest
6. **Phase 3**: Generate all SKILL.md files using extracted phone books + local paths
7. **Phase 4 Level 1**: Run structural validation on all skills
8. **Phase 4 Level 2**: Run dependency validation
9. **Phase 4 Level 3**: Run functional tests
10. **Phase 4 Level 4**: Kill network, re-run all tests
11. **Phase 5**: Generate skill registry with test results

Report completion status after each phase. If any phase fails, stop and fix before proceeding.

---

## Important Rules

1. **No cloud API URLs in any SKILL.md operation commands.** The skill operations must use only local commands, local file paths, and local services. If an operation genuinely requires network (like web search), classify it as NETWORK-REQUIRED and note the local alternative (SearXNG).

2. **Every operation must have a concrete example.** Not "run a search", but the actual `rg` command with flags.

3. **Preserve parameter structures from the MCP phone books.** Someone already figured out what inputs are useful. Keep that intelligence.

4. **Skills must be self-documenting.** A developer reading the SKILL.md with no other context should be able to use every operation.

5. **The docs-lookup skill is the priority.** This replaces the most commonly used MCP (Context7) and impacts every coding task. Get this right first.

6. **Playwright stays as a running MCP.** Browser state requires a live process. The browser skill documents patterns but doesn't replace the MCP server.

7. **Test with network OFF.** This is the only test that actually matters. If it doesn't work offline, it doesn't work.

8. **`--depth 1` for docs repos, full clone for software repos.** Docs are reference; software may need full history for building.

9. **Update procedure in every skill.** When the user reconnects to the internet, they should be able to `git pull` everything in one command.

10. **Track what was cloned and when.** The clone manifest is your source of truth for freshness. Stale docs are better than no docs, but the user should know the age.