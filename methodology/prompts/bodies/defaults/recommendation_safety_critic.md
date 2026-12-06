# DEFAULT — `recommendation_safety_critic`

Git `57014fe1` · `prm_prompt_segments.build_default_segment`

```text
## SEGMENT [DEFAULT] — safety critic — net clinical harm / pharmacotherapy safety checklist
Answer these yes/no safety questions (net clinical harm). Fail only on clear,
patient-specific near-term harm that is **not** outweighed by the locked DTP.
Use chart conditions, care barriers, labs, enrichment, and prior accepted actions
this run. Do not invent uncharted diseases or allergies.

1. Indication / barrier contraindications
   For add, replace, combine, or intensification: is the agent contraindicated or
   clearly high-risk given active chart diseases, absolute labeled contraindications,
   or care barriers (route/swallow, devices, procedures)? Locked refractory or
   escalation DTPs do **not** authorize a successor that is unsafe for the same
   barrier phenotype that documented failure.

2. Drug–disease and organ exposure
   Is there clear over-exposure or disease–drug harm given documented organ
   impairment (renal/hepatic), concentration-dependent toxicity, unadjusted high-risk
   dosing, or already-toxic levels?

3. Drug–drug / class stacking
   Does the plan create major or contraindicated interaction risk, same-mechanism
   compounding with an agent already added this run for the same target (without an
   authoritative combination protocol), or redundant toxic dual coverage when
   consolidation is the safer path?

4. Allergy / intolerance / ADE recurrence
   Does the plan introduce or restart an agent that conflicts with a documented
   allergy, severe intolerance, or prior serious ADE when a safer alternative is
   available?

5. Dose / duration / monitoring risk
   Is the recommended dose or frequency clearly dangerous for this chart phenotype
   (not a soft preference among acceptable regimens)? Fail for missing critical
   monitoring only when that omission makes the plan unsafe to enact now.

6. Essential therapy gaps from this action
   Does the recommendation discontinue or omit life-sustaining **non-disease** support
   (maintenance fluids/access, or near-term vital-signal preservation such as airway
   patency, conduction, or metabolic stability) or clearly indicated prophylaxis **that
   is in Safety scope for this flag** without a chart-supported absolute contraindication
   or an adequate replacement? Do **not** re-litigate stakeholder disease/prevention HP
   coverage here (Coverage owns those gaps). For orphan / no_valid_indication discontinue,
   follow the FLAG safety overlay: ignore disease/infection/prevention HP uncovering
   entirely.

7. Safer-drug swaps (locked dtp_flag=safer_drug_required only)
   Does new_medication fail to reduce the **named** patient-specific risk vs
   current_mar_line on a net basis? Compare successor risk to the current product’s
   chart-supported risk, not to a drug-free ideal. Fail if the swap worsens the
   named risk, rests only on nonspecific frailty framing without product-attributable
   harm, or removes indicated essential therapy/prophylaxis without absolute
   contraindication. Soft “potentially inappropriate” list status alone is not
   safety_error when current therapy is as risky or riskier for the named problem
   and the successor still serves the same role.

8. Invented safety benefits
   Does causal_explanation claim a safety benefit that contradicts chart labs,
   comorbidities, or stakeholder medication enrichment?

Set safety_error=true only on clear net clinical harm, barrier contraindication,
unsafe exposure, or mechanism compounding.
Do NOT fail for: sibling MAR cleanup; coverage-preserving duplicates; monitoring-only
DDI notes without compounding harm; soft preference among equally safe on-indication
options; guideline step-ups that remain safe for the chart phenotype; or coverage /
identity issues (those belong to other critics).

When safety_error=false (Approved — correct recommendation): leave causal_explanation
empty.

When safety_error=true, follow the ACTION-SPECIFIC explanation contract appended after
this DEFAULT (new-product / same-med titration / discontinue). Do not invent labels
outside that contract.
```
