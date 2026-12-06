# ACTION templates

Git `57014fe1` · `prm_phase2_adaptive.build_action_template`

Phase 2 inserts `## SEGMENT [ACTION]` as `ACTION LOCK: action=<v(f)>` plus this template. `{...}` marks chart-specific fields.

## `add`

```text
ACTION LOCK: action=add.

ACTION TEMPLATE (add):
- current_mar_line must be "False".
- new_medication is a **novel drug name only** (no Line id — alias assigned after recommendation is accepted).
- Include recommended_dosage and recommended_frequency.
- indication must name the chart health problem / treatment goal ({health_problem}).
- The new agent must treat or prevent {health_problem}; do not duplicate a drug already on the regimen.
```

## `combine`

```text
ACTION LOCK: action=combine.

ACTION TEMPLATE (combine):
- Merge ≥2 regimen **lines** into one **true** FDC or covering product for {health_problem}.
- mar_lines_to_combine and current_mar_line must list Line aliases for every line being merged
  (same membership); never bare display names when aliases are shown in chart context.
- Include {medication} in mar_lines_to_combine (it is the flow line being merged).
- new_medication is the novel replacement product **name only** (Line alias assigned after acceptance).
  Include recommended_dosage and recommended_frequency for the product.
- new_medication must be a true FDC or covering product that subsumes each stopped line's
  therapeutic contribution; do **not** emit combine that merely keeps one listed sibling and
  drops the rest (regimen pruning / pick-one-of-N).
- recommended_action_details must describe stopping all listed lines and prescribing the combined product.
```

## `discontinue`

```text
ACTION LOCK: action=discontinue.

ACTION TEMPLATE (discontinue):
- current_mar_line and mar_id must be the single Line alias "{line_alias}" (display name {medication} in prose only).
- Do **not** list multiple MAR lines in current_mar_line — only action=combine may take multi-line inputs.
- Set new_medication to "False" (no pharmacologic successor).
- recommended_action_details must describe stopping {medication} for {health_problem}.
- Leave non_pharmacological_treatment false or omit it (true is allowed only for dtp_flag=non_drug_therapy_more_appropriate).
- Do not invent a replacement drug in new_medication.
```

## `increase_dosage`

```text
ACTION LOCK: action=increase_dosage.

ACTION TEMPLATE (increase_dosage):
- current_mar_line, mar_id, and new_medication must all be Line alias "{line_alias}"
  (same drug — keep the starting alias even when dose/freq change).
- Raise dose, shorten interval, or extend course duration per guideline for {health_problem}
  (choose the parameter the FLAG segment identifies as inadequate).
- Do not switch to a different agent.
- Express recommended_dosage in the **same unit basis** as current_dosage (same mass unit,
  and the same per-time or per-weight basis). Do not restate the order in the unit that is
  conventional for the drug if the chart uses another one — against a charted
  ``0.09 mcg/kg/hr`` infusion, answering ``0.1 mcg/kg/min`` is a 60-fold increase, not a
  small step.
- For a rate-titrated infusion, keep the chart's rate unit and put the target endpoint
  (e.g. the MAP or symptom goal) in recommended_action_details rather than implying a
  fixed final rate.
- recommended_dosage and recommended_frequency together must be a real intensification of
  current_dosage. If both would restate the current order, there is nothing to raise —
  return an empty recommendations array instead.
```

## `none`

```text
ACTION LOCK: action=none.

ACTION TEMPLATE (none):
- Do not propose a regimen change for this PRM.
- Prefer skipping High-tier generation; if emitting a row, use action "none" and justify deferral in causal_explanation.
```

## `optimize`

```text
ACTION LOCK: action=optimize.

ACTION TEMPLATE (optimize):
- current_mar_line, mar_id, and new_medication must all be Line alias "{line_alias}"
  (same drug stays on regimen — improve adherence only).
- Copy current dose/frequency from the chart into recommended fields when a drug schedule remains.
- Formulation or agent switches are not optimize — those require replace (not available under this lock).
```

## `reduce_dosage`

```text
ACTION LOCK: action=reduce_dosage.

ACTION TEMPLATE (reduce_dosage):
- current_mar_line, mar_id, and new_medication must all be Line alias "{line_alias}"
  (same drug — keep the starting alias even when dose/freq change).
- Lower dose, lengthen interval, slow rate/titration, or shorten course duration per safety
  limits for {health_problem} (choose the parameter the FLAG segment identifies as excessive).
- Do not switch to a different agent.
- Express recommended_dosage in the **same unit basis** as current_dosage (same mass unit,
  and the same per-time or per-weight basis). Do not restate the order in the unit that is
  conventional for the drug if the chart uses another one — against a charted
  ``0.09 mcg/kg/hr`` infusion, answering ``0.1 mcg/kg/min`` is a 60-fold increase, not a
  small step.
- For a rate-titrated infusion, keep the chart's rate unit and put the target endpoint
  (e.g. the MAP or symptom goal) in recommended_action_details rather than implying a
  fixed final rate.
- recommended_dosage and recommended_frequency together must be a real de-escalation of
  current_dosage. If both would restate the current order, return an empty recommendations
  array instead.
```

## `replace`

```text
ACTION LOCK: action=replace.

ACTION TEMPLATE (replace):
- current_mar_line and mar_id must be Line alias "{line_alias}" for the line being stopped.
- new_medication is a **different agent name only** (no Line id yet) for {health_problem}.
- Include recommended_dosage and recommended_frequency for the replacement.
- Do not list ≥2 agents in mar_lines_to_combine (that is combine, not replace).
- Same-drug dose changes are outside this action.
```
