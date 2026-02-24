# Project Context: Corporate World Simulation for Investigative Inference Benchmarking

---

## The Problem

In corporate investigations — fraud detection, compliance reviews, insider trading probes, whistleblower attribution — an investigator faces a mass of organizational evidence: emails, meeting records, documents, system logs, org charts, process records. From this evidence they must reconstruct what happened, who was involved, what they knew, and when.

This reasoning is hard not because any single step is complex, but because:

- Evidence is scattered across many sources and formats
- People are referred to indirectly (code names, roles, euphemisms, pronouns)
- Organizational structure must often be inferred rather than given
- Multiple concurrent activities create overlapping signals
- Confidence varies — being CC'd on an email is weaker evidence than authoring a report
- Patterns across many events carry information that no single event does

We want to build a **benchmark** that tests a system's ability to perform this kind of reasoning. To do that, we need to generate realistic corporate worlds with known ground truth, so we can measure what a system gets right and what it misses.

---

## The Objective

Build a **generator** that produces:

1. A synthetic corporate world (organization, people, departments, hierarchy, processes, concurrent activities)
2. A realistic evidence stream (emails, meetings, documents, system logs) that emerges naturally from the simulated world
3. Embedded ambiguity (aliases, indirect references, implicit relationships) that a reasoning system must resolve
4. Complete ground truth (who is in what department, who reports to whom, what each alias refers to, who knew what when)

And an **inference engine** that:

1. Takes the observable evidence (not the full ground truth)
2. Applies rules to derive structural facts, resolve aliases, and attribute knowledge
3. Produces conclusions with calibrated confidence levels
4. Can be evaluated against ground truth for precision and recall

The generator and inference engine must be **consistent** — they share a single schema so they can't disagree about what evidence means or what rules apply.

---

## What Gets Inferred (The Target Facts)

The benchmark tests inference across several tiers, from basic structural facts to higher-level conclusions. These tiers build on each other — you need the lower tiers to do the higher ones.

### Tier 1: Identity and Attributes
What department is someone in? What's their seniority level? What's their functional title? These are rarely stated outright in every email — they're established through patterns like department meeting attendance, distribution list membership, communication clusters, vocabulary usage, and occasional explicit mentions (signatures, title references).

### Tier 2: Relationships and Hierarchy
Who reports to whom? Who has authority over whom? Who works closely together? Evidence comes from patterns: regular update emails flowing upward, delegation language flowing downward, approval request/response pairs, CC-your-boss habits, meeting organizer/attendee asymmetry.

### Tier 3: Group and Committee Membership
What standing groups exist, and who's in them? Evidence: stable cross-departmental sets of people co-attending regular meetings, shared distribution lists, recurring thematic email threads.

### Tier 4: Activity Existence and Team Composition
What initiatives, projects, or processes are underway? Who's on each team? Evidence: communication clusters around shared code names or vocabulary, external party engagement, confidentiality patterns, budget references.

### Tier 5: Roles Within Activities
Who leads, who approves, who executes, who liaises with external parties? Evidence: who organizes meetings, who sends status updates, who receives approval requests, who communicates with outside counsel or auditors.

### Tier 6: Process Stage and Temporal State
What stage is each activity in? When did transitions happen? Evidence: artifact types matching stage templates (e.g., a "due diligence report" means DD stage), vocabulary shifts over time, new actors joining as stages change.

### Tier 7: Alias Resolution
What does "Project Polaris" refer to? What about "the sensitive matter" or "Casey's initiative"? Resolution comes from matching features in the alias context (actors, vocabulary, timing, organizational routing) against the activity profiles established in earlier tiers.

### Tier 8: Knowledge Attribution
Who knew what, when, and how confidently? This is the final layer — once you know the structure, relationships, activities, and aliases, you can trace information flow through communication chains and attribute knowledge with appropriate confidence.

---

## Technical Approach

### Single Schema, Two Directions

The core architectural principle: **everything is defined once in a shared schema, and both the generator and the inference engine derive their behavior from it.**

The schema defines:

- **Types** — Person, Department, Activity, Stage, Email, Meeting, Document, Topic, etc.
- **Relations** — `member_of`, `reports_to`, `attended`, `sent_email`, `authored`, `email_mentions`, etc. Each relation has typed arguments, a flag indicating whether it's directly observable in evidence, and an associated modal strength.
- **Behavioral generation rules** — how structural facts produce events. For example: `member_of(person, dept)` causes the person to email same-department colleagues with probability 0.50. `reports_to(person, manager)` causes weekly update emails from person to manager. `holds_role(person, lead, activity)` causes the person to organize activity meetings and send status updates.
- **Inference rules** — how evidence supports deriving facts. Two kinds:
  - *Tuple rules* fire on individual evidence items (e.g., `authored(person, doc) ∧ doc_mentions(doc, topic) → knows(person, topic, must)`)
  - *Pattern rules* fire on aggregates (e.g., `count(update_emails(A→B)) ≥ 4 → reports_to(A, B, likely)`)
- **Activity type templates** — each activity type (Acquisition, Compliance Audit, System Migration, etc.) defines its stages, required roles per stage, vocabulary, artifact types, typical external parties, and confidentiality level.
- **Alias templates** — patterns for indirect references (code names, descriptive aliases, role-based references, euphemisms, pronominal references) with conditions on when each type applies.
- **Modality system** — four confidence levels (must_know, likely_know, may_know, possible_know) with degrade (one hop of indirection drops one level), promote (independent corroboration raises one level), and combine functions.

The generator reads the schema to know what events to produce and what probabilities to use. The inference engine reads the same schema to know what rules to apply. They can't disagree because they share a single source of truth.

### Generation Pipeline

The generator follows a simple pipeline:

**Step 1: Sample an organization.** Create departments, assign people to roles and levels, establish reporting lines, create cross-functional committees, assign external parties. This is procedural — fill a template with random names and assignments subject to structural constraints.

**Step 2: Sample activities.** Pick 4-7 activity types from the template library, assign start dates, compute stage timelines, assign actors by matching role requirements to the org chart, optionally assign code names for confidential activities.

**Step 3: Simulate events forward.** For each activity, step through stages chronologically. At each stage, generate meetings, email threads, and documents according to behavioral rules — who communicates with whom, how often, using what vocabulary, in what patterns. Also generate ambient events not tied to any specific activity (routine department meetings, casual inter-personal emails, administrative communications). Events are timestamped and accumulate into a chronological evidence stream.

**Step 4: Apply aliases.** Walk through the evidence and randomly replace some direct activity references with indirect ones (code names, descriptive phrases, euphemisms, pronouns). The probability and type distribution of aliases is configurable. The surrounding context (actors, vocabulary, timing) remains unchanged — these natural features are what make the aliases resolvable.

**Step 5: Compute ground truth.** Run the inference engine over *all* facts (including hidden ones) to get the "god's eye" view. Run it again over only observable facts to get the "investigator's view." The gap between these is what makes the benchmark interesting.

### How Patterns Work

A critical feature of the system: many structural facts aren't established by single evidence items but by patterns across many items. The generator doesn't create patterns directly — it creates individual events according to behavioral probability rules, and patterns emerge from accumulation over simulated time.

For example, the behavioral rule says people in the same department communicate more frequently with each other. Over 20 simulated weeks, this produces a visible cluster in the communication graph. The inference engine has a corresponding pattern rule that detects high-frequency communication clusters and infers department co-membership.

The round-trip works like this:

```
Structural fact: member_of(Alice, Procurement)
  ↓ behavioral rule: intra-department communication probability = 0.50
  ↓ generates over time: Alice emails Procurement colleagues frequently
  ↓ observable pattern: communication frequency cluster
  ↓ inference pattern rule: frequent communication with dept members → member_of
  ↓ derived fact: member_of(Alice, Procurement, strength=may)
  ↓ combined with other signals (distribution list, meeting attendance, vocabulary)
  ↓ promoted: member_of(Alice, Procurement, strength=likely or must)
```

The schema documents these round-trips as `structural_inference_pairs` so consistency can be validated.

### Modal Confidence

Different evidence types produce different levels of confidence. The modality system is a thin layer on the existing rule framework:

- Each base relation has a default modal strength (authored = must, direct_recipient = likely, cc = may, department_proximity = possible)
- Each inference rule specifies its output strength — either fixed, degraded from input (one hop drops one level), or combined from multiple inputs (independent corroboration raises one level)
- The inference engine keeps the strongest version of each derived fact
- Two independent paths to the same conclusion promote confidence: may + may (independent) → likely

This means the system's output isn't binary — it's a graded assessment: "Alice must_know about the vendor fraud (she authored the report). Bob likely_know (direct email recipient). Carol may_know (CC'd). Dave possible_know (in the same department)."

### Forward Chaining: Why and What It Means

The inference engine uses **forward chaining** — start from observed evidence, apply rules to derive new facts, repeat until no new facts can be derived (fixed point).

This is the right model because:

- It's tractable — polynomial in evidence size, no exponential branching
- It's monotonic — facts accumulate, never retract
- It handles ambiguity as constraint narrowing — "someone in Procurement" narrows through intersection with other constraints, without branching into separate worlds per candidate
- It naturally produces provenance — each derived fact records what evidence and rules produced it

The boundary of forward chaining defines what this benchmark tests and what it doesn't. We stay in the tractable zone by avoiding:

- Mutual exclusion ("exactly one person did it")
- Counterfactual reasoning ("if they knew, they would have acted")
- Minimum explanation ("fewest people who could explain the evidence")
- Joint hypothesis evaluation ("did these two people conspire?")

These require search over alternative worlds and are deliberately excluded. The benchmark tests how well a system can accumulate evidence, recognize patterns, resolve ambiguity through convergence, and produce calibrated confidence — all within the forward-chaining paradigm.

### Alias Resolution

Aliases are the most visible inference challenge in the benchmark. An alias like "Project Polaris" or "the sensitive matter" must be linked to its referent activity through forward-chaining over contextual features:

- **Actor matching** — who's in the email? Do they match a specific activity's team?
- **Vocabulary matching** — does the surrounding text use domain-specific terms that map to a particular activity type?
- **Temporal matching** — when does the alias appear? What activities are active at that time?
- **Organizational routing** — which departments are the sender/recipients in? Does that match an activity's organizational home?
- **External party matching** — is an external party (law firm, auditor, consultant) mentioned or CC'd that's uniquely engaged for one activity?
- **Process stage matching** — does the language suggest a specific process stage, and is only one activity at that stage?

Difficulty emerges naturally from the random overlap between concurrent activities. When two activities share actors, vocabulary, and timing, aliases between them are harder to resolve. When activities are distinctive on every dimension, aliases are trivial. The generator doesn't engineer difficulty — it falls out of the sampled world, and harder or easier worlds can be selected after generation.

---

## What Needs to Be Built

### 1. The Schema Definition (YAML)
The shared schema file defining types, relations (with modal strengths and observability flags), behavioral generation rules, tuple inference rules, pattern inference rules, activity type templates (stages, roles, vocabulary, artifacts), alias templates, and the modality system. This is the single source of truth.

### 2. The World Generator
Reads the schema. Samples an organization (departments, people, roles, hierarchy, committees, external parties). Samples an activity portfolio from templates. Simulates events forward by stepping through activity stages and generating emails/meetings/documents according to behavioral probability rules. Applies alias substitution. Computes ground truth.

### 3. The Inference Engine
Reads the schema. Loads tuple rules and pattern rules. Implements forward chaining with modal propagation — tuple-level rules fire on individual facts, pattern rules fire on aggregates, both iterate to fixed point. Handles modal strength: keeps strongest version of each fact, applies degrade/promote/combine functions.

### 4. The Evaluation Harness
Compares inference engine output against ground truth. Measures per-tier accuracy (structural facts, relationships, activity identification, alias resolution, knowledge attribution). Measures modal calibration (are "must" conclusions actually correct more often than "may" conclusions?). Reports on what the system gets right, what it misses, and where it's overconfident or underconfident.

---

## Key Design Principles

**Simplicity over engineering.** The generator uses random sampling and template-based event generation. Difficulty isn't engineered per-alias — it emerges from natural overlap between activities. Generate many worlds, filter for the properties you want.

**One schema, two directions.** The generator and inference engine read the same schema. Adding a new relation, rule, or activity type is a single edit that both sides pick up automatically.

**Patterns emerge from structure.** The generator doesn't create communication patterns explicitly. It creates individual events according to structural probability rules. Patterns emerge from accumulation. The inference engine detects these patterns through aggregate rules.

**Modality is a thin layer.** Four confidence levels, two functions (degrade, promote), one principle (keep the strongest version). Modal strength is just one extra field per relation and one extra computation per rule application.

**Forward chaining only.** No backtracking, no search, no alternative world comparison. Ambiguity is represented as constraint sets that narrow through intersection. This keeps everything tractable and the benchmark well-defined.

---

## Reference Documents

The following documents contain detailed technical exploration of the concepts above. They were developed iteratively and contain extensive examples, worked scenarios, and design rationale:

- **Forward Chaining Tutorial** — the theoretical foundation: what's tractable via forward chaining, what requires search, the fundamental boundary (symmetric vs. asymmetric consequences of ambiguity), 10 levels of evidence complexity, 5 complete investigation scenarios
- **Process Inference Tutorial** — process/workflow modeling: sequential processes, branching, unobserved stage inference, concurrent process disambiguation, hidden process discovery
- **Alias Resolution Design** — the feature vocabulary for alias inference (12 dimensions), 8 difficulty levels, the overlap matrix concept, how to generate resolution paths
- **Simple Simulation Architecture** — the stripped-down generation approach: template + random sampling + alias substitution, no backward planning
- **Schema-Driven Generation** — the single-schema approach: relation definitions that drive both generation and inference, ensuring consistency automatically
- **Modal Schema** — incorporating confidence levels: evidence strength taxonomy, degrade/promote functions, worked example tracing modality through a scenario
- **Patterns and Structural Inference** — pattern-based reasoning for structural facts: behavioral generation rules, aggregate inference rules, the six tiers of structural inference, how patterns connect generation to inference
