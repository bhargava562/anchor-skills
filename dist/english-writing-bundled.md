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

---

# ============================================================
# PROGRESSIVE DISCLOSURE REFERENCES
# ============================================================

## Reference: references/composition-and-prose-craft.md

# Composition & Prose Craft

> **Reference Module for `english-writing`**  
> *Guidelines for paragraph architecture, logical flow, lexical variety, prose economy, and sentence rhythm.*

---

## 1. Paragraph Architecture & Logical Flow

A well-crafted paragraph is an organized unit of thought, not merely a collection of grammatically sound sentences.

### Progression Model
When developing an explanation or technical argument, structure ideas in a sensible sequence:
1. **Core Assertion / Topic Focus**: State the central reality or problem directly.
2. **Mechanism / Root Cause**: Explain how or why the phenomenon occurs.
3. **Cascading Effects / Implications**: Show the practical consequences, constraints, or trade-offs.
4. **Resolution or Concluding Insight**: State the mitigation, standard approach, or summarizing point.

### Example Progression
* *Premise*: Distributed systems struggle when incoming traffic surges unpredictably.
* *Mechanism*: Stateless services can scale horizontally, but shared stateful bottlenecks (relational databases, locks, network switches) cannot absorb exponential concurrency immediately.
* *Consequence*: Queues saturate, connection pools exhaust, and timeouts trigger cascading retry storms across upstream services.
* *Resolution*: Without backpressure or graceful shedding, the entire cluster risks degradation.

---

## 2. Coherence & Cohesion: Natural Transitions

Cohesion connects adjacent sentences so that readers follow the argument without friction.

### Natural Lexical Ties vs. Mechanical Conjuncts
* **Anti-Pattern (Mechanical Transition Stuffing)**: Beginning every sentence with a robotic linking adverb:
  * *Poor*: *"Traffic increases rapidly. Furthermore, databases become slow. Moreover, connection pools exhaust. Consequently, services crash."*
* **Best Practice (Lexical Hooks & Demonstrative Pronouns)**: Link sentences by carrying key concepts or demonstratives across clause boundaries:
  * *Effective*: *"When sudden traffic spikes hit distributed systems, downstream databases quickly become the critical bottleneck. These stateful stores cannot provision capacity instantly, causing incoming requests to queue. As queue depths grow, client timeouts trigger aggressive retries, creating a cascading failure loop that overwhelms the remaining infrastructure."*

---

## 3. Lexical Variety vs. Technical Precision

### The Golden Rule
> **Avoid unnecessary repetition; preserve useful repetition when it improves accuracy, emphasis, or clarity. Never force unnatural synonyms.**

### When to Vary Words
Vary secondary content words, verbs of action, and relational phrases when repeated use sounds monotonous:
* *Repetitive*: *"The system handles requests quickly. The system handles errors by retrying. The system handles logging separately."*
* *Varied*: *"The service processes requests quickly, recovers from errors via automated retries, and delegates logging to an external pipeline."*

### When to Preserve Words (Technical Precision Invariant)
Do **not** use thesaurus-hunting synonyms for established technical nouns, protocols, or core architectural entities:
* *Correct*: Consistently use `distributed systems`, `database`, `latency`, `cache`, `network`.
* *Harmful*: Replacing `database` with *"data repository"*, *"information vault"*, or *"electronic storehouse"* merely to avoid repeating the word. Technical precision always outranks stylistic variety.

---

## 4. Sentence Rhythm & Structural Variety

Monotonous writing uses identical sentence lengths and structures repeatedly (e.g., five medium-length Subject-Verb-Object sentences in a row).

### Techniques for Rhythm
1. **Combine Short and Complex Sentences**: Follow a detailed, compound-complex explanation with a crisp, punchy assertion.
   * *Example*: *"When connection pools exhaust and downstream dependencies stop responding, timeouts multiply across the call graph. The cluster collapses."*
2. **Vary Sentence Openers**:
   * *Subject First*: *"Sudden traffic surges saturate thread pools."*
   * *Participial Phrase*: *"Lacking automated backpressure mechanisms, upstream proxies continue forwarding traffic."*
   * *Prepositional / Conditional Clause*: *"Under sustained overload, aggressive client retries worsen the outage."*

---

## 5. Prose Economy & Eliminating Redundancy

Prose economy means maximizing information density while removing fluff, tautologies, and empty throat-clearing.

### Throat-Clearing Preambles to Eliminate
* *"It is important to understand that..."* $\rightarrow$ Delete.
* *"In the modern technological landscape of today..."* $\rightarrow$ Delete.
* *"It is widely acknowledged that distributed systems..."* $\rightarrow$ *"Distributed systems..."*

### Tautologies (Redundant Duplications)
* *"completely full"* $\rightarrow$ *"full"*
* *"future plans"* $\rightarrow$ *"plans"*
* *"unexpected surprise"* $\rightarrow$ *"surprise"*
* *"period of time"* $\rightarrow$ *"period"* / *"time"*
* *"revert back"* $\rightarrow$ *"revert"*

### Factual Grounding Rule
Never invent unverified statistics (*"99.9% of outages"*, *"studies prove that..."*) to artificially substantiate an argument. Rely strictly on causal logic, verifiable engineering mechanisms, or provided source context.

## Reference: references/professional-writing.md

# Professional Writing & Clarity Principles

> **Reference Module for `english-writing`**  
> *Domain-neutral guidelines for clear, direct, and concise professional communication.*

---

## 1. Direct Sentence Openings

### Principle
Begin sentences with the primary subject and clear, active verbs rather than burying the core message behind throat-clearing preambles.

### Anti-Patterns vs. Direct Phrasing
* *Weak/Delayed*: *"It should be noted that in our recent evaluation, the benchmark tests demonstrated higher throughput."*
* *Direct*: *"Recent benchmark tests demonstrated higher throughput."*
* *Weak/Delayed*: *"There were several team members who noticed an issue with the endpoint."*
* *Direct*: *"Several team members noticed an issue with the endpoint."*

---

## 2. Conciseness: Trimming Wordy Padding

Replace bloated multi-word idioms with direct, crisp alternatives:

| Wordy Phrase | Concise Replacement |
| :--- | :--- |
| *in order to* | **to** |
| *due to the fact that* | **because** |
| *at this point in time* | **now** / **currently** |
| *has the ability to* | **can** |
| *make an examination of* | **examine** |
| *give consideration to* | **consider** |
| *for the purpose of* | **for** / **to** |
| *with the exception of* | **except** |
| *in the event that* | **if** |
| *bring to a conclusion* | **conclude** |

---

## 3. Eliminating Empty Corporate Fluff

Professional prose gains authority through specific evidence, technical accuracy, and concrete facts—never through inflated adjectives.

### Words to Eliminate
* *"Results-driven"* / *"Dynamic"* / *"Passionate"* / *"Visionary"*
* *"World-class"* / *"Cutting-edge"* / *"Game-changing"* / *"State-of-the-art"*
* *"Seamlessly"* / *"Synergistic"* / *"Best-of-breed"*

### Concrete Replacement Principle
Replace qualitative boasting with concrete technical description:
* *Fluffy*: *"Spearheaded a dynamic, game-changing architecture that seamlessly revolutionized our workflow."*
* *Substantive*: *"Redesigned the messaging pipeline with Apache Kafka, reducing message latency from 1.2s to 180ms."*

---

## 4. Parallel Structure in Professional Lists

Whether constructing documentation bullet points, email lists, or project milestones, maintain identical grammatical forms across all items in a list:

### Consistent Part of Speech
* **Gerund Series**: All items start with an *-ing* verb:
  * *Correct*:
    * *Monitoring database health and memory utilization.*
    * *Optimizing slow queries via indexing.*
    * *Configuring read replicas for high availability.*
* **Imperative / Action Series**: All items start with an imperative verb (common in checklists or instructions):
  * *Correct*:
    * *Verify the cryptographic signature.*
    * *Inspect the payload headers.*
    * *Forward the request to the upstream proxy.*
* **Noun Phrase Series**: All items start with a noun:
  * *Correct*:
    * *Automated nightly backups.*
    * *Role-based access control.*
    * *Distributed request tracing.*

---

## 5. Tone Calibration & Levels of Formality

Adjust phrasing to match the requested level of formality without sacrificing clarity:

| Register | Context | Characteristics | Example |
| :--- | :--- | :--- | :--- |
| **Formal** | Executive briefs, whitepapers, legal/policy notes | Objective third-person, full verb forms (no contractions), measured vocabulary. | *"The committee evaluated three architectural proposals before reaching consensus."* |
| **Professional-Neutral** | Technical documentation, peer code reviews, engineering emails | Direct, respectful, standard contractions acceptable, focused on problem-solving. | *"We recommend migrating to PostgreSQL because query response times have doubled."* |
| **Conversational-Professional** | Slack/Teams messages, collaborative notes | Brief, collegial, direct calls-to-action. | *"Could you review the updated deployment config when you have a moment?"* |

---

## 6. Voice Calibration & Intentional Passive Voice

Passive voice is a valid, natural grammatical construction. It is not inherently an error.

### When Passive Voice is Appropriate
* The actor is unknown, confidential, or irrelevant: *"The production cluster was provisioned in `us-east-1`."*
* The recipient or result of the action deserves primary topical focus: *"The zero-day vulnerability was patched within two hours."*
* Objective scientific or technical reporting: *"Samples were incubated at 37°C for 24 hours."*

### Directive
Prefer active voice when it improves clarity, conciseness, or when explicitly requested by a consuming workflow. Do **not** convert valid passive constructions mechanically merely to avoid passive voice.

---

## 7. Overcorrection Prevention & Lexical Precision

When refining prose, apply the principle of minimal perturbation:

### Core Guardrails
1. **Unchanged on Correct Input**: If the source text is already grammatically sound and the requested mode is Mode A (Correction), return it unchanged.
2. **No Stylistic Tampering in Correction Mode**: Do not alter phrasing, syntax, or tone when the user or calling workflow requested only grammatical correction.
3. **Purposeful Repetition vs. Forced Synonyms**: Avoid useless repetition, but preserve repetition when it reinforces technical accuracy, clarity, or deliberate rhetorical emphasis. Never force unnatural synonyms (e.g., swapping a precise domain term like *"latency"* for *"lag"* or *"delay"*).
4. **Technical Terminology Integrity**: Never substitute valid technical terms with generic words for the sake of vocabulary variety.
5. **No Unrequested Audit Logs**: Do not output grammatical audits, vocabulary tables, or rule commentary by default in routine deliverables. Deliver clean, final prose directly unless critique/audit output was explicitly requested (Mode D).

## Reference: references/sentence-structure.md

# Sentence Structure & Clause Mechanics

> **Reference Module for `english-writing`**  
> *Conceptual synthesis informed by English Grammar in Use (Raymond Murphy, 5th Ed., Units 92–97, 109–110, 113–120).*

---

## 1. Clauses vs. Sentences

### Independent Clause
* **CONCEPT**: A clause containing a subject and a finite verb that expresses a complete thought and can stand alone as a grammatical sentence.
* **STRUCTURE**: `[Subject] + [Verb] (+ Object / Complement)`
* **EXAMPLE**: *"The service authenticated the token."*

### Dependent (Subordinate) Clause
* **CONCEPT**: A clause containing a subject and verb that begins with a subordinating conjunction or relative pronoun. It cannot stand alone.
* **STRUCTURE**: `[Subordinating Conjunction] + [Subject] + [Verb]`
* **EXAMPLE**: *"...because the database connection timed out."*

---

## 2. Sentence Types & Clause Coordination

### 2.1 Simple Sentence
* **CONCEPT**: A single independent clause expressing one complete idea.
* **EXAMPLE**: *"The deployment completed successfully at midnight."*

### 2.2 Compound Sentence (Coordination)
* **CONCEPT**: Two or more independent clauses joined by a coordinating conjunction (*for, and, nor, but, or, yet, so*) or a semicolon.
* **STRUCTURE**: `[Independent Clause], + [Coordinating Conjunction] + [Independent Clause]`
* **COMMON ERROR**: Comma splice (joining two independent clauses with only a comma).
  * *Incorrect*: *"The cache invalidated, the query latency spiked immediately."*
  * *Correction*: *"The cache invalidated, and the query latency spiked immediately."* Or use a semicolon: *"The cache invalidated; the query latency spiked immediately."*

### 2.3 Complex Sentence (Subordination)
* **CONCEPT**: One independent clause combined with one or more dependent clauses introduced by subordinators (*although, because, since, while, after, before, unless, provided*).
* **PUNCTUATION RULE**: When the dependent clause precedes the independent clause, place a comma after it. When it follows, a comma is usually unnecessary.
  * *Leading Dependent*: *"Although the cluster experienced heavy traffic, response times remained stable."*
  * *Trailing Dependent*: *"Response times remained stable although the cluster experienced heavy traffic."*

---

## 3. Structural Faults to Eliminate

### 3.1 Sentence Fragments
* **CONCEPT**: An incomplete sentence masquerading as a complete one, missing either a subject, a finite verb, or standing as an unattached subordinate clause.
* **COMMON ERROR**: *"Which reduced processing time by 15%."*
* **CORRECTION**: Attach the fragment to the preceding independent clause:
  * *"The algorithm cached intermediate results, which reduced processing time by 15%."*

### 3.2 Run-on Sentences & Comma Splices
* **COMMON ERROR**: *"The team pushed the hotfix the build failed on CI."*
* **CORRECTION**: Split into two sentences or join with a coordinator:
  * *"The team pushed the hotfix, but the build failed on CI."*

---

## 4. Word Order: Verbs, Objects, and Adverbs

*(Informed by Murphy Units 109–110)*

### 4.1 Verb and Object Adjacency
* **RULE**: In English, the direct object normally follows immediately after the verb. Do not insert adverbs or prepositional phrases between a transitive verb and its direct object.
  * *Incorrect*: *"The engineer explained clearly the architectural pattern."*
  * *Correct*: *"The engineer explained the architectural pattern clearly."*
  * *Incorrect*: *"We discussed yesterday the migration timeline."*
  * *Correct*: *"We discussed the migration timeline yesterday."*

### 4.2 Adverb Placement with Auxiliaries
* **RULE**: Adverbs of frequency and certainty (*always, often, already, probably, never, also*) go **between** the auxiliary and the main verb, or after the simple verb *be*.
  * *Incorrect*: *"The server will restart probably tonight."*
  * *Correct*: *"The server will probably restart tonight."*
  * *Incorrect*: *"They have finished already the testing phase."*
  * *Correct*: *"They have already finished the testing phase."*

---

## 5. Parallel Structure

### CONCEPT
Items in a series, list, or compound predicate must share the identical grammatical form.

### PATTERNS
1. **Series of Gerunds**:
   * *Incorrect*: *"Her duties include writing unit tests, to deploy microservices, and maintenance of documentation."*
   * *Correct*: *"Her duties include writing unit tests, deploying microservices, and maintaining documentation."*
2. **Series of Infinitives**:
   * *Correct*: *"The objective is to refactor legacy modules, reduce technical debt, and improve test coverage."* (The marker *to* may apply to all items or be repeated before each).
3. **Series of Predicate Verbs**:
   * *Incorrect*: *"The script parses the raw logs, validated the payload, and sends alerts."*
   * *Correct*: *"The script parses the raw logs, validates the payload, and sends alerts."*

## Reference: references/verb-system.md

# Verb System & Auxiliary Mechanics

> **Reference Module for `english-writing`**  
> *Conceptual synthesis informed by English Grammar in Use (Raymond Murphy, 5th Ed., Units 1–16, 26–36, 42–46, 49–52).*

---

## 1. Main Verbs vs. Auxiliary Verbs

A verb phrase consists of a **main verb** expressing the core action or state, optionally preceded by one or more **auxiliary (helping) verbs** that indicate tense, aspect, voice, negation, or modality.

---

## 2. The Three Primary Auxiliaries: *DO*, *BE*, *HAVE*

### 2.1 Auxiliary *DO / DOES / DID*
*(Informed by Murphy Units 2, 5, 49, 51)*

* **CONCEPT**: Used to form questions, negative statements, and emphatic assertions in the Present Simple and Past Simple when no other auxiliary verb is present.
* **STRUCTURE**:
  * Negative: `[Subject] + do/does/did + not + [Base Verb]`
  * Question: `[Question Word] + do/does/did + [Subject] + [Base Verb]?`
* **COMMON ERRORS**:
  * *Missing auxiliary in questions*: *"Why the service crashed yesterday?"*  
    $\rightarrow$ **Correction**: *"Why did the service crash yesterday?"*
  * *Incorrect word order without auxiliary*: *"What means this status code?"*  
    $\rightarrow$ **Correction**: *"What does this status code mean?"*
  * *Double-inflected past tense*: *"The system didn't failed."*  
    $\rightarrow$ **Correction**: *"The system didn't fail."* (Auxiliary *did* carries the past tense; main verb remains base infinitive).
* **RULE ON SUBJECT QUESTIONS**:
  * If the question word (*who / what*) is the **subject** of the sentence, do **not** use *do/does/did*:
    * *"What caused the outage?"* (Correct: *what* is the subject).
    * *"What did the team discover?"* (Correct: *the team* is the subject; *what* is the object).

---

### 2.2 Auxiliary *BE (am, is, are, was, were, been, being)*
*(Informed by Murphy Units 1, 6, 42–44)*

* **Continuous Aspect**: `[be] + [verb-ing]`
  * Expresses an ongoing, incomplete activity at a reference point in time.
  * *Present*: *"The application is processing the queue."*
  * *Past*: *"The service was synchronizing data when the connection dropped."*
* **Passive Voice**: `[be] + [past participle]`
  * Focuses on the receiver or outcome of the action rather than the agent.
  * *Present*: *"Data is encrypted in transit."*
  * *Past*: *"The patch was deployed at midnight."*
* **COMMON ERROR**: Confusing active continuous with passive participle.
  * *Incorrect*: *"The report was generating by the system."*
  * *Correction (Active)*: *"The system was generating the report."*
  * *Correction (Passive)*: *"The report was being generated by the system."*

---

### 2.3 Auxiliary *HAVE (have, has, had)*
*(Informed by Murphy Units 7–16)*

* **Present Perfect**: `have/has + [past participle]`
  * Connects a past action to the present moment, indicating recent occurrence, ongoing relevance, or life experience up to now.
  * *Correct*: *"We have resolved the incident."* (The incident is resolved now).
  * *Correct*: *"The platform has operated without downtime since April."*
  * *Contrast with Past Simple*: Use simple past when specifying a finished time period (*yesterday*, *in 2023*, *last week*):
    * *Incorrect*: *"We have completed the migration last week."*
    * *Correct*: *"We completed the migration last week."*
* **Past Perfect**: `had + [past participle]`
  * Indicates an action completed *before* another past event.
  * *Correct*: *"By the time the alert fired, the service had already restarted."*

---

## 3. Modal Auxiliary Verbs

*(Informed by Murphy Units 26–36)*

Modal verbs (*can, could, may, might, must, should, would*) modify the mood, likelihood, necessity, or capability of the main verb:

| Modal | Communicative Role | Professional Example |
| :--- | :--- | :--- |
| **can / be able to** | Current capability or possibility | *"The parser can process 5,000 records per second."* |
| **could** | Past capability or tentative suggestion | *"We could decouple the authentication layer."* |
| **may / might** | Possibility (unconfirmed fact) | *"The latency spike might stem from disk I/O contention."* |
| **must / have to** | Deduction or mandatory requirement | *"The payload must conform to the JSON schema."* |
| **should / had better** | Recommendation or expected outcome | *"The pipeline should finish within five minutes."* |
| **would** | Hypothetical consequence | *"Refactoring would reduce maintenance overhead."* |

* **RULE**: Modals are followed directly by the bare infinitive (without *to*):
  * *Incorrect*: *"The team must to update the certificate."*
  * *Correct*: *"The team must update the certificate."*

---

## 4. Tense Consistency Across Clauses

* Maintain a logical temporal timeline across related clauses in compound and complex sentences.
* **COMMON ERROR (Tense Drift)**:
  * *Incorrect*: *"Last quarter we migrated the database to PostgreSQL and it improves performance, but we are monitoring index health now."*
  * *Diagnostic*: The first clause (*migrated*) and second clause (*improves*) describe the completed past event; the third clause describes the current state.
  * *Correct*: *"Last quarter we migrated the database to PostgreSQL and it improved performance, but we are monitoring index health now."*

---

## 5. Active Voice vs. Nuanced Passive Voice

*(Informed by Murphy Units 42–44)*

* **Passive voice is NOT a grammatical error.**
* Use **Active Voice** when the agent (who performed the action) is known, important, and leads to direct, vigorous prose:
  * *"The security team identified three critical vulnerabilities."*
* Use **Passive Voice** when:
  1. The actor is unknown or irrelevant:
     * *"Over 10,000 transactions were processed during the blackout."*
  2. The subject being acted upon is the proper topic of discussion:
     * *"The legacy monolith was successfully decommissioned."*
  3. Stating objective security or system policies:
     * *"All API tokens are hashed before storage."*
* **Directive**: Prefer active voice for clarity and brevity, but do not dogmatically convert valid, purposeful passive constructions.

---

# ============================================================
# LOCAL CONFIGURATION OVERRIDES (overrides.md)
# ============================================================

# English Writing — Overrides & Configuration

This file provides project-level and user-specific configuration overrides for the `english-writing` skill. Modify these settings to tune default operating modes, tone guidelines, and vocabulary rules.

---

## 1. Operating Mode Override

* **Default**: `Mode B` (Clarity Improvement)
* **Options**:
  * `Mode A` (Grammar Correction only - minimal changes)
  * `Mode B` (Clarity Improvement - moderate targeted edits)
  * `Mode C` (Professional Rewrite - controlled restructuring)
  * `Mode D` (Review & Critique - diagnostic output)
  * `Mode E` (Composition & Content Generation - original composition)

```yaml
default_mode: Mode B
```

---

## 2. Style & Tone Preferences

```yaml
style_preferences:
  dialect: US_English        # Options: US_English, UK_English
  oxford_comma: true         # Enforce Oxford comma
  active_voice_bias: true    # Prefer active voice over passive voice
  formality_level: high      # Options: casual, standard, high
```

---

## 3. Domain Terminology & Protected Terms

List terms that must never be modified, rewritten, or simplified:

* Specific product names, brand names, and trademarked terms
* Code-level symbols, API methods, and variable names
* Technical acronyms (e.g., ADR, BLUF, JTBD, RICE, SLA)
