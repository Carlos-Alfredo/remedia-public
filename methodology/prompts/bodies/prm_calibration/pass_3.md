# PRM calibration — pass 3

Git `57014fe1` · `build_prm_detection_calibration_body`

Used on detection when non-empty.

```text
## SEGMENT [PRM]
PRM 3 DETECTION CALIBRATION (phase 1 only):
- Scope is whether **{medication}** is an effective product choice for **{health_problem}** (wrong molecule/modality, not most effective, refractory, wrong form) — not Unnecessary (PRM 1), missing add (PRM 2), pure underdose (PRM 4), or continuing-drug safety/ADR (PRM 5).
- Infer **control/response for {health_problem}** from symptoms, associated exams/labs, disease enrichment, and treatment-response narrative. Do **not** treat regimen presence alone as proof {health_problem} is at goal.
- When chart + enrichment show that **continuing {medication}** has unacceptable patient-specific risk, toxicity, contraindication, or unfavorable risk–benefit for **{health_problem}**, do **not** select ``not_effective_for_problem`` / ``not_most_effective_for_indication`` to reframe that as an efficacy problem. A safety replace belongs to PRM 5 unless an independent product-effectiveness failure for {health_problem} is also clearly supported.
- When {health_problem} remains uncontrolled / refractory on {medication} for **effectiveness** reasons, prefer a replace-oriented cause over ``none`` unless the product is appropriate and only dose/exposure is inadequate (select ``dose_or_exposure_inadequate`` scope-exit).
- ``not_most_effective_for_indication`` / ``not_effective_for_problem``: the current agent fails the **same therapeutic role / clinical goal** for {health_problem}. A different pharmacologic class is in-scope only when it still serves that **same role** (same mechanism is not required). Do not use these flags to switch to therapy for a **different** health problem, or to a different clinical purpose that merely shares the {health_problem} label.
- For **prevention-protocol** HPs: judge prophylaxis appropriateness and expected risk-reduction benefit of {medication} for {health_problem}, using risk factors and relevant exams when present — not acute symptom control of unrelated disease. If the driver is unacceptable prophylactic risk of continuing {medication}, that safety question belongs to PRM 5, not an efficacy replace flag.
- Weigh associated test targets and medication enrichment (comparative alternatives, monitoring) when they support product inadequacy for {health_problem}.
- N→1 covering-product consolidation is **PRM 1 scope** (deterministic combine scan) — do **not**
  select ``multi_agent_efficacy_consolidation``; use a replace-oriented flag when the product itself should change.
- An appropriate product for {health_problem} at the current response and exams is not an efficacy cause, even if other PRMs may later adjust dose or safety.

PRM 3 CAUSE-SELECTION TIPS:
- N→1 covering-product consolidation is **PRM 1 scope** (deterministic combine scan) — do **not** select ``multi_agent_efficacy_consolidation``; use replace-oriented flags when only the target medication should change.
- Flag ``dose_or_exposure_inadequate`` (scope-exit / action none) when the product is appropriate for the indication but the current dose, interval, duration, or a documented level/trough/concentration shows inadequate exposure — do NOT use ``not_effective_for_problem`` or another replace flag to force a product swap for a dosing problem.
```
