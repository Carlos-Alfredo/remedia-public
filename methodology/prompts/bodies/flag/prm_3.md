# FLAG overlays — PRM 3

Git `57014fe1` · `prm_flag_prompt_focus.FLAG_PROMPT_FOCUS`

Inserted as `## SEGMENT [FLAG]` (or critic FLAG slices) when this `dtp_flag` is locked.

## `condition_refractory`

Clinical focus: Documented failure of the current agent. Replace, or discontinue only when the problem is already controlled.

### detection_critic

```text
FLAG-SPECIFIC detection critic (condition_refractory):
- Clinical focus: Condition refractory to the current drug (documented failure).
- Set logic_error without chart-supported inadequate response/failure.
```

### actor_addendum

```text
Replace with an on-role substitute after documented failure of the current agent for the same indication. Discontinue without a substitute only when the health problem is already controlled and a substitute is not necessary. Not knowing an easy substitute is not a reason to discontinue or to return an empty recommendations array. While the problem remains uncontrolled, choose replace. Return an empty recommendations array only when every on-role substitute that can be grounded would be unsafe on this chart.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (condition_refractory):
- Clinical focus: Failure-driven replace. Discontinue without a substitute only when the
  health problem is already controlled and a substitute is not necessary.
- Coverage: for replace, same-indication substitute; fail if unrelated class switch without
  failure rationale. For discontinue: fail unless the chart shows the problem is already
  controlled and a substitute is not necessary. Fail a discontinue or an empty
  recommendations array chosen because a substitute was hard to name while the problem
  remains uncontrolled. An empty array is acceptable only when every grounded on-role
  substitute would be unsafe.
```

### recommendation_safety

```text
FLAG-SPECIFIC safety (condition_refractory):
- Documented failure authorizes a **safe** same-indication substitute. Discontinue without
  a substitute only when the health problem is already controlled and a substitute is not
  necessary. An empty recommendations array is acceptable only when every grounded
  on-role substitute would be unsafe.
- Do not accept a successor that is contraindicated by the failure phenotype or by
  active chart barriers, even when the allowlist includes replace.
```

## `dose_or_exposure_inadequate`

Clinical focus: Product appropriate; dose/exposure inadequate — defer PRM 4.

### detection_critic

```text
FLAG-SPECIFIC detection critic (dose_or_exposure_inadequate):
- Clinical focus: Appropriate product but inadequate dose/interval/level — defer PRM 4.
- VALID phase-1 stop (action none). Set logic_error if used when the product itself is wrong
  for the indication (should be replace/consolidation instead).
```

### actor_addendum

```text
No PRM 3 regimen change — the product is appropriate but dose/exposure is inadequate; defer intensification of the same agent to PRM 4.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (dose_or_exposure_inadequate):
- Phase-2 should not run; fail if a product swap is proposed under this deferral flag.
```

## `inappropriate_dosage_form`

Clinical focus: Dosage form/route inappropriate — prefer replace; discontinue only when the role can safely stop.

### detection_critic

```text
FLAG-SPECIFIC detection critic (inappropriate_dosage_form):
- Clinical focus: Form/route mismatch (not wrong molecule for efficacy).
- Set logic_error if the explanation is only about choosing a different active ingredient
  for better efficacy without form/route problems.
```

### actor_addendum

```text
Prefer replace with an appropriate dosage form or product for the same indication/route need. Discontinue without a substitute only when that role is already covered on the chart or the health problem is already controlled and this form is not necessary. While the role is still required and uncovered, choose replace. Not knowing an easy substitute is not a reason to discontinue or to return an empty recommendations array. Return an empty recommendations array only when every grounded replace would be unsafe and discontinue is not medically viable.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (inappropriate_dosage_form):
- Clinical focus: Form/route correction via replace. Discontinue without a substitute only
  when the role is already covered or the problem is already controlled.
- Coverage: for replace, new product should fix the form/route problem; fail if unexplained
  molecule swap only. For discontinue: fail if a still-required uncovered role is abandoned,
  or if discontinue was chosen because an acceptable form or route was hard to name.
```

## `not_effective_for_problem`

Clinical focus: Drug not effective for the medical problem — prefer replace; discontinue only when the role can safely stop.

### detection_critic

```text
FLAG-SPECIFIC detection critic (not_effective_for_problem):
- Clinical focus: Wrong/ineffective agent for the problem's therapeutic role/goal.
- Accept only when chart supports product ineffectiveness for that role; a different
  pharmacologic class is fine only if it still serves the same role.
- Set logic_error if evidence only shows underdose of an appropriate agent (PRM 4 defer),
  if the only coherent chart issue is continuing-drug safety/toxicity (PRM 5), or if the
  swap targets a different health problem or a different clinical purpose under the same
  health-problem label.
```

### actor_addendum

```text
Prefer replace with an agent effective for the **same therapeutic role / clinical goal** of the flagged health problem. Discontinue without a substitute only when that role is already covered on the chart or the health problem is already controlled and a substitute is not necessary. While the role is still required and uncovered, choose replace. A different pharmacologic class is acceptable only when it still serves that same role. Do not substitute an agent that addresses a different clinical purpose under the same health-problem label. Not knowing an easy substitute is not a reason to discontinue or to return an empty recommendations array. Return an empty recommendations array only when every grounded replace would be unsafe and discontinue is not medically viable.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (not_effective_for_problem):
- Clinical focus: Effective agent for the same therapeutic role. Discontinue without a
  substitute only when the role is already covered or the problem is already controlled.
- Coverage: for replace, new_medication must preserve the flagged therapeutic role; fail on
  substitutes for a different health problem or different clinical purpose, or if a
  documented active role of the stopped agent is dropped without rationale. Do not fail
  solely for a different pharmacologic class when the same role is preserved. For
  discontinue: fail if a still-required uncovered role is abandoned, or if discontinue was
  chosen because an on-role substitute was hard to name.
```

## `not_most_effective_for_indication`

Clinical focus: Same-indication efficacy gap — prefer replace; discontinue only when the role can safely stop.

### detection_critic

```text
FLAG-SPECIFIC detection critic (not_most_effective_for_indication):
- Clinical focus: Current agent is not the most effective for this indication /
  health-problem therapeutic role/goal.
- Accept when chart supports a better on-role agent choice for the flagged health
  problem, including a different pharmacologic class that still serves that same
  therapeutic role (same mechanism is not required).
- Set logic_error if the issue is pure underdose of an appropriate product (defer PRM 4),
  if ≥2 targets need N→1 consolidation (PRM 1 combine scope — set dtp_flag="none" here),
  if the only coherent chart issue is continuing-drug safety/toxicity (PRM 5), or if the
  proposed swap would abandon the flagged health problem's therapeutic role for a
  different clinical purpose.
```

### actor_addendum

```text
Prefer replace with a more effective agent for the **same indication / therapeutic role** (same health problem or prevention-protocol goal). Discontinue without a substitute only when that role is already covered on the chart or the health problem is already controlled and a substitute is not necessary. While the role is still required and uncovered, choose replace. A different pharmacologic class is allowed only when it still serves that same role. Do not substitute therapy for a **different** health problem, or a different clinical purpose under the same label. Not knowing an easy substitute is not a reason to discontinue or to return an empty recommendations array. Return an empty recommendations array only when every grounded replace would be unsafe and discontinue is not medically viable.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (not_most_effective_for_indication):
- Clinical focus: Same-indication / same-role efficacy replace. Discontinue without a
  substitute only when the role is already covered or the problem is already controlled.
- Coverage: for replace, new_medication must preserve the flagged therapeutic role; fail if
  the plan is effectively discontinue + add for a different clinical purpose, or drops a
  documented active role of the stopped agent without rationale. Do not fail solely because
  the replacement uses a different pharmacologic class while still covering the same role.
  For discontinue: fail if a still-required uncovered role is abandoned, or if discontinue
  was chosen because a more effective agent was hard to name.
```
