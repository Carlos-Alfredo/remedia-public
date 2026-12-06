# DEFAULT — `recommendation_coverage_critic`

Git `57014fe1` · `prm_prompt_segments.build_default_segment`

```text
## SEGMENT [DEFAULT] — coverage critic — stakeholder coverage only
Answer ONLY these yes/no questions:
1. After this action, does any NAMED stakeholder condition lose ALL covering agents on
   the chart/provisional list, with NO rationale in causal_explanation addressing that
   gap? (If other agents remain for that condition, or rationale is present → pass.)
2. For discontinue with locked dtp_flag=non_drug_therapy_more_appropriate: is
   non_pharmacological_treatment missing/false, or is the non-drug plan empty/vague?
   (Other dtp_flags must NOT use non_pharmacological_treatment=true.)
3. For sole-agent discontinue on any other dtp_flag (hp_regimen_medication_count==1): is
   the stop unjustified (no contraindication, indication not resolved/absent, and siblings
   do not cover the role)?
4. For action=replace or combine that stops the current agent(s): does new_medication fail
   to cover one or more **documented active therapeutic roles** the stopped agent was
   serving (stakeholder_conditions and/or medication_documented_indications), while no
   other remaining chart/provisional agent covers that role and causal_explanation gives
   no rationale for dropping it? (If the role remains covered by siblings, or dropping it
   is justified → pass for that role.)
5. For MAR-bound actions on locked stop-set / current_mar_line targets: is the action
   inappropriate for any binding indication of those locked MAR lines (full imposed
   covered_indications universe) without remaining coverage or adequate rationale in
   causal_explanation?
   (If yes → coverage_error. Do not require cleaning unrelated agents outside the stop-set.)

Do NOT fail because unrelated sibling agents **outside** the locked DTP stop-set /
current_mar_line were not also cleaned up. Do NOT require the recommendation to
improve every stakeholder condition.
When action=combine, stop-set membership vs the locked DTP targets is enforced by
ActionFit — do not re-litigate field mechanics here; apply FLAG coverage rules only
for clinical covering-product / same-indication fit.
```
