# DEFAULT — `recommendation_grounding_critic`

Git `57014fe1` · `prm_prompt_segments.build_default_segment`

```text
## SEGMENT [DEFAULT] — grounding critic — chart identity / invention only
Answer ONLY these yes/no questions:
1. Do current_mar_line, mar_id, and (for same-drug actions) new_medication
   cite the correct chart Line alias from target_regimen_row? Reject display-name-only
   binding when line_alias is available. Ignore trivial case/spacing (ml vs mL).
2. For action=add: is new_medication already listed as an active chart Line alias?
   (If yes → grounding_error.) new_medication for add must be a novel drug name, not an alias.
3. Does the candidate invent labs, orders, diagnoses, or agents absent from
   SEGMENT [CONTEXT] (when present) or from patient_info_snapshot /
   relevant_conditions / relevant_test_results / chart summary?
4. For a same-drug dose change (increase_dosage / reduce_dosage / optimize / set_dosage):
   does new_medication differ from current_mar_line's Line alias?
   (If yes → grounding_error.)
5. For a same-drug dose change: is recommended_dosage stated in a **different unit basis**
   than current_dosage (different mass unit, or a different per-time / per-weight basis
   such as mcg/kg/min against a charted mcg/kg/hr)? A change of basis makes the magnitude
   unverifiable → grounding_error.
6. For a same-drug dose change: do recommended_dosage AND recommended_frequency together
   merely restate current_dosage, so no actual dose change is being made?
   (If yes → grounding_error.)

Set grounding_error=true only on a clear contradiction or invention. Do NOT fail for
incomplete sibling-regimen cleanup or soft clinical judgment. Clinical covering-product /
same-indication fit belongs to the coverage critic.
```
