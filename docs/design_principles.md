# Skill Shelf — Design Principles & Instruction Architecture

This document articulates the engineering principles governing **Skill Shelf**. By treating prompt engineering as software architecture, we apply classical **Object-Oriented Programming (OOP), SOLID, and DRY principles** to instruction sets, documentation, and agent workflows.

---

## 1. 2-Tier Progressive Disclosure

### The Context Window Bottleneck
Large Language Models (LLMs) operate under finite context budgets. Monolithic prompts (>1,000 lines) degrade model performance in three distinct ways:
1. **Lost in the Middle**: Crucial instructions placed in the middle of long prompts are frequently ignored.
2. **Instruction Drift & Hallucination**: Distracting heuristics cause the model to jump ahead, misinterpret constraints, or invent facts.
3. **Token Inefficiency**: Loading an entire library of rules on every turn burns tokens and degrades latency.

### The 2-Tier Solution
Skill Shelf decomposes knowledge into two strictly bounded tiers:

```mermaid
flowchart TD
    subgraph Discovery["Step 0: Routing"]
        Index["INDEX.md<br/>Master Intent Router"]
    end

    subgraph Tier1["Tier 1: Master Workflow (<120 lines)"]
        SkillMD["SKILL.md<br/>• agentskills.io frontmatter<br/>• I/O contracts & triggers<br/>• Step-by-step pipeline<br/>• Pointers to Tier 2 references"]
        Overrides["overrides.md<br/>• Personal & workspace customizations"]
    end

    subgraph Tier2["Tier 2: Deep Heuristics (Loaded on Demand)"]
        RefA["references/engineering-standards.md"]
        RefB["references/task-plan-template.md"]
        RefC["references/review-rubric.md"]
    end

    Index -->|"Discovers matching skill"| SkillMD
    SkillMD -->|"Loads local overrides"| Overrides
    SkillMD -.->|"Step 2: Needs architecture rules"| RefA
    SkillMD -.->|"Step 3: Needs template"| RefB
```

* **Tier 1 (`SKILL.md`)**:
  * Must remain strictly **under 120 lines** (enforced by `scripts/validate_skills.py`).
  * Acts as the algorithmic orchestrator: specifies triggers, prerequisites, inputs, outputs, phase transitions, and relative links to Tier 2 references.
* **Tier 2 (`references/*.md`)**:
  * Modular deep-dives: detailed checklists, mental model taxonomies, validation rubrics, syntax guides, and templates.
  * **Rule**: Tier 2 references are **never loaded upfront**. The agent fetches a reference file via MCP only when executing the specific step that requires it.

---

## 2. Context Hygiene & Anti-Vibe-Coding Rules

Prompt instructions must be engineered with the same precision as systems software. Vague, conversational prose degrades model determinism.

### Core Rules for Context Hygiene
1. **Zero Fluff & Cheerleading**:
   * Prohibited: *"You are an elite, world-class software architect! Strive for utmost perfection and be awesome."*
   * Required: *"Analyze the system architecture against SOLID principles. Verify that controllers are thin and business logic is isolated in domain services."*
2. **The "What Breaks?" Test**:
   * For every rule, sentence, or constraint added to a skill, ask: **"What specific failure occurs in the AI output if this line is deleted?"**
   * If removing the line does not measurably increase output defects, delete it immediately.
3. **Concrete Formulas Over Vague Directives**:
   * Prohibited: *"Make the code clean and well-structured."*
   * Required: *"Limit function length to under 30 lines. Enforce Single Responsibility: each class must have one reason to change."*
4. **Issue Manifest Before Execution**:
   * Complex workflows (such as debugging or code review) require the agent to generate an explicit **Issue Manifest** or **Triage Table** before suggesting code modifications.
   * Prevents premature fixes and unverified guessing.

---

## 3. `enabledTools` Allowlists, Least Privilege & Schema Bloat Defense

Connecting an AI agent to an external tool repository introduces security, stability, and token-efficiency risks if the tool surface is unrestricted.

```text
┌────────────────────────────────────────────────────────┐
│                   AI AGENT RUNTIME                     │
└───────────────────────────┬────────────────────────────┘
                            │
               Restricted by enabledTools:
               ["get_file_contents", "search_code"]
                            │
                            ▼
┌────────────────────────────────────────────────────────┐
│              GITHUB COPILOT READ-ONLY MCP              │
│       https://api.githubcopilot.com/mcp/readonly       │
├────────────────────────────────────────────────────────┤
│  ALLOWED (Lean Schemas <500 tokens):                   │
│  ✔ Read INDEX.md & AGENTS.md                           │
│  ✔ Read skills/<name>/SKILL.md                         │
│  ✔ Read skills/<name>/references/*.md                  │
│  ✔ Search repository files by symbol or path           │
│                                                        │
│  FORBIDDEN & PHYSICALLY BLOCKED:                       │
│  ✖ Write, edit, or commit files                        │
│  ✖ Execute shell commands or scripts                   │
│  ✖ Delete repository assets                            │
│  ✖ Access environment variables or local secrets       │
│  ✖ 50+ bloated administrative / mutation tool schemas  │
└────────────────────────────────────────────────────────┘
```

### 3.1 The Mechanics of Tool Schema Bloat & Token Budgets
In the Model Context Protocol (MCP), tool registration is not a free operation. To enable an agent to call a tool, the MCP server emits a detailed **JSON Schema** definition describing:
- Tool name, intent, and high-level description.
- Input parameter schemas (`type`, nested `properties`, descriptions, and `enum` arrays).
- Required arguments and validation constraints.

When an AI agent connects naively to a full-featured MCP provider (such as GitHub Copilot MCP or a broad developer tool gateway), the server advertises its complete tool catalog — often **30 to 60+ tools** encompassing issue tracking, branch manipulation, pull request reviews, workflow triggers, and repository mutations.

#### The 22k Token Limit Warning
When these complete JSON schemas are serialized into the model's system prompt on **every single turn**, they consume an astonishing **15,000 to 22,000+ tokens** of pure tool schema overhead before a single character of the user's prompt or skill instructions is ingested.

Modern agent runtimes (including Google Antigravity, Claude Code, and Copilot) enforce strict prompt token budgets and trigger **22k token limit warnings** (or active degradation alerts) when schema overhead approaches or exceeds 22,000 tokens.

```mermaid
flowchart TD
    subgraph AntiPattern["Unfiltered MCP Connection (Schema Bloat)"]
        direction TB
        RawServer["Remote MCP Server<br/>(50+ tools advertised)"]
        EagerLoad["Eager Registration<br/>(All schemas injected)"]
        BloatPrompt["System Prompt: 22k+ Tokens of Tool Schemas<br/>⚠️ '22k Token Limit Warning' Triggered<br/>• Context window starved<br/>• Instruction drift ('Lost in the Middle')<br/>• High latency & API cost"]
        RawServer --> EagerLoad --> BloatPrompt
    end

    subgraph DualGate["Skill Shelf Dual-Gate Defense (<500 Tokens)"]
        direction TB
        FilteredServer["Remote MCP Server"]
        Headers["Gate 1: HTTP Headers<br/>• X-MCP-Toolsets: read<br/>• X-MCP-Tools: get_file_contents,search_code"]
        ClientFilter["Gate 2: Client Allowlist<br/>• enabledTools: ['get_file_contents', 'search_code']"]
        LeanPrompt["System Prompt: <500 Tokens of Tool Schemas<br/>✔ 0 Warnings (21,500+ tokens reclaimed)<br/>✔ 98% Schema Reduction<br/>✔ Peak attention for progressive disclosure"]
        FilteredServer --> Headers --> ClientFilter --> LeanPrompt
    end
```

### 3.2 Pathologies Induced by Schema Bloat
Unchecked tool schema bloat inflicts four severe failures on autonomous agent systems:
1. **Context Window Starvation**: Burning 22k tokens on dormant tool schemas severely curtails the remaining space for project code diffs, conversation history, and Tier 2 reference playbooks.
2. **Instruction Drift & Attention Dilution ("Lost in the Middle")**: Dense schema definitions saturate transformer attention heads. Crucial constraints declared in `SKILL.md` or `SECURITY.md` are diluted, leading to skipped verification steps or improper reasoning.
3. **Tool Confusion & Hallucinated Mutations**: When given write, delete, or execution schemas, models frequently hallucinate destructive operations (e.g., trying to commit temporary files or open PRs) instead of staying within read-only procedural boundaries.
4. **Latency & Cost Penalties**: Prefilling and encoding 22,000 superfluous schema tokens on every conversational turn adds hundreds of milliseconds of turn latency and balloons API token costs.

### 3.3 Physical Prevention via Dual-Gate Filtering (`headers` + `enabledTools`)
Skill Shelf physically prevents schema bloat and silences the 22k warning through a **dual-gate defense-in-depth model**:

#### Gate 1: Server-Side Transport Filtering (HTTP Headers)
During the initial MCP HTTP/SSE handshake, the agent client transmits specific scoping headers:
```http
X-MCP-Toolsets: read
X-MCP-Tools: get_file_contents,search_code
```
* The remote MCP server evaluates these headers before serializing tools.
* All tool schemas for mutation, workflow triggers, pull requests, and repository settings are **pruned at the server boundary**.
* The server physically never transmits the unwanted schemas over the network.

#### Gate 2: Client-Side Allowlist Enforcement (`enabledTools`)
As a fail-safe against servers that do not support header-based filtering, Antigravity and compatible runners enforce client-side allowlisting:
```json
"enabledTools": [
  "get_file_contents",
  "search_code"
]
```
* The client-side MCP manager discards any tool definition not explicitly enumerated in `enabledTools`.
* Only the schemas for `get_file_contents` and `search_code` are registered in the LLM's active function registry.

#### Gate 3: Lazy vs. Eager Tool Loading
* **Eager Loading**: Greedily exposes all schemas to the model at all times.
* **Lazy Loading**: Defers or isolates tool schemas, ensuring that dormant tools never inflate prompt token counts. Combined with dual-gate filtering, the active schema payload is reduced from **~22,000 tokens down to <450 tokens** (>98% reduction).

### 3.4 Principle of Least Privilege & Security Isolation
* **Least Privilege**: A procedural skill consumer only needs to discover paths and read markdown content. Eliminating write and execution tools guarantees the procedural brain cannot be corrupted.
* **Prompt Injection Defense**: If an untrusted external document contains prompt injection attempts (e.g., instructing the agent to overwrite skills or delete branches), the agent physically lacks the tool primitives to carry out such attacks.
* **Deterministic Execution**: The agent acts strictly as a read-only consumer, ensuring repeatable skill runs across all platforms.

---

## 4. Base + Overrides Pattern (`overrides.md`)

Upstream base skills must remain pure, universal, and reusable across multiple users and teams. However, individual developers require customized preferences, stricter constraints, or project-specific tooling.

Skill Shelf resolves this via the **Base + Overrides Pattern**:
Every skill folder contains an `overrides.md` file at its root.

```text
skills/systematic-debugging/
├── SKILL.md            # Universal base skill (upstream, pristine)
├── overrides.md        # Local customizations & personal preferences
└── references/         # Universal checklists & taxonomies
```

### The Four Deterministic Override Primitives

When authoring `overrides.md`, use these four standardized verbs:

```markdown
# Local Overrides: Systematic Debugging

### ADD
- Prioritize reproducing bugs inside Docker container environments before checking host setups.
- Append a memory leak check step when debugging Node.js or Go services.

### REPLACE
- Replace default curl network diagnostics with `httpie` commands.
- Use Vitest instead of Jest for all unit test verification.

### RESTRICT
- Do NOT apply code modifications without an approved reproduction test case.
- Never modify database migration files that have already landed in production.

### PRIORITISE
- Prioritize backward API compatibility over architectural refactoring.
- Elevate type-safety constraints above runtime micro-optimizations.
```

### Conflict Resolution Precedence
When an agent executes a workflow, conflicts are resolved in this deterministic order:

$$\text{Global Safety / Security} > \text{Workspace / User } \texttt{overrides.md} > \text{Base } \texttt{SKILL.md} \text{ Defaults}$$

---

## 5. Read-Only Boundaries & Separation of Flows

Skill Shelf enforces a strict distinction between how skills are authored and how skills are consumed:

```mermaid
flowchart LR
    subgraph BuildFlow["BUILD FLOW (Developer & Git)"]
        Author["Author / Edit Skills"] --> Validate["Run validate_skills.py"]
        Validate --> Bundle["Run bundle_skills.py"]
        Bundle --> Commit["Git Commit & Push to GitHub"]
    end

    subgraph UseFlow["USE FLOW (AI Agents at Runtime)"]
        Agent["AI Agent Runtime"] --> QueryMCP["Query GitHub Copilot MCP<br/>(Read-Only Boundary)"]
        QueryMCP --> Exec["Execute Skill Workflow"]
        Exec --> Artifact["Deliver Verified Output"]
    end

    Commit -.->|"Immutable State"| QueryMCP
```

### Guarantees of the Read-Only Boundary
* **No Runtime Mutation**: Agents cannot modify their own skill instructions during execution.
* **Reproducibility**: Two different agents invoking the same skill at the same commit hash receive identical instructions.
* **Zero Contamination**: Errors or hallucinations produced during a specific task execution cannot contaminate the canonical skill library.

---

## 6. SOLID & DRY Applied to Prompt & Skill Engineering

Instruction sets suffer from the same entropy as application code. Skill Shelf directly implements the SOLID and DRY principles:

### S — Single Responsibility Principle (SRP)
* Each skill has **one** clear purpose:
  * `core-thinking`: First-principles decomposition and trade-off analysis.
  * `systematic-debugging`: Root-cause tracing and bug reproduction.
  * `planning-and-architecture`: System design and task planning.
  * `code-review`: Subagent diff review and severity triage.
  * `english-writing`: Reusable language and prose quality.
* Supporting files (`references/`) own narrow knowledge slices (e.g. `engineering-standards.md` owns SOLID rules; it does not dictate debugging protocols).

### O — Open/Closed Principle (OCP)
* Skills are **open for extension** (via `overrides.md`), but **closed for modification** (the base `SKILL.md` remains untouched).
* New project requirements do not require fork-bombing or rewriting upstream skills.

### L — Liskov Substitution Principle (LSP)
* Sub-skills and references are interchangeable if they satisfy the declared input/output contract.
* Any writing engine satisfying the language quality contract can replace `english-writing` without breaking consumer skills.

### I — Interface Segregation Principle (ISP)
* Skills expose lean, decoupled contracts. An agent only reads the reference files it actually needs for its current step.
* A pure code review task does not load prose composition rules; a resume planning task does not load root-cause checklists.

### D — Dependency Inversion Principle (DIP)
* High-level skill instructions depend on abstract capability contracts, not concrete agent-specific tooling.
* A skill declares: *"Retrieve file contents using the available read tool"*, rather than hardcoding vendor-specific syntax like `"call antigravity_tool_xyz"`.

### DRY — Don't Repeat Yourself
* Cross-cutting heuristics are defined in exactly one place:
  * English linguistic rules $\rightarrow$ `skills/english-writing/`
  * Engineering boundaries $\rightarrow$ `skills/planning-and-architecture/references/engineering-standards.md`
  * Root cause checklist $\rightarrow$ `skills/systematic-debugging/references/root-cause-checklist.md`
* Domain workflows link to these shared references rather than duplicating them.
