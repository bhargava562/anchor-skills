# Skill Shelf: Master Intent-to-Skill Routing Index

> **Instant intent-to-skill resolution table for AI agents and human operators.**  
> Enables zero-shot skill discovery, preserving token budget through 2-tier progressive disclosure.

---

## 1. How to Use This Index (On-Demand Progressive Disclosure)

AI agents operating over MCP (e.g., GitHub Copilot MCP, local filesystem MCP) or within IDE workspaces must **never** load all skills into context at once. Bloating the prompt with unneeded instructions degrades reasoning, exhausts token windows, and triggers context-window warnings.

Instead, agents must follow the **3-Tier On-Demand Progressive Disclosure Protocol**:

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│ Tier 0: Discovery & Intent Routing                                          │
│ Agent inspects INDEX.md (~130 lines) to match user intent to target skill. │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ Tier 1: Entry Point Loading                                                 │
│ Agent reads ONLY skills/<name>/SKILL.md (<120 lines, ~800 tokens).          │
│ Contains core orchestration workflow, invariants, and operating modes.      │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ Tier 2: On-Demand Sub-Resource Loading (Lazy Fetch)                         │
│ Agent reads specific references/*.md, assets/*.md, or overrides.md          │
│ ONLY when reaching a workflow phase that explicitly demands deep rules.     │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Execution Directives for Agents:
1. **Match Intent**: Locate the user's primary trigger in the [Master Routing Table](#2-master-routing-table) or [Detailed Intent Mapping Matrix](#3-detailed-intent-mapping-matrix).
2. **Fetch Entry Point Only**: Load only `skills/<skill-name>/SKILL.md`. Every skill entry point is strictly under 120 lines.
3. **Lazy-Load References**: Do not read `references/` or `assets/` upfront. Fetch a reference document only when an active workflow step explicitly directs you to consult it.
4. **Check Overrides**: Read `skills/<skill-name>/overrides.md` to identify project-specific constraints, commands, or forbidden patterns.
5. **Context Hygiene in Compound Pipelines**: When handing off work between skills (e.g., debugging $\rightarrow$ code-review $\rightarrow$ writing), discard intermediate reference context to keep the working window lean.

---

## 2. Master Routing Table

| Skill Name | Domain | Primary Triggers & Intent Patterns | Entry Point | Key Sub-Resources | Primary Output Deliverable |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`core-thinking`** | Cognitive | First-principles decomposition, evaluating complex architectural/product trade-offs, technical decision making, pre-mortem failure mode analysis, structured analytical reasoning, clarifying ambiguous problems, BLUF synthesis. | [`skills/core-thinking/SKILL.md`](skills/core-thinking/SKILL.md) | [`references/mental-models.md`](skills/core-thinking/references/mental-models.md)<br>[`overrides.md`](skills/core-thinking/overrides.md) | Decision matrix with weighted criteria, explicit failure modes, and BLUF recommendation. |
| **`brainstorm-and-validate`** | Cognitive / Product | Ideating new features or ventures, stress-testing concepts, 4-step wedge discovery, competitor moat analysis, ROI hurdle gating, narrowing ambiguous problems, interactive specification via one-question-at-a-time loop. | [`skills/brainstorm-and-validate/SKILL.md`](skills/brainstorm-and-validate/SKILL.md) | [`references/discovery-framework.md`](skills/brainstorm-and-validate/references/discovery-framework.md)<br>[`references/validation-rubric.md`](skills/brainstorm-and-validate/references/validation-rubric.md)<br>[`overrides.md`](skills/brainstorm-and-validate/overrides.md) | Validated wedge proposal, competitor moat analysis, or structured product spec. |
| **`planning-and-architecture`** | Engineering | System design, technical architecture, component boundaries, applying SOLID/Clean Code, writing Architecture Decision Records (ADRs), generating bite-sized testable task plans with exact file paths and verification commands. | [`skills/planning-and-architecture/SKILL.md`](skills/planning-and-architecture/SKILL.md) | [`references/task-plan-template.md`](skills/planning-and-architecture/references/task-plan-template.md)<br>[`references/engineering-standards.md`](skills/planning-and-architecture/references/engineering-standards.md)<br>[`assets/adr-template.md`](skills/planning-and-architecture/assets/adr-template.md)<br>[`overrides.md`](skills/planning-and-architecture/overrides.md) | Formatted ADR, component interface diagrams, and phased execution plan with CLI test verifications. |
| **`systematic-debugging`** | Engineering | Triaging bugs, fixing failing tests, diagnosing unexpected runtime exceptions, analyzing stack traces, reproducing intermittent crashes, root-cause isolation, verifying surgical fixes before committing. | [`skills/systematic-debugging/SKILL.md`](skills/systematic-debugging/SKILL.md) | [`references/root-cause-checklist.md`](skills/systematic-debugging/references/root-cause-checklist.md)<br>[`overrides.md`](skills/systematic-debugging/overrides.md) | 4-phase root-cause analysis, reproduction script/test, validated surgical fix, and regression test. |
| **`code-review`** | Engineering | Inspecting git diffs or pull requests, subagent work verification, code quality audits, detecting architectural leaks and security bugs, severity triage (Critical, Important, Minor), test suite verification before completion. | [`skills/code-review/SKILL.md`](skills/code-review/SKILL.md) | [`references/review-rubric.md`](skills/code-review/references/review-rubric.md)<br>[`overrides.md`](skills/code-review/overrides.md) | Structured review report with severity-graded findings, red-flag checklist, and pass/fail verdict. |
| **`english-writing`** | Language / Prose | Drafting, rewriting, or polishing English text, resume bullets, technical documentation, emails, executive memos, fixing grammar/syntax, enforcing active voice and high prose density while freezing factual claims and metrics. | [`skills/english-writing/SKILL.md`](skills/english-writing/SKILL.md) | [`references/composition-and-prose-craft.md`](skills/english-writing/references/composition-and-prose-craft.md)<br>[`references/professional-writing.md`](skills/english-writing/references/professional-writing.md)<br>[`references/sentence-structure.md`](skills/english-writing/references/sentence-structure.md)<br>[`references/verb-system.md`](skills/english-writing/references/verb-system.md)<br>[`overrides.md`](skills/english-writing/overrides.md) | Clear, concise, grammatically flawless prose with 100% preservation of technical and factual claims. |

---

## 3. Detailed Intent Mapping Matrix

Use this matrix to map user conversational prompts directly to the appropriate skill:

| User Utterance / Prompt Scenario | Primary Skill | Secondary Skill (if compound) | Action Flow |
| :--- | :--- | :--- | :--- |
| *"I have this raw idea for a developer tool, but I don't know if it's viable."* | `brainstorm-and-validate` | `core-thinking` | Run 4-step wedge discovery, evaluate competitor moat, and validate ROI before designing architecture. |
| *"We need to decide whether to migrate our monolith to microservices or modular monolith."* | `core-thinking` | `planning-and-architecture` | Apply first-principles decomposition, build a weighted trade-off matrix, surface failure modes upfront, then draft an ADR. |
| *"Write a technical architecture plan to implement OAuth2 PKCE in our React + FastAPI app."* | `planning-and-architecture` | `code-review` | Produce component interface specs, define thin controllers, and generate bite-sized testable tasks with file paths. |
| *"My test is failing with a NullPointerException in payment_worker.go, fix it."* | `systematic-debugging` | — | Halt guessing. Reproduce with minimal test, trace causal chain backwards to root trigger, apply surgical fix, verify zero regression. |
| *"Review this git diff / pull request before I merge it to main."* | `code-review` | `systematic-debugging` | Triage changes into Critical / Important / Minor findings, check red flags (hidden mutations, missing errors, untracked async), verify test coverage. |
| *"Polish this technical design document for leadership review. Make it punchy and professional."* | `english-writing` | — | Activate Mode B/C, eliminate filler words, enforce active verbs, maximize prose economy, and freeze all technical facts. |
| *"A bug was reported in production. After we fix it, we need to update our incident post-mortem."* | `systematic-debugging` | `english-writing` | Phase 1-4 systematic diagnosis and verified repair; then compose post-mortem prose with factual invariants. |
| *"How should we design our database schema for high-throughput multi-tenant billing?"* | `planning-and-architecture` | `core-thinking` | Isolate domain models, evaluate normalization vs denormalization trade-offs, draft ADR with rollback strategies. |
| *"We need an interactive interview to narrow down requirements for our new CLI tool."* | `brainstorm-and-validate` | `planning-and-architecture` | Execute one-question-at-a-time discovery loop, clarify user pain points, lock scope, then hand off to architecture. |
| *"Explain why our distributed cache keeps stalling under spike traffic."* | `systematic-debugging` | `core-thinking` | Trace causal chain through network and thread dumps, analyze pre-mortem assumptions, isolate cache herd effect. |
| *"Audit this pull request for security vulnerabilities, race conditions, and error handling."* | `code-review` | — | Inspect diff against review rubric, check concurrency barriers and unhandled errors, verify tests execute cleanly. |
| *"Draft an executive email explaining our new platform roadmap to stakeholders."* | `english-writing` | `core-thinking` | Format using BLUF, eliminate corporate buzzwords, ensure high prose density and clarity, preserve timeline invariants. |

---

## 4. Compound Multi-Skill Pipelines

Complex projects often traverse multiple skills in sequence. Agents should execute these handoffs sequentially, shedding previous reference context to maintain hygiene:

### Pipeline A: Feature Concept to Implementation
```text
┌───────────────────────────┐      ┌───────────────────────────────┐      ┌───────────────────────┐
│ brainstorm-and-validate   ├─────►│ planning-and-architecture     ├─────►│ code-review           │
│ (Wedge, ROI, Scope Gate)  │      │ (ADR, Interfaces, Task Steps) │      │ (Diff audit, Triage)  │
└───────────────────────────┘      └───────────────────────────────┘      └───────────────────────┘
```

### Pipeline B: Incident Triage to Post-Mortem
```text
┌───────────────────────────┐      ┌───────────────────────────────┐      ┌───────────────────────┐
│ systematic-debugging      ├─────►│ code-review                   ├─────►│ english-writing       │
│ (Root Cause, Surgical Fix)│      │ (Regression & Safety Verdict) │      │ (Post-Mortem Prose)   │
└───────────────────────────┘      └───────────────────────────────┘      └───────────────────────┘
```

### Pipeline C: High-Stakes Architecture Decision
```text
┌───────────────────────────┐      ┌───────────────────────────────┐
│ core-thinking             ├─────►│ planning-and-architecture     │
│ (First Principles, Risks) │      │ (Formal ADR & Task Plan)      │
└───────────────────────────┘      └───────────────────────────────┘
```

---

## 5. Skill Directory Layout Reference

All 6 skills strictly adhere to the `agentskills.io` specification and the `<120 lines` entry point ceiling:

```text
skills/
├── core-thinking/
│   ├── SKILL.md                          # Primary entry point (<120 lines)
│   ├── overrides.md                      # Personal/project overlay rules
│   └── references/
│       └── mental-models.md              # First-principles heuristics & matrices
├── brainstorm-and-validate/
│   ├── SKILL.md                          # Primary entry point (<120 lines)
│   ├── overrides.md                      # Personal/project overlay rules
│   └── references/
│       ├── discovery-framework.md        # 4-step wedge discovery methodology
│       └── validation-rubric.md          # Competitor, ROI, & scope gating
├── planning-and-architecture/
│   ├── SKILL.md                          # Primary entry point (<120 lines)
│   ├── overrides.md                      # Personal/project overlay rules
│   ├── assets/
│   │   └── adr-template.md               # Standard Architecture Decision Record
│   └── references/
│       ├── task-plan-template.md         # Phased task execution structure
│       └── engineering-standards.md      # SOLID, Clean Code, boundaries
├── systematic-debugging/
│   ├── SKILL.md                          # Primary entry point (<120 lines)
│   ├── overrides.md                      # Personal/project overlay rules
│   └── references/
│       └── root-cause-checklist.md       # 4-phase causal tracing protocol
├── code-review/
│   ├── SKILL.md                          # Primary entry point (<120 lines)
│   ├── overrides.md                      # Personal/project overlay rules
│   └── references/
│       └── review-rubric.md              # Severity grading & red flags
└── english-writing/
    ├── SKILL.md                          # Primary entry point (<120 lines)
    ├── overrides.md                      # Personal/project overlay rules
    ├── examples/
    │   └── before-after.md               # Transformation examples
    ├── references/
    │   ├── composition-and-prose-craft.md# Paragraph cohesion & rhythm
    │   ├── professional-writing.md       # Conciseness, voice calibration & tone
    │   ├── sentence-structure.md         # Syntax, clauses & fragments
    │   └── verb-system.md                # Tense consistency & auxiliaries
    └── tests/
```

---

## 6. Maintenance & Integrity Checks

To ensure the routing table remains synchronized with the physical repository:
- Run `python scripts/validate_skills.py` to verify that all 6 skills conform to `<120 lines`, have valid YAML frontmatter, valid relative links, and `overrides.md`.
- Run `python scripts/security_audit.py` to confirm zero prompt injections, unicode obfuscations, or credential leaks.
- Run `python scripts/bundle_skills.py` to regenerate standalone bundles in `dist/` for web/chat use.
- Confirm every entry point links to a valid `skills/<name>/SKILL.md`.
- Ensure all skills do not exceed the 120-line ceiling in their primary entry point (strictly < 120 lines).
- Ensure every skill directory contains an `overrides.md`.
