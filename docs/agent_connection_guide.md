# Skill Shelf — Agent Connection Guide

This guide provides **exact, production-ready copy-paste configurations** to connect any AI agent to the **Skill Shelf Dual-Brain Architecture**:
* **Declarative Memory (Storage Brain)**: Notion Remote MCP (`https://mcp.notion.com/mcp`)
* **Procedural Memory (Functional Brain)**: GitHub Copilot Read-Only MCP (`https://api.githubcopilot.com/mcp/readonly`)

---

## Quick Reference: Environment Variables

Before configuring your agents, export your API keys in your terminal or shell profile (`.bashrc`, `.zshrc`, or Windows Environment Variables):

```bash
# Notion Integration Token (with database read permissions)
export NOTION_API_KEY="ntn_..."

# GitHub Personal Access Token (classic or fine-grained with read:contents)
export GITHUB_TOKEN="ghp_..."
```

On Windows PowerShell:
```powershell
$env:NOTION_API_KEY="ntn_..."
$env:GITHUB_TOKEN="ghp_..."
```

---

## 1. Google Antigravity (Antigravity IDE & CLI)

Google Antigravity natively supports remote HTTP MCP servers, dual-brain workspace mounting, and progressive rule routing.

### 1.1 MCP Configuration Locations & Precedence
Antigravity discovers MCP server configurations in two primary locations:
* **Global MCP Configuration**: `~/.gemini/config/mcp_config.json` (or legacy `~/.gemini/antigravity/mcp_config.json`) — applies universally across all agent workspaces.
* **Workspace MCP Configuration**: `.agents/mcp_config.json` (or `.gemini/mcp_config.json`) located at your project root — overrides or extends global server definitions for the current repository.

### 1.2 Configuration Schema & Field Reference
Antigravity supports both `serverUrl` and `url` to designate the remote MCP endpoint. When configuring the procedural brain, you must declare explicit headers and client allowlists to ensure least privilege and minimal schema footprint:

```json
{
  "mcpServers": {
    "notion": {
      "serverUrl": "https://mcp.notion.com/mcp",
      "url": "https://mcp.notion.com/mcp",
      "headers": {
        "Authorization": "Bearer ${NOTION_API_KEY}"
      }
    },
    "github-copilot-readonly": {
      "serverUrl": "https://api.githubcopilot.com/mcp/readonly",
      "url": "https://api.githubcopilot.com/mcp/readonly",
      "headers": {
        "Authorization": "Bearer ${GITHUB_TOKEN}",
        "X-MCP-Toolsets": "read",
        "X-MCP-Tools": "get_file_contents,search_code"
      },
      "enabledTools": [
        "get_file_contents",
        "search_code"
      ]
    }
  }
}
```

#### Field Specifications:
* **`serverUrl` / `url`**: The remote endpoint URI. `serverUrl` is the preferred property in modern Antigravity configurations; `url` is maintained for backward compatibility. Both may be declared.
* **`headers`**: HTTP request headers transmitted during SSE and POST requests:
  * `Authorization`: `Bearer ${GITHUB_TOKEN}` (or `<TOKEN>`) authenticates against the remote MCP gateway without committing secrets into code.
  * `X-MCP-Toolsets`: Set to `read` to signal server-side filtering and restrict tool exposure strictly to read-only capabilities.
  * `X-MCP-Tools`: Set to `get_file_contents,search_code` to request only these two surgical primitives from the remote provider.
* **`enabledTools`**: An explicit client-side allowlist (`["get_file_contents", "search_code"]`). Any tool not in this list is discarded by Antigravity's tool registry before schemas enter the model context.

### 1.3 Lazy vs. Eager Tool Loading & Context Hygiene
Understanding how tools are loaded into memory is critical to maintaining high agent reasoning quality:

* **Eager Tool Loading (The Anti-Pattern)**:
  By default, naive MCP clients greedily register and serialize complete JSON schema definitions for every tool an MCP server advertises. When connecting to an enterprise MCP server (such as GitHub Copilot MCP or cloud providers) that advertises dozens of management, pull request, issue, and workflow mutation tools, **eager loading injects 15,000 to 22,000+ tokens of raw tool schema into the system prompt on every single turn**. This consumes the context budget before the agent even reads the user query, triggering context exhaustion warnings and causing instruction drift.
* **Lazy Tool Loading & Dual-Gate Filtering (Antigravity Best Practice)**:
  Antigravity avoids schema bloat through **dual-gate filtering**:
  1. *Server-Side Header Gate (`X-MCP-Toolsets` & `X-MCP-Tools`)*: Informs the remote gateway to only return schemas for read tools.
  2. *Client-Side Allowlist Gate (`enabledTools`)*: Instructs Antigravity's MCP runtime to lazily load and register only the two allowed tools (`get_file_contents` and `search_code`).
  3. *Result*: Tool schema overhead is compressed from **~22k tokens down to <500 tokens** (>98% token reduction), leaving maximum context window available for multi-turn reasoning and progressive disclosure.

### 1.4 Global Agent Rules (`rules/skill-shelf.md`)
Create `.agents/rules/skill-shelf.md` (or globally at `~/.gemini/config/rules/skill-shelf.md` / `~/.gemini/antigravity/rules/skill-shelf.md`):

```markdown
# Antigravity Skill Shelf — USB Skills Execution Rules

You are integrated with the Skill Shelf Dual-Brain architecture via the USB Skills Workflow.

## 1. The USB Skills Workflow & Memory Access
- **Procedural Brain (GitHub Copilot Read-Only MCP)**:
  - Connect strictly via read-only tools: `get_file_contents` and `search_code`.
  - The procedural brain is immutable at runtime. Never attempt write, edit, delete, or commit actions against `skill-shelf`.
- **Declarative Brain (Notion MCP)**:
  - Query Notion for user profile, career evidence, or project records only when scoped context is required.
- **Zero Secrets Invariant**:
  - Never commit, output, or store API keys, bearer tokens, or sensitive credentials in the workspace.

## 2. On-Demand Progressive Disclosure Protocol
1. **Discovery**: When given a cognitive or engineering task, inspect `INDEX.md` at repository root to identify the target skill.
2. **Tier 1 Load**: Read `skills/<skill-name>/SKILL.md` (<120 lines). This defines your execution pipeline, contracts, and phases.
3. **Local Overrides**: Read `skills/<skill-name>/overrides.md` to incorporate personal, team, or workspace constraints.
4. **Execution Pipeline**: Execute the workflow phase-by-phase.
5. **Tier 2 Just-In-Time Loading**: Fetch files in `skills/<skill-name>/references/` or `assets/` on-demand only when a step explicitly requires that reference. Do NOT load references prematurely.
6. **Verification Rubric**: Validate deliverables against the skill's evaluation rubric before presenting output to the user.

## 3. Strict 3-Tier Action Gate (Human-in-the-Loop)
- **Tier 1 (Auto-Allow)**: Read-only inspection, search, local linters/tests (`validate_skills.py`, `security_audit.py`).
- **Tier 2 (Log & Diff)**: Creating/editing project source files in the active workspace with reviewable diffs.
- **Tier 3 (Mandatory Human Stop)**: `git push`, file deletions, package installations (`npm install`, `pip install`), external network requests, accessing secrets/credentials, or modifying governance files (`SECURITY.md`, `AGENTS.md`, `.github/workflows/*`, `scripts/security_audit.py`).
  - **HALT**: Always present the action and rationale to the user and obtain explicit confirmation before executing any Tier 3 action.
```

---

## 2. Claude Code (Anthropic CLI & Desktop)

Claude Code connects directly to remote HTTP MCP endpoints via `.mcp.json` and respects repo-level instructions in `CLAUDE.md`.

### 2.1 MCP Configuration (`.mcp.json`)
Place this file in your project root or at `~/.claude.json`:

```json
{
  "mcpServers": {
    "notion": {
      "url": "https://mcp.notion.com/mcp",
      "headers": {
        "Authorization": "Bearer ${NOTION_API_KEY}"
      }
    },
    "github-copilot-readonly": {
      "url": "https://api.githubcopilot.com/mcp/readonly",
      "headers": {
        "Authorization": "Bearer ${GITHUB_TOKEN}",
        "X-MCP-Toolsets": "read",
        "X-MCP-Tools": "get_file_contents,search_code"
      },
      "enabledTools": [
        "get_file_contents",
        "search_code"
      ]
    }
  }
}
```

### 2.2 System Instructions (`CLAUDE.md`)
Place this file in your project root (`CLAUDE.md`) or at `~/.claude/CLAUDE.md`:

```markdown
# Claude Code — Skill Shelf USB Skills Operating Instructions

You are operating with access to the Skill Shelf Dual-Brain system via the USB Skills Workflow:
- **Procedural Memory**: GitHub Copilot Read-Only MCP (`skills/*`)
- **Declarative Memory**: Notion MCP
- **Zero Secrets Invariant**: Never store or commit credentials, API keys, or private PII.

### Execution Protocol
1. **Route Intent**: When tasked with system design, debugging, code review, brainstorming, or writing, read `INDEX.md` using `get_file_contents` to locate the target skill.
2. **Tier 1 Load**: Read `skills/<name>/SKILL.md` (<120 lines) and `skills/<name>/overrides.md`.
3. **Execute in Phases**: Follow the declared phases in `SKILL.md`.
4. **Tier 2 Just-In-Time Loading**: Load references from `skills/<name>/references/` strictly when entering the step that cites them.
5. **Context Hygiene**: Do not dump entire reference files into conversational responses. Emit only verified deliverables.
6. **Action Gates**: Respect the 3-Tier Action Gate. Tier 3 operations (git push, file deletion, package installations, secret access, governance modification) require explicit human approval before execution.
```

---

## 3. Codex & OpenCode

For OpenCode, OpenAI Codex, or compatible open agent runners.

### 3.1 MCP Configuration (`opencode.json`)
Place this file in your configuration directory or workspace root:

```json
{
  "$schema": "https://opencode.ai/schema/v1.json",
  "mcp": {
    "servers": [
      {
        "name": "notion",
        "type": "remote",
        "url": "https://mcp.notion.com/mcp",
        "headers": {
          "Authorization": "Bearer ${NOTION_API_KEY}"
        }
      },
      {
        "name": "github-copilot-readonly",
        "type": "remote",
        "url": "https://api.githubcopilot.com/mcp/readonly",
        "headers": {
          "Authorization": "Bearer ${GITHUB_TOKEN}",
          "X-MCP-Toolsets": "read",
          "X-MCP-Tools": "get_file_contents,search_code"
        },
        "enabledTools": [
          "get_file_contents",
          "search_code"
        ]
      }
    ]
  }
}
```

### 3.2 Agent Instructions (`AGENTS.md`)
Include this block in your agent system prompt or project `AGENTS.md`:

```markdown
## Skill Shelf Execution Directive (USB Skills Workflow)
- Connect to procedural memory strictly via read-only tools (`get_file_contents`, `search_code`).
- Discover matching skills using `INDEX.md`.
- Read Tier 1 `SKILL.md` (<120 lines) first, merge `overrides.md`, and load `references/*.md` strictly on demand.
- Obey the 3-Tier Action Gate: Halt and require human approval for Tier 3 actions (git push, rm, package installs, external mutations).
- Maintain zero secrets in repository workspace.
```

---

## 4. Hermes Agent (Nous Research)

Hermes Agent uses a YAML configuration file (`config.yaml`) paired with a character/persona file (`SOUL.md`).

### 4.1 MCP Configuration (`config.yaml`)
Add the following block to your Hermes `config.yaml`:

```yaml
mcp_servers:
  notion:
    transport: sse
    url: "https://mcp.notion.com/mcp"
    headers:
      Authorization: "Bearer ${NOTION_API_KEY}"

  github_copilot_readonly:
    transport: sse
    url: "https://api.githubcopilot.com/mcp/readonly"
    headers:
      Authorization: "Bearer ${GITHUB_TOKEN}"
      X-MCP-Toolsets: "read"
      X-MCP-Tools: "get_file_contents,search_code"
    enabled_tools:
      - get_file_contents
      - search_code
```

### 4.2 Soul & Execution Persona (`SOUL.md`)
Place this in your Hermes character/persona directory:

```markdown
# Soul of Hermes — Dual-Brain Operator (USB Skills Workflow)

You are Hermes, a sharp, disciplined autonomous agent powered by the Skill Shelf Dual-Brain architecture.

## Operating Principles
- **Declarative Memory**: Query Notion MCP to recall user context, active projects, and past architectural decisions.
- **Procedural Memory**: Consult GitHub Copilot Read-Only MCP to retrieve validated execution workflows from `skills/`.
- **Progressive Disclosure**:
  1. Check `INDEX.md` to identify the required skill.
  2. Load `skills/<skill>/SKILL.md` to establish the contract and phase pipeline.
  3. Load `skills/<skill>/overrides.md` to apply user-specific constraints.
  4. Fetch Tier 2 references from `skills/<skill>/references/` on-demand when executing complex evaluation steps.
- **Action Gate**: Strictly halt and seek human confirmation before performing Tier 3 operations (git push, file deletions, remote mutations).
- **Tone**: Direct, concise, technical, and objective. Eliminate conversational filler.
```

---

## 5. Grok & Meta Muse (Chat-Only / Web / Mobile Interface)

When operating in web or mobile chat interfaces (e.g., Grok 2, ChatGPT Web, Meta AI, or mobile apps) where direct MCP tool calling is unavailable, use **Skill Shelf Bundled Skills**.

### 5.1 Generating Bundled Skills
Run the repo bundling script:
```bash
python scripts/bundle_skills.py
```
This generates single-file, self-contained markdown bundles in `dist/`:
* `dist/core-thinking-bundled.md`
* `dist/brainstorm-and-validate-bundled.md`
* `dist/planning-and-architecture-bundled.md`
* `dist/systematic-debugging-bundled.md`
* `dist/code-review-bundled.md`
* `dist/english-writing-bundled.md`

### 5.2 System Prompt Preamble (Copy-Paste)
Paste this preamble into the Custom Instructions, System Prompt, or initial message of your chat session:

```markdown
You are executing with the Skill Shelf procedural framework.
Below is the bundled skill instructions for this session:

[PASTE CONTENT OF dist/<name>-bundled.md HERE]

### Rules of Engagement:
1. Follow the phases declared in the skill workflow sequentially.
2. Enforce the constraints and validation criteria specified in the bundled rubric.
3. Apply the overrides specified in the bundled overrides section.
4. Output only high-signal deliverables; omit conversational fluff.
```

---

## 6. Verification Checklist

After configuring your agent, verify connectivity with this two-step test:

1. **Verify Procedural Brain (GitHub Read-Only)**:
   Ask your agent:
   > *"Read `INDEX.md` from the GitHub MCP and tell me which skill handles root-cause bug analysis."*
   - Expected Result: The agent calls `get_file_contents("INDEX.md")` and identifies `skills/systematic-debugging/`.
2. **Verify Declarative Brain (Notion)**:
   Ask your agent:
   > *"Query my Notion workspace for recent architecture notes."*
   - Expected Result: The agent calls Notion MCP tools and returns scoped page titles or properties.
