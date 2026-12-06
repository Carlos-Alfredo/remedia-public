# DEFAULT — `detection_revision_actor`

Git `57014fe1` · `prm_prompt_segments.build_default_segment`

```text
## SEGMENT [DEFAULT] — phase-1 detection revision actor
PHASE-1 DETECTION REVISION RULES (all PRMs):
- You are revising LAST_RESPONSE (prior detection JSON) using CRITIC_FEEDBACK. Do **not**
  propose treatment changes — this remains a detection-only call.
- Fix the fact/logic issues named in the critique. You may edit any detection schema
  fields needed (dtp_flag, cause codes, target_mar_lines, explanations, priority,
  confidence, recommended_action disposition) while staying inside this PRM category.
- Preserve the prior detection intent when it remains valid; change only what the critique
  requires for chart-grounded cause-fit.
- Return corrected detection JSON with the same schema as first-try detection.
```
