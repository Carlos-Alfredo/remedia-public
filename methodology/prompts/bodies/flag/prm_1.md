# FLAG overlays — PRM 1

Git `57014fe1` · `prm_flag_prompt_focus.FLAG_PROMPT_FOCUS`

Inserted as `## SEGMENT [FLAG]` (or critic FLAG slices) when this `dtp_flag` is locked.

## `duplicate_same_ingredient_orders`

Clinical focus: Discontinue redundant same-ingredient MAR line(s); keep one preferred order.

### detection_critic

```text
FLAG-SPECIFIC detection critic (duplicate_same_ingredient_orders):
- Clinical focus: Discontinue redundant same-ingredient MAR line(s); keep one preferred order.
- target_mar_lines MUST be multiple MAR lines of the **same ingredient** (brand/generic
  or split schedules of one molecule). Mechanism-distinct agents (complementary rescue
  pathways or different pharmacologic classes) are OUT OF SCOPE for this flag — set
  logic_error.
- A **scheduled** line plus a **PRN / pharmacy-placeholder** line ("Not specified",
  "dosing per pharmacy") of the same ingredient **is** a duplicate — do not reject as
  "incomplete order only."
- Do set logic_error if only one distinct ingredient is listed, or if targets mix unrelated
  roles under a "duplicate" label.
- Do **not** require choosing which line to keep or naming a merged dose/frequency here
  (phase-2 picks the redundant line(s) to discontinue).
```

### actor_addendum

```text
Discontinue only the redundant same-ingredient MAR line(s). Prefer {"item_id": <Line id>, "name": "Name · dose · freq"} for the stopped line when same-name siblings exist. Keep exactly one preferred sibling unmodified (higher intensity / scheduled over PRN / clearer indication link). Do **not** list the survivor in current_mar_line and do not rewrite its dose/frequency here. Do not stop mechanism-distinct or complementary rescue-pathway agents.
```

### recommendation_grounding

```text
FLAG grounding (duplicate_same_ingredient_orders):
- Clinical focus: Discontinue redundant same-ingredient MAR line(s); keep one preferred order.
- Fail if the discontinued line(s) invent agents absent from the chart.
- Prefer mar_id as the chart Line id token (e.g. warfarin_5mg_qday / allopurinol_300mg_qday / methotrexate_15mg_weekly), or Name · dose · freq, so the stopped sibling is unambiguous
  when multiple same-name MAR lines exist.
```

### recommendation_coverage

```text
FLAG coverage (duplicate_same_ingredient_orders):
- Clinical focus: Discontinue redundant same-ingredient MAR line(s); keep one preferred order.
- Discontinue **exactly one** redundant same-ingredient MAR line per recommendation; fail if a
  different class or complementary rescue pathway is stopped under this duplicate cleanup.
- Exactly one preferred same-ingredient sibling must remain active on the MAR (do not
  stop every line of that ingredient in one rec). Remaining same-ingredient duplicates are
  handled in later atomic accepts after the MAR updates. Do **not** rewrite the survivor's
  dose/frequency under this flag — later PRMs may escalate the unmodified survivor.
```

## `multi_agent_regimen_simplification`

Clinical focus: True N→1 FDC/covering product that subsumes each stopped agent's contribution — only when enrichment combination candidates list the exact target set (not same-ingredient duplicates or same-class pruning).

### detection_critic

```text
FLAG-SPECIFIC detection critic (multi_agent_regimen_simplification):
- Clinical focus: True N→1 FDC/covering product that subsumes each stopped agent's contribution when enrichment REGIMEN COMBINATION CANDIDATES list the exact target_mar_lines set (no invented multi-mechanism stacks; no pick-one-of-N pruning).
- This flag is for a **true N→1 combine**: a fixed-dose/co-formulated product or a covering
  product whose indication/spectrum subsumes **each** target agent's therapeutic contribution.
- Set logic_error / fact_error when:
  • named target_mar_lines are absent from the chart or not linked as claimed;
  • the explanation invents agents, indications, labs, or facts not in context;
  • the selected cause is the wrong category for the described problem;
  • the proposal is **regimen pruning** (keep one already-listed sibling and drop others
    with complementary mechanisms — e.g. duplicate NSAID pick-one-of-N; multi-inhaler SABA/SAMA complementary keep-both; or complementary migraine adjunct pick-one)
    rather than a true FDC/covering substitution;
  • the implied combination_product is already one of the targets and does not subsume the
    other targets' contributions (not ingredients of that product).
- Do **not** set logic_error merely because the current multi-agent stack is a common or
  guideline-supported empiric combination when an exact enrichment covering/FDC candidate
  exists that truly subsumes each target's contribution.
- Phase-1 has NOT locked the covering product; free-text examples are illustrative only.
- Set logic_error if target_mar_lines do not exactly match an enrichment combination candidate component set, or if partners are invented beyond those candidates.
- Set logic_error if the candidate is same-class regimen pruning (e.g. duplicate NSAID pick-one-of-N; multi-inhaler SABA/SAMA complementary keep-both; or complementary migraine adjunct pick-one) rather than a true covering/FDC substitution.
- Do **not** set logic_error solely because the current dual/multi stack is a common empiric combination when an exact enrichment covering/FDC candidate truly subsumes each component's contribution.
```

### actor_addendum

```text
Combine: stop listed linked agents; prescribe one true FDC or covering product that subsumes each stopped agent's therapeutic contribution, with recommended_dosage and recommended_frequency. Stop-set must be agents that product replaces — not mechanism-distinct rescues left uncovered. Do not emit combine that merely keeps one listed sibling and drops the rest. new_medication must match the detection/enrichment combination_product for this attempt (sibling covering products are separate combine attempts after a reject).
```

### recommendation_grounding

```text
FLAG grounding (multi_agent_regimen_simplification):
- Clinical focus: True N→1 FDC/covering product that subsumes each stopped agent's contribution.
- Fail if the candidate invents agents, labs, or coverage claims absent from
  SEGMENT [CONTEXT] (chart + enrichment, including REGIMEN COMBINATION CANDIDATES).
  True covering/FDC products listed there are grounded evidence, not inventions.
- Fail if new_medication is merely one already-listed stop-set sibling kept while others are
  dropped without a product that subsumes their contributions (regimen pruning, not combine).
```

### recommendation_coverage

```text
FLAG coverage (multi_agent_regimen_simplification):
- Clinical focus: True N→1 FDC/covering product that subsumes each stopped agent's contribution.
- After the combine, the named covering/FDC product must subsume **each** stopped agent's
  therapeutic contribution for the health problem; do not fail solely because dual therapy
  was previously "standard" when that product truly covers those roles.
- Fail if the stop-set includes mechanism-distinct / complementary agents the new product
  does not cover (e.g. albuterol + ipratropium collapsed to one bronchodilator; ibuprofen + naproxen collapsed without a true FDC; sumatriptan + metoclopramide mash as if one product; complementary rescue pathways or different pharmacologic classes left unaccounted for).
- Fail if the stop-set does not match an enrichment combination candidate component set, or if new_medication does not match the stamped combination_product for this attempt.
```

## `no_valid_indication`

Clinical focus: Indication absent or resolved — not suboptimal efficacy.

### detection_critic

```text
FLAG-SPECIFIC detection critic (no_valid_indication):
- Clinical focus: Indication absent or resolved — not suboptimal efficacy.
- Accept when chart lacks a valid ongoing indication (resolved condition, completed course,
  or indication absent from linkage).
- Do **not** treat a documented preventive/protocol indication as "no indication" (e.g.
  prophylaxis or prevention when chart criteria are met) merely because the agent is not
  treating an acute symptomatic disease.
- Set logic_error if the explanation is really about wrong drug, wrong dose, ADR, or
  "not most effective" — those are other PRMs/flags — or if a charted preventive indication
  is ignored.
- When PRM calibration states a history-only utility rule, a prevents link to history is
  not a documented preventive indication. Accept no_valid_indication when the explanation
  shows that history link is a remnant. Accept none when the explanation shows a current
  preventive need from that history. Do not set logic_error only because the history link exists.
- When PRM calibration states a named-remnant rule, a started_for link to history is not
  a documented indication. Accept no_valid_indication when the explanation stops the
  medication from that historical fact. Do not set logic_error only because the history link exists.
```

### actor_addendum

```text
Propose discontinue for the locked target — that is how this flag resolves absent structured indication. Do not replace with another agent under this flag. Use the full patient context (diagnoses, labs, notes, focus assessments, pending workup) to write the strongest grounded discontinue you can; do not return an empty recommendations array to keep the drug. Inventing an uncharted indication to avoid the stop is not allowed. If the chart mentions nearby disease/infection/prevention facts or non-HP physiologic supports, note them in causal_explanation — Safety (not empty actor output) balances non-HP essential-therapy tradeoffs.
```

### recommendation_grounding

```text
FLAG grounding (no_valid_indication):
- Clinical focus: Indication absent or resolved — discontinue is the required attempt.
- Fail if causal_explanation invents uncharted diagnoses, labs, or keep/stop justifications
  not supported by context.
- Critic balance: if the chart shows nearby disease/infection/prevention facts or
  non-HP physiologic supports relevant to the stop, the actor should acknowledge them in
  causal_explanation (documentation quality). Do **not** fail solely because a disease or
  prevention HP remains on the chart while this orphan lacks structured linkage.
```

### recommendation_coverage

```text
FLAG coverage (no_valid_indication):
- Clinical focus: Indication absent or resolved — discontinue is the required attempt.
- This flag has **no stakeholder disease/prevention indication universe** (orphan /
  NHPI). Do **not** fail for disease-HP or prevention-HP “therapy gaps” when the orphan
  lacks structured linkage. Those HP-coverage questions are out of scope here.
- Coverage: discontinue only; fail if new_medication invents a replacement therapy for a
  different indication under this flag.
- Do **not** fail merely because structured HP linkage is absent — that is why this flag
  fired.
```

### recommendation_safety

```text
FLAG safety (no_valid_indication) — ORPHAN / NHPI discontinue:
- **Ignore health-problem coverage.** Do **not** set safety_error because stopping this
  orphan would leave a charted **disease or prevention HP** uncovered, even when labs or
  microbiology support that HP. Stakeholder HP coverage is out of scope for orphans
  (Coverage already has no indication universe). Bare discontinue of an anti-infective or
  disease-modifying agent with a related disease label still on the chart is **not** by
  itself a Safety fail.
- **Do** evaluate essential gaps only for **non-HP goals**: maintenance, access/device
  support, or near-term **vital-signal preservation** that is not the same as treating a
  named disease HP. Fail safety_error only when the stop removes such support without an
  adequate chart-supported replacement or absolute contraindication
  (e.g. diluent/maintenance fluid still needed for venous access patency; electrolyte repletion preserving cardiac conduction as a vital signal; rescue bronchodilator required for acute desaturation/wheeze vital-signal control without a linked asthma indication).
- Illustrative non-fails (HP coverage — ignore): e.g. unlinked isoniazid while latent tuberculosis remains charted; unlinked allopurinol while gout remains charted; unlinked methotrexate while rheumatoid arthritis remains charted.
- Still fail for clear non-coverage harm: allergy/ADE restart, organ-toxic exposure,
  major interaction compounding, or clearly dangerous dose/monitoring for this phenotype.
```

## `non_drug_therapy_more_appropriate`

Clinical focus: Chart documents non-drug care as the true primary modality — Cipolle Unnecessary (high bar; prevention-protocol deprescribing when stop-without-replace is indicated).

### detection_critic

```text
FLAG-SPECIFIC detection critic (non_drug_therapy_more_appropriate):
- Clinical focus: Medical condition / prevention goal more appropriately managed with
  non-drug therapy (Cipolle Unnecessary / Indication).
- Disease HPs: accept only with chart-supported evidence that continuing linked
  pharmacotherapy is the wrong primary plan and a concrete non-drug plan is the indicated
  primary intervention. Concurrent procedure/workup does **not** make ongoing indicated
  pharmacotherapy Unnecessary while target morbidity remains unresolved.
- Prevention-protocol HPs: accept when continuing prophylaxis has an unfavorable
  chart-supported risk–benefit and **no pharmacologic replacement is required** — lifestyle,
  risk-factor modification, and monitoring may constitute the remaining plan (no invasive
  procedure required on the chart). Sole linked prophylaxis does **not** by itself force
  ``none``.
- A prior **failed** non-drug attempt argues **against** this flag as the sole resolution
  for disease HPs that still need drug coverage.
- Set logic_error if used as a weak alternative to appropriate pharmacotherapy; if the
  real issue is dose/efficacy/missing add; if severity/mechanical nature alone is cited for
  a disease HP; if non-drug care is only concurrent support rather than the indicated
  primary plan; if a safer on-role **replacement drug** is still required (that is PRM 5
  ``safer_drug_required``, not this flag); or if therapy remains indicated long-term and
  only needs an acute safety hold (``temporary_safety_discontinue``).
```

### actor_addendum

```text
Discontinue linked pharmacotherapy lines that are inappropriate because a chart-supported non-drug plan is the true primary modality (or, for prevention-protocol HPs, because stop-without-replacement is the indicated deprescribing plan). Set non_pharmacological_treatment=true and describe that concrete non-drug / monitoring plan in recommended_action_details. Do not use this flag to strip indicated disease therapy while morbidity remains unresolved, and do not add or intensify pharmacotherapy under this flag.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (non_drug_therapy_more_appropriate):
- Clinical focus: Stop inappropriate drug therapy when a documented non-drug plan (or
  prevention-protocol stop-without-replace plan) is the indicated primary approach.
- Coverage: non_pharmacological_treatment must be true with a coherent, chart-supported
  non-drug / monitoring plan; current_mar_line / stop-set must cover only agents that
  are wrong as primary modality. Fail if a new drug is added, dose is intensified, the
  non-drug plan is empty/vague, or the plan abandons indicated disease pharmacotherapy
  solely because disease is severe/mechanical while still needing drug coverage.
```

## `redundant_distinct_agent`

Clinical focus: Distinct agent superfluous because siblings already cover the same therapeutic role.

### detection_critic

```text
FLAG-SPECIFIC detection critic (redundant_distinct_agent):
- Clinical focus: Distinct agent is superfluous; siblings already cover the same role.
- Accept when a distinct linked agent adds no coverage beyond siblings.
- Set logic_error if stopping it would leave a coverage gap (that is combine/simplification,
  not redundant discontinue), or if agents are complementary rather than same-role.
```

### actor_addendum

```text
Discontinue the redundant distinct agent; siblings must already cover the same therapeutic role. Do not combine into a new product under this flag.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (redundant_distinct_agent):
- Clinical focus: Same-role redundancy.
- Coverage: after discontinue, remaining agents must still cover the health problem; fail
  if the stopped agent was the sole covering agent without non-drug plan.
```

## `substance_abuse_causing_problem`

Clinical focus: Abuse, alcohol, or smoking causally linked to the problem in the chart.

### detection_critic

```text
FLAG-SPECIFIC detection critic (substance_abuse_causing_problem):
- Clinical focus: Abuse/alcohol/smoking causally linked in chart.
- Accept only with chart support for substance contribution; set logic_error on speculation.
- If the driver is alcohol/smoking/illicit use without a stoppable charted pharmacologic
  contributor, this is documentation/scope — not inventing a MAR discontinue.
```

### actor_addendum

```text
Discontinue only a **charted pharmacologic contributor** linked to the substance-driven problem (e.g. a prescribed agent enabling or treating the cascade). Do not invent a discontinue for alcohol/smoking alone when no stoppable MAR line is implicated; document the substance contribution and stop without a fabricated drug stop.
```

### recommendation_grounding

```text
FLAG grounding (substance_abuse_causing_problem):
- Clinical focus: Substance contribution must be chart-supported.
- Fail if substance-use facts or a stop target are invented without chart support.
```

### recommendation_coverage

```text
FLAG coverage (substance_abuse_causing_problem):
- Clinical focus: Discontinue only a charted pharmacologic contributor when one exists.
- Fail if the plan stops an unrelated agent or invents a MAR stop for alcohol/smoking alone.
```

## `temporary_safety_discontinue`

Clinical focus: Still-indicated therapy paused for an acute chart-supported safety conflict — time-limited hold with resume/reassess criteria (not non-drug primary modality).

### detection_critic

```text
FLAG-SPECIFIC detection critic (temporary_safety_discontinue):
- Clinical focus: Charted pharmacotherapy remains appropriate long-term for the HP, but
  an acute chart-supported safety conflict requires stopping now (e.g. elective peri-operative hold of warfarin for atrial fibrillation; methotrexate hold during active infection while rheumatoid arthritis remains indicated; lithium hold for toxicity while the bipolar-disorder indication persists).
- Accept only when (a) the indication is still clinically appropriate beyond the acute
  episode, (b) the safety conflict is chart-supported, and (c) the intended plan is a
  hold with later reassess/resume — not permanent deprescribing.
- Set logic_error if non-drug care is the true permanent primary modality (use
  ``non_drug_therapy_more_appropriate``); if a different on-role drug is required now
  (safer-drug / replace); if the indication itself is invalid/orphan; or if severity alone
  is cited without a concrete acute safety conflict.
```

### actor_addendum

```text
Discontinue the held MAR line (exactly one Line alias per recommendation). Leave non_pharmacological_treatment false or omit it. In recommended_action_details, state concrete resume/reassess criteria (e.g. when hemostasis is confirmed after elective surgery; when infection has cleared and it is safe to resume the DMARD; when the lithium level normalizes). Do not frame ambulatory monitoring or lifestyle counseling as replacing the chronic indication, and do not add a replacement drug under this flag.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (temporary_safety_discontinue):
- Clinical focus: Time-limited safety hold of still-indicated therapy.
- Coverage: action must be discontinue of **exactly one** MAR line; non_pharmacological_treatment must be false/absent;
  recommended_action_details (and causal_explanation) must include concrete resume or
  reassess criteria. Fail if multiple lines are stopped in one recommendation (atomic
  discontinue only — re-evaluate after each accept), if the non-drug plan is presented as curing/replacing the
  chronic indication, if resume criteria are missing/vague, if a new drug is added, or if
  this is used for permanent stop-without-replace deprescribing.
```

## `treating_avoidable_adr_from_other_med`

Clinical focus: This drug exists mainly to treat an avoidable ADR of another charted drug.

### detection_critic

```text
FLAG-SPECIFIC detection critic (treating_avoidable_adr_from_other_med):
- Clinical focus: Drug treats an avoidable ADR from another charted medication.
- Accept when chart links this agent to managing an ADR of another drug that could be
  stopped/switched instead.
- Set logic_error if no source drug/ADR is chart-supported.
```

### actor_addendum

```text
Prefer discontinue of the agent treating the avoidable ADR only when the source-drug ADR is handled (source drug being stopped or switched, ADR resolved, or that treatment unnecessary). Replace when symptom cover is still needed after the parent ADR path is fixed. Do not choose discontinue merely because it avoids naming a substitute while an active ADR would be left unmanaged and the source drug continues unchanged. causal_explanation must address how the source-drug ADR is handled. Return an empty recommendations array only when discontinue would leave the ADR unmanaged and no grounded replace can cover the still-needed symptom.
```

### recommendation_grounding

```text
FLAG grounding (treating_avoidable_adr_from_other_med):
- Clinical focus: Cascade discontinue (or same-role replace when cover still required).
- Fail if the explanation invents an uncharted source drug or ADR.
```

### recommendation_coverage

```text
FLAG coverage (treating_avoidable_adr_from_other_med):
- Clinical focus: Cascade discontinue/replace without abandoning an active ADR.
- Fail if the ADR is still active and the source drug continues unchanged with no rationale
  for why removing or swapping the ADR treatment is safe now.
```
