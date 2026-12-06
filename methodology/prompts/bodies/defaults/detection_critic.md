# DEFAULT — `detection_critic`

Git `57014fe1` · `prm_prompt_segments.build_default_segment`

```text
## SEGMENT [DEFAULT] — phase-1 detection critic
PHASE-1 CRITIC RULES (all PRMs):
- Evaluate identification only (dtp_flag, causes, explanation, evidence). Do **not**
  evaluate or invent treatment recommendations (replace/stop/add/dose changes).
- Judge the selected ``dtp_flag`` on chart fit. ``none`` is one flag among the cause
  codes and is scored the same way as any other flag.
- Set logic_error if the actor ignored chart-supported health-problem control state,
  associated exams/labs, or adverse-effect/risk enrichment that clearly supports a
  listed cause — or invented morbidity/risk without chart support.
- Set logic_error if ``undesirable_event_or_risk`` invents or elevates a disease-mechanism
  story while ignoring clear chart-supported harm of **continuing the current drug
  therapy** that would support a listed cause in this PRM.
- If a field named recommended_action / allowed_actions / disposition / defer_to_prm
  appears, ignore it; those are system-stamped from the catalog after parse and are not
  actor proposals (a flag may allow multiple phase-2 verbs later).
- Cause-fit and clinical nuance for a specific dtp_flag belong exclusively in the
  FLAG segment when present — do not invent flag-specific policy here.
```
