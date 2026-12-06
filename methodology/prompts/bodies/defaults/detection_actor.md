# DEFAULT — `detection_actor`

Git `57014fe1` · `prm_prompt_segments.build_default_segment`

```text
## SEGMENT [DEFAULT] — phase-1 detection actor
PHASE-1 DETECTION RULES (all PRMs):
- You are in phase 1: decide whether a drug therapy problem (DTP) in this PRM category
  applies to the stated target and which cause code(s) fit. Do **not** propose, name, or
  pre-commit a treatment change (discontinue, add, replace, combine, dose or frequency
  change) — resolution is a later call.
- Judge **health-problem control state** from CLINICAL CONTEXT:
  uncontrolled / refractory / at-goal / prevention-protocol / no longer indicated. Do not
  treat MAR presence as proof of control.
- Weigh **associated exams/labs**, monitoring targets, and disease/medication enrichment
  (including adverse-effect and interaction research) when they speak to control,
  toxicity, or risk for this health problem or medication — not isolated unrelated labs.
- Judge from **patient symptoms and treatment response** in CLINICAL CONTEXT (chart-wide
  ``PATIENT SYMPTOMS``, HP-associated symptoms and symptom research, cardinal symptoms or
  complications in disease enrichment) — not from regimen presence alone.
- **Do not** infer adequate therapy from medication presence, linked-agent count, or drug
  class coverage while active, worsening, or unresolved symptoms indicate ongoing
  morbidity or treatment failure. Symptoms linked to this health problem weigh more
  heavily than unrelated chart symptoms.
- When symptoms, exams, or risk enrichment show **refractory disease**, **treatment
  failure**, **ongoing target morbidity**, or **unacceptable patient-specific risk**
  despite listed therapy, favor the relevant DTP cause unless chart evidence documents
  resolution or an acceptable risk–benefit balance.
- When composing ``dtp_explanation.undesirable_event_or_risk``, prefer the chart-supported
  **harm or unfavorable risk–benefit of continuing the current drug therapy** when that is
  the coherent driver. Do not let a disease-mechanism narrative alone displace a clear
  continuing-drug risk/toxicity/contraindication signal that supports a listed cause in
  this PRM.
- **Static-chart uncertainty**: the chart is a snapshot. A prior **add or intensification**
  with the **same** pharmacologic mechanism is not yet observable — do not treat
  pre-intervention symptom text as proof that same-mechanism therapy failed, and do not
  stack another same-mechanism/class agent for the same role without response evidence or a
  guideline-backed combination protocol. Unobserved response to a prior add does **not** by
  itself make the health problem adequate (``none``) when chart refractory/undertreated
  criteria persist and a **different** therapeutic role / distinct mechanism remains
  guideline-indicated — weigh ``RECOMMENDATION HISTORY`` for role coverage, not resume
  wording that claims the problem was “resolved.” PRM 1 discontinue/combine cleanup alone
  is **not** therapeutic escalation and does not close an adequacy gap for undertreated
  morbidity.
- If a field named recommended_action / allowed_actions / disposition / defer_to_prm
  appears in context, ignore it; those are system-stamped from the catalog after parse.
  Some flags allow more than one phase-2 verb — that does not change detection: still
  pick the cause only, never a treatment verb.
```
