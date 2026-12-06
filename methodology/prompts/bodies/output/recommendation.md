# OUTPUT — recommendation (phase 2)

Git `57014fe1` · `prompt_blocks.build_output_format_block`

Phase-2 OUTPUT is rendered from the recommendation JSON schema for the locked verb. `{medication}` / `{health_problem}` stand in for chart fields. Safety/coverage/grounding critics use unlabeled return JSON, not this segment.

## Locked action `add`

```text
## SEGMENT [OUTPUT]
OUTPUT FORMAT:
Return ONLY a JSON object with a "recommendations" array (0 or 1 row per call).
{
  "recommendations": [
    {
      "causal_explanation": "[REQUIRED (max 600 chars). Explain why {medication} is not effective for {health_problem} and why the chosen action keeps therapy effective and safe. If discontinue, why stopping is medically viable (role already covered, or the problem is already controlled), not because a substitute was hard to name. If a guideline is provided, state which recommendation supports the decision; if risk_level is 'high', justify why it is acceptable. COMPARATOR GROUNDING: state a drug as present, prescribed, or co-administered ONLY if it is on the current chart/regimen. Any drug that is NOT on the regimen — including a guideline-listed option or an alternative you weighed and rejected — must be named explicitly as a considered, non-charted alternative (e.g. 'chosen over the alternative <drug>, which is not on the regimen'), never phrased as if it were already ordered or being combined with a charted drug.]",
      "recommendation_resume": "[REQUIRED when action is not 'none' (max 200 chars, one sentence). Compact history line for this recommendation using Line aliases (e.g. 'Discontinued mar_line_1 due to bleeding risks.'). Distinct from causal_explanation — this feeds the patient-wide recommendation history prompt. Use empty string when action is 'none'.]"
    }
  ]
}
```

## Locked action `combine`

```text
## SEGMENT [OUTPUT]
OUTPUT FORMAT:
Return ONLY a JSON object with a "recommendations" array (0 or 1 row per call).
{
  "recommendations": [
    {
      "causal_explanation": "[REQUIRED (max 600 chars). Explain why {medication} is not effective for {health_problem} and why the chosen action keeps therapy effective and safe. If discontinue, why stopping is medically viable (role already covered, or the problem is already controlled), not because a substitute was hard to name. If a guideline is provided, state which recommendation supports the decision; if risk_level is 'high', justify why it is acceptable. COMPARATOR GROUNDING: state a drug as present, prescribed, or co-administered ONLY if it is on the current chart/regimen. Any drug that is NOT on the regimen — including a guideline-listed option or an alternative you weighed and rejected — must be named explicitly as a considered, non-charted alternative (e.g. 'chosen over the alternative <drug>, which is not on the regimen'), never phrased as if it were already ordered or being combined with a charted drug.]",
      "recommendation_resume": "[REQUIRED when action is not 'none' (max 200 chars, one sentence). Compact history line for this recommendation using Line aliases (e.g. 'Discontinued mar_line_1 due to bleeding risks.'). Distinct from causal_explanation — this feeds the patient-wide recommendation history prompt. Use empty string when action is 'none'.]"
    }
  ]
}
```

## Locked action `discontinue`

```text
## SEGMENT [OUTPUT]
OUTPUT FORMAT:
Return ONLY a JSON object with a "recommendations" array (0 or 1 row per call).
{
  "recommendations": [
    {
      "causal_explanation": "[REQUIRED (max 600 chars). Explain why {medication} is not effective for {health_problem} and why the chosen action keeps therapy effective and safe. If discontinue, why stopping is medically viable (role already covered, or the problem is already controlled), not because a substitute was hard to name. If a guideline is provided, state which recommendation supports the decision; if risk_level is 'high', justify why it is acceptable. COMPARATOR GROUNDING: state a drug as present, prescribed, or co-administered ONLY if it is on the current chart/regimen. Any drug that is NOT on the regimen — including a guideline-listed option or an alternative you weighed and rejected — must be named explicitly as a considered, non-charted alternative (e.g. 'chosen over the alternative <drug>, which is not on the regimen'), never phrased as if it were already ordered or being combined with a charted drug.]",
      "recommendation_resume": "[REQUIRED when action is not 'none' (max 200 chars, one sentence). Compact history line for this recommendation using Line aliases (e.g. 'Discontinued mar_line_1 due to bleeding risks.'). Distinct from causal_explanation — this feeds the patient-wide recommendation history prompt. Use empty string when action is 'none'.]",
      "reason_for_ineffectiveness": "[REQUIRED when discontinuing. Why stopping {medication} is medically viable for {health_problem} (the role is already covered, or the problem is already controlled and a substitute is not necessary). Do not cite inability to name a substitute.]",
      "recommended_action_details": "[Describe ONLY stopping {medication} (deprescribe/taper/monitor) and non-drug measures; do not name another drug to start.]",
      "addressed_symptom": "[REQUIRED. For symptomatic-treatment actionable recommendations (action not 'none'): exact target symptom name from symptom_indication / symptomatic focus context. Otherwise: exact name of an ASSOCIATED SYMPTOM this recommendation addresses as part of condition or prevention care, or 'N/A'.]",
      "risk_level": "[REQUIRED. One of none|low|moderate|high (prioritize none/low/moderate; justify 'high' in causal_explanation). 'fatal' is forbidden.]"
    }
  ]
}
```

## Locked action `increase_dosage`

```text
## SEGMENT [OUTPUT]
OUTPUT FORMAT:
Return ONLY a JSON object with a "recommendations" array (0 or 1 row per call).
{
  "recommendations": [
    {
      "causal_explanation": "[REQUIRED (max 600 chars). Explain why {medication} is not effective for {health_problem} and why the chosen action keeps therapy effective and safe. If discontinue, why stopping is medically viable (role already covered, or the problem is already controlled), not because a substitute was hard to name. If a guideline is provided, state which recommendation supports the decision; if risk_level is 'high', justify why it is acceptable. COMPARATOR GROUNDING: state a drug as present, prescribed, or co-administered ONLY if it is on the current chart/regimen. Any drug that is NOT on the regimen — including a guideline-listed option or an alternative you weighed and rejected — must be named explicitly as a considered, non-charted alternative (e.g. 'chosen over the alternative <drug>, which is not on the regimen'), never phrased as if it were already ordered or being combined with a charted drug.]",
      "recommendation_resume": "[REQUIRED when action is not 'none' (max 200 chars, one sentence). Compact history line for this recommendation using Line aliases (e.g. 'Discontinued mar_line_1 due to bleeding risks.'). Distinct from causal_explanation — this feeds the patient-wide recommendation history prompt. Use empty string when action is 'none'.]"
    }
  ]
}
```

## Locked action `none`

```text
## SEGMENT [OUTPUT]
OUTPUT FORMAT:
Return ONLY a JSON object with a "recommendations" array (0 or 1 row per call).
{
  "recommendations": [
    {
      "causal_explanation": "[REQUIRED (max 600 chars). Explain why {medication} is not effective for {health_problem} and why the chosen action keeps therapy effective and safe. If discontinue, why stopping is medically viable (role already covered, or the problem is already controlled), not because a substitute was hard to name. If a guideline is provided, state which recommendation supports the decision; if risk_level is 'high', justify why it is acceptable. COMPARATOR GROUNDING: state a drug as present, prescribed, or co-administered ONLY if it is on the current chart/regimen. Any drug that is NOT on the regimen — including a guideline-listed option or an alternative you weighed and rejected — must be named explicitly as a considered, non-charted alternative (e.g. 'chosen over the alternative <drug>, which is not on the regimen'), never phrased as if it were already ordered or being combined with a charted drug.]",
      "recommendation_resume": "[REQUIRED when action is not 'none' (max 200 chars, one sentence). Compact history line for this recommendation using Line aliases (e.g. 'Discontinued mar_line_1 due to bleeding risks.'). Distinct from causal_explanation — this feeds the patient-wide recommendation history prompt. Use empty string when action is 'none'.]"
    }
  ]
}
```

## Locked action `optimize`

```text
## SEGMENT [OUTPUT]
OUTPUT FORMAT:
Return ONLY a JSON object with a "recommendations" array (0 or 1 row per call).
{
  "recommendations": [
    {
      "causal_explanation": "[REQUIRED (max 600 chars). Explain why {medication} is not effective for {health_problem} and why the chosen action keeps therapy effective and safe. If discontinue, why stopping is medically viable (role already covered, or the problem is already controlled), not because a substitute was hard to name. If a guideline is provided, state which recommendation supports the decision; if risk_level is 'high', justify why it is acceptable. COMPARATOR GROUNDING: state a drug as present, prescribed, or co-administered ONLY if it is on the current chart/regimen. Any drug that is NOT on the regimen — including a guideline-listed option or an alternative you weighed and rejected — must be named explicitly as a considered, non-charted alternative (e.g. 'chosen over the alternative <drug>, which is not on the regimen'), never phrased as if it were already ordered or being combined with a charted drug.]",
      "recommendation_resume": "[REQUIRED when action is not 'none' (max 200 chars, one sentence). Compact history line for this recommendation using Line aliases (e.g. 'Discontinued mar_line_1 due to bleeding risks.'). Distinct from causal_explanation — this feeds the patient-wide recommendation history prompt. Use empty string when action is 'none'.]"
    }
  ]
}
```

## Locked action `reduce_dosage`

```text
## SEGMENT [OUTPUT]
OUTPUT FORMAT:
Return ONLY a JSON object with a "recommendations" array (0 or 1 row per call).
{
  "recommendations": [
    {
      "causal_explanation": "[REQUIRED (max 600 chars). Explain why {medication} is not effective for {health_problem} and why the chosen action keeps therapy effective and safe. If discontinue, why stopping is medically viable (role already covered, or the problem is already controlled), not because a substitute was hard to name. If a guideline is provided, state which recommendation supports the decision; if risk_level is 'high', justify why it is acceptable. COMPARATOR GROUNDING: state a drug as present, prescribed, or co-administered ONLY if it is on the current chart/regimen. Any drug that is NOT on the regimen — including a guideline-listed option or an alternative you weighed and rejected — must be named explicitly as a considered, non-charted alternative (e.g. 'chosen over the alternative <drug>, which is not on the regimen'), never phrased as if it were already ordered or being combined with a charted drug.]",
      "recommendation_resume": "[REQUIRED when action is not 'none' (max 200 chars, one sentence). Compact history line for this recommendation using Line aliases (e.g. 'Discontinued mar_line_1 due to bleeding risks.'). Distinct from causal_explanation — this feeds the patient-wide recommendation history prompt. Use empty string when action is 'none'.]"
    }
  ]
}
```

## Locked action `replace`

```text
## SEGMENT [OUTPUT]
OUTPUT FORMAT:
Return ONLY a JSON object with a "recommendations" array (0 or 1 row per call).
{
  "recommendations": [
    {
      "causal_explanation": "[REQUIRED (max 600 chars). Explain why {medication} is not effective for {health_problem} and why the chosen action keeps therapy effective and safe. If discontinue, why stopping is medically viable (role already covered, or the problem is already controlled), not because a substitute was hard to name. If a guideline is provided, state which recommendation supports the decision; if risk_level is 'high', justify why it is acceptable. COMPARATOR GROUNDING: state a drug as present, prescribed, or co-administered ONLY if it is on the current chart/regimen. Any drug that is NOT on the regimen — including a guideline-listed option or an alternative you weighed and rejected — must be named explicitly as a considered, non-charted alternative (e.g. 'chosen over the alternative <drug>, which is not on the regimen'), never phrased as if it were already ordered or being combined with a charted drug.]",
      "recommendation_resume": "[REQUIRED when action is not 'none' (max 200 chars, one sentence). Compact history line for this recommendation using Line aliases (e.g. 'Discontinued mar_line_1 due to bleeding risks.'). Distinct from causal_explanation — this feeds the patient-wide recommendation history prompt. Use empty string when action is 'none'.]",
      "reason_for_ineffectiveness": "[One of: 'not_most_effective', 'refractory', 'not_effective_for_disorder', 'inadequate_form', 'contraindicated'.]",
      "recommended_replacement": "[REQUIRED for replace. Same as new_medication — the substitute drug for {health_problem}.]",
      "new_medication": "[REQUIRED for replace. Novel replacement drug name only (no Line id yet).]",
      "recommended_dosage": "[REQUIRED when a drug is prescribed: exactly two words (amount + unit), e.g. '5 mg'. No route or schedule here.]",
      "recommended_frequency": "[REQUIRED when a drug is prescribed: schedule only, e.g. 'once daily'.]",
      "indication": "[REQUIRED when introducing or substituting a drug (add/replace/combine). Primary chart health-problem label for new_medication (usually the flow health_problem when it remains covered).]",
      "addressed_symptom": "[REQUIRED. For symptomatic-treatment actionable recommendations (action not 'none'): exact target symptom name from symptom_indication / symptomatic focus context. Otherwise: exact name of an ASSOCIATED SYMPTOM this recommendation addresses as part of condition or prevention care, or 'N/A'.]",
      "risk_level": "[REQUIRED. One of none|low|moderate|high (prioritize none/low/moderate; justify 'high' in causal_explanation). 'fatal' is forbidden.]"
    }
  ]
}
```
