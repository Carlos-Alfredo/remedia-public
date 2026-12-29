# Extraction — Patient demographics

Git `57014fe1` · `list_collect._patient`

## `vf.extract.list.patient`

```text
## SEGMENT [DEFAULT]
Write the patient's age and sex as the chart states them. An empty field is legal only when CONTEXT does not state that fact.

## SEGMENT [FOCUS]
This bucket owns age and sex. Copy the chart's words.

## SEGMENT [OUTPUT]
Return ONLY JSON: {"patient": {"age": "", "sex": ""}}.

## SEGMENT [CONTEXT]
CHART:
{clinical_note}
```
