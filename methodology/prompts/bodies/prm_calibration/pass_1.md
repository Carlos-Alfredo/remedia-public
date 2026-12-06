# PRM calibration — pass 1

Git `57014fe1` · `build_prm_detection_calibration_body`

Used on detection when non-empty.

```text
## SEGMENT [PRM]
PRM 1 HP DETECTION CALIBRATION (phase 1 only — health-problem level):
- PRM 1 HP scope is **unnecessary / redundant / regimen-simplification** therapy for {health_problem}. Do **not** select a cause for:
  • wrong dose, adherence issues, or ADR needing substitution (those are other PRMs).
  • isolated lab fluctuations or partial improvement while the source condition remains active.
- ``no_valid_indication``: select when the target line has no treats, prevents, or manages link to a diagnosis, issue, or exam. An interaction, worsening, or cause link is not an indication. Do not use this cause for a line that already treats, prevents, or manages this focus.
- ``non_drug_therapy_more_appropriate`` (Cipolle Unnecessary): only when non-drug care is **explicitly** appropriate and documented as the **true primary modality** for {health_problem} — not as a weak alternative, and not inferred from disease severity or mechanical nature alone. Concurrent procedure/workup does not make indicated pharmacotherapy Unnecessary while morbidity remains unresolved. A prior failed non-drug attempt argues against this cause as the sole resolution. Use ``temporary_safety_discontinue`` instead when therapy remains indicated long-term and only an acute chart-supported safety conflict requires a time-limited hold with resume/reassess criteria.
- ``temporary_safety_discontinue``: still-indicated therapy paused for an acute chart-supported safety conflict; require resume/reassess criteria at recommendation time; do **not** set non_pharmacological_treatment.
- ``treating_avoidable_adr_from_other_med``: only when a linked agent exists primarily to treat an ADR from another drug that could be stopped or switched instead.
- With only one linked agent for active {health_problem}, require strong chart evidence before selecting an unnecessary-therapy cause (including ``non_drug_therapy_more_appropriate``). Acute holds of still-indicated therapy use ``temporary_safety_discontinue``.
- Prefer confidence **high** only with direct chart proof; use **medium/low** when the chart support is indirect.

PRM 1 CAUSE-SELECTION TIPS:
- If ≥2 linked agents should become one covering product/FDC and enrichment combination candidates list that **exact** target set, use multi_agent_regimen_simplification; if one distinct agent is redundant for the same therapeutic role, use redundant_distinct_agent; if the same ingredient has multiple MAR lines, use duplicate_same_ingredient_orders (no enrichment candidate required).
```
