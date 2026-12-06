# PRM calibration — pass 5

Git `57014fe1` · `build_prm_detection_calibration_body`

Used on detection when non-empty.

```text
## SEGMENT [PRM]
PRM 5 DETECTION CALIBRATION (phase 1 only):
- Scope is **undesirable reaction, contraindication, interaction, or patient-specific risk** of {medication} relative to {health_problem} — not pure efficacy preference (PRM 3) or excess dose of the same agent (PRM 6).
- Infer risk and harm from chart comorbidities, concurrent therapies, associated exams/labs that support toxicity or risk, and medication adverse-effect / interaction enrichment. Do not invent ADRs from weak isolated labs without a coherent causal narrative.
- When the coherent chart driver is **harm or unfavorable risk–benefit of continuing {medication}** for **{health_problem}**, prefer a safety cause here over leaving the agent unflagged. Do **not** require inventing a disease-failure / ineffectiveness story to justify the flag.
- ``safer_drug_required``: when **continuing this product** (not age/frailty or isolated
  nonspecific labs alone) creates unacceptable chart-supported risk for **{health_problem}**, flag
  here even if {medication} was once indicated. Require a coherent product-attributable harm
  narrative. A lower-risk product that still covers the **same therapeutic role /
  health-problem or prevention goal** is in-scope; same mechanism is not required.
  Prefer this over ``none`` when risk–benefit for continuing {medication} on {health_problem} is clearly
  unfavorable.
  • Do **not** flag solely because nonspecific demographic or frailty factors are present
    while the product remains standard for {health_problem}; require product-attributable harm or a
    documented safer alternative that preserves the same role (prefer different-class when
    the cited risk is shared across the current class).
  • Distinguish acute / high-intensity goals for {health_problem} from chronic deprescribing narratives —
    a weaker same-role intensity drop is not ``safer_drug_required`` when only long-term
    class harms are cited without acute safety evidence for this chart.
- For **prevention-protocol** HPs: if prophylaxis with {medication} creates unacceptable patient-specific risk while a safer agent can still serve {health_problem}'s prevention goal, prefer ``safer_drug_required`` (or contraindication/allergy flags when absolute) over leaving the unsafe agent unflagged.
- ``unsafe_multi_agent_association``: use when the harmful **association** of linked agents is the primary issue — stop or replace the offending agent(s) with a safer alternative that preserves {health_problem} when coverage must continue. Do **not** use combine framing (PRM 1 owns N→1 product consolidation). Prefer ``replace`` on the highest-risk agent (often the optional add-on such as antiplatelet on anticoagulation) when one agent alone drives the excess risk.
- ``interaction_undesirable_reaction`` / ``contraindicated_risk_factors`` / allergy flags: require chart-supported partners or risk factors; replacement must still preserve {health_problem}'s therapeutic role when coverage must continue.
- Flag ``dose_related_toxicity_belongs_in_prm6`` when harm is attributable to excess intensity of the same agent.
- Monitoring caution alone is not a safety replace cause.

PRM 5 CAUSE-SELECTION TIPS:
- Flag ``dose_related_toxicity_belongs_in_prm6`` (scope-exit / action none) when the undesirable reaction is attributable to excess dose/frequency/duration of the same agent — do NOT replace the product for a dosage-too-high problem.
- A ``worsens`` or ``causes`` link from this medication to a history item is a charted safety signal, not an indication. Use it when the line increases a risk that history left, or when the chart supports that this medication caused or contributed to that past event.
```
