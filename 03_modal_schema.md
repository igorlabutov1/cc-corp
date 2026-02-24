# Modal Strength in the Schema Framework

## How Different Evidence Types Produce Different Confidence Levels and How Rules Propagate Them

---

## The Problem

Not all evidence is equal. Reading a document yourself is stronger evidence of knowledge than being CC'd on an email. Being CC'd is stronger than being in a department where someone else read it. A direct meeting attendance is stronger than hearing secondhand that the meeting discussed a topic.

If the inference engine treats everything as binary (knows or doesn't know), it loses this information. You need **modalities** — levels of confidence that different evidence types produce and that rules propagate according to clear semantics.

The question: how do modalities fit into the single-schema approach without turning the schema into a mess?

---

## The Modal Lattice

Define an ordered set of confidence levels. This is part of the schema — defined once, used everywhere.

```yaml
modalities:
  levels:
    - name: must_know
      strength: 4
      meaning: "Logically entailed by confirmed direct evidence"
      
    - name: likely_know
      strength: 3
      meaning: "Strong evidence from reliable source or multiple independent paths"
      
    - name: may_know
      strength: 2
      meaning: "Reasonable basis from single indirect evidence"
      
    - name: possible_know
      strength: 1
      meaning: "Weak or speculative — could have known but limited evidence"

  combination_rules:
    same_topic_independent_sources:
      description: "Two independent evidence paths to same conclusion"
      rule: "max(a, b) promoted by 1, capped at must_know"
      # If you may_know from source A and may_know from source B independently,
      # that's likely_know.
    
    chain_degradation:
      description: "Knowledge passed through a communication hop"
      rule: "source_strength - 1, floored at possible_know"
      # If Alice must_know and tells Bob, Bob likely_know.
      # If Alice likely_know and tells Bob, Bob may_know.
    
    group_to_individual:
      description: "Group-level evidence applied to individual members"
      rule: "source_strength - 1, floored at possible_know"
      # exists_knower(Legal, Topic) at strength 3 → each member at strength 2
```

That's the entire modal system. Three operations:

1. **Assignment** — each evidence type produces a specific modal strength
2. **Combination** — independent paths to the same conclusion promote strength
3. **Degradation** — indirect paths (hops, group-to-individual) reduce strength

---

## Evidence Types and Their Modal Strengths

This is where the real content lives. Each relation definition in the schema now includes the modal strength it produces.

```yaml
relations:

  # ──────────────────────────────────────────
  # STRENGTH 4: must_know
  # Direct, confirmed, first-person evidence
  # ──────────────────────────────────────────

  - name: authored
    args: {person: Person, document: Document, time: TimePoint}
    modal_strength: must_know
    rationale: "If you wrote it, you definitely know its contents."
    generated_by: document_simulation
    observable: true

  - name: signed
    args: {person: Person, document: Document, time: TimePoint}
    modal_strength: must_know
    rationale: "Signing implies review and acceptance of content."
    generated_by: approval_simulation
    observable: true

  - name: presented
    args: {person: Person, topic: Topic, meeting: Meeting, time: TimePoint}
    modal_strength: must_know
    rationale: "If you presented on it, you know it."
    generated_by: meeting_simulation
    observable: true

  - name: system_action
    args: {person: Person, action: Action, target: Resource, time: TimePoint}
    modal_strength: must_know
    rationale: "System logs are definitive — person performed the action."
    generated_by: system_simulation
    observable: true

  # ──────────────────────────────────────────
  # STRENGTH 3: likely_know
  # Strong indirect evidence, high reliability
  # ──────────────────────────────────────────

  - name: direct_recipient
    args: {person: Person, email: Email, time: TimePoint}
    modal_strength: likely_know
    rationale: "Direct recipients are expected to read the email."
    generated_by: email_simulation
    observable: true

  - name: attended
    args: {person: Person, meeting: Meeting, time: TimePoint}
    modal_strength: likely_know
    rationale: "Attendees are expected to hear what was discussed."
    generated_by: meeting_simulation
    observable: true

  - name: formally_briefed
    args: {briefer: Person, recipient: Person, topic: Topic, time: TimePoint}
    modal_strength: likely_know
    rationale: "Formal briefing is a deliberate knowledge transfer."
    generated_by: stage_event_simulation
    observable: partially

  - name: distributed_to_direct
    args: {document: Document, person: Person, time: TimePoint}
    modal_strength: likely_know
    rationale: "Named on distribution list — expected to read."
    generated_by: document_simulation
    observable: true

  # ──────────────────────────────────────────
  # STRENGTH 2: may_know
  # Moderate indirect evidence
  # ──────────────────────────────────────────

  - name: cc_on_email
    args: {person: Person, email: Email, time: TimePoint}
    modal_strength: may_know
    rationale: "CC'd people often skim or skip. May or may not have read."
    generated_by: email_simulation
    observable: true

  - name: distributed_to_group
    args: {document: Document, group: Group, time: TimePoint}
    modal_strength: may_know
    rationale: "Sent to a group — individual members may or may not read."
    generated_by: document_simulation
    observable: true

  - name: in_meeting_but_topic_unclear
    args: {person: Person, meeting: Meeting, time: TimePoint}
    modal_strength: may_know
    rationale: "Attended a meeting that may have discussed the topic — agenda unclear."
    generated_by: meeting_simulation
    observable: true

  - name: had_access
    args: {person: Person, resource: Resource, time_range: TimeRange}
    modal_strength: may_know
    rationale: "Had access to a system/folder but may not have looked."
    generated_by: access_control_simulation
    observable: true

  - name: replied_to_thread
    args: {person: Person, email_thread: EmailThread, time: TimePoint}
    modal_strength: may_know
    rationale: "Replied in thread — probably read at least some of it."
    generated_by: email_simulation
    observable: true

  # ──────────────────────────────────────────
  # STRENGTH 1: possible_know
  # Weak, speculative, or very indirect
  # ──────────────────────────────────────────

  - name: bcc_on_email
    args: {person: Person, email: Email, time: TimePoint}
    modal_strength: possible_know
    rationale: "BCC suggests awareness but weak engagement expected."
    generated_by: email_simulation
    observable: false  # BCC is hidden from other recipients

  - name: in_department_where_discussed
    args: {person: Person, department: Department, topic: Topic, time: TimePoint}
    modal_strength: possible_know
    rationale: "Topic was discussed in their department — might have heard."
    generated_by: derived
    observable: false

  - name: hallway_proximity
    args: {person: Person, event: Event, time: TimePoint}
    modal_strength: possible_know
    rationale: "Was nearby — might have overheard or been informally told."
    generated_by: location_simulation
    observable: false

  - name: role_implies_awareness
    args: {person: Person, topic: Topic, role: Role}
    modal_strength: possible_know
    rationale: "Their role suggests they'd typically know about this type of topic."
    generated_by: derived
    observable: false
```

---

## Rules With Modal Propagation

Now the inference rules carry modality explicitly. Each rule specifies what modal strength the conclusion gets, based on the inputs.

```yaml
rules:

  # ═══════════════════════════════════════════
  # DIRECT KNOWLEDGE RULES
  # These assign initial modal strength from evidence
  # ═══════════════════════════════════════════

  - name: knowledge_from_authoring
    when:
      - authored(?person, ?doc, ?time)
      - doc_mentions(?doc, ?topic)
    then:
      - knows(?person, ?topic, ?time, via=?doc, strength=must_know)

  - name: knowledge_from_signing
    when:
      - signed(?person, ?doc, ?time)
      - doc_mentions(?doc, ?topic)
    then:
      - knows(?person, ?topic, ?time, via=?doc, strength=must_know)

  - name: knowledge_from_presenting
    when:
      - presented(?person, ?topic, ?meeting, ?time)
    then:
      - knows(?person, ?topic, ?time, via=?meeting, strength=must_know)

  - name: knowledge_from_direct_email
    when:
      - direct_recipient(?person, ?email, ?time)
      - email_mentions(?email, ?topic)
    then:
      - knows(?person, ?topic, ?time, via=?email, strength=likely_know)

  - name: knowledge_from_meeting_attendance
    when:
      - attended(?person, ?meeting, ?time)
      - meeting_topic(?meeting, ?topic)
    then:
      - knows(?person, ?topic, ?time, via=?meeting, strength=likely_know)

  - name: knowledge_from_formal_briefing
    when:
      - formally_briefed(?briefer, ?person, ?topic, ?time)
    then:
      - knows(?person, ?topic, ?time, via=briefing, strength=likely_know)

  - name: knowledge_from_cc
    when:
      - cc_on_email(?person, ?email, ?time)
      - email_mentions(?email, ?topic)
    then:
      - knows(?person, ?topic, ?time, via=?email, strength=may_know)

  - name: knowledge_from_group_distribution
    when:
      - distributed_to_group(?doc, ?group, ?time)
      - doc_mentions(?doc, ?topic)
      - member_of(?person, ?group, ?time_range)
      - ?time in ?time_range
    then:
      - knows(?person, ?topic, ?time, via=?doc, strength=may_know)

  - name: knowledge_from_access
    when:
      - had_access(?person, ?resource, ?time_range)
      - resource_contains(?resource, ?topic)
    then:
      - knows(?person, ?topic, latest(?time_range), via=?resource, strength=may_know)

  - name: knowledge_from_bcc
    when:
      - bcc_on_email(?person, ?email, ?time)
      - email_mentions(?email, ?topic)
    then:
      - knows(?person, ?topic, ?time, via=?email, strength=possible_know)

  - name: knowledge_from_department_proximity
    when:
      - exists_knower(?group, ?topic, ?time)
      - member_of(?person, ?group, ?time_range)
      - ?time in ?time_range
    then:
      - knows(?person, ?topic, ?time, via=department_proximity, strength=possible_know)

  # ═══════════════════════════════════════════
  # PROPAGATION RULES
  # Knowledge transfers between people — with degradation
  # ═══════════════════════════════════════════

  - name: knowledge_via_communication
    when:
      - knows(?person_a, ?topic, ?time_a, via=?source, strength=?s)
      - communicated(?person_a, ?person_b, ?time_b)
      - ?time_b > ?time_a
    then:
      - knows(?person_b, ?topic, ?time_b, via=?person_a, strength=degrade(?s))
    # degrade: must→likely, likely→may, may→possible, possible→possible

  - name: knowledge_via_forwarded_email
    when:
      - knows(?person_a, ?topic, ?time_a, via=?source, strength=?s)
      - forwarded_email(?person_a, ?person_b, ?email, ?time_b)
      - email_mentions(?email, ?topic)
      - ?time_b > ?time_a
    then:
      - knows(?person_b, ?topic, ?time_b, via=?email, strength=degrade(?s))

  - name: knowledge_via_reporting_chain
    when:
      - knows(?manager, ?topic, ?time, via=?source, strength=?s)
      - reports_to(?subordinate, ?manager, ?time_range)
      - ?time in ?time_range
    then:
      - knows(?subordinate, ?topic, ?time, via=reporting_chain, strength=degrade(degrade(?s)))
    # Double degrade for implicit transfer through hierarchy
    # must→may, likely→possible, may→possible, possible→gone

  # ═══════════════════════════════════════════
  # TOPIC IMPLICATION — preserves strength
  # ═══════════════════════════════════════════

  - name: topic_implication
    when:
      - knows(?person, ?topic_a, ?time, via=?source, strength=?s)
      - topic_implies(?topic_a, ?topic_b)
    then:
      - knows(?person, ?topic_b, ?time, via=?source, strength=?s)
    # Topic implication doesn't degrade — if you know X and X implies Y,
    # you know Y at the same strength.

  # ═══════════════════════════════════════════
  # COMBINATION — independent paths strengthen
  # ═══════════════════════════════════════════

  - name: independent_path_strengthening
    when:
      - knows(?person, ?topic, ?time_a, via=?source_a, strength=?s_a)
      - knows(?person, ?topic, ?time_b, via=?source_b, strength=?s_b)
      - ?source_a != ?source_b
      - independent(?source_a, ?source_b)
    then:
      - knows(?person, ?topic, latest(?time_a, ?time_b), 
              via=combined(?source_a, ?source_b), 
              strength=promote(max(?s_a, ?s_b)))
    # Two independent paths: take the stronger and promote by one level.
    # may + may (independent) → likely
    # likely + may (independent) → must
    # must + anything → must (already max)

  # ═══════════════════════════════════════════
  # GROUP-LEVEL AGGREGATION
  # ═══════════════════════════════════════════

  - name: group_knowledge_aggregation
    when:
      - knows(?person, ?topic, ?time, via=?source, strength=?s)
      - member_of(?person, ?group, ?time_range)
      - ?time in ?time_range
    then:
      - exists_knower(?group, ?topic, ?time, strength=?s)
    # Group knowledge inherits strongest individual member's knowledge.

  - name: group_count_knowledge
    when:
      - count(?n, knows(?person, ?topic, ?time, _, strength >= may_know)
              where member_of(?person, ?group, _))
    then:
      - count_knowers(?group, ?topic, ?time, count=?n)
```

---

## The Degrade and Promote Functions

These are tiny, defined once in the schema:

```yaml
modal_functions:

  degrade:
    must_know: likely_know
    likely_know: may_know
    may_know: possible_know
    possible_know: possible_know  # floor
    description: "One hop of indirection reduces confidence by one level."

  promote:
    possible_know: may_know
    may_know: likely_know
    likely_know: must_know
    must_know: must_know  # ceiling
    description: "Independent corroboration raises confidence by one level."

  combine:
    description: "For two strengths from independent sources: promote(max(a, b))"
    # This means:
    #   possible + possible (independent) → may
    #   may + may (independent) → likely
    #   likely + likely (independent) → must
    #   may + possible (independent) → likely
    #   any + must → must
```

---

## How This Changes the Generator

The generator now tags every fact it emits with its modal strength. This is trivial — each relation definition already specifies its strength.

```python
def generate_email(self, stage, participants, topics, activity):
    sender = random.choice(participants)
    recipients = random.sample(participants, k=random.randint(1, len(participants)))
    cc_list = maybe_add_cc(participants, activity)
    time = random_in(stage.time_range)
    email_topics = random.sample(topics, k=random.randint(1, len(topics)))
    
    email = Email(sender=sender, recipients=recipients, 
                  cc=cc_list, time=time, topics=email_topics)
    
    facts = set()
    
    # Sender authored → must_know (they wrote it)
    for t in email_topics:
        facts.add(Fact('knows', sender, t, time, email, strength='must_know'))
    
    # Direct recipients → likely_know
    for r in recipients:
        facts.add(Fact('direct_recipient', r, email, time))
    
    # CC'd people → may_know
    for c in cc_list:
        facts.add(Fact('cc_on_email', c, email, time))
    
    # Email content
    for t in email_topics:
        facts.add(Fact('email_mentions', email, t))
    
    return email, facts
```

The generator doesn't do anything special for modalities — it just emits the base relations, and the inference engine applies the rules (which include the modal strength assignments).

---

## How This Changes the Inference Engine

The forward chaining engine now handles strength as a first-class attribute of facts.

```python
class ModalFact:
    def __init__(self, relation, args, strength, via, time):
        self.relation = relation
        self.args = args
        self.strength = strength
        self.via = via
        self.time = time
    
    def __eq__(self, other):
        # Two facts are "about the same thing" if relation and core args match
        return (self.relation == other.relation and 
                self.args == other.args)
    
    def dominates(self, other):
        # This fact is strictly stronger evidence for the same claim
        return (self == other and 
                self.strength > other.strength)


def forward_chain_modal(facts, rules, schema):
    fact_set = {}  # key: (relation, core_args) → strongest ModalFact
    
    # Initialize with base facts
    for f in facts:
        key = (f.relation, tuple(f.args))
        if key not in fact_set or f.strength > fact_set[key].strength:
            fact_set[key] = f
    
    changed = True
    while changed:
        changed = False
        for rule in rules:
            for binding in rule.match(fact_set):
                new_fact = rule.apply(binding, schema)
                key = (new_fact.relation, tuple(new_fact.args))
                
                if key not in fact_set:
                    # New fact — add it
                    fact_set[key] = new_fact
                    changed = True
                elif new_fact.strength > fact_set[key].strength:
                    # Same claim, stronger evidence — upgrade
                    fact_set[key] = new_fact
                    changed = True
                # If same or weaker strength, skip — already have better evidence
    
    return fact_set
```

The key change: **when the engine derives the same claim at different strengths, it keeps the strongest.** And the combination rule explicitly promotes strength when independent sources agree.

This means the fixed-point computation naturally produces the strongest defensible conclusion for each claim. No special handling needed — the modal algebra is baked into the rules.

---

## Worked Example: Modal Propagation Through a Scenario

Let's trace how modalities flow through a realistic evidence chain.

```
EVIDENCE:

E1: Alice authored the DD report.
    → authored(Alice, DD_Report, Mar-01)
    → DD_Report mentions VendorRisk
    Rule fires: knowledge_from_authoring
    → knows(Alice, VendorRisk, Mar-01, via=DD_Report, strength=MUST)

E2: Alice presented at the executive meeting on Mar-05.
    → presented(Alice, VendorRisk, ExecMeeting, Mar-05)
    Rule fires: knowledge_from_presenting
    → knows(Alice, VendorRisk, Mar-05, via=ExecMeeting, strength=MUST)
    (Already MUST from E1, this confirms but doesn't change level.)

E3: Bob was a direct recipient of the meeting summary email.
    → direct_recipient(Bob, SummaryEmail, Mar-06)
    → email_mentions(SummaryEmail, VendorRisk)
    Rule fires: knowledge_from_direct_email
    → knows(Bob, VendorRisk, Mar-06, via=SummaryEmail, strength=LIKELY)

E4: Carol was CC'd on the same email.
    → cc_on_email(Carol, SummaryEmail, Mar-06)
    Rule fires: knowledge_from_cc
    → knows(Carol, VendorRisk, Mar-06, via=SummaryEmail, strength=MAY)

E5: The email was also sent to "Legal team" (group distribution).
    → distributed_to_group(SummaryEmail, Legal, Mar-06)
    Dave is in Legal.
    Rule fires: knowledge_from_group_distribution
    → knows(Dave, VendorRisk, Mar-06, via=SummaryEmail, strength=MAY)

E6: Dave later forwarded a note to Eve mentioning the topic.
    → forwarded_email(Dave, Eve, ForwardedNote, Mar-10)
    → email_mentions(ForwardedNote, VendorRisk)
    Dave knows at MAY strength.
    Rule fires: knowledge_via_forwarded_email
    → knows(Eve, VendorRisk, Mar-10, via=ForwardedNote, strength=degrade(MAY)=POSSIBLE)

E7: But Eve was ALSO CC'd on the original summary email (E4-adjacent).
    → cc_on_email(Eve, SummaryEmail, Mar-06)
    Rule fires: knowledge_from_cc
    → knows(Eve, VendorRisk, Mar-06, via=SummaryEmail, strength=MAY)

    Now Eve has TWO independent paths:
      Path 1: CC on summary email → MAY (via SummaryEmail)
      Path 2: Forward from Dave → POSSIBLE (via ForwardedNote)
    
    Rule fires: independent_path_strengthening
      Sources are independent (SummaryEmail ≠ ForwardedNote, different paths)
      promote(max(MAY, POSSIBLE)) = promote(MAY) = LIKELY
    → knows(Eve, VendorRisk, Mar-10, via=combined, strength=LIKELY)

E8: Frank is in Legal but was not on the email or CC list.
    However, exists_knower(Legal, VendorRisk) is established (from Dave).
    Rule fires: knowledge_from_department_proximity
    → knows(Frank, VendorRisk, Mar-06, via=department_proximity, strength=POSSIBLE)
```

**Final knowledge state for VendorRisk:**

```
Alice:  MUST      (authored the report)
Bob:    LIKELY    (direct email recipient)
Carol:  MAY       (CC'd)
Dave:   MAY       (group distribution to Legal)
Eve:    LIKELY    (CC + independent forward — promoted by combination)
Frank:  POSSIBLE  (department proximity only)
```

This is a realistic and useful gradation. Alice definitely knew. Bob almost certainly knew. Carol probably knew. Dave probably knew. Eve likely knew (two independent weak signals combine to a strong one). Frank might have known.

All computed automatically by the forward-chaining engine applying modal rules from the schema. The generator just emitted the base evidence facts — the modal algebra did the rest.

---

## How Modal Strength Connects to Alias Resolution

Modal strength directly affects alias resolution confidence. When the system tries to resolve an alias, the evidence supporting each candidate activity has different modal strengths:

```yaml
rules:

  - name: alias_resolution_candidate
    when:
      - alias_used(?evidence, ?surface_form, referent=unknown)
      - evidence_context(?evidence, ?actors, ?topics, ?time)
      - activity_match(?activity, ?actors, ?topics, ?time, match_strength=?ms)
    then:
      - alias_candidate(?surface_form, ?activity, confidence=?ms)

  - name: alias_resolution_by_actor_must
    when:
      - alias_used(?evidence, ?surface_form, referent=unknown)
      - ?evidence.actors contains ?person
      - holds_role(?person, ?role, ?activity)
      - ?role is unique_to ?activity  # person only has this role in one activity
    then:
      - alias_candidate(?surface_form, ?activity, confidence=must_know)
    # If the email is FROM someone who only works on one activity, 
    # the alias almost certainly refers to that activity.

  - name: alias_resolution_by_actor_likely
    when:
      - alias_used(?evidence, ?surface_form, referent=unknown)
      - ?evidence.actors contains ?person
      - holds_role(?person, ?role, ?activity)
      - count(activities where holds_role(?person, _, ?a)) = 2
    then:
      - alias_candidate(?surface_form, ?activity, confidence=likely_know)
    # Person is in two activities — not unique but narrows significantly.

  - name: alias_resolution_by_vocabulary_likely
    when:
      - alias_used(?evidence, ?surface_form, referent=unknown)
      - email_mentions(?evidence, ?topic)
      - ?topic in activity_type(?activity).vocabulary.values()
      - count(activities where ?topic in vocabulary) = 1
    then:
      - alias_candidate(?surface_form, ?activity, confidence=likely_know)
    # Vocabulary term unique to one activity → strong signal.

  - name: alias_resolution_by_vocabulary_may
    when:
      - alias_used(?evidence, ?surface_form, referent=unknown)
      - email_mentions(?evidence, ?topic)
      - ?topic in activity_type(?activity).vocabulary.values()
      - count(activities where ?topic in vocabulary) > 1
    then:
      - alias_candidate(?surface_form, ?activity, confidence=may_know)
    # Vocabulary shared across activities → weaker signal.

  - name: alias_resolution_by_external_party
    when:
      - alias_used(?evidence, ?surface_form, referent=unknown)
      - ?evidence.actors contains ?external
      - external_engaged(?external, ?activity, _)
      - count(activities where external_engaged(?external, _, _)) = 1
    then:
      - alias_candidate(?surface_form, ?activity, confidence=must_know)
    # External party unique to one activity → definitive.

  - name: alias_resolution_combination
    when:
      - alias_candidate(?surface_form, ?activity, confidence=?c1, via=?source1)
      - alias_candidate(?surface_form, ?activity, confidence=?c2, via=?source2)
      - ?source1 != ?source2
    then:
      - alias_candidate(?surface_form, ?activity, confidence=promote(max(?c1, ?c2)))
    # Multiple independent signals for same alias → same activity: strengthen.

  - name: alias_resolved
    when:
      - alias_candidate(?surface_form, ?activity, confidence=?c)
      - not exists(alias_candidate(?surface_form, ?other_activity, confidence >= ?c)
                   where ?other_activity != ?activity)
    then:
      - alias_resolved(?surface_form, ?activity, confidence=?c)
    # Resolved when one candidate is strictly strongest.
```

So alias resolution itself produces modal outputs. "Project Polaris" might be resolved to the acquisition at `must_know` confidence (unique external party in the email). "The initiative" might be resolved to the acquisition at `may_know` confidence (timing match + actor match, but other activities are also plausible).

---

## The Schema Extension: Adding Modalities

Here's what changes in the schema file to support modalities:

```yaml
# Add to the top of schema.yaml:

modalities:
  levels: [must_know, likely_know, may_know, possible_know]
  ordering: must_know > likely_know > may_know > possible_know
  
  functions:
    degrade:
      must_know: likely_know
      likely_know: may_know
      may_know: possible_know
      possible_know: possible_know
    
    promote:
      possible_know: may_know
      may_know: likely_know
      likely_know: must_know
      must_know: must_know

# Each relation now has a modal_strength field:

relations:
  - name: authored
    args: {person: Person, document: Document, time: TimePoint}
    modal_strength: must_know
    # ... rest as before

  - name: direct_recipient
    args: {person: Person, email: Email, time: TimePoint}
    modal_strength: likely_know
    # ... rest as before

  - name: cc_on_email
    args: {person: Person, email: Email, time: TimePoint}
    modal_strength: may_know
    # ... rest as before

# Each rule now specifies how to compute output strength:

rules:
  - name: knowledge_from_authoring
    when:
      - authored(?person, ?doc, ?time)
      - doc_mentions(?doc, ?topic)
    then:
      - knows(?person, ?topic, ?time, via=?doc)
    output_strength: must_know  # fixed — authoring always produces must

  - name: knowledge_from_direct_email
    when:
      - direct_recipient(?person, ?email, ?time)
      - email_mentions(?email, ?topic)
    then:
      - knows(?person, ?topic, ?time, via=?email)
    output_strength: likely_know  # fixed — direct receipt always produces likely

  - name: knowledge_via_communication
    when:
      - knows(?person_a, ?topic, ?time_a, via=?source, strength=?s)
      - communicated(?person_a, ?person_b, ?time_b)
      - ?time_b > ?time_a
    then:
      - knows(?person_b, ?topic, ?time_b, via=?person_a)
    output_strength: degrade(?s)  # dynamic — depends on input strength

  - name: independent_path_strengthening
    when:
      - knows(?person, ?topic, ?time_a, via=?source_a, strength=?s_a)
      - knows(?person, ?topic, ?time_b, via=?source_b, strength=?s_b)
      - ?source_a != ?source_b
    then:
      - knows(?person, ?topic, latest(?time_a, ?time_b), via=combined)
    output_strength: promote(max(?s_a, ?s_b))  # dynamic — combines inputs
```

**Three kinds of output strength computation:**

1. **Fixed** — the rule always produces a specific strength (`must_know`, `likely_know`, etc.)
2. **Degraded** — the output is one level weaker than the input: `degrade(?input_strength)`
3. **Combined** — multiple inputs are merged: `promote(max(?s_a, ?s_b))`

The inference engine reads these specifications and computes accordingly. No special cases — just applying the functions defined in the `modalities` section.

---

## How the Generator Uses Modalities for Ground Truth

The generator computes ground truth in two passes:

```python
def compute_ground_truth(all_facts, rules, schema):
    # Pass 1: Forward chain with all facts (including hidden ones)
    # This gives the "god's eye view" — what can be derived with full info
    full_knowledge = forward_chain_modal(all_facts, rules, schema)
    
    # Pass 2: Forward chain with only observable facts
    # This gives the "investigator's view" — what can be derived from evidence
    observable = {f for f in all_facts if schema.is_observable(f.relation)}
    investigator_knowledge = forward_chain_modal(observable, rules, schema)
    
    # The gap between these two is what makes the benchmark interesting:
    # Things that are MUST in full_knowledge but POSSIBLE in investigator_knowledge
    # are hard to establish from the evidence alone.
    
    return GroundTruth(
        full=full_knowledge,
        observable=investigator_knowledge,
        gaps={k: (full_knowledge[k].strength, investigator_knowledge.get(k, None))
              for k in full_knowledge
              if k not in investigator_knowledge or 
                 investigator_knowledge[k].strength < full_knowledge[k].strength}
    )
```

The `gaps` are particularly useful for benchmark design. A fact that's `must_know` in ground truth but only `possible_know` from observable evidence represents something a good inference system should try to strengthen through additional reasoning — finding more evidence paths, combining indirect signals, etc.

---

## Why This Is Still Simple

Despite looking like more machinery, the modal system adds very little actual complexity:

1. **One new field per relation** (`modal_strength`): a string from a fixed vocabulary of four values.

2. **One new field per rule** (`output_strength`): either a fixed value or a function call (`degrade(?s)` or `promote(max(?s_a, ?s_b))`).

3. **Two small functions** (`degrade` and `promote`): four-entry lookup tables.

4. **One change to the inference engine**: when deriving a fact that already exists, keep the stronger one instead of ignoring the duplicate.

Everything else stays the same. The generator emits the same base facts. The rules have the same conditions. The forward-chaining algorithm has the same structure. You're just tagging facts with a strength level and propagating it through the algebra.

The modal system is a thin layer on top of the existing schema-driven architecture — not a separate system.

---

## The Full Picture

```
Schema defines:
  ├── Modality levels: [must, likely, may, possible]
  ├── Degrade/promote functions: simple lookup tables
  ├── Relations: each tagged with default modal strength
  ├── Rules: each specifying output strength (fixed, degraded, or combined)
  └── Same types, same activity templates, same alias templates as before

Generator:
  ├── Emits facts exactly as before
  ├── Each fact carries its relation's modal strength
  └── Ground truth = forward_chain_modal(all_facts)

Inference engine:
  ├── Same forward chaining loop
  ├── Rules now compute output strength per their specification
  ├── Duplicate facts: keep the stronger one
  ├── Combination rule: independent paths promote strength
  └── Output: each derived fact tagged with its confidence level

Result:
  Every claim the system makes has a defensible confidence level.
  "Alice must_know VendorRisk" (she wrote the report)
  "Eve likely_know VendorRisk" (two independent weak paths combined)
  "Frank possible_know VendorRisk" (department proximity only)
  
  The benchmark can evaluate not just WHAT the system infers
  but HOW CONFIDENT it is — and whether that confidence is calibrated.
```
