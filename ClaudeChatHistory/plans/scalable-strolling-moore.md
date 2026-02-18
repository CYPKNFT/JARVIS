# Submodule Architecture Plan

## Context

The Workspace (~25.8GB on disk) is a fresh git repo with no commits and no remotes. It contains several major components (JARVIS, OfflineMPCs, Tools) alongside 23GB of third-party cloned repos (GitHubVault) and machine-local session data (ClaudeChatHistory). The goal is to make this repo GitHub-permissible by splitting components into submodules so each repo stays under GitHub's size limits, while maintaining a single `git clone --recursive` bootstrap experience.

**Current state:** `.git` initialized, zero commits, zero remotes. No subdirectory has its own `.git`. `gh` CLI authenticated as CYPKNFT via SSH.

---

## Repository Layout (4 public repos on CYPKNFT)

| Repo | Content | Est. Git Size |
|------|---------|---------------|
| `CYPKNFT/Workspace` | Root orchestrator: config, .gitmodules, bootstrap scripts, vault manifest | ~20KB |
| `CYPKNFT/JARVIS` | AI agent workspace: blueprints, self-reflection, docs, plans | ~100KB |
| `CYPKNFT/OfflineMPCs` | Self-hosted MCP stack: skills, CLI tools, manifests, tests | ~500KB |
| `CYPKNFT/Tools` | Standalone utilities: Dictation, WebBrowse | ~50KB |

**NOT tracked:** GitHubVault (23GB, gitignored, tracked via manifest), ClaudeChatHistory (machine-local), PortableChat (empty), `.claude/` (machine-specific config).

---

## Phase 1: Create Submodule Repos

For each of JARVIS, OfflineMPCs, Tools:

### 1a. JARVIS

- Create repo: `gh repo create CYPKNFT/JARVIS --public -d "AI agent development workspace"`
- `cd JARVIS && git init`
- Create `.gitignore`:
  ```
  .DS_Store
  **/.DS_Store
  .claude/
  ```
- `git add -A && git commit -m "Initial commit" && git remote add origin git@github.com:CYPKNFT/JARVIS.git && git push -u origin main`

### 1b. OfflineMPCs

- Create repo: `gh repo create CYPKNFT/OfflineMPCs --public -d "Self-hosted MCP stack"`
- `cd OfflineMPCs && git init`
- Create `.gitignore`:
  ```
  .venv/
  data/docs-index.db
  data/chromadb/
  data/projects.db
  data/messages.db
  docs/
  mcp-phonebooks/
  tests/results/
  .DS_Store
  **/.DS_Store
  **/__pycache__/
  **/*.pyc
  ```
- `git add -A && git commit -m "Initial commit" && git remote add origin git@github.com:CYPKNFT/OfflineMPCs.git && git push -u origin main`

### 1c. Tools

- Create repo: `gh repo create CYPKNFT/Tools --public -d "Standalone utilities"`
- `cd Tools && git init`
- Create `.gitignore`:
  ```
  **/venv/
  **/.venv/
  .DS_Store
  **/.DS_Store
  **/__pycache__/
  **/*.pyc
  ```
- `git add -A && git commit -m "Initial commit" && git remote add origin git@github.com:CYPKNFT/Tools.git && git push -u origin main`

---

## Phase 2: Restructure Root Repo

### 2a. Remove plain directories, re-add as submodules

```bash
cd /Users/lucassaintlaurent/Desktop/Workspace

# Back up (they now have .git from Phase 1)
mv JARVIS JARVIS.bak
mv OfflineMPCs OfflineMPCs.bak
mv Tools Tools.bak

# Add as submodules (clones from GitHub)
git submodule add git@github.com:CYPKNFT/JARVIS.git JARVIS
git submodule add git@github.com:CYPKNFT/OfflineMPCs.git OfflineMPCs
git submodule add git@github.com:CYPKNFT/Tools.git Tools
```

### 2b. Restore gitignored local data

```bash
cp -r OfflineMPCs.bak/.venv OfflineMPCs/.venv
cp -r OfflineMPCs.bak/data OfflineMPCs/data
cp -r OfflineMPCs.bak/docs OfflineMPCs/docs
cp -r OfflineMPCs.bak/mcp-phonebooks OfflineMPCs/mcp-phonebooks
cp -r Tools.bak/Dictation/venv Tools/Dictation/venv
```

### 2c. Verify content matches, then delete backups

```bash
diff -rq JARVIS.bak JARVIS --exclude='.git' --exclude='.DS_Store'
# (similar for OfflineMPCs and Tools, excluding gitignored dirs)
rm -rf JARVIS.bak OfflineMPCs.bak Tools.bak
```

### 2d. Update root `.gitignore`

Replace current `.gitignore` with:
```gitignore
# Third-party cloned repos (23GB, tracked via githubvault-manifest.json)
GitHubVault/

# Machine-local Claude Code data
ClaudeChatHistory/
.claude/

# Future/empty
PortableChat/

# Dependencies and environments
**/venv/
**/.venv/
**/node_modules/
**/__pycache__/
**/*.pyc
**/.env

# OS artifacts
.DS_Store
**/.DS_Store
```

### 2e. Create new root files

1. **`githubvault-manifest.json`** - Auto-generated from `GitHubVault/ReadMe.md`, listing every repo URL and target folder path
2. **`bootstrap.sh`** - One-command setup: clones submodules, reads manifest to clone GitHubVault repos, sets up Python venvs, creates local directories
3. **`bootstrap.ps1`** - Windows equivalent for the PC
4. **`README.md`** - Brief workspace overview with bootstrap instructions

### 2f. Create and push root repo

```bash
gh repo create CYPKNFT/Workspace --public -d "Development workspace"
git remote add origin git@github.com:CYPKNFT/Workspace.git
git add .gitmodules .gitignore CLAUDE.md PC-CLAUDE.md README.md bootstrap.sh bootstrap.ps1 githubvault-manifest.json
git commit -m "Initial commit: workspace with 3 submodules"
git push -u origin main
```

---

## Phase 3: Verify

```bash
cd /tmp
git clone --recursive git@github.com:CYPKNFT/Workspace.git Workspace-test
# Confirm: JARVIS/, OfflineMPCs/, Tools/ present with code
# Confirm: no .venv, no data/*.db, no GitHubVault/
rm -rf /tmp/Workspace-test
```

---

## Files Modified/Created

| File | Action |
|------|--------|
| `.gitignore` | Rewrite (add ClaudeChatHistory, .claude, PortableChat, .DS_Store) |
| `.gitmodules` | Created by `git submodule add` |
| `README.md` | New - workspace overview |
| `bootstrap.sh` | New - macOS/Linux setup script |
| `bootstrap.ps1` | New - Windows setup script |
| `githubvault-manifest.json` | New - generated from GitHubVault/ReadMe.md |
| `JARVIS/.gitignore` | New |
| `OfflineMPCs/.gitignore` | New |
| `Tools/.gitignore` | New |

---

## Verification

1. `git clone --recursive` in /tmp produces a working workspace with all code, no large data
2. Each submodule repo is independently cloneable and usable
3. `./bootstrap.sh` successfully sets up venvs and clones GitHubVault repos
4. Total git size across all 4 repos < 1MB (well under GitHub limits)
5. No files > 100MB committed anywhere
