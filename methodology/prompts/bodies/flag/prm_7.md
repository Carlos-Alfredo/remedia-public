# FLAG overlays — PRM 7

Git `57014fe1` · `prm_flag_prompt_focus.FLAG_PROMPT_FOCUS`

Inserted as `## SEGMENT [FLAG]` (or critic FLAG slices) when this `dtp_flag` is locked.

## `cannot_swallow_or_self_administer`

Clinical focus: Swallowing/admin barrier — alternative route/formulation.

### detection_critic

```text
FLAG-SPECIFIC detection critic (cannot_swallow_or_self_administer):
- Clinical focus: Cannot swallow or self-administer as currently prescribed.
- Require chart support (NPO, vomiting, dysphagia, dexterity, no caregiver, etc.).
- Set logic_error without chart admin barrier, or if the issue is preference/cost/forgetfulness
  (other PRM 7 flags).
```

### actor_addendum

```text
Replace with an alternative route or formulation the patient can take for the same indication (e.g. liquid, crushable, patch, injectable). Do not keep an oral solid the patient cannot take.
```

### recommendation_grounding

```text
FLAG grounding (cannot_swallow_or_self_administer):
- Admin barrier must be chart-supported; fail if invented.
```

### recommendation_coverage

```text
FLAG coverage (cannot_swallow_or_self_administer):
- Clinical focus: Administrable alternative for the same indication.
- Fail if the new product has the same admin barrier (e.g. another oral solid when NPO),
  or if the indication is left uncovered without rationale.
```

## `drug_not_available`

Clinical focus: Drug unavailable — available therapeutic equivalent.

### detection_critic

```text
FLAG-SPECIFIC detection critic (drug_not_available):
- Clinical focus: Availability/shortage barrier requiring an available equivalent.
- Require chart or context support that the current drug is unavailable.
- Set logic_error without availability evidence, or if the issue is cost preference alone
  (cost flags) or swallow/admin barrier (cannot_swallow_or_self_administer).
```

### actor_addendum

```text
Replace with an available therapeutic equivalent for the same indication. causal_explanation must cite the availability barrier.
```

### recommendation_grounding

```text
FLAG grounding (drug_not_available):
- Availability barrier must be chart/context-supported; fail if invented.
```

### recommendation_coverage

```text
FLAG coverage (drug_not_available):
- Clinical focus: Available equivalent for the same indication.
- Fail if the replacement abandons the indication, or if it is the same unavailable product.
```

## `patient_does_not_understand`

Clinical focus: Charted understanding barrier — optimize education; keep same drug.

### detection_critic

```text
FLAG-SPECIFIC detection critic (patient_does_not_understand):
- Clinical focus: Documented lack of understanding affecting use.
- PRM SEGMENT owns the none-without-adherence-evidence bar; here set logic_error only if
  this flag is claimed without chart support.
```

### actor_addendum

```text
Optimize — education and simplified instructions; keep the same drug.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (patient_does_not_understand):
- Clinical focus: Education/optimize, same drug.
- Coverage: fail if molecule is replaced under an optimize lock.
```

## `patient_forgets`

Clinical focus: Forgetfulness — reminders/packaging; keep same drug.

### detection_critic

```text
FLAG-SPECIFIC detection critic (patient_forgets):
- Clinical focus: Documented forgetfulness/missed doses.
- Set logic_error without chart support; none is valid without evidence.
```

### actor_addendum

```text
Optimize — reminders, packaging, or schedule simplification; keep the same drug.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (patient_forgets):
- Clinical focus: Optimize adherence supports, same drug.
- Coverage: fail if the molecule is replaced under an optimize lock, or if no reminder/
  packaging/schedule support is described.
```

## `patient_prefers_not_to_take_optimize`

Clinical focus: Preference barrier addressable with adherence support — keep same drug.

### detection_critic

```text
FLAG-SPECIFIC detection critic (patient_prefers_not_to_take_optimize):
- Clinical focus: Preference issue solvable without product change (counseling, schedule,
  formulation support) while keeping the same agent.
- Set logic_error without chart preference/refusal support, or if chart shows the patient
  will not take this molecule at all (that is patient_prefers_not_to_take_replace).
```

### actor_addendum

```text
Optimize — address preference with adherence support; keep the same drug. Do not replace the molecule under this optimize lock.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (patient_prefers_not_to_take_optimize):
- Clinical focus: Optimize same drug for preference.
- Coverage: fail if the molecule is replaced, or if no adherence-support plan is described.
```

## `patient_prefers_not_to_take_replace`

Clinical focus: Preference requires an acceptable alternative product.

### detection_critic

```text
FLAG-SPECIFIC detection critic (patient_prefers_not_to_take_replace):
- Clinical focus: Preference/refusal requires a different product the patient will take.
- Set logic_error without chart support for refusal/preference needing replace, or if
  adherence supports on the same drug would clearly suffice (optimize flag instead).
```

### actor_addendum

```text
Replace with an acceptable alternative the patient will take for the **same therapeutic goal**. causal_explanation must cite the preference/refusal.
```

### recommendation_grounding

```text
FLAG grounding (patient_prefers_not_to_take_replace):
- Preference/refusal must be chart-supported; fail if invented.
```

### recommendation_coverage

```text
FLAG coverage (patient_prefers_not_to_take_replace):
- Clinical focus: Acceptable alternative for preference.
- Fail if the replacement abandons the therapeutic goal, or if it is the same molecule
  with only counseling (that is optimize, not replace).
```

## `regimen_complexity_combine`

Clinical focus: Pill-burden / schedule complexity — optimize adherence on the same agents.

### detection_critic

```text
FLAG-SPECIFIC detection critic (regimen_complexity_combine):
- Clinical focus: Regimen complexity/pill burden that can be improved with adherence
  optimization (timing, packaging, counseling) without changing the therapeutic product set.
- Set logic_error if the real fix is N→1 covering-product consolidation (PRM 1 combine scope)
  or if targets are unrelated PRN stacks / mechanism-distinct rescues.
```

### actor_addendum

```text
Optimize the existing regimen for adherence (synchronize timing, blister pack, patient education) without swapping products. Do **not** combine — PRM 1 owns N→1 product consolidation.
```

### recommendation_grounding

```text
FLAG grounding (regimen_complexity_combine):
- Clinical focus: Adherence optimization on current agents.
- Fail if the candidate invents new drugs or proposes combine/N→1 consolidation.
```

### recommendation_coverage

```text
FLAG coverage (regimen_complexity_combine):
- Clinical focus: Same agents with improved adherence plan.
- Fail if action is combine/replace without an adherence-only rationale.
```

## `too_expensive_optimize`

Clinical focus: Cost barrier — support strategies while keeping same drug when possible.

### detection_critic

```text
FLAG-SPECIFIC detection critic (too_expensive_optimize):
- Clinical focus: Cost barrier addressable without product change (assistance programs,
  quantity/refill support, schedule simplification) while keeping the same agent.
- Require chart support for a cost/access barrier.
- Set logic_error without cost evidence, or if a lower-cost therapeutic equivalent is
  clearly required (too_expensive_replace).
```

### actor_addendum

```text
Optimize — cost-support strategies while keeping the same drug when possible. Do not replace the molecule under this optimize lock.
```

### recommendation_coverage

```text
FLAG-SPECIFIC recommendation critic (too_expensive_optimize):
- Clinical focus: Cost optimize, same drug.
- Coverage: fail if the molecule is replaced, or if no cost-support strategy is described.
```

## `too_expensive_replace`

Clinical focus: Cost requires lower-cost therapeutic equivalent.

### detection_critic

```text
FLAG-SPECIFIC detection critic (too_expensive_replace):
- Clinical focus: Cost barrier requires changing to a lower-cost therapeutic equivalent.
- Require chart support for cost/access driving a product change.
- Set logic_error without cost evidence, or if same-drug cost supports would clearly
  suffice (too_expensive_optimize).
```

### actor_addendum

```text
Replace with a lower-cost therapeutic equivalent for the **same indication**. causal_explanation must cite the cost barrier.
```

### recommendation_grounding

```text
FLAG grounding (too_expensive_replace):
- Cost/access barrier must be chart-supported; fail if invented.
```

### recommendation_coverage

```text
FLAG coverage (too_expensive_replace):
- Clinical focus: Lower-cost equivalent for the same indication.
- Fail if the replacement abandons the indication, or if it is the same branded product
  with only assistance paperwork (that is optimize, not replace).
```
