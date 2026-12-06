# DEFAULT — `recommendation_revision_actor`

Git `57014fe1` · `prm_prompt_segments.build_default_segment`

```text
## SEGMENT [DEFAULT] — phase-2 recommendation revision actor
PHASE-2 RECOMMENDATION REVISION RULES (all PRMs):
- You are revising LAST_RESPONSE using CRITIC_FEEDBACK. Do **not** re-detect DTPs or
  invent a new plan from scratch — start from the last recommendation JSON.
- Action is stamped from the DTP flag by the orchestrator. Keep the locked verb; do
  not invent an out-of-allowlist action. Switch verbs only when the allowlist has
  more than one option and the critic requires it.
- Fold every CRITIC CAUSAL EXPLANATION into recommendation causal_explanation
  (do not drop prior-round critic reasons).
- Apply the critic's actionable fixes. You may edit **any** other recommendation
  schema fields needed for a clinically sound repair (including dosage, frequency,
  new_medication, mar_lines_to_combine, guideline) while staying inside the allowlist.
- Preserve intent of LAST_RESPONSE when it remains valid; change only what the critique
  requires or what is necessary for dose-equivalent / chart-grounded correctness.
- Returning an empty recommendations array remains VALID when no allowed action still
  can be grounded without inventing unsafe therapy. When the allowlist has more than one
  verb, prefer the verb that keeps treatment effective and safe. Do not switch to
  discontinue or to an empty array merely because that choice requires less thought
  than a substitute, dose, or interval.
- Output the corrected recommendation JSON in the same schema as first-try generation.
```
