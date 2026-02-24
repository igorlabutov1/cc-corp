# Alias and Group Reference Sampling

## How Indirect References Are Generated and How Inference Rules Resolve Them

---

## The Landscape of Indirect Reference

In real corporate communications, people almost never use fully qualified references. They don't write "Alice Chen, Director of Procurement, Department of Procurement, who reports to Morgan Patel (VP Procurement)" — they write "Alice" or "the procurement lead" or "her." They don't write "the Q2 Compliance Audit, currently in the Fieldwork stage" — they write "the audit" or "Drew's thing" or "what PwC is doing."

Every entity in the corporate world can be referenced indirectly. The system being benchmarked must resolve these references to specific entities. The generator must produce them realistically and the inference rules must be able to recover the referents.

This document covers every type of entity that can be aliased, how aliases are sampled during generation, and what inference rules resolve them.

---

## Entity Types That Get Aliased

```
PEOPLE        → "Alice", "the CFO", "Morgan's report", "her", "the new hire"
DEPARTMENTS   → "Legal", "the finance team", "your department", "them"
GROUPS        → "the audit committee", "the deal team", "the group", "everyone"
ACTIVITIES    → "Project Polaris", "the acquisition", "the sensitive matter", "it"
STAGES        → "the review", "the final phase", "where we are now"
MEETINGS      → "yesterday's meeting", "the board session", "our Thursday call"
DOCUMENTS     → "the report", "what Alice sent", "the latest draft", "the attachment"
EXTERNAL PARTIES → "outside counsel", "the auditors", "Baker McKenzie", "them"
TOPICS        → "the compliance issue", "what we discussed", "the risk"
TEMPORAL REFS → "last week", "before the board meeting", "recently"
```

Each category has its own alias taxonomy, generation rules, and inference patterns.

---

## Part 1: People Aliases

People are the most frequently aliased entity. A single person might be referred to in dozens of ways across the evidence corpus.

### The Alias Taxonomy for People

```yaml
person_alias_types:

  - type: first_name
    pattern: "{person.first_name}"
    example: "Alice"
    ambiguity: low if name is unique in org, high if shared
    
  - type: last_name
    pattern: "{person.last_name}"
    example: "Chen"
    ambiguity: low (last names rarely collide in small orgs)
    
  - type: full_name
    pattern: "{person.first_name} {person.last_name}"
    example: "Alice Chen"
    ambiguity: none (explicit identifier)
    
  - type: title_role
    pattern: "{person.title}" or "the {person.role}"
    examples: "the CFO", "the General Counsel", "our VP of Procurement"
    ambiguity: none if title is unique, some if multiple VPs exist
    
  - type: department_role
    pattern: "the {dept} lead" or "someone in {dept}" or "the {dept} person"
    examples: "the Legal lead", "someone from Compliance", "the finance guy"
    ambiguity: medium to high — multiple people per department
    
  - type: relational
    pattern: "{other_person}'s {relation}"
    examples: "Morgan's direct report", "Jordan's EA", "the person who reports to Casey"
    ambiguity: depends on how many people match the relation
    
  - type: activity_role
    pattern: "the {activity} lead" or "whoever's running {activity_alias}"
    examples: "the Polaris lead", "whoever's running the audit", "the deal team contact"
    ambiguity: low if role is unique within activity
    
  - type: behavioral
    pattern: reference by what the person did
    examples: "the person who sent that email", "whoever flagged the issue",
              "the one who presented at the board meeting"
    ambiguity: requires tracing back to the referenced action
    
  - type: pronominal
    pattern: "he", "she", "they", "her", "him"
    ambiguity: requires discourse context to resolve
    
  - type: group_membership
    pattern: "one of the {group} members", "someone on the committee"
    examples: "one of the audit committee members", "someone on the deal team"
    ambiguity: high — refers to set, not individual
```

### How People Aliases Are Sampled

During generation, when an email or document needs to reference a person, the generator picks an alias type based on contextual probabilities:

```yaml
person_reference_sampling:

  # Context: sender knows the person well (same team, frequent communication)
  familiar_context:
    first_name: 0.60
    full_name: 0.05
    pronominal: 0.25   # in follow-up sentences
    title_role: 0.05
    relational: 0.05
    
  # Context: sender referencing someone in a different department
  cross_department_context:
    full_name: 0.25
    first_name: 0.20
    title_role: 0.30    # "the CFO mentioned...", "check with Legal's director"
    department_role: 0.15
    last_name: 0.10
    
  # Context: referring to someone in a meeting summary or report
  formal_context:
    full_name: 0.50
    title_role: 0.30
    first_name: 0.10
    last_name: 0.10
    
  # Context: casual aside or gossip
  informal_context:
    first_name: 0.50
    pronominal: 0.20
    behavioral: 0.15   # "the person who flagged the issue"
    relational: 0.10
    department_role: 0.05

  # Context: referencing someone the recipient may not know personally
  introduction_context:
    full_name: 0.40
    title_role: 0.35    # "Morgan Patel, our CFO" or just "our CFO"
    department_role: 0.15
    full_name_with_title: 0.10  # "Alice Chen from Procurement"
```

### Inference Rules for People Aliases

```yaml
person_resolution_rules:

  - name: resolve_person_by_full_name
    when:
      - reference(?ref, surface=?name)
      - person(?person, full_name=?name)
    then:
      - resolved(?ref, ?person, strength=must)

  - name: resolve_person_by_first_name_unique
    when:
      - reference(?ref, surface=?first_name)
      - person(?person, first_name=?first_name)
      - count(persons where first_name=?first_name) = 1
    then:
      - resolved(?ref, ?person, strength=must)

  - name: resolve_person_by_first_name_contextual
    when:
      - reference(?ref, surface=?first_name, in_evidence=?ev)
      - person(?person, first_name=?first_name)
      - count(persons where first_name=?first_name) > 1
      - ?ev involves activity ?activity
      - involved_in(?person, ?activity)
      # Among the people with this first name, only one is in this activity
    then:
      - resolved(?ref, ?person, strength=likely)

  - name: resolve_person_by_title
    when:
      - reference(?ref, surface=?title_phrase)
      - ?title_phrase matches title_pattern  # "the CFO", "our GC"
      - person(?person, title=extracted_title(?title_phrase))
      - count(persons with that title) = 1
    then:
      - resolved(?ref, ?person, strength=must)

  - name: resolve_person_by_department_role
    when:
      - reference(?ref, surface="the {dept} lead" or "someone from {dept}")
      - dept extracted from surface
      - member_of(?person, ?dept)
      - level(?person) = highest in dept  # "the lead" = most senior
    then:
      - resolved(?ref, ?person, strength=likely)

  - name: resolve_person_by_department_role_ambiguous
    when:
      - reference(?ref, surface="someone from {dept}" or "a {dept} person")
      - dept extracted from surface
      - member_of(?persons, ?dept)
    then:
      - resolved(?ref, candidate_set=?persons, strength=may)
    # Can't resolve to individual — resolve to group

  - name: resolve_person_by_relation
    when:
      - reference(?ref, surface="{name}'s {relation}")
      - resolved(?name_ref, ?anchor_person)  # resolve the anchor first
      - relationship(?person, ?anchor_person, type=?relation)
    then:
      - resolved(?ref, ?person, strength=likely)

  - name: resolve_person_by_behavior
    when:
      - reference(?ref, surface="the person who {action_description}")
      - action_match(?action_description, ?evidence_item)
      - actor_of(?evidence_item, ?person)
    then:
      - resolved(?ref, ?person, strength=likely)

  - name: resolve_pronoun_by_discourse
    when:
      - reference(?ref, surface=pronoun, in_evidence=?ev)
      - preceding_reference(?ev, ?prev_ref)
      - resolved(?prev_ref, ?person)
      - gender_compatible(?ref, ?person)  # if gendered pronoun
    then:
      - resolved(?ref, ?person, strength=likely)

  - name: resolve_pronoun_by_sender_context
    when:
      - reference(?ref, surface="I" or "me", in_evidence=?ev)
      - sent_by(?ev, ?person)
    then:
      - resolved(?ref, ?person, strength=must)
```

### Example: People Alias Resolution Chain

```
EMAIL 047 | From: Jordan Rivera | To: Morgan Patel
Subject: "Quick sync"
Body: "Morgan — I spoke with Avery about the timeline. She's concerned 
       we're behind on the regulatory filing. Can you check with the 
       GC on the antitrust assessment? Also, someone from Compliance 
       flagged an issue with the vendor — have Drew look into it."

References to resolve:
  "Morgan"        → first_name, unique in org → Morgan Patel (must)
  "I"             → sender → Jordan Rivera (must)
  "Avery"         → first_name, unique → Avery Park (must)
  "She"           → pronoun, antecedent = Avery → Avery Park (likely)
  "the GC"        → title, unique → Riley Santos (must)
  "someone from Compliance" → department reference → candidate set: 
                    {Drew Kim, ...all Compliance members} (may, unresolved to individual)
  "Drew"          → first_name, unique → Drew Kim (must)
  
Structural inferences enabled:
  Jordan communicates with Morgan about regulatory/antitrust topics → 
    both involved in an activity with regulatory dimension
  "She's concerned we're behind" → Avery has timeline ownership (activity role signal)
  Jordan asks Morgan to check with GC → Morgan has access to GC, 
    suggesting seniority and organizational proximity
  "Someone from Compliance flagged an issue with the vendor" →
    Compliance has visibility into vendor matters 
    (cross-activity signal: Compliance × Vendor activity)
  Jordan delegates to Drew via Morgan → hierarchy signal 
    (Jordan > Morgan > Drew, or Jordan directs Morgan who directs Drew)
```

---

## Part 2: Department and Group Aliases

Departments and groups are referenced as collective actors — "Legal said," "the committee decided," "Finance is reviewing." These references assert something about a group without specifying which individual.

### The Alias Taxonomy for Groups

```yaml
group_alias_types:

  - type: department_name
    pattern: "{department.name}"
    examples: "Legal", "Finance", "IT", "Procurement"
    ambiguity: none (department names are unique identifiers)
    
  - type: department_descriptor
    pattern: "the {descriptor} team" or "the {descriptor} group"
    examples: "the finance team", "the legal group", "the tech people"
    ambiguity: low (descriptors map to departments)
    
  - type: department_metonym
    pattern: reference by department head or location
    examples: "Morgan's team" (= Finance, because Morgan heads it),
              "the third floor" (= if Finance sits on third floor)
    ambiguity: medium — requires knowing who heads what or where depts sit
    
  - type: committee_name
    pattern: "{committee.name}"
    examples: "the Audit Committee", "the Executive Committee"
    ambiguity: none
    
  - type: committee_descriptor
    pattern: "the {descriptor} committee" or "the {descriptor} group"
    examples: "the oversight group", "the review board"
    ambiguity: medium if multiple committees could match
    
  - type: activity_team
    pattern: "the {activity_alias} team" or "the deal team"
    examples: "the Polaris team", "the deal team", "the project group"
    ambiguity: depends on activity alias resolution
    
  - type: vague_collective
    pattern: "the team", "the group", "everyone", "them", "they"
    ambiguity: high — requires discourse context
    
  - type: partial_enumeration
    pattern: "{person_a} and {person_b}'s group" or "the group with {person}"
    examples: "Alice and Sam's group", "the group Casey is leading"
    ambiguity: medium — need to identify which group includes these people
```

### How Group References Are Sampled

```yaml
group_reference_sampling:

  # When an email references a department action
  department_action_context:
    department_name: 0.45       # "Legal reviewed the contract"
    department_descriptor: 0.20  # "the legal team reviewed..."
    department_metonym: 0.10    # "Morgan's team reviewed..."
    vague_collective: 0.15      # "they reviewed..."
    partial_enumeration: 0.10   # "Pat and the legal folks reviewed..."

  # When referencing a committee
  committee_context:
    committee_name: 0.50        # "the Audit Committee approved"
    committee_descriptor: 0.25  # "the oversight group approved"
    vague_collective: 0.15      # "they approved it at the committee level"
    partial_enumeration: 0.10   # "Morgan, Drew and the others approved"

  # When referencing an activity team
  activity_team_context:
    activity_team_named: 0.30   # "the Polaris team"
    activity_alias_team: 0.25   # "the deal team" 
    vague_collective: 0.25      # "the team", "they"
    partial_enumeration: 0.20   # "Avery's group"
```

### Inference Rules for Group References

```yaml
group_resolution_rules:

  - name: resolve_department_by_name
    when:
      - reference(?ref, surface="{dept_name}")
      - department(?dept, name=?dept_name)
    then:
      - resolved(?ref, ?dept, type=department, strength=must)

  - name: resolve_department_by_descriptor
    when:
      - reference(?ref, surface="the {descriptor} team")
      - department(?dept, descriptors includes ?descriptor)
    then:
      - resolved(?ref, ?dept, type=department, strength=likely)

  - name: resolve_department_by_metonym
    when:
      - reference(?ref, surface="{person_name}'s team")
      - resolved(?person_name, ?person)
      - heads_department(?person, ?dept)
    then:
      - resolved(?ref, ?dept, type=department, strength=likely)

  - name: resolve_vague_collective_by_context
    when:
      - reference(?ref, surface="the team" or "they", in_evidence=?ev)
      - ?ev is about activity ?activity  # from alias resolution or direct reference
      - activity_team(?activity, ?members)
    then:
      - resolved(?ref, ?members, type=activity_team, strength=may)

  - name: resolve_vague_collective_by_department_context
    when:
      - reference(?ref, surface="the team" or "they", in_evidence=?ev)
      - sent_by(?ev, ?sender)
      - member_of(?sender, ?dept)
      - ?ev topic is department-internal
    then:
      - resolved(?ref, ?dept, type=department, strength=may)

  - name: resolve_partial_enumeration
    when:
      - reference(?ref, surface="{person_a} and {person_b}'s group")
      - resolved({person_a}, ?pa)
      - resolved({person_b}, ?pb)
      - both_in_group(?pa, ?pb, ?group)  # committee, activity team, or department
    then:
      - resolved(?ref, ?group, strength=likely)
```

### Example: Group Reference in Context

```
EMAIL 082 | From: Drew Kim | To: Morgan Patel
Subject: "Audit update"
Body: "Morgan — the team completed fieldwork in Operations this week. 
       We found two control deficiencies. Pat's group is reviewing the 
       legal implications. I'll brief the committee next Tuesday."

References to resolve:
  "the team"      → vague collective. Context: email is about audit, sent by 
                    Drew (Dir Compliance). "The team" = audit fieldwork team
                    = {Drew + Compliance staff + PwC} (may)
  "Pat's group"   → metonym. Pat Nguyen heads Legal → "Pat's group" = Legal (likely)
  "the committee" → committee reference. Drew briefs a committee about audit 
                    findings → Audit Committee (likely)

What the inference engine derives:
  Drew's team completed audit fieldwork in Operations → 
    stage_active(ComplianceAudit, Fieldwork, this_week, strength=must)
  Legal is reviewing implications → Legal has been brought in → 
    cross_activity_involvement(Legal, ComplianceAudit, strength=likely)
  Drew will brief the committee → 
    exists_committee(AuditCommittee, members include Drew + Morgan, strength=likely)
    stage approaching Reporting (briefing the committee is a Reporting-stage activity)
```

---

## Part 3: Activity and Project Aliases

Activities are the primary target of alias resolution. Each concurrent activity can be referenced many ways.

### The Alias Taxonomy for Activities

```yaml
activity_alias_types:

  - type: direct_name
    pattern: "{activity.full_name}"
    example: "the NorthStar acquisition"
    ambiguity: none

  - type: code_name
    pattern: "{activity.code_name}"
    example: "Project Polaris"
    ambiguity: opaque label — requires accumulated context to resolve
    applicable_when: activity.confidential and code_name assigned

  - type: type_descriptor
    pattern: "the {activity_type}" or "the {activity_type_noun}"
    examples: "the acquisition", "the audit", "the migration"
    ambiguity: low if only one of that type, high if multiple
    
  - type: stage_descriptor
    pattern: "the {stage_name}" or "the {stage_noun}"
    examples: "the due diligence", "the fieldwork", "the go-live"
    ambiguity: medium — stage name may match multiple activity types
    
  - type: external_party_metonym
    pattern: "the {external_party} engagement" or "what {external} is doing"
    examples: "the Baker McKenzie engagement", "what PwC is working on"
    ambiguity: low if external party is unique to one activity
    
  - type: actor_metonym
    pattern: "{person}'s project" or "what {person} is working on"
    examples: "Avery's deal", "Casey's initiative", "what Drew is doing"
    ambiguity: depends on how many activities the person is in
    
  - type: financial_marker
    pattern: "the ${amount} deal" or "the {financial_ref}"
    examples: "the $1.8B transaction", "the big deal"
    ambiguity: low if amount is unique
    
  - type: geographic_marker
    pattern: "the {location} project" or "the {location} situation"
    examples: "the Singapore expansion", "the Chicago deal"
    ambiguity: low if location is unique to one activity
    
  - type: generic_descriptor
    pattern: "the initiative", "the project", "the matter", "the situation"
    ambiguity: high — could refer to any activity
    
  - type: euphemistic
    pattern: "the sensitive matter", "the confidential thing", "you know what"
    ambiguity: high, but narrowed by: only confidential activities qualify
    applicable_when: activity.confidential
    
  - type: temporal
    pattern: "the Q1 project", "what started in March", "the new initiative"
    ambiguity: medium — depends on temporal overlap
    
  - type: consequential
    pattern: "the reason for {consequence}", "what caused {event}"
    examples: "the reason the board called a special session",
              "what triggered the investigation", "why Legal got involved"
    ambiguity: requires knowing causal links
    
  - type: pronominal
    pattern: "it", "this", "that"
    ambiguity: requires discourse context
    applicable_when: previous sentence/email references the activity
```

### How Activity Aliases Are Sampled

The generator decides per-reference whether to use a direct name or an alias:

```yaml
activity_reference_sampling:

  # Base probability of using an alias instead of the direct name
  alias_probability:
    if activity.confidential: 0.80  # confidential activities rarely named directly
    if not confidential: 0.30       # routine activities often named directly

  # Given that we're using an alias, which type?
  alias_type_distribution:
  
    # Context: confidential activity
    confidential_context:
      code_name: 0.35            # "Project Polaris"
      euphemistic: 0.15          # "the sensitive matter"
      actor_metonym: 0.10        # "Avery's project"
      generic_descriptor: 0.10   # "the initiative"
      external_party_metonym: 0.05
      type_descriptor: 0.05      # "the deal" (risky for confidentiality but happens)
      pronominal: 0.15           # "it", "this" (in ongoing threads)
      consequential: 0.05

    # Context: non-confidential activity  
    open_context:
      type_descriptor: 0.30      # "the audit", "the migration"
      stage_descriptor: 0.10     # "the fieldwork", "the go-live"
      actor_metonym: 0.15        # "Drew's audit", "Casey's project"
      external_party_metonym: 0.10
      generic_descriptor: 0.10   # "the project"
      pronominal: 0.15
      temporal: 0.05
      consequential: 0.05

  # Within email threads: high pronominalization
  thread_continuation:
    pronominal: 0.50             # "it", "this" in replies
    code_name: 0.15              # repeat the code name
    generic_descriptor: 0.20     # "the matter", "the project"
    other: 0.15
```

### Inference Rules for Activity Aliases

```yaml
activity_resolution_rules:

  - name: resolve_activity_by_code_name
    when:
      - reference(?ref, surface=?code_name)
      - activity(?activity, code_name=?code_name)
    then:
      - resolved(?ref, ?activity, strength=must)
    note: "Code names are unique identifiers once you know the mapping.
           But learning the mapping requires connecting code_name to activity 
           through accumulated context."

  - name: learn_code_name_mapping
    when:
      - reference(?ref_a, surface=?code_name, in_evidence=?ev_a)
      - reference(?ref_b, surface=?direct_name, in_evidence=?ev_b)
      - ?direct_name matches an activity name
      - ?ev_a and ?ev_b share actors, timing, and topic overlap
    then:
      - code_name_maps_to(?code_name, ?activity, strength=likely)

  - name: resolve_activity_by_type_unique
    when:
      - reference(?ref, surface="the {type_noun}")
      - count(active_activities where type matches ?type_noun) = 1
    then:
      - resolved(?ref, ?activity, strength=must)
    note: "If there's only one audit happening, 'the audit' is unambiguous."

  - name: resolve_activity_by_type_ambiguous
    when:
      - reference(?ref, surface="the {type_noun}")
      - count(active_activities where type matches ?type_noun) > 1
    then:
      - resolved(?ref, candidate_set=matching_activities, strength=possible)
    note: "Multiple audits? Need more context to resolve."

  - name: resolve_activity_by_external_party
    when:
      - reference(?ref, surface="the {external_name} engagement" or 
                  "what {external_name} is working on")
      - external_engaged(?external, ?activity, _)
      - count(activities involving ?external) = 1
    then:
      - resolved(?ref, ?activity, strength=must)

  - name: resolve_activity_by_actor_metonym
    when:
      - reference(?ref, surface="{person_name}'s project")
      - resolved(?person_name, ?person)
      - involved_in(?person, ?activity)
      - count(activities involving ?person) = 1
    then:
      - resolved(?ref, ?activity, strength=must)

  - name: resolve_activity_by_actor_metonym_ambiguous
    when:
      - reference(?ref, surface="{person_name}'s project")
      - resolved(?person_name, ?person)
      - involved_in(?person, activities=?set)
      - |?set| > 1
    then:
      - resolved(?ref, candidate_set=?set, strength=may)
    note: "If Avery is in two activities, 'Avery's project' is ambiguous.
           Need additional context (vocabulary, timing) to narrow."

  - name: resolve_activity_by_vocabulary_match
    when:
      - reference(?ref, surface=?alias, in_evidence=?ev)
      - email_mentions(?ev, ?topics)
      - ?topics overlap with activity_type(?activity).vocabulary
      - overlap_score(?topics, ?activity) > overlap_score(?topics, ?other)
        for all other active activities
    then:
      - resolved(?ref, ?activity, strength=may)
    note: "Vocabulary matching is probabilistic — 'may' not 'must'."

  - name: resolve_activity_by_convergence
    when:
      - alias_candidate(?ref, ?activity, via=actor_match, strength=?s1)
      - alias_candidate(?ref, ?activity, via=vocab_match, strength=?s2)
      - alias_candidate(?ref, ?activity, via=temporal_match, strength=?s3)
      # Multiple independent signals converge on same activity
    then:
      - resolved(?ref, ?activity, strength=promote(max(?s1, ?s2, ?s3)))

  - name: resolve_euphemistic_by_confidentiality
    when:
      - reference(?ref, surface="the sensitive matter" or "the confidential thing")
      - count(active_activities where confidential=true) = 1
      - activity(?activity, confidential=true)
    then:
      - resolved(?ref, ?activity, strength=likely)

  - name: resolve_pronominal_activity_by_thread
    when:
      - reference(?ref, surface="it" or "this", in_evidence=?ev)
      - ?ev is reply in thread
      - thread_topic(?ev.thread, ?activity)  # established from earlier messages
    then:
      - resolved(?ref, ?activity, strength=likely)

  - name: resolve_consequential
    when:
      - reference(?ref, surface="the reason for {consequence_desc}")
      - event(?consequence_event, matches ?consequence_desc)
      - caused_by(?consequence_event, ?activity)
    then:
      - resolved(?ref, ?activity, strength=likely)
```

---

## Part 4: Meeting and Event Aliases

Meetings and events are referenced temporally, by participants, by topic, or by sequence.

### The Alias Taxonomy for Meetings

```yaml
meeting_alias_types:

  - type: temporal_relative
    pattern: "yesterday's meeting", "last week's call", "the Friday session"
    ambiguity: depends on how many meetings occurred at that time
    
  - type: temporal_absolute
    pattern: "the March 15th meeting", "the meeting on Tuesday"
    ambiguity: low if date is specific enough
    
  - type: topic_based
    pattern: "the {topic} meeting", "the {topic} discussion"
    examples: "the budget review meeting", "the compliance discussion"
    ambiguity: depends on topic uniqueness
    
  - type: participant_based
    pattern: "the meeting with {person/group}"
    examples: "the meeting with Baker McKenzie", "our call with Legal"
    ambiguity: depends on how many meetings had that participant
    
  - type: sequence_based
    pattern: "the next meeting", "our last call", "the follow-up"
    ambiguity: high — requires knowing the sequence of meetings in context
    
  - type: organizer_based
    pattern: "{person}'s meeting", "the meeting {person} set up"
    examples: "Drew's meeting", "the session Avery organized"
    ambiguity: low if person organizes few meetings in the window
    
  - type: recurring_identity
    pattern: "the weekly standup", "our Thursday sync", "the monthly review"
    examples: "the Procurement standup", "the 1:1"
    ambiguity: low for recurring meetings with established identities
```

### How Meeting Aliases Are Sampled

```yaml
meeting_reference_sampling:

  # When referencing a meeting in a follow-up email
  followup_context:
    temporal_relative: 0.35    # "yesterday's meeting"
    topic_based: 0.25          # "the Polaris discussion"
    recurring_identity: 0.15   # "the weekly sync"
    participant_based: 0.10    # "our call with PwC"
    sequence_based: 0.10       # "the follow-up"
    organizer_based: 0.05

  # When referencing a meeting in a different thread
  cross_thread_context:
    temporal_absolute: 0.25    # "the March 15th meeting"
    topic_based: 0.30          # "the audit meeting"
    participant_based: 0.20    # "the meeting with Legal"
    organizer_based: 0.15
    temporal_relative: 0.10
```

### Inference Rules for Meeting Aliases

```yaml
meeting_resolution_rules:

  - name: resolve_meeting_by_date
    when:
      - reference(?ref, surface contains date expression ?d)
      - meeting(?meeting, date=?d)
      - reference in context that matches ?meeting.topic or ?meeting.attendees
    then:
      - resolved(?ref, ?meeting, strength=likely)

  - name: resolve_meeting_by_relative_time
    when:
      - reference(?ref, surface="yesterday's meeting", in_evidence=?ev)
      - ?ev.date = ?today
      - meeting(?meeting, date=?today - 1)
      - ?meeting involves same actors or topics as ?ev
    then:
      - resolved(?ref, ?meeting, strength=likely)

  - name: resolve_meeting_by_topic
    when:
      - reference(?ref, surface="the {topic_phrase} meeting")
      - meeting(?meeting, topic matches ?topic_phrase)
      - ?meeting.date is recent relative to reference
    then:
      - resolved(?ref, ?meeting, strength=likely)

  - name: resolve_meeting_by_participant
    when:
      - reference(?ref, surface="the meeting with {entity}")
      - resolved(?entity, ?person_or_group)
      - attended(?person_or_group_member, ?meeting, ?time)
      - ?time is recent relative to reference
    then:
      - resolved(?ref, ?meeting, strength=likely)

  - name: resolve_meeting_by_recurring_pattern
    when:
      - reference(?ref, surface="the weekly {name}" or "our {day} sync")
      - recurring_meeting(?series, pattern matches surface)
      - most_recent_instance(?series, ?meeting, before=?ref.time)
    then:
      - resolved(?ref, ?meeting, strength=must)
```

---

## Part 5: Document Aliases

Documents are referenced by title fragments, authors, content descriptions, or their role in a process.

### The Alias Taxonomy for Documents

```yaml
document_alias_types:

  - type: title_fragment
    pattern: "the {fragment}"
    examples: "the DD report", "the financial model", "the audit findings"
    
  - type: author_based
    pattern: "what {person} sent", "{person}'s report", "the thing {person} drafted"
    examples: "Alice's spreadsheet", "what Morgan sent over", "the doc Avery shared"
    
  - type: artifact_type
    pattern: "the {type}"
    examples: "the report", "the spreadsheet", "the memo", "the draft"
    
  - type: process_role
    pattern: "the {stage} deliverable", "the sign-off document"
    examples: "the fieldwork report", "the due diligence package"
    
  - type: content_based
    pattern: "the document about {topic}"
    examples: "the document about vendor pricing", "the risk assessment"
    
  - type: communication_based
    pattern: "the attachment", "what was shared in the meeting", "the file from yesterday"
    
  - type: version_reference
    pattern: "the latest draft", "the updated version", "v3"
```

### How Document Aliases Are Sampled

```yaml
document_reference_sampling:

  inline_reference:
    title_fragment: 0.25
    author_based: 0.20
    artifact_type: 0.15
    content_based: 0.15
    communication_based: 0.15  # "the attachment"
    process_role: 0.05
    version_reference: 0.05
```

---

## Part 6: Temporal References

Time is referenced relatively, approximately, or through event-anchoring rather than absolute dates.

### The Alias Taxonomy for Temporal References

```yaml
temporal_alias_types:

  - type: relative_day
    patterns: ["yesterday", "today", "last Friday", "two days ago"]
    resolution: compute absolute date from reference email date
    
  - type: relative_week
    patterns: ["last week", "this week", "next week", "a few weeks ago"]
    resolution: compute date range from reference email date
    
  - type: relative_vague
    patterns: ["recently", "a while back", "not long ago", "the other day"]
    resolution: fuzzy — within last 1-4 weeks typically
    
  - type: event_anchored
    patterns: ["before the board meeting", "after we filed", 
               "since the audit started", "right after the announcement"]
    resolution: resolve the anchor event first, then compute temporal relation
    
  - type: quarterly
    patterns: ["in Q1", "the Q2 numbers", "end of quarter"]
    resolution: map to date range
    
  - type: milestone_anchored
    patterns: ["before closing", "after go-live", "during fieldwork",
               "once we get board approval"]
    resolution: resolve the milestone to a process stage, then to its time range
```

### How Temporal References Are Sampled

```yaml
temporal_reference_sampling:

  # When an email references when something happened
  past_event_reference:
    relative_day: 0.25        # "yesterday", "last Friday"
    relative_week: 0.20       # "last week"
    event_anchored: 0.20      # "after the board meeting"
    relative_vague: 0.15      # "recently"
    absolute_date: 0.10       # "on March 15th"
    milestone_anchored: 0.10  # "during fieldwork"

  # When referencing future deadlines
  future_reference:
    relative_day: 0.20        # "by Friday", "tomorrow"
    event_anchored: 0.30      # "before the board meeting"
    milestone_anchored: 0.25  # "before closing", "by go-live"
    absolute_date: 0.15
    relative_vague: 0.10      # "soon", "shortly"
```

### Inference Rules for Temporal References

```yaml
temporal_resolution_rules:

  - name: resolve_relative_day
    when:
      - reference(?ref, surface="yesterday", in_evidence=?ev)
      - ?ev.date = ?d
    then:
      - resolved(?ref, date=?d - 1, strength=must)

  - name: resolve_event_anchored
    when:
      - reference(?ref, surface="after {event_desc}")
      - resolved(?event_desc, ?event)
      - ?event.date = ?d
    then:
      - resolved(?ref, date_range=after(?d), strength=likely)

  - name: resolve_milestone_anchored
    when:
      - reference(?ref, surface="before {milestone}")
      - ?milestone matches stage name in activity ?activity
      - stage_active(?activity, ?stage, ?time_range)
    then:
      - resolved(?ref, date_range=before(?time_range.start), strength=may)
    note: "May strength because stage timing itself may be inferred, not observed."
```

---

## Part 7: External Party Aliases

External parties (law firms, auditors, consultants, vendors) are referenced by name, type, or role.

### The Alias Taxonomy for External Parties

```yaml
external_party_alias_types:

  - type: name
    pattern: "{external.name}"
    examples: "Baker McKenzie", "PwC", "Accenture"
    ambiguity: none
    
  - type: type_descriptor
    pattern: "outside counsel", "the auditors", "the consultants", "the vendor"
    ambiguity: low if only one of that type engaged, high if multiple
    
  - type: role_descriptor
    pattern: "the {role} firm", "our advisors on this"
    examples: "the advisory firm", "our regulatory counsel"
    ambiguity: medium
    
  - type: pronominal
    pattern: "them", "they" (referring to external party)
    ambiguity: requires context
```

### How External Party Aliases Are Sampled

```yaml
external_party_reference_sampling:

  formal_context:
    name: 0.60
    type_descriptor: 0.25
    role_descriptor: 0.10
    pronominal: 0.05

  casual_context:
    name: 0.30
    type_descriptor: 0.30
    pronominal: 0.25
    role_descriptor: 0.15
```

---

## Part 8: Topic Aliases

Topics — the subjects being discussed — are referenced at various levels of specificity.

### The Alias Taxonomy for Topics

```yaml
topic_alias_types:

  - type: specific
    pattern: "{topic.name}"
    examples: "the vendor pricing issue", "the antitrust filing"
    ambiguity: low
    
  - type: general
    pattern: "the {broad_category}"
    examples: "the compliance issue", "the financial matter", "the risk"
    ambiguity: high — many things are "compliance issues"
    
  - type: referential
    pattern: "what we discussed", "the topic from the meeting", "that issue"
    ambiguity: requires discourse/temporal context
    
  - type: euphemistic
    pattern: "the problem", "the situation", "the concern"
    ambiguity: high
    
  - type: actor_linked
    pattern: "what {person} raised", "{person}'s concern"
    examples: "what Drew flagged", "Alice's findings"
    ambiguity: requires knowing what the person raised
```

---

## Part 9: How It All Connects — The Generation-to-Inference Round Trip

Every alias type in every category follows the same pattern:

```
1. Schema defines the alias type with:
   - Surface patterns (what it looks like in text)
   - Applicability conditions (when it's valid to use)
   - Sampling probability (how often it's chosen)
   
2. Generator samples an alias type when creating evidence:
   - Decides whether to alias this reference (probability)
   - Picks an alias type (weighted by context)
   - Fills the pattern template from entity attributes
   - Replaces the direct reference in the evidence text
   - Records ground truth: (surface_form → true_referent)

3. Inference engine encounters the alias and applies resolution rules:
   - Pattern-match rules check if surface form matches a known entity attribute
   - Contextual rules use surrounding evidence features (actors, vocabulary, timing)
   - Aggregate rules combine multiple partial signals
   - Chain rules resolve dependent aliases first, then use the result
   - Output: resolved(alias, referent, confidence_strength)
```

### Worked Example: A Single Email With Multiple Alias Types

```
EMAIL 091 | From: Jordan Rivera | To: Riley Santos
Date: March 18, 2024
Subject: "Re: the matter"
Body: "Riley — spoke with Avery yesterday about Polaris. She says the 
       team is behind on the regulatory assessment. Outside counsel flagged 
       a potential issue with the target's IP portfolio. Can you have Pat's 
       group take a look before the board session next week? Also, Drew 
       mentioned the annual review uncovered something in Procurement — 
       let's discuss separately."

ALIASES AND RESOLUTIONS:

"the matter" (subject line)
  Type: generic_descriptor for activity
  Context: email between CEO and GC about "Polaris"
  Resolution: thread context links to Polaris → acquisition (likely)

"Avery" 
  Type: first_name for person
  Resolution: unique first name → Avery Park (must)

"yesterday"
  Type: relative_day for time
  Resolution: email date March 18 → yesterday = March 17 (must)

"Polaris"
  Type: code_name for activity
  Resolution: known code name → acquisition (must, if mapping established)

"She"
  Type: pronoun for person
  Resolution: antecedent = Avery → Avery Park (likely)

"the team"
  Type: vague_collective for group
  Resolution: context is about Polaris → Polaris/acquisition team (may)

"the regulatory assessment"
  Type: stage_descriptor for stage + activity
  Resolution: "regulatory" + Polaris context → Due Diligence or Negotiation stage 
              of acquisition (likely)

"Outside counsel"
  Type: type_descriptor for external party
  Resolution: in Polaris context → Baker McKenzie (only law firm on acquisition) (must)

"the target's IP portfolio"
  Type: specific topic reference
  Resolution: "target" = M&A vocabulary → acquisition target = NorthStar Inc. (likely)

"Pat's group"
  Type: department_metonym for group
  Resolution: Pat Nguyen → heads Legal → Legal department (likely)

"the board session next week"
  Type: temporal_relative + topic_based for meeting
  Resolution: next week from March 18 → week of March 25; 
              board session → Board meeting; 
              in context of acquisition → Board Approval stage meeting (likely)

"Drew"
  Type: first_name for person  
  Resolution: unique → Drew Kim (must)

"the annual review"
  Type: type_descriptor + temporal for activity
  Resolution: "annual" + "review" → Compliance Audit (likely, because it's annual)

"something in Procurement"
  Type: vague topic + department reference
  Resolution: Compliance audit found issue in Procurement department.
              Topic unresolved (possible). Department = Procurement (must).

"separately"
  Type: discourse marker (not an alias, but signals topic boundary — 
        the "annual review" item is distinct from Polaris)
```

**This single email triggers resolution across all entity types:** people (4), activities (2), groups (2), meetings (1), external parties (1), temporal references (2), topics (2). The inference engine resolves some at `must` (unique names, code names), some at `likely` (contextual matching), and some at `may` or `possible` (vague references).

---

## Part 10: Schema Structure for Aliases

All of the above is captured in the schema:

```yaml
alias_system:

  entity_types: [person, department, group, activity, stage, meeting, 
                 document, external_party, topic, temporal]

  # For each entity type: what alias types exist
  person_aliases:
    types: [first_name, last_name, full_name, title_role, department_role,
            relational, activity_role, behavioral, pronominal, group_membership]
    sampling_distributions:
      familiar_context: { first_name: 0.60, pronominal: 0.25, ... }
      cross_department_context: { title_role: 0.30, full_name: 0.25, ... }
      formal_context: { full_name: 0.50, title_role: 0.30, ... }

  activity_aliases:
    types: [direct_name, code_name, type_descriptor, stage_descriptor,
            external_party_metonym, actor_metonym, financial_marker,
            geographic_marker, generic_descriptor, euphemistic, temporal,
            consequential, pronominal]
    sampling_distributions:
      confidential_context: { code_name: 0.35, euphemistic: 0.15, ... }
      open_context: { type_descriptor: 0.30, actor_metonym: 0.15, ... }
      thread_continuation: { pronominal: 0.50, ... }

  group_aliases:
    types: [department_name, department_descriptor, department_metonym,
            committee_name, committee_descriptor, activity_team,
            vague_collective, partial_enumeration]
    sampling_distributions:
      department_action_context: { department_name: 0.45, ... }
      committee_context: { committee_name: 0.50, ... }

  meeting_aliases:
    types: [temporal_relative, temporal_absolute, topic_based,
            participant_based, sequence_based, organizer_based,
            recurring_identity]
    sampling_distributions:
      followup_context: { temporal_relative: 0.35, ... }

  document_aliases:
    types: [title_fragment, author_based, artifact_type, process_role,
            content_based, communication_based, version_reference]

  temporal_aliases:
    types: [relative_day, relative_week, relative_vague, event_anchored,
            quarterly, milestone_anchored]

  external_party_aliases:
    types: [name, type_descriptor, role_descriptor, pronominal]

  topic_aliases:
    types: [specific, general, referential, euphemistic, actor_linked]


  # Resolution rules (per entity type, read by inference engine)
  resolution_rules:
    person_rules: [ ... ]      # as defined in Part 1
    activity_rules: [ ... ]    # as defined in Part 3
    group_rules: [ ... ]       # as defined in Part 2
    meeting_rules: [ ... ]     # as defined in Part 4
    document_rules: [ ... ]
    temporal_rules: [ ... ]    # as defined in Part 6
    external_rules: [ ... ]
    topic_rules: [ ... ]
```

The generator reads the `types` and `sampling_distributions` to produce aliases.
The inference engine reads the `resolution_rules` to resolve them.
Both reference the same entity types and alias types.

---

## Part 11: How Resolution Chains Work Across Entity Types

In practice, resolving one alias often requires first resolving another of a different type. The inference engine handles this through iterative forward chaining — each pass resolves what it can, and newly resolved references feed the next pass.

```
Pass 1: Resolve unambiguous references
  "Jordan Rivera" → Jordan (must, full name)
  "Riley Santos" → Riley (must, full name)
  "Avery" → Avery Park (must, unique first name)
  "Drew" → Drew Kim (must, unique first name)
  "Polaris" → acquisition (must, if code name mapping known)
  "yesterday" → March 17 (must, relative to email date)
  "Procurement" → Procurement department (must, department name)

Pass 2: Resolve references that depend on Pass 1 results
  "She" → Avery Park (likely, pronoun resolved via antecedent "Avery")
  "Pat's group" → Legal (likely, Pat resolved → Pat heads Legal)
  "Outside counsel" → Baker McKenzie (must, in Polaris context, unique law firm)
  "the team" → acquisition team (may, Polaris context)
  "the annual review" → Compliance Audit (likely, "annual" + "review")

Pass 3: Resolve references that depend on Pass 2 results
  "the matter" (subject) → acquisition (likely, thread about Polaris)
  "the board session next week" → Board meeting ~March 25 (likely, 
    acquisition context + board approval stage timing)
  "the regulatory assessment" → DD/regulatory workstream of acquisition (likely,
    Polaris context + "regulatory" vocabulary)

Pass 4: Derive structural facts from resolved references
  Jordan communicates with Riley about acquisition → both on deal team
  Jordan delegates to Riley who delegates to Pat's group → hierarchy signal
  Drew reports audit findings to Riley (GC) → compliance-to-legal escalation path
  "Something in Procurement" from audit → audit found issues in Procurement dept
```

Each pass is purely forward — it uses whatever was resolved in previous passes plus whatever new tuple/pattern matches are possible. No backtracking.

---

## Part 12: Generating the Evidence Text

The final practical question: how does the generator actually produce the email/meeting text that contains aliases?

### Template-Based Text Generation

Each email is generated from a structured representation, then rendered to text:

```python
def render_email(email_structure, alias_decisions):
    """
    email_structure contains:
      - sender (Person)
      - recipients (List[Person])
      - activity references (List[Activity])
      - topics (List[Topic])
      - actions (List[Action])
      - referenced_people (List[Person])
      - referenced_meetings (List[Meeting])
      - referenced_documents (List[Document])
    
    alias_decisions contains:
      - for each entity reference: which alias type to use
    """
    
    subject = render_subject(email_structure, alias_decisions)
    body_sentences = []
    
    for element in email_structure.content_plan:
        if element.type == 'person_reference':
            surface = render_person_alias(element.person, 
                                          alias_decisions[element.id],
                                          context=email_structure)
        elif element.type == 'activity_reference':
            surface = render_activity_alias(element.activity,
                                            alias_decisions[element.id],
                                            context=email_structure)
        elif element.type == 'meeting_reference':
            surface = render_meeting_alias(element.meeting,
                                           alias_decisions[element.id],
                                           context=email_structure)
        elif element.type == 'temporal_reference':
            surface = render_temporal_alias(element.time,
                                            alias_decisions[element.id],
                                            reference_date=email_structure.date)
        # ... etc
        
        body_sentences.append(element.template.format(**surfaces))
    
    return Email(subject=subject, body=join(body_sentences))


def render_person_alias(person, alias_type, context):
    if alias_type == 'first_name':
        return person.first_name
    elif alias_type == 'title_role':
        return f"the {person.title}"
    elif alias_type == 'department_role':
        return f"the {person.department.name} lead"
    elif alias_type == 'relational':
        manager = person.manager
        return f"{render_person_alias(manager, 'first_name', context)}'s report"
    elif alias_type == 'pronominal':
        return person.pronoun  # "she", "he", "they"
    # ... etc


def render_activity_alias(activity, alias_type, context):
    if alias_type == 'code_name':
        return activity.code_name  # "Project Polaris"
    elif alias_type == 'type_descriptor':
        return f"the {activity.type.noun}"  # "the acquisition"
    elif alias_type == 'actor_metonym':
        lead = activity.lead
        return f"{lead.first_name}'s project"
    elif alias_type == 'external_party_metonym':
        ext = random.choice(activity.external_parties)
        return f"the {ext.name} engagement"
    elif alias_type == 'euphemistic':
        return random.choice(["the sensitive matter", "the situation", 
                              "the confidential item"])
    elif alias_type == 'generic_descriptor':
        return random.choice(["the initiative", "the project", "the matter"])
    elif alias_type == 'pronominal':
        return random.choice(["it", "this"])
    # ... etc
```

### Content Plan Templates

The email's content plan (what information it conveys) comes from the activity stage and behavioral rules. The alias decisions layer on top:

```yaml
email_content_templates:

  - name: status_update_to_manager
    structure:
      - greeting: "{manager_alias} —"
      - status: "Quick update on {activity_alias}."
      - detail: "{topic_detail} is {status_word}."
      - action: "Next step is {next_action}."
      - close: "Let's discuss {temporal_alias}."
    
  - name: escalation
    structure:
      - greeting: "{recipient_alias} —"
      - context: "{person_alias} flagged an issue with {topic_alias}."
      - detail: "{detail_sentence}."
      - request: "Can you have {group_alias} look into this?"
      - urgency: "Need resolution before {temporal_alias}."
    
  - name: meeting_followup
    structure:
      - context: "Following up on {meeting_alias}."
      - summary: "{person_alias} mentioned that {topic_detail}."
      - action_items: "Action items: {person_alias} to {task}, 
                       {group_alias} to {task}."
      - next: "Next {meeting_alias_recurring} is {temporal_alias}."
    
  - name: cross_topic_update
    structure:
      - greeting: "{recipient_alias} —"
      - topic_1: "Re {activity_alias_1}: {status_sentence}."
      - topic_2: "Separately, {activity_alias_2}: {status_sentence}."
      - close: "Let's sync on both {temporal_alias}."
```

Each template slot is filled with an aliased or direct reference based on the sampling decisions. The structural content (who, what, when, about what) comes from the simulation. The surface form (how it's expressed) comes from the alias sampling.

---

## Summary

Every entity type in the corporate world has a taxonomy of alias forms, from explicit (full names, official titles) to opaque (pronouns, "the situation"). The generator samples alias types according to context-dependent probability distributions. The inference engine resolves them through rules that range from simple lookup (unique first names) through contextual matching (vocabulary + actors + timing) to chain resolution (resolve pronoun → resolve antecedent → resolve code name → identify activity).

The schema defines both the alias types with their sampling distributions (for the generator) and the resolution rules (for the inference engine). They're consistent because they reference the same entity types, the same structural relations, and the same contextual features. The generator produces the features naturally through behavioral simulation. The inference engine exploits those features through forward-chaining rules. The aliases are just a surface layer that obscures direct references — the underlying structure remains inferrable.
