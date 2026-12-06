# FLAG overlays — PRM 5

Git `57014fe1` · `prm_flag_prompt_focus.FLAG_PROMPT_FOCUS`

Inserted as `## SEGMENT [FLAG]` (or critic FLAG slices) when this `dtp_flag` is locked.

## `allergic_reaction`

Clinical focus: Documented allergy — prefer a non-cross-reactive replace while the role is required.

### detection_critic

```text
FLAG-SPECIFIC detection critic (allergic_reaction):
- Clinical focus: Documented allergic reaction.
- Set logic_error without chart allergy/reaction support.
```

### actor_addendum

```text
Prefer replace with a non-cross-reactive alternative for the same indication when that role is still required. Discontinue without a substitute only when the allergen's therapeutic role can safely stop. While the role is still required and uncovered, choose replace. A replacement must be outside the allergen's cross-reactive class (e.g. do not swap one penicillin for another under a penicillin allergy). Do not keep the allergen on the regimen. Not knowing an easy substitute is not a reason to discontinue or to return an empty recommendations array. Return an empty recommendations array only when every grounded replace would be unsafe and discontinue is not medically viable.
```

### recommendation_grounding

```text
FLAG grounding (allergic_reaction):
- Clinical focus: Allergy-safe non-cross-reactive replace. Discontinue without a substitute
  only when the role can safely stop.
- Allergy/reaction must be chart-supported; fail if invented.
```

### recommendation_coverage

```text
FLAG coverage (allergic_reaction):
- Clinical focus: Non-cross-reactive replace while the role is required. Discontinue only
  when that role can safely stop.
- Fail if the new agent belongs to the same cross-reactive class as the documented
  allergen, or if a still-required indication is left uncovered without rationale. Fail
  discontinue chosen because a non-cross-reactive alternative was hard to name while the
  indication is still required.
```

## `contraindicated_risk_factors`

Clinical focus: Documented contraindication / risk factors preclude current agent.

### detection_critic

```text
FLAG-SPECIFIC detection critic (contraindicated_risk_factors):
- Clinical focus: Contraindication or major risk factors against current agent.
- Accept when chart documents an absolute/relative contraindication or major risk that
  precludes continued use of this agent.
- Set logic_error if contraindications are invented, or if only soft preferences /
  inconvenience are cited without a true safety contraindication.
```

### actor_addendum

```text
Prefer replace with an agent without the contraindication while preserving the therapeutic role. Discontinue without a substitute only when that role can safely stop. While the role is still required and uncovered, choose replace. Name the contraindication/risk factor in causal_explanation. Not knowing an easy substitute is not a reason to discontinue or to return an empty recommendations array. Return an empty recommendations array only when every grounded replace would be unsafe and discontinue is not medically viable.
```

### recommendation_grounding

```text
FLAG grounding (contraindicated_risk_factors):
- Clinical focus: Contraindication-driven replace. Discontinue without a substitute only
  when the role can safely stop.
- Contraindication/risk factors must be chart-supported; fail if invented.
```

### recommendation_coverage

```text
FLAG coverage (contraindicated_risk_factors):
- Clinical focus: Chosen action must remove the named contraindication exposure.
- For replace: fail if the new agent shares the same contraindication, or if indication
  coverage is dropped without rationale.
- For discontinue: fail if a still-required role is abandoned without rationale when a
  safe on-role alternative is clearly available, or if discontinue was chosen because that
  alternative was hard to name.
```

## `dose_related_toxicity_belongs_in_prm6`

Clinical focus: Dose/exposure toxicity — defer PRM 6; no PRM 5 swap.

### detection_critic

```text
FLAG-SPECIFIC detection critic (dose_related_toxicity_belongs_in_prm6):
- Clinical focus: Toxicity is dose/exposure-related — defer PRM 6.
- VALID phase-1 stop. Set logic_error if a clear non-dose ADR/allergy was ignored.
```

### actor_addendum

```text
No PRM 5 regimen change — the reaction is dose/exposure-related; defer dosage reduction of the same agent to PRM 6.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (dose_related_toxicity_belongs_in_prm6):
- Phase-2 should not run; fail if a replace is proposed under this deferral flag.
```

## `interaction_undesirable_reaction`

Clinical focus: Named interaction-driven harm — prefer a non-interacting replace; discontinue only when the role can safely stop.

### detection_critic

```text
FLAG-SPECIFIC detection critic (interaction_undesirable_reaction):
- Clinical focus: Interaction causes undesirable reaction.
- Require chart-supported interacting agents (both members of the pair on the chart);
  set logic_error on speculation.
```

### actor_addendum

```text
Prefer replace with an alternative that does **not** interact with the remaining charted partner while preserving coverage. Discontinue without a substitute only when the flagged agent's role can safely stop. While the role is still required and uncovered, choose replace. Name the interacting pair in causal_explanation and state how the chosen action breaks the interaction. Not knowing an easy substitute is not a reason to discontinue or to return an empty recommendations array. Return an empty recommendations array only when every grounded replace would be unsafe and discontinue is not medically viable.
```

### recommendation_grounding

```text
FLAG grounding (interaction_undesirable_reaction):
- Clinical focus: Interaction resolution via replace. Discontinue without a substitute only
  when the role can safely stop.
- Named interaction pair must be chart-consistent; fail if either member is invented.
```

### recommendation_coverage

```text
FLAG coverage (interaction_undesirable_reaction):
- Clinical focus: The chosen action must actually break the named interaction.
- For replace: fail if the new agent shares the same interacting mechanism/class with the
  remaining partner, or if indication coverage is dropped without rationale.
- For discontinue: fail if a still-required role is abandoned without rationale when a
  safe non-interacting alternative is available, or if discontinue was chosen because that
  alternative was hard to name.
```

## `non_dose_related_undesirable_reaction`

Clinical focus: Charted ADR / strong causal link — not weak lab inference alone.

### detection_critic

```text
FLAG-SPECIFIC detection critic (non_dose_related_undesirable_reaction):
- Clinical focus: Non-dose-related undesirable reaction with chart support.
- Accept when ADR is documented or strongly causally linked.
- Set logic_error when only weak isolated lab inference is blamed without a coherent ADR
  narrative, especially if the drug still has a documented ongoing indication.
```

### actor_addendum

```text
Prefer replace with a safer **on-indication** alternative that removes the ADR and preserves the therapeutic role. Discontinue without a substitute only when that role can safely stop. While the role is still required and uncovered, choose replace. Not knowing an easy substitute is not a reason to discontinue or to return an empty recommendations array. Return an empty recommendations array only when every grounded replace would be unsafe and discontinue is not medically viable.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (non_dose_related_undesirable_reaction):
- Clinical focus: ADR-driven same-indication safer replace. Discontinue without a substitute
  only when the role can safely stop.
- Coverage: fail if ADR rationale invents uncharted reactions, or if replace/discontinue
  abandons a still-indicated therapy without addressing that indication. Fail discontinue
  chosen because a safer alternative was hard to name while the role is still required.
```

## `regimen_administered_too_rapidly`

Clinical focus: Administration rate/regimen unsafe — safer product/regimen or stop.

### detection_critic

```text
FLAG-SPECIFIC detection critic (regimen_administered_too_rapidly):
- Clinical focus: Unsafe administration rate/regimen requiring a **product/regimen change**
  (or stop when no safe product is needed).
- Accept only when the current product cannot be administered safely at any feasible
  rate/schedule for this patient — a different product/formulation or stop is needed.
- Set logic_error if simply slowing the infusion/titration of the **same** product would
  resolve the problem (that is PRM 6 dose_administered_too_rapidly, not a PRM 5 change).
- Set logic_error if the issue is steady-state dose toxicity (PRM 6) without rate problems.
```

### actor_addendum

```text
Prefer replace with a product/regimen that can be administered safely for the same indication. Discontinue without a substitute only when safe continuation of this role is not required. While the indication still requires therapy, choose replace. causal_explanation must state why slowing the current product's rate is not sufficient (otherwise this belongs to PRM 6). Not knowing an easy substitute is not a reason to discontinue or to return an empty recommendations array. Return an empty recommendations array only when every grounded replace would be unsafe and discontinue is not medically viable.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (regimen_administered_too_rapidly):
- Clinical focus: Safer admin regimen via replace. Discontinue only when safe continuation
  of this role is not required.
- Coverage: replace must remove the administration-rate hazard; fail if it carries the same
  rate/administration problem or drops the indication without rationale. Fail discontinue
  chosen because a safer product was hard to name while the indication still requires therapy.
```

## `safer_drug_required`

Clinical focus: Patient-specific risk warrants a lower-risk on-indication alternative.

### detection_critic

```text
FLAG-SPECIFIC detection critic (safer_drug_required):
- Clinical focus: Safer on-role alternative needed because continuing the current product
  has unacceptable chart-supported patient-specific risk for the flagged health-problem /
  prevention goal.
- Accept only when the **current product** (not generic frailty/age or isolated nonspecific
  labs alone) drives unacceptable risk, with coherent chart-supported rationale
  (comorbidities, concurrent therapies, associated exams/labs, adverse-effect/interaction
  enrichment), including prevention-protocol HPs where continuing the current agent is
  unsafe while a safer product can still serve the same prevention goal.
  Same mechanism is not required.
- Prefer this over leaving the unsafe agent unflagged when continuing-drug risk is the
  clear driver; do not require an efficacy-failure narrative.
- Set logic_error if used for pure efficacy preference without safety rationale (PRM 3),
  for a true allergy/absolute contraindication already covered by allergic_reaction /
  contraindicated_risk_factors, if risk is invented without chart/enrichment support,
  or if only nonspecific frailty/lab findings are cited without product-attributable harm.
```

### actor_addendum

```text
Prefer replace with a lower-risk agent that still covers the same therapeutic role / health-problem or prevention-protocol goal. Discontinue without a substitute only when that role can safely stop. While the role is still required and uncovered, choose replace. A different pharmacologic class is allowed when it preserves that role. causal_explanation must name the patient-specific risk being reduced. Not knowing an easy substitute is not a reason to discontinue or to return an empty recommendations array. Return an empty recommendations array only when every grounded replace would be unsafe and discontinue is not medically viable.
```

### recommendation_grounding

```text
FLAG grounding (safer_drug_required):
- Clinical focus: Risk-driven same-role / same-goal replace. Discontinue without a substitute
  only when the role can safely stop.
- Fail if the cited patient-specific risk is invented without chart support.
```

### recommendation_coverage

```text
FLAG coverage (safer_drug_required):
- Clinical focus: Lower-risk alternative for the same therapeutic role / preventive or
  treatment goal. Discontinue only when that role can safely stop.
- For replace: comparative safety is **in scope** — fail when ``new_medication`` does
  **not** have lower patient-specific risk than ``current_mar_line`` for the **named**
  undesirable event / risk (use chart + any enrichment for both agents). Soft clinical
  risk judgment **is** required for this flag.
- Fail same-class / within-class lateral swaps unless enrichment/chart shows the current
  product carries a harm the replacement specifically avoids.
- Fail intensity drops to a weaker same-role class when the chart goal is acute /
  high-intensity therapy and only chronic/long-term class harms are cited.
- Fail if replace abandons the flagged health problem or any documented active therapeutic
  role without rationale, does not address the named risk, or is an efficacy upgrade
  without a safety rationale. Do not fail solely because the replacement uses a different
  pharmacologic class while still covering the same role **and** reducing the named risk.
- For discontinue: fail if an on-role safer alternative is chart-supported and the stop
  abandons a still-required role without rationale. Fail discontinue chosen because a
  safer agent was hard to name or could not be grounded while the role is still required.
```

### recommendation_safety

```text
FLAG safety (safer_drug_required):
- Net comparative safety vs current_mar_line for the **named** risk — not vs a drug-free ideal.
- For replace: fail when new_medication does not reduce that named risk, worsens
  renal/bleeding/aspiration risk on this chart, or rests only on nonspecific frailty/lab framing.
- Fail non-pharmacologic-only replacement of indicated chemoprophylaxis / essential therapy
  without absolute contraindication / major bleed / HIT.
- Fail maintenance IV fluid/diluent vehicle swaps lacking strong fluid-attributable harm, or
  that drop a still-needed co-indication of the current fluid.
- Do NOT fail solely because new_medication appears on a potentially-inappropriate geriatric
  list when it remains role-preserving and net-safer (or least-harmful) vs current for the
  named risk. Prefer replace when it reduces the named risk and preserves the role.
  Discontinue only when the role can safely stop. Do not accept discontinue merely because
  a safer successor was hard to name or could not be grounded.
```

## `unsafe_multi_agent_association`

Clinical focus: Unsafe co-administration — replace or discontinue the offending agent(s).

### detection_critic

```text
FLAG-SPECIFIC detection critic (unsafe_multi_agent_association):
- Clinical focus: Unsafe multi-agent association resolved by replacing/stopping the high-risk agent.
- Accept only when the chart supports a **material adverse-effect risk or harm** from
  co-administering the named linked agents (toxicity, clinically important interaction,
  contraindicated combination, or documented association-driven AE).
- Set logic_error if the stack is a common or guideline-supported empiric combination
  (including complementary dual coverage) **without** a charted safety signal — that is
  not an unsafe association.
- Set logic_error if targets invent uncharted agents, or if the issue is mere regimen
  simplification / pill-burden / **duplicate same-ingredient MAR lines** (out of scope —
  use dtp_flag="none"; duplicate-line cleanup is unnecessary-therapy detection, not
  unsafe_multi_agent_association).
- Phase-1 has NOT locked the safer covering product; free-text examples are illustrative only.
```

### actor_addendum

```text
Prefer replace of the agent(s) driving the unsafe association with a safer substitute that preserves the role. Discontinue without a substitute only when that role can safely stop (typically an optional add-on once coverage is otherwise secured). While the role is still required and uncovered, choose replace. Do **not** use combine; PRM 1 owns N→1 product consolidation. Not knowing an easy substitute is not a reason to discontinue or to return an empty recommendations array. Return an empty recommendations array only when every grounded replace would be unsafe and discontinue is not medically viable.
```

### recommendation_grounding

```text
FLAG grounding (unsafe_multi_agent_association):
- Clinical focus: Unsafe multi-agent association resolved by replace/discontinue of the offending agent.
- Fail if the candidate invents agents, labs, interaction facts, or AE claims absent from
  SEGMENT [CONTEXT] (chart + enrichment).
```

### recommendation_coverage

```text
FLAG coverage (unsafe_multi_agent_association):
- Clinical focus: Unsafe multi-agent association resolved by replace/discontinue of the offending agent.
- The replacement must resolve the **named safety problem** of the unsafe association
  while still covering the indication when needed.
- Do **not** pass merely because dual therapy was previously "standard" — this flag
  requires a safety-driven replace/discontinue, not empiric stack preference.
- Fail if the plan uses combine (PRM 1 owns N→1 consolidation) or abandons required
  indication coverage without rationale.
```
