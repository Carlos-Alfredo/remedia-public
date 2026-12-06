# FLAG overlays — PRM 4

Git `57014fe1` · `prm_flag_prompt_focus.FLAG_PROMPT_FOCUS`

Inserted as `## SEGMENT [FLAG]` (or critic FLAG slices) when this `dtp_flag` is locked.

## `dose_too_low`

Clinical focus: Meaningful dose increase of the same agent — reject trivial deltas.

### detection_critic

```text
FLAG-SPECIFIC detection critic (dose_too_low):
- Clinical focus: Current dose of the same agent is too low for the indication/response.
- Accept when chart supports under-intensity (vitals, levels, guideline dose).
- Set logic_error if the product itself is wrong (PRM 3) or only risk factors are cited.
```

### actor_addendum

```text
Increase dosage — raise the dose of the **same** medication by a clinically meaningful step (or an explicit titrate-to-target order). Do not propose trivial numeric bumps that do not change clinical intensity.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (dose_too_low):
- Clinical focus: Meaningful same-agent dose increase.
- Coverage: fail if new dose/frequency is trivially unchanged in clinical effect, or if the
  molecule is swapped (that is replace, not increase_dosage).
```

## `duration_too_short`

Clinical focus: Course/duration too short — extend the same agent's course.

### detection_critic

```text
FLAG-SPECIFIC detection critic (duration_too_short):
- Clinical focus: Duration/course too short for the indication.
- Set logic_error if the real issue is wrong drug selection, or if the evidence is really
  about per-dose intensity (that is dose_too_low, not duration).
```

### actor_addendum

```text
The locked action verb is increase_dosage, but the clinical change here is **course length**: extend the duration of the same medication per indication, stating the target course in recommended_action_details. Do not raise the mg strength when only the course length is inadequate.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (duration_too_short):
- Clinical focus: Adequate course length of the same agent.
- Coverage: fail on unexplained molecule replacement, or if the plan raises per-dose
  strength with no duration change when the flagged cause is a too-short course.
```

## `interaction_reduces_active_drug`

Clinical focus: Charted interaction reduces active drug — increase same-agent exposure.

### detection_critic

```text
FLAG-SPECIFIC detection critic (interaction_reduces_active_drug):
- Clinical focus: Interaction reduces active drug exposure.
- Accept with chart-supported interacting pair; set logic_error on speculation.
- Locked action is same-agent increase; do not invent replace/discontinue of the interactant
  here (other PRMs/flags), but the explanation should acknowledge the interaction pair.
```

### actor_addendum

```text
Increase dosage of the **same** medication to offset reduced active drug from a charted interaction. In causal_explanation, name the interacting pair and why dose adjustment of this agent (rather than only noting the interactant) is the chosen resolution under this PRM 4 lock — do not silently dose-chase.
```

### recommendation_grounding

```text
FLAG grounding (interaction_reduces_active_drug):
- Clinical focus: Offset interaction by same-agent increase.
- Interacting partner/effect must be chart-supported; fail if invented.
```

### recommendation_coverage

```text
FLAG coverage (interaction_reduces_active_drug):
- Clinical focus: Meaningful same-agent exposure increase addressing the named interaction.
- Fail if the molecule is swapped, or if explanation ignores the charted interactant entirely.
```

## `interval_too_infrequent`

Clinical focus: Shorten dosing interval of the same medication.

### detection_critic

```text
FLAG-SPECIFIC detection critic (interval_too_infrequent):
- Clinical focus: Interval too long for needed exposure/response.
- Set logic_error if the issue is molecule choice rather than schedule, or if evidence is
  really about a single underdose with an appropriate interval (dose_too_low).
```

### actor_addendum

```text
Increase dosage — the flagged cause is schedule sparsity, so **shorten the dosing interval** of the same medication; raise per-dose strength only if an interval change alone cannot reach adequate exposure.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (interval_too_infrequent):
- Clinical focus: Meaningful interval shortening of the same agent.
- Coverage: the plan should primarily shorten the interval; fail if molecule changes, if
  schedule is effectively unchanged, or if only per-dose strength rises with no schedule
  rationale when the flagged cause is infrequent dosing.
```
