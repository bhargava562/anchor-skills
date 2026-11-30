---
name: english-writing
description: Use when drafting, correcting, rewriting, or reviewing English writing where grammar, sentence structure, clarity, or professional phrasing needs attention.
---

# English Writing Skill

## 1. Purpose
Provide a portable, reusable language-quality capability for English writing. Diagnoses and corrects grammatical, structural, and stylistic flaws while strictly safeguarding factual truth, technical precision, and claim scope.

---

## 2. When to Use & When NOT to Use

### Use When:
* Drafting, revising, or proofreading text in English (resumes, emails, technical documentation, LinkedIn posts, reports).
* Correcting grammar, tense inconsistencies, subject-verb agreement, and punctuation.
* Resolving awkward sentence constructions, run-ons, comma splices, and fragments.
* Polishing prose for clarity, conciseness, and natural professional tone.
* Performing a language quality check as a sub-skill invoked by a domain workflow.

### Do NOT Use When:
* Formatting data structures (JSON, YAML, CSV) or source code syntax.
* Generating creative fiction, humor, or intentional non-standard dialect.
* Making domain-specific decisions outside of language quality (e.g., job qualification decisions).

---

## 3. Runtime Expectations
* **Memory**: Not required for general language tasks; consuming workflows pass context on demand.
* **Web Search**: Disabled by default; query externally only to verify specialized domain terms or company names.
* **Codebase Access**: Not required unless reviewing documentation embedded directly in source files.

---

## 4. Operating Modes (Default: Mode B)

| Mode | Objective | Transformation Scope |
| :--- | :--- | :--- |
| **Mode A: Grammar Correction** | Fix grammar, tense, agreement, punctuation. | **Minimal changes only.** Edits strictly required for correctness; zero restyling. |
| **Mode B: Clarity Improvement** *(Default)* | Fix awkward phrasing, run-ons, fragments, transitions. | **Targeted edits.** Improve readability while preserving length, vocabulary, and tone. |
| **Mode C: Professional Rewrite** | Upgrade prose to clear, concise, active standards. | **Controlled restructuring.** Eliminate wordiness and filler; lock all facts and metrics. |
| **Mode D: Review & Critique** | Inspect text and provide actionable editorial feedback. | **Diagnostic output.** Problem and root-cause analysis, followed by corrected deliverable. |
| **Mode E: Composition & Generation** | Generate coherent prose or explanations from prompts. | **Original composition.** Logical progression, sentence variety, and prose economy. |

---

## 5. Meaning & Claim Invariants (Frozen Elements)

The following elements are **immutable invariants** (prohibited from altering, generalizing, or inflating):
1. **Entities & Names**: People, organizations, clients, products, libraries.
2. **Dates & Timelines**: Years, durations, frequencies, sequences.
3. **Numbers & Quantitative Metrics**: Percentages, counts, monetary values (e.g., *"reduced latency by 32%"* must never become *"improved performance"*).
4. **Technical Terminology**: Specific technical nouns (*Spring Boot*, *PostgreSQL*, *Kubernetes*, *JWT*).
5. **Scope of Claims**: *"Assisted in designing"* $\ne$ *"Architected"*; *"Maintained a service"* $\ne$ *"Spearheaded an enterprise transformation"*.
6. **Relationships & Responsibility**: Do not alter who performed an action or the level of responsibility.
7. **Degree of Certainty**: Definite claims remain definite; qualified statements (*"may indicate"*) remain qualified.

---

## 6. Editorial Directives & Non-Negotiables
1. **Do Not Overcorrect**: If source text is grammatically correct in Mode A, return it unchanged. Never rewrite merely to alter style.
2. **Lexical Precision & Tone**: Preserve technical terms and purposeful repetition. Avoid unnatural synonyms, corporate jargon, or unprompted audit reports.
3. **Nuanced Voice**: Passive voice is valid when the actor is unknown, unimportant, or the result is emphasized. Do not mechanically force active voice. See [professional-writing.md](references/professional-writing.md).
4. **Priority Hierarchy**: (1) Preserve factual meaning $\rightarrow$ (2) Preserve technical invariants $\rightarrow$ (3) Correct grammar $\rightarrow$ (4) Improve clarity $\rightarrow$ (5) Match tone. *Make the smallest change necessary.*

---

## 7. Execution Workflows

### 7.1 Revision & Correction Workflow (Modes A, B, C, D)
1. **Identify Mode & Audience**: Set target tolerance (A: minimal, B: flow, C: professional rewrite, D: critique).
2. **Freeze Invariants**: Lock entities, metrics, technical terms, relationships, and claim scope.
3. **Diagnose & Consult References**:
   * Clause / structure problems? → Consult [sentence-structure.md](references/sentence-structure.md)
   * Verb / auxiliary / tense?    → Consult [verb-system.md](references/verb-system.md)
   * Wordiness / filler / tone?   → Consult [professional-writing.md](references/professional-writing.md)
4. **Apply Minimal Necessary Correction**.
5. **Verification Gate**: Confirm 100% meaning preservation, zero fact alteration, and absence of overcorrection.

### 7.2 Original Composition Workflow (Mode E)
1. **Identify Purpose, Audience & Format**: Determine explanatory goal and register.
2. **Arrange Logical Progression**: Sequence ideas causally (Premise $\rightarrow$ Mechanism $\rightarrow$ Consequence $\rightarrow$ Resolution).
3. **Draft with Prose Craft**: Consult [composition-and-prose-craft.md](references/composition-and-prose-craft.md) for cohesion, transitions, rhythm, and prose economy.
4. **Maintain Lexical Precision**: Use precise domain terminology; vary secondary words naturally without forced synonyms.
5. **Eliminate Redundancy & Filler**: Strip throat-clearing preambles and empty clichés.
6. **Verification Gate**: Confirm causal soundness, factual grounding (zero fabricated statistics), and clean mechanics.

---

## 8. Progressive Disclosure References
* **Sentence Structure & Clauses**: [sentence-structure.md](references/sentence-structure.md) — *Clauses, coordination, fragments, comma splices, parallel lists.*
* **Verb System & Auxiliaries**: [verb-system.md](references/verb-system.md) — *Auxiliaries, question/negative forms, modals, tenses, passive voice.*
* **Professional Writing**: [professional-writing.md](references/professional-writing.md) — *Direct openings, trimming padding, eliminating corporate fluff, voice calibration.*
* **Composition & Prose Craft**: [composition-and-prose-craft.md](references/composition-and-prose-craft.md) — *Paragraph architecture, cohesion, rhythm, prose economy.*
* **Customization Overrides**: [overrides.md](overrides.md) — *Local repository and user rules overlay.*
