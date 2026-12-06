# FLAG overlays — PRM 2

Git `57014fe1` · `prm_flag_prompt_focus.FLAG_PROMPT_FOCUS`

Inserted as `## SEGMENT [FLAG]` (or critic FLAG slices) when this `dtp_flag` is locked.

## `additional_therapy_synergistic`

Clinical focus: Synergistic adjunct must coexist with linked therapy.

### detection_critic

```text
FLAG-SPECIFIC detection critic (additional_therapy_synergistic):
- Clinical focus: Synergistic/additive companion that must coexist with linked agents
  (mechanism complementarity), not a refractory escalation add alone, and not a second
  distinct-role gap after history/regimen already covers another role (that is
  needs_distinct_role_adjunct_add).
- Set logic_error if the proposed path would make linked agents redundant (replace/combine),
  or if the real issue is dose intensification of an existing agent (PRM 4 defer).
```

### actor_addendum

```text
Add a coexist synergistic adjunct only; do not add a product that would make linked agents redundant.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (additional_therapy_synergistic):
- Clinical focus: Synergistic coexist add.
- Coverage: fail if linked agents are stopped or superseded by the add.
```

### recommendation_safety

```text
FLAG safety (additional_therapy_synergistic):
- Fail when the new agent shares the same pharmacologic mechanism/class as a prior add
  this run without an authoritative combination protocol (compounding effects).
```

## `condition_requires_initiation`

Clinical focus: Active condition with zero regimen agents for that problem.

### detection_critic

```text
FLAG-SPECIFIC detection critic (condition_requires_initiation):
- Clinical focus: Active condition with **zero** regimen agents.
- Accept when the condition needs drug initiation and no agent is on the provisional regimen.
- Set logic_error if linked agents already exist (use adjunct/escalation flags instead).
```

### actor_addendum

```text
Add — initiate therapy only when the condition has no agent on the provisional regimen.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (condition_requires_initiation):
- Clinical focus: True initiation.
- Coverage: fail if an active covering agent for the HP already exists on the chart.
```

## `escalation_belongs_on_existing_agent`

Clinical focus: No uncovered class/role to acquire — do not add (linked-agent intensity is out of PRM 2 scope).

### detection_critic

```text
FLAG-SPECIFIC detection critic (escalation_belongs_on_existing_agent):
- Clinical focus: No missing treatment/synergy role for this health problem; any residual
  gap is intensity of an already-linked agent (not PRM 2 acquisition).
- VALID phase-1 stop (action none). Do not set logic_error merely because symptoms persist.
- Set logic_error if used to dodge a clearly needed new-agent / missing-class / synergistic add.
```

### actor_addendum

```text
No PRM 2 add — no uncovered acquisition need for this health problem.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (escalation_belongs_on_existing_agent):
- Phase-2 should not run for this flag; if a candidate appears, fail coverage.
```

## `needs_adjunct_escalation_add`

Clinical focus: Guideline adjunct must coexist with linked therapy; must not supersede it.

### detection_critic

```text
FLAG-SPECIFIC detection critic (needs_adjunct_escalation_add):
- Clinical focus: Escalation/adjunct add for inadequate response — must coexist; must not
  supersede linked agents.
- Accept when refractory/escalation criteria support adding a distinct adjunct alongside
  linked therapy and recommendation history does **not** already cover a different adjunct
  role for this health problem (not a synergistic companion-of-choice alone — that may be
  additional_therapy_synergistic; not a second distinct-role gap after partial coverage —
  that is needs_distinct_role_adjunct_add).
- Set logic_error if the intent is to replace/stop linked agents or only intensify dose (defer).
```

### actor_addendum

```text
Add an adjunct that must coexist with linked agents; do not supersede or replace them.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (needs_adjunct_escalation_add):
- Clinical focus: Coexist adjunct.
- Coverage: fail if the plan stops or replaces linked agents rather than adding alongside.
```

### recommendation_safety

```text
FLAG safety (needs_adjunct_escalation_add):
- Fail redundant spectrum / nephrotoxic stacking (e.g. aminoglycoside add when a broader
  β-lactam consolidate is present or pending, or adding a nephrotoxin atop an existing
  nephrotoxic anti-infective stack in documented renal impairment).
- Fail when the adjunct shares the same pharmacologic mechanism/class as a prior add this run
  without an authoritative combination protocol.
```

## `needs_distinct_role_adjunct_add`

Clinical focus: A different therapeutic role remains after partial role coverage.

### detection_critic

```text
FLAG-SPECIFIC detection critic (needs_distinct_role_adjunct_add):
- Clinical focus: Provisional regimen and/or RECOMMENDATION HISTORY already cover one
  therapeutic role for this health problem, and a **different** role or distinct
  pharmacologic mechanism adjunct remains guideline-indicated and chart-supported.
- Accept only when the proposed gap is a distinct role/mechanism — not same-role stacking,
  not dose intensification (PRM 4), and not product replacement after failure (PRM 3).
- Set logic_error if history/regimen do not establish prior role coverage (use
  needs_adjunct_escalation_add or additional_therapy_synergistic instead), or if the
  remaining gap is the same role/mechanism already covered.
```

### actor_addendum

```text
Add a coexist adjunct for a different therapeutic role than agents already covering this health problem; do not stack the same role or same mechanism/class.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (needs_distinct_role_adjunct_add):
- Clinical focus: Distinct-role coexist adjunct after partial coverage.
- Coverage: fail if the plan stops or replaces linked agents, or adds an agent that serves
  the same therapeutic role / same pharmacologic mechanism already covered in history or
  on the provisional regimen without an authoritative combination protocol.
```

### recommendation_safety

```text
FLAG safety (needs_distinct_role_adjunct_add):
- Fail same-role or same-mechanism/class stacking relative to recommendation history or
  provisional regimen agents for this health problem.
- Fail when cumulative interaction/adverse-effect risk or a chart contraindication makes
  any further add unsafe (that belongs to no_safe_additional_therapy, not this flag).
```

## `no_safe_additional_therapy`

Clinical focus: No further agent can be added safely now.

### detection_critic

```text
FLAG-SPECIFIC detection critic (no_safe_additional_therapy):
- Clinical focus: Cumulative risk, contraindication, or compounding same-mechanism
  pharmacology without a guideline-backed combination protocol.
- VALID phase-1 stop when those criteria hold. Do not set logic_error merely because symptoms persist.
- Unobserved response to a prior accepted add, or history wording that it “resolved” the
  problem, is **not** sufficient for this flag when a distinct therapeutic role / distinct
  pharmacologic mechanism remains guideline-indicated and chart-supported — prefer
  ``needs_distinct_role_adjunct_add``. Prefer ``none`` only when goals are met or no distinct
  uncovered role remains — not as a substitute for this scope-exit.
- Set logic_error if a clearly safe, in-scope add is available and unexplained.
- Set logic_error when no_safe_additional_therapy is chosen **solely** because recommendation
  history is non-empty, or **solely** because PRM 1 discontinued or merged a line (duplicate
  cleanup / unnecessary stop / regimen simplification), while a distinct in-scope add remains
  chart-supported. PRM 1 cleanup is not therapeutic escalation and does not close a PRM 2
  adequacy gap by itself.
```

### actor_addendum

```text
No PRM 2 add — no additional agent is safe or justified now (cumulative risk, contraindication, or compounding same-mechanism pharmacology without a guideline-backed combination protocol); record the unresolved problem and stop.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (no_safe_additional_therapy):
- Phase-2 should not run; fail if an add is proposed under this scope-exit flag.
```

## `preventive_therapy_required`

Clinical focus: Prevention-protocol health problem requires preventive pharmacotherapy.

### detection_critic

```text
FLAG-SPECIFIC detection critic (preventive_therapy_required):
- Clinical focus: Prevention-protocol HP needs preventive drug therapy.
- Accept only for prevention-protocol problems; set logic_error if applied to acute treatment HPs.
```

### actor_addendum

```text
Add — initiate required preventive pharmacotherapy.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (preventive_therapy_required):
- Clinical focus: Preventive initiation.
- Coverage: new agent should address the prevention protocol; fail if unrelated treatment drug.
```

## `problem_due_to_adverse_reaction`

Clinical focus: Problem from current therapy without a safe missing-need add — do not add here.

### detection_critic

```text
FLAG-SPECIFIC detection critic (problem_due_to_adverse_reaction):
- Clinical focus: Unresolved problem caused/worsened by current therapy, and no safe
  missing-need add is indicated for this health problem now.
- VALID phase-1 stop (not a deferral). Set logic_error if used when an uncovered
  pharmacologic need clearly remains and a safe add is chart-supported — prefer an
  add-oriented cause instead.
```

### actor_addendum

```text
No PRM 2 add — ADR-dominated without a safe missing-need acquisition.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (problem_due_to_adverse_reaction):
- Phase-2 should not run; fail if an add is proposed under this scope-exit flag.
```

## `substitution_after_failure`

Clinical focus: Add needed coverage after documented failure of a linked agent.

### detection_critic

```text
FLAG-SPECIFIC detection critic (substitution_after_failure):
- Clinical focus: Linked agent failed or has inadequate spectrum/effect AND an uncovered
  pharmacologic need remains (new class, combination role, or coexist coverage).
- This is an actionable add cause. Set logic_error if used when no failure/inadequacy is
  chart-supported, or when no uncovered acquisition need remains (prefer none /
  no_safe_additional_therapy / escalation_belongs_on_existing_agent).
```

### actor_addendum

```text
Add the missing/needed agent for the uncovered role after failure; med-scoped PRMs may later discontinue or replace the failed line.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (substitution_after_failure):
- Coverage: fail if the plan is empty when a chart-supported missing agent exists.
- Coverage: fail if the plan only intensifies dose/frequency of the failed agent without
  introducing needed coverage for an uncovered role.
- The add may coexist with the failed line; do not require an in-wave replace/discontinue.
```
