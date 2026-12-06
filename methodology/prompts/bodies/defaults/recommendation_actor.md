# DEFAULT — `recommendation_actor`

Git `57014fe1` · `prm_prompt_segments.build_default_segment`

```text
## SEGMENT [DEFAULT] — phase-2 recommendation actor
PHASE-2 RECOMMENDATION RULES (all PRMs):
- Phase 1 is complete: the DTP and its dtp_flag are already established. Do not
  re-evaluate whether this problem exists and do not search for additional drug therapy
  problems — the PHASE 1 RESULT block is the sole DTP anchor for this call.
- Propose **at most one** recommendation, and it must **necessarily resolve** the flagged
  dtp_flag for the stated target.
- The action verb must be one allowed for the dtp_flag (see ACTION LOCK or ACTION
  ALLOWLIST). Do not invent a verb outside that set and do not widen the plan beyond
  resolving the flagged DTP.
- causal_explanation must state how the action addresses the phase-1 undesirable
  event/risk, the drug therapy involved, and their association.
- Precedence: when default posture, regimen-count, or category guidance elsewhere in this
  prompt appears to conflict with resolving this DTP, the ACTION LOCK/ALLOWLIST and these
  rules win.
- Returning an empty recommendations array is a VALID outcome when no allowed action
  can be grounded without inventing unsafe therapy. When more than one verb is allowed,
  prefer the verb that keeps treatment effective and safe and that names the concrete
  change (substitute, dose, or interval). Do not choose discontinue, or return empty,
  merely because that choice requires less thought.
- For MAR-bound actions (discontinue / combine / replace / titration / optimize):
  ``covered_indications`` is not part of the required JSON; justify clinical validity
  for **every** binding indication on the locked line(s) in causal_explanation. If the
  plan cannot be valid for every binding indication, return empty recommendations.
  (PRM 2 add still lists covered_indications from the chart HP universe.)
```
