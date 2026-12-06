# FLAG overlays — PRM 6

Git `57014fe1` · `prm_flag_prompt_focus.FLAG_PROMPT_FOCUS`

Inserted as `## SEGMENT [FLAG]` (or critic FLAG slices) when this `dtp_flag` is locked.

## `dose_administered_too_rapidly`

Clinical focus: Administration/titration too rapid — slow same agent.

### detection_critic

```text
FLAG-SPECIFIC detection critic (dose_administered_too_rapidly):
- Clinical focus: Too-rapid administration/titration toxicity.
- Accept when the chart supports a rate/titration problem (infusion-rate reaction,
  too-fast up-titration) resolvable by slowing the **same** product.
- Set logic_error on speculation, or if the same product cannot be given safely at any
  feasible rate — that is a PRM 5 product replace, not a rate slowdown.
```

### actor_addendum

```text
Reduce dosage — slower titration or administration rate of the **same** medication; state the safer rate/titration schedule in recommended_action_details.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (dose_administered_too_rapidly):
- Clinical focus: Safer rate for the same agent.
- Coverage: fail if the molecule is swapped, or if no concrete slower rate/titration is
  described.
```

## `dose_too_high`

Clinical focus: Intensity above indication / toxic dose of the same agent — not mere risk factors.

### detection_critic

```text
FLAG-SPECIFIC detection critic (dose_too_high):
- Clinical focus: Per-dose / total amount above what the **charted** indication role warrants,
  or toxicity from excess exposure of this same agent.
- Judge amount against the indication-intensity ladder (maintenance/ordinary prevention vs
  high-risk prophylaxis vs active/rescue). Critical illness or risk factors alone do not
  authorize active-treatment amounts for a prevention/maintenance role.
- PRM SEGMENT owns none-vs-risk-factor calibration; this FLAG segment only scores a positive
  dose_too_high claim.
- Set logic_error if dose_too_high is claimed from risk factors alone without excess
  intensity/toxicity relative to the charted role.
```

### actor_addendum

```text
Prefer reduce_dosage — lower the dose of the same medication to an indication-appropriate intensity that keeps therapy effective and safe. Discontinue only when continued exposure of this agent is not medically justified (the product should be removed rather than titrated). Not knowing a lower dose or a longer interval is not a reason to discontinue or to return an empty recommendations array. Prefer the same-agent change that keeps therapy effective and safe.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (dose_too_high):
- Clinical focus: Same-agent dose reduction. Discontinue only when continued exposure is
  not medically justified.
- Coverage: fail if molecule is swapped (replace), or if reduce_dosage does not meaningfully
  lower exposure when that verb is chosen. Fail discontinue chosen because a lower dose was
  hard to name.
```

## `duration_too_long`

Clinical focus: Duration too long — prefer a shorter course of the same agent.

### detection_critic

```text
FLAG-SPECIFIC detection critic (duration_too_long):
- Clinical focus: Course longer than indicated.
- Set logic_error without chart/guideline support for excess duration, or if the evidence
  is really about per-dose intensity (that is dose_too_high, not duration).
```

### actor_addendum

```text
Prefer reduce_dosage with a **course-length** change: shorten or taper the same medication's course per guideline, stating the target end/taper in recommended_action_details. Do not cut the mg strength when only the course length is excessive. Discontinue only when continued exposure of this agent is not medically justified. Not knowing a lower dose or a longer interval is not a reason to discontinue or to return an empty recommendations array. Prefer the same-agent change that keeps therapy effective and safe.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (duration_too_long):
- Clinical focus: Shorten/taper the same agent's course. Discontinue only when continued
  exposure is not medically justified.
- Coverage: for reduce_dosage, fail if the plan only lowers per-dose strength with no
  course-length change when the flagged cause is excess duration. Fail discontinue chosen
  because a shorter course was hard to name.
```

## `frequency_too_short`

Clinical focus: Dosing interval too short / too frequent for indication.

### detection_critic

```text
FLAG-SPECIFIC detection critic (frequency_too_short):
- Clinical focus: Frequency/interval more intensive than the **charted** indication role
  warrants (excess daily/schedule exposure of the same agent).
- Judge schedule against the indication-intensity ladder: maintenance/ordinary prevention
  usually uses the least intensive standard interval for that role; high-risk prophylaxis may
  use the upper prophylactic schedule when chart-supported; active/rescue schedules require
  chart acuity or a labeled high-intensity regimen for that role.
- Dual indication labels do not automatically authorize the shorter interval; do not invent
  active-treatment frequency from critical illness or risk factors alone.
- Set logic_error if only risk factors are cited without excess schedule intensity vs the
  charted role, or if a ``none``/rebuttal upgrades prevention/maintenance to rescue frequency
  without chart acuity.
```

### actor_addendum

```text
Prefer reduce_dosage — the flagged cause is schedule intensity, so **lengthen the dosing interval** of the same medication; reduce per-dose strength only if an interval change alone cannot reach safe exposure. Discontinue only when continued exposure of this agent is not medically justified. Not knowing a lower dose or a longer interval is not a reason to discontinue or to return an empty recommendations array. Prefer the same-agent change that keeps therapy effective and safe.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (frequency_too_short):
- Clinical focus: Less intensive schedule of the same agent. Discontinue only when continued
  exposure is not medically justified.
- Coverage: for reduce_dosage, the plan should primarily lengthen the interval; fail if it
  only cuts per-dose strength with no schedule rationale when the flagged cause is frequency.
  Fail discontinue chosen because a longer interval was hard to name.
```

## `interaction_toxic_reaction`

Clinical focus: Toxic interaction — prefer reducing exposure of the same agent.

### detection_critic

```text
FLAG-SPECIFIC detection critic (interaction_toxic_reaction):
- Clinical focus: Interaction causing toxic reaction.
- Require chart-supported interaction; set logic_error on speculation.
- Allowed actions are same-agent reduction or discontinue; do not invent replace of the
  interactant here, but the explanation should name the interacting pair and toxic effect.
```

### actor_addendum

```text
Prefer reduce_dosage of the **same** medication to address the toxic interaction. Discontinue only when continued exposure of this agent is not medically justified. In causal_explanation, name the interacting pair and why the chosen action addresses the toxicity — do not silently dose-chase without acknowledging the interactant. Not knowing a lower dose or a longer interval is not a reason to discontinue or to return an empty recommendations array. Prefer the same-agent change that keeps therapy effective and safe.
```

### recommendation_grounding

```text
FLAG grounding (interaction_toxic_reaction):
- Clinical focus: Same-agent reduction. Discontinue only when continued exposure is not medically justified.
- Interaction/toxicity claims must be chart-consistent; fail if invented.
```

### recommendation_coverage

```text
FLAG coverage (interaction_toxic_reaction):
- Clinical focus: Meaningful exposure reduction of the same agent. Discontinue only when
  continued exposure is not medically justified.
- Fail if the molecule is swapped (replace), or if explanation ignores the charted
  interactant entirely. Fail discontinue chosen because a lower dose was hard to name.
```
