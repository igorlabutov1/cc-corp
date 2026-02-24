# One Schema, Two Directions

## How to Define Things Once and Get Both a Generator and Inference Rules Automatically

---

## The Problem

You have two systems that need to agree:

1. **The generator** — produces a world (org chart, processes, events, evidence)
2. **The inference engine** — takes evidence and derives conclusions using rules

If you write the generator by hand and the inference rules by hand, they'll disagree. The generator might emit evidence that no rule can process. Rules might expect evidence the generator never produces. Aliases might rely on features that rules don't know how to exploit. The whole benchmark becomes inconsistent.

The fix: **define everything once in a shared schema, and derive both the generator and the rules from that schema.**

---

## The Core Insight: Rules and Generation Are Inverses

A forward inference rule says:

```
IF read(Person, Doc) AND doc_mentions(Doc, Topic)
THEN may_know(Person, Topic)
```

The generator's job, when simulating a "reading" event, is to produce exactly the facts that this rule consumes:

```
emit: read(Person, Doc)
emit: doc_mentions(Doc, Topic)
```

So the rule **defines what the generator must emit.** And the generator's templates **define what rules can fire on.**

If both are derived from the same definition, they're automatically consistent.

---

## The Schema: Relation Definitions

The single source of truth is a set of **relation definitions**. Each definition describes:

- What the relation means
- What arguments it takes (with types)
- How it gets generated (for the simulator)
- How it gets used in inference (for the rule engine)
- What it derives (consequences)

Here's what a relation definition looks like:

```yaml
relation: read
  args:
    - person: Person
    - document: Document  
    - time: TimePoint
  generated_by:
    trigger: stage_event
    condition: person is assigned to stage that produces document
  observable: true  # appears in evidence
  display_template: "{person.name} read {document.title} on {time}"

relation: doc_mentions
  args:
    - document: Document
    - topic: Topic
  generated_by:
    trigger: document_creation
    condition: document's stage has topic in its topic_set
  observable: true
  display_template: "{document.title} mentions {topic.name}"

relation: may_know
  args:
    - person: Person
    - topic: Topic
    - time: TimePoint
    - source: Evidence  # provenance
  generated_by: DERIVED  # not directly generated — inferred
  inference_rule:
    name: reading_knowledge
    if:
      - read(person, doc, time)
      - doc_mentions(doc, topic)
    then:
      - may_know(person, topic, time, source=doc)
  observable: false  # derived, not directly in evidence
```

**From this single definition:**

- The generator knows: when someone reads a document, emit `read(person, doc, time)`.
- The generator knows: when creating a document, emit `doc_mentions(doc, topic)` based on the stage's topic set.
- The inference engine knows: if it sees `read` and `doc_mentions`, derive `may_know`.
- Both use the same argument types, the same relation names, the same semantics.

---

## The Type System

Relations reference types. Types are also defined once:

```yaml
type: Person
  attributes:
    - name: String
    - department: Department
    - level: HierarchyLevel
    - roles: List[Role]
    - committees: List[Committee]
  
type: Department
  values: [Finance, Legal, Procurement, Operations, IT, Compliance]

type: HierarchyLevel
  values: [Board, CSuite, VP, Director, Staff]
  ordering: Board > CSuite > VP > Director > Staff

type: Activity
  attributes:
    - type: ActivityType
    - stages: List[Stage]
    - assigned_actors: List[Person]
    - external_parties: List[ExternalParty]
    - vocabulary: List[String]
    - code_name: Optional[String]
    - confidential: Boolean
    - timeline: TimeRange

type: Stage
  attributes:
    - name: String
    - activity: Activity
    - time_range: TimeRange
    - required_roles: List[Role]
    - participants: List[Person]
    - produces: List[ArtifactType]
    - topics: List[Topic]
    - predecessor: Optional[Stage]

type: Evidence
  subtypes: [Email, Meeting, Document, SystemLog]
  attributes:
    - id: ID
    - time: TimePoint
    - actors: List[Person]
    - references_activity: Optional[Activity]
    - content_topics: List[Topic]
    - alias_surface_form: Optional[String]  # if reference was aliased
```

The generator uses these types to create instances. The inference engine uses them to type-check rule arguments. Same types, same constraints.

---

## The Relation Library

Here's a practical set of relation definitions that covers the main inference patterns. Each one is the **single source** for both generation and inference.

### Base Relations (Generated Directly)

These are the facts the generator emits. They appear in the evidence.

```yaml
# Organizational facts (static, given)
relation: member_of
  args: [person: Person, group: Group, time_range: TimeRange]
  generated_by: org_chart_sampling
  observable: true  # the system being benchmarked has access to org chart

relation: reports_to
  args: [person: Person, manager: Person, time_range: TimeRange]
  generated_by: org_chart_sampling
  observable: true

relation: holds_role
  args: [person: Person, role: Role, activity: Activity]
  generated_by: activity_actor_assignment
  observable: false  # role assignments may not be visible to the benchmark system

relation: external_engaged
  args: [external: ExternalParty, activity: Activity, time_range: TimeRange]
  generated_by: activity_instantiation
  observable: partially  # engagement letters may or may not be visible

# Event facts (from forward simulation)
relation: attended
  args: [person: Person, meeting: Meeting, time: TimePoint]
  generated_by: meeting_simulation
  observable: true  # meeting invites are evidence

relation: sent_email
  args: [sender: Person, recipients: List[Person], email: Email, time: TimePoint]
  generated_by: email_simulation
  observable: true

relation: cc_on_email
  args: [person: Person, email: Email]
  generated_by: email_simulation
  observable: true

relation: authored
  args: [person: Person, document: Document, time: TimePoint]
  generated_by: document_simulation
  observable: true

relation: distributed_to
  args: [document: Document, person_or_group: PersonOrGroup]
  generated_by: document_simulation
  observable: true

relation: meeting_topic
  args: [meeting: Meeting, topic: Topic]
  generated_by: meeting_simulation  # drawn from stage's topic set
  observable: partially  # agenda may show topic, or may be vague

relation: email_mentions
  args: [email: Email, topic: Topic]
  generated_by: email_body_generation  # drawn from activity vocabulary
  observable: true  # it's in the email text

relation: doc_mentions
  args: [document: Document, topic: Topic]
  generated_by: document_content_generation
  observable: true

relation: stage_active
  args: [activity: Activity, stage: Stage, time_range: TimeRange]
  generated_by: activity_simulation  # computed from stage scheduling
  observable: false  # process state isn't directly visible

relation: stage_completed
  args: [activity: Activity, stage: Stage, time: TimePoint]
  generated_by: activity_simulation
  observable: false  # unless there's an artifact proving completion

# Alias facts (from alias substitution step)
relation: alias_used
  args: [evidence: Evidence, surface_form: String, true_referent: Activity]
  generated_by: alias_substitution
  observable: false  # this IS what the benchmark must infer
```

### Derived Relations (Inference Rules)

These are computed by the inference engine from base relations. The definitions serve as both the generator's ground truth computation and the inference engine's rule set.

```yaml
# Knowledge propagation
relation: may_know
  args: [person: Person, topic: Topic, time: TimePoint, via: Evidence]
  inference_rules:
  
    - name: knowledge_from_reading
      if:
        - distributed_to(doc, person)
        - doc_mentions(doc, topic)
        - authored(_, doc, time)
      then: may_know(person, topic, time, via=doc)
    
    - name: knowledge_from_meeting
      if:
        - attended(person, meeting, time)
        - meeting_topic(meeting, topic)
      then: may_know(person, topic, time, via=meeting)
    
    - name: knowledge_from_email_recipient
      if:
        - sent_email(_, recipients, email, time)
        - person in recipients
        - email_mentions(email, topic)
      then: may_know(person, topic, time, via=email)
    
    - name: knowledge_from_email_cc
      if:
        - cc_on_email(person, email)
        - email_mentions(email, topic)
        - sent_email(_, _, email, time)
      then: possible_know(person, topic, time, via=email)
      # CC is weaker — possible, not may
    
    - name: knowledge_from_authoring
      if:
        - authored(person, doc, time)
        - doc_mentions(doc, topic)
      then: must_know(person, topic, time, via=doc)
      # If you wrote it, you definitely know it

# Topic implication (alias chains)
relation: topic_implies
  args: [topic_a: Topic, topic_b: Topic]
  generated_by: activity_type_template  # each activity defines its topic graph
  observable: true  # these are organizational knowledge / common sense
  
  inference_rule:
    name: transitive_knowledge_via_implication
    if:
      - may_know(person, topic_a, time, via)
      - topic_implies(topic_a, topic_b)
    then: may_know(person, topic_b, time, via)

# Stage inference from evidence
relation: stage_inferred
  args: [activity: Activity, stage: Stage, time: TimePoint, evidence: Evidence]
  inference_rules:
  
    - name: stage_from_artifact
      if:
        - authored(person, doc, time)
        - holds_role(person, role, activity)
        - stage_produces(stage, doc.type)  # from stage template
        - stage in activity.stages
      then: stage_inferred(activity, stage, time, doc)
    
    - name: stage_from_actor_set
      if:
        - attended(persons, meeting, time)
        - persons matches stage.required_roles for some stage in activity
      then: stage_inferred(activity, stage, time, meeting)
    
    - name: predecessor_inference
      if:
        - stage_inferred(activity, stage, time, _)
        - stage.predecessor = prev_stage
      then: must_have_completed(activity, prev_stage, before=time)

# Group-level knowledge
relation: exists_knower
  args: [group: Group, topic: Topic, time: TimePoint]
  inference_rule:
    name: group_knowledge
    if:
      - may_know(person, topic, time, _)
      - member_of(person, group, time_range)
      - time in time_range
    then: exists_knower(group, topic, time)

# Alias resolution support
relation: evidence_consistent_with
  args: [evidence: Evidence, activity: Activity, confidence: Confidence]
  inference_rules:
  
    - name: actor_match
      if:
        - evidence.actors overlaps activity.assigned_actors
      then: evidence_consistent_with(evidence, activity, 
            confidence=|overlap| / |evidence.actors|)
    
    - name: temporal_match
      if:
        - evidence.time in activity.timeline
      then: evidence_consistent_with(evidence, activity, confidence=weak)
    
    - name: vocabulary_match
      if:
        - evidence.content_topics overlaps activity.vocabulary
      then: evidence_consistent_with(evidence, activity,
            confidence=|overlap| / |evidence.content_topics|)
    
    - name: external_party_match
      if:
        - evidence.actors contains external
        - external_engaged(external, activity, _)
      then: evidence_consistent_with(evidence, activity, confidence=strong)
```

---

## How This Becomes Automatic

### The Generator Reads the Schema

The generator doesn't have hand-written simulation logic per relation. It reads the relation definitions and follows the `generated_by` fields:

```python
def simulate_meeting(stage, activity, org):
    # From the schema, we know a meeting generates:
    #   attended(person, meeting, time)
    #   meeting_topic(meeting, topic)
    
    time = random_in(stage.time_range)
    participants = select_participants(stage.required_roles, org)
    topics = sample(stage.topics, k=random(1,3))
    
    meeting = Meeting(time=time, attendees=participants, topics=topics)
    
    facts = []
    for p in participants:
        facts.append(Fact('attended', person=p, meeting=meeting, time=time))
    for t in topics:
        facts.append(Fact('meeting_topic', meeting=meeting, topic=t))
    
    return meeting, facts
```

The generator looks at the schema to know what facts to emit. If you add a new relation to the schema (say `meeting_location`), the generator sees it needs to produce that, and you add one line to the meeting simulation. The inference engine automatically gets any rules that use `meeting_location`.

### The Inference Engine Reads the Schema

The inference engine's rules are the `inference_rule` blocks in the schema. It doesn't have hand-written rules — it reads them:

```python
def load_rules(schema):
    rules = []
    for relation in schema.relations:
        if relation.inference_rules:
            for rule_def in relation.inference_rules:
                rule = ForwardRule(
                    name=rule_def.name,
                    conditions=[parse_condition(c) for c in rule_def.if_],
                    conclusions=[parse_conclusion(c) for c in rule_def.then_]
                )
                rules.append(rule)
    return rules

def forward_chain(facts, rules):
    changed = True
    while changed:
        changed = False
        for rule in rules:
            new_facts = rule.apply(facts)
            for f in new_facts:
                if f not in facts:
                    facts.add(f)
                    changed = True
    return facts
```

### Ground Truth Is Just Forward Chaining With Full Information

The generator computes ground truth by running the same inference engine over the **complete** fact set (including facts marked `observable: false`). The benchmark system runs the same engine over only the observable facts. The difference is what makes the benchmark challenging.

```python
def compute_ground_truth(all_facts, rules):
    # All facts, including hidden ones
    return forward_chain(all_facts, rules)

def benchmark_system_view(all_facts, rules):
    # Only observable facts
    observable = {f for f in all_facts if schema.is_observable(f.relation)}
    return forward_chain(observable, rules)
```

Ground truth includes `may_know(Alice, Bribery, March, via=doc)` because the generator knows Alice read the document. The benchmark system might not have that direct fact — it has to infer it from emails and meeting records.

---

## The Topic Graph: Where Aliases Get Their Structure

Aliases work through topic implication. This is defined once in the schema's topic graph, shared between generator and inference engine.

```yaml
# Topic graph for an acquisition
activity_type: Acquisition
  topic_graph:
    NorthStarAcquisition:
      implies: [MergerActivity, StrategicTransaction, TargetCompanyDD]
    MergerActivity:
      implies: [RegulatoryFiling, ShareholderApproval, IntegrationPlanning]
    TargetCompanyDD:
      implies: [FinancialReview, LegalReview, OperationalAssessment]
    FinancialReview:
      implies: [RevenueRecognition, AssetValuation]
    
  vocabulary_to_topic_mapping:
    "target": TargetCompanyDD
    "synergies": IntegrationPlanning
    "regulatory": RegulatoryFiling
    "due diligence": TargetCompanyDD
    "deal": MergerActivity
    "integration": IntegrationPlanning
    "closing": MergerActivity
    "antitrust": RegulatoryFiling

# Topic graph for compliance audit  
activity_type: ComplianceAudit
  topic_graph:
    AnnualAudit:
      implies: [AuditPlanning, AuditFieldwork, AuditReporting]
    AuditFieldwork:
      implies: [ControlTesting, SampleSelection, FindingsIdentification]
    
  vocabulary_to_topic_mapping:
    "findings": FindingsIdentification
    "controls": ControlTesting
    "testing": ControlTesting
    "deficiency": FindingsIdentification
    "remediation": AuditReporting
```

**The generator uses this** to decide what vocabulary goes into emails and documents about each activity. When generating an email for the acquisition's DD stage, it pulls terms from the DD-related topics.

**The inference engine uses this** to resolve vocabulary-based evidence. When it sees "target assessment" in an email, it maps "target" → `TargetCompanyDD` → `NorthStarAcquisition` → acquisition activity. That's a forward-chaining inference through the topic graph.

**Aliases interact with this naturally.** When an email says "Project Polaris — the target assessment is ready," the system sees:
- "Project Polaris" — unresolved alias.
- "target assessment" → vocabulary maps to `TargetCompanyDD` → only the acquisition has this topic.
- Therefore "Project Polaris" is about the acquisition.

The vocabulary-to-topic mapping is defined once. Both sides use it.

---

## How Alias Substitution Works With the Schema

The alias substitution step (Step 4 from the simple generator) also reads the schema:

```yaml
alias_templates:
  code_name:
    pattern: "{activity.code_name}"
    applicable_when: activity.code_name is not null
    replaces: activity direct reference in subject/body
    
  descriptive:
    patterns:
      - "the {activity_type_noun}"     # "the acquisition", "the audit"
      - "the {stage_noun}"             # "the review", "the assessment"
      - "the initiative"
      - "the project"
      - "the matter"
    replaces: activity direct reference
    
  role_based:
    patterns:
      - "{actor.name}'s {role_noun}"   # "Avery's project"
      - "what {actor.name} is working on"
    requires: actor is uniquely or primarily associated with activity
    replaces: activity direct reference
    
  metonymic:
    patterns:
      - "the {external_party.name} engagement"
      - "the {geographic_marker} project"
      - "the ${financial_marker} deal"
    requires: the referenced attribute exists for the activity
    replaces: activity direct reference
    
  euphemistic:
    patterns:
      - "the sensitive matter"
      - "the situation"
      - "you know what"
      - "the topic we discussed"
    applicable_when: activity.confidential == true
    replaces: activity direct reference
    
  pronominal:
    patterns:
      - "this"
      - "it"
      - "the matter"
    applicable_when: previous message in thread references same activity
    replaces: activity direct reference
```

The substitution step picks a template, fills it from the activity's attributes, and replaces the direct reference. The inference engine knows about these patterns because the same schema defines both what gets generated and what patterns carry signal.

---

## The Consistency Guarantee

Here's why this approach ensures consistency:

```
Schema defines relation R:
  R has arguments (a, b, c) of types (T1, T2, T3)
  R is generated when condition C holds
  R participates in inference rule X

Generator:
  When condition C holds during simulation,
  emit R(a, b, c) with correctly-typed arguments.

Inference engine:
  Rule X fires when R(a, b, c) is in the fact set.
  Types are checked against (T1, T2, T3).

Because both read the same definition of R:
  - The generator always emits facts the engine can consume.
  - The engine never expects facts the generator can't produce.
  - Argument types always match.
  - Relation semantics are shared.
```

If you change a relation (add an argument, change a type, modify a rule), both sides see the change because they both read the same schema file.

---

## Practical Schema File Format

You could use YAML, JSON, or even a simple DSL. Here's a minimal practical format:

```yaml
# schema.yaml

types:
  Person:
    attributes: {name: String, department: Department, level: Level}
  Department:
    enum: [Finance, Legal, Procurement, Operations, IT, Compliance]
  # ... etc

relations:
  - name: attended
    args: {person: Person, meeting: Meeting, time: TimePoint}
    generated_by: meeting_simulation
    observable: true
    
  - name: may_know
    args: {person: Person, topic: Topic, time: TimePoint, via: Evidence}
    derived: true
    observable: false

rules:
  - name: knowledge_from_meeting
    when:
      - attended(?person, ?meeting, ?time)
      - meeting_topic(?meeting, ?topic)
    then:
      - may_know(?person, ?topic, ?time, ?meeting)
  
  - name: knowledge_from_email
    when:
      - sent_email(?sender, ?recipients, ?email, ?time)
      - ?person in ?recipients
      - email_mentions(?email, ?topic)
    then:
      - may_know(?person, ?topic, ?time, ?email)
  
  - name: knowledge_from_document
    when:
      - distributed_to(?doc, ?person)
      - doc_mentions(?doc, ?topic)
      - authored(?anyone, ?doc, ?time)
    then:
      - may_know(?person, ?topic, ?time, ?doc)
  
  - name: topic_implication
    when:
      - may_know(?person, ?topic_a, ?time, ?via)
      - topic_implies(?topic_a, ?topic_b)
    then:
      - may_know(?person, ?topic_b, ?time, ?via)
  
  - name: predecessor_stage_inference
    when:
      - stage_inferred(?activity, ?stage, ?time, ?evidence)
      - predecessor(?activity_type, ?prev_stage, ?stage)
    then:
      - must_have_completed(?activity, ?prev_stage, before=?time)

activity_types:
  - name: Acquisition
    stages:
      - {name: Screening, roles: [CEO, CorpDev], topics: [TargetIdentification], produces: [ScreeningReport]}
      - {name: DueDiligence, roles: [CFO, CorpDev, GC, ExternalCounsel], topics: [TargetCompanyDD, FinancialReview], produces: [DDReport, FinancialModel]}
      - {name: Negotiation, roles: [CEO, GC, ExternalCounsel], topics: [DealTerms, MergerAgreement]}
      - {name: BoardApproval, roles: [CEO, CFO, Board], topics: [StrategicTransaction]}
      - {name: Closing, roles: [CEO, CFO, GC, ExternalCounsel], topics: [MergerActivity, RegulatoryFiling]}
    vocabulary: {target: TargetCompanyDD, synergies: IntegrationPlanning, regulatory: RegulatoryFiling, deal: MergerActivity, antitrust: RegulatoryFiling}
    typical_external: [LawFirm, FinancialAdvisor]
    confidential: true

  - name: ComplianceAudit
    stages:
      - {name: Planning, roles: [Compliance, CFO], topics: [AuditPlanning]}
      - {name: Fieldwork, roles: [Compliance, ExternalAuditor, DeptHeads], topics: [ControlTesting, SampleSelection]}
      - {name: Reporting, roles: [Compliance, CFO, ExternalAuditor], topics: [FindingsIdentification, AuditReporting]}
      - {name: Remediation, roles: [Compliance, DeptHeads], topics: [RemediationPlanning]}
    vocabulary: {findings: FindingsIdentification, controls: ControlTesting, testing: ControlTesting, deficiency: FindingsIdentification}
    typical_external: [AuditFirm]
    confidential: false

alias_types:
  - type: code_name
    pattern: "{activity.code_name}"
    requires: code_name exists
  - type: descriptive
    patterns: ["the {type_noun}", "the initiative", "the project", "the matter"]
  - type: role_based
    patterns: ["{primary_actor.name}'s project", "what {actor.name} is working on"]
  - type: euphemistic
    patterns: ["the sensitive matter", "the situation", "you know what"]
    requires: confidential
  # ... etc
```

**One file. Both the generator and the inference engine read it.** Add a relation, both sides see it. Change a rule, both sides see it. Add an activity type with new stages and vocabulary, both sides see it.

---

## The Generator Code (Sketch)

```python
class WorldGenerator:
    def __init__(self, schema_path):
        self.schema = load_schema(schema_path)
    
    def generate(self, params):
        org = self.sample_org(params)
        activities = self.sample_activities(params, org)
        
        facts = set()
        
        # Emit org facts
        for person in org.people:
            facts.add(Fact('member_of', person, person.department, person.tenure))
            if person.manager:
                facts.add(Fact('reports_to', person, person.manager, person.tenure))
        
        # Simulate each activity
        for activity in activities:
            activity_facts = self.simulate_activity(activity, org)
            facts.update(activity_facts)
        
        # Ambient events
        ambient_facts = self.generate_ambient(org, params)
        facts.update(ambient_facts)
        
        # Apply aliases
        aliases = self.apply_aliases(facts, activities, params)
        
        # Compute ground truth by forward chaining with ALL facts
        rules = load_rules(self.schema)
        ground_truth = forward_chain(facts, rules)
        
        # Compute observable surface
        observable = {f for f in facts if self.schema.is_observable(f.relation)}
        
        return World(facts, observable, aliases, ground_truth, org, activities)
    
    def simulate_activity(self, activity, org):
        facts = set()
        activity_type = self.schema.activity_types[activity.type_name]
        
        for stage_def in activity_type.stages:
            stage = activity.stages[stage_def.name]
            
            # Select participants by matching roles to org chart
            participants = self.match_roles(stage_def.roles, org, activity)
            
            # Generate meetings
            for _ in range(random.randint(1, 3)):
                meeting, meeting_facts = self.generate_meeting(
                    stage, participants, stage_def.topics)
                facts.update(meeting_facts)
            
            # Generate emails
            for _ in range(random.randint(2, 5)):
                email, email_facts = self.generate_email(
                    stage, participants, stage_def.topics, activity)
                facts.update(email_facts)
            
            # Generate documents
            for artifact_type in stage_def.produces:
                doc, doc_facts = self.generate_document(
                    stage, participants, stage_def.topics, artifact_type)
                facts.update(doc_facts)
        
        return facts
    
    def generate_email(self, stage, participants, topics, activity):
        """Generate email facts using the schema's relation definitions."""
        sender = random.choice(participants)
        recipients = random.sample(participants, k=random.randint(1, len(participants)))
        time = random_in(stage.time_range)
        
        # Sample topics from the stage's topic set
        email_topics = random.sample(topics, k=random.randint(1, len(topics)))
        
        # Sample vocabulary from the activity type's vocabulary mapping
        vocab = self.schema.activity_types[activity.type_name].vocabulary
        used_terms = [term for term, topic in vocab.items() 
                      if topic in email_topics]
        
        # Build the email content referencing the activity
        email = Email(
            sender=sender, recipients=recipients, time=time,
            topics=email_topics, vocabulary_used=used_terms,
            activity_reference=activity  # direct reference, may be aliased later
        )
        
        # Emit facts per schema relation definitions
        facts = set()
        facts.add(Fact('sent_email', sender, recipients, email, time))
        for r in recipients:
            pass  # sent_email already captures recipients
        for t in email_topics:
            facts.add(Fact('email_mentions', email, t))
        
        return email, facts
```

### The Inference Engine Code (Sketch)

```python
class InferenceEngine:
    def __init__(self, schema_path):
        self.schema = load_schema(schema_path)
        self.rules = load_rules(self.schema)
    
    def infer(self, observable_facts):
        """Run forward chaining over observable facts."""
        return forward_chain(observable_facts, self.rules)

def load_rules(schema):
    """Read rules directly from schema definitions."""
    rules = []
    for rule_def in schema.rules:
        rules.append(ForwardRule(
            name=rule_def.name,
            conditions=rule_def.when,  # list of pattern-match conditions
            conclusions=rule_def.then   # list of facts to derive
        ))
    return rules
```

**Same schema file feeds both.** The generator calls `load_schema` and uses the activity type definitions, relation definitions, and vocabulary mappings to generate facts. The inference engine calls `load_schema` and uses the rule definitions to derive new facts. They can't disagree because they read the same source.

---

## What You Actually Need to Write By Hand

Surprisingly little:

1. **The schema file** — relation definitions, rules, activity type templates, alias templates. This is the "ontology" of your world. Maybe 200-500 lines of YAML.

2. **The sampling logic** — how to randomly fill org chart slots, pick activity types, assign actors to roles. This is generic and doesn't depend on specific relations. Maybe 100-200 lines of code.

3. **The event generation templates** — how to produce natural-language email subjects and bodies from topics and vocabulary. This is the most "creative" part. Could be simple template strings or could use an LLM for more natural variation. Maybe 50-100 templates.

4. **The alias substitution logic** — read alias templates from schema, randomly apply. Maybe 50 lines of code.

Everything else — the inference rules, the ground truth computation, the consistency between generation and inference — comes automatically from the schema.

---

## Adding New Things

Want to add a new activity type? Add it to the schema:

```yaml
  - name: Litigation
    stages:
      - {name: Assessment, roles: [GC, ExternalCounsel], topics: [LegalRisk]}
      - {name: Discovery, roles: [Legal, ExternalCounsel], topics: [DocumentProduction]}
      - {name: Negotiation, roles: [GC, CEO, ExternalCounsel], topics: [Settlement]}
      - {name: Trial, roles: [GC, ExternalCounsel, CEO], topics: [LegalProceedings]}
    vocabulary: {plaintiff: LegalRisk, damages: LegalRisk, settlement: Settlement, discovery: DocumentProduction, deposition: DocumentProduction}
    typical_external: [LawFirm]
    confidential: true
```

The generator automatically knows how to simulate it (same stage-stepping logic, just different roles and topics). The inference engine automatically handles evidence from it (same rules fire on the same relation types). No code changes needed.

Want to add a new inference rule? Add it to the schema:

```yaml
  - name: knowledge_from_reporting_chain
    when:
      - must_know(?person, ?topic, ?time, ?via)
      - reports_to(?subordinate, ?person, ?time_range)
      - ?time in ?time_range
    then:
      - may_know(?subordinate, ?topic, ?time, via=reporting_chain)
```

Both the ground truth computation and the benchmark inference engine pick it up. No code changes.

Want to add a new relation? Define it in the schema with its generation trigger and any rules that use it. Both sides see it.

---

## The Semi-Automatic Part

The only thing that requires human judgment is **designing the schema itself**: what relations exist, what rules connect them, what activity types matter, what vocabulary maps to what topics.

But this is a one-time design task, not a per-world task. You design the schema once. Then you generate unlimited worlds by random sampling. The schema is the "physics" of your corporate world. Worlds are instances.

And the schema is **modular**: you can start with 5 relation types and 3 rules, generate worlds, see if they're interesting, then add more relations and rules incrementally. Each addition is self-contained — add a relation definition with its generation trigger and its inference rules, and everything stays consistent.

---

## Summary

```
Schema (YAML/JSON):
  ├── Type definitions (Person, Department, Activity, Stage, Topic, ...)
  ├── Relation definitions (attended, sent_email, doc_mentions, may_know, ...)
  │     Each has: args with types, generated_by, observable flag
  ├── Inference rules (knowledge_from_meeting, topic_implication, ...)
  │     Each has: conditions (pattern match), conclusions (new facts)
  ├── Activity type templates (Acquisition, Audit, Migration, ...)
  │     Each has: stages with roles/topics/artifacts, vocabulary mapping
  └── Alias templates (code_name, descriptive, euphemistic, ...)

Generator reads schema:
  → Knows what facts to emit for each event type
  → Knows what vocabulary to use for each activity
  → Knows what roles to assign for each stage
  → Computes ground truth by forward chaining ALL facts through rules

Inference engine reads schema:
  → Knows what rules to apply
  → Forward chains over OBSERVABLE facts only
  → Uses same relation types, same argument types, same semantics

Consistency guarantee:
  Both sides read the same file.
  Can't disagree.
```
