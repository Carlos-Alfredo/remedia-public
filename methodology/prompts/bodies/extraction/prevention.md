# Extraction — Preventions

Git `57014fe1` · `list_collect._collect_prompt`, `list_collect._check_prompt`

## Collect — `vf.extract.list.prevention.collect`

```text
## SEGMENT [DEFAULT]
Write the prevention list from CONTEXT. This bucket owns each prevention or prophylaxis need the chart names and each prophylaxis the current regimen is already providing. Use a short label for the need. The label does not have to appear in the chart. An empty list is legal only when CONTEXT names no prevention need and the regimen is not already providing prophylaxis. Shape example, not a chart fact: name Cardiovascular Prophylaxis, source_text Patient uses aspirin as prevention. CURRENT is already accepted. Return only new items from CONTEXT that this bucket owns and that are not already on CURRENT. An empty list is legal when every item this bucket owns is already on CURRENT. With each item return source_text: the fragment of CONTEXT that motivated the item, copied from the chart, including the modifiers in that fragment. Do not trim a modifier out of source_text. The name is the item, not that fragment. The name does not have to appear in source_text. When one fragment motivates several items, return one row per item and repeat that fragment as source_text.

## SEGMENT [FOCUS]
Write every named prevention need and every prophylaxis already in use. Take: venous thromboembolism prophylaxis; stress-ulcer prophylaxis; vaccine due. Leave for other buckets: a disease already diagnosed; a symptom; a medication line copied in full; a previous problem; background context. One need per row. Do not tag a body system.

## SEGMENT [OUTPUT]
Return ONLY JSON: {"prevention": [{"name": "", "source_text": ""}]}. Empty list is legal.

## SEGMENT [CONTEXT]
CURRENT:
{accepted_items}

CHART:
{clinical_note}
```

## Check — `vf.extract.list.prevention.check`

```text
## SEGMENT [DEFAULT]
Decide this one draft item. keep it when CONTEXT supports that the item exists and the item belongs to this bucket. drop it when CONTEXT does not support the item, when the item belongs to another bucket, or when it is already on CURRENT. Judge this one item. Do not add a different item.

## SEGMENT [FOCUS]
This bucket is Prevention. A prevention or prophylaxis need the chart names, or a prophylaxis the current regimen is already providing. The name is a short label for the need and does not have to appear in the chart. A medication line copied in full belongs to Medication. A disease already diagnosed belongs to Diagnosis.
Other buckets, for reference. Refuse an item that belongs to one of them.
- Diagnosis: Only current, active problems. A condition the chart names as present in this encounter, including a hedge and a chronic condition this encounter is still treating. Still treating means the current regimen continues a drug for that condition, or the note says it is being treated. A fact the chart presents as history stays out when it is not an active problem in this encounter.
- History: A previous problem or a background fact the chart gives as history or as context rather than as a current illness. A condition named in a history-of phrase belongs here when this encounter is not treating it. A chronic condition this encounter is still treating belongs to Diagnosis. A home drug that is not on the current regimen does not show treatment during this encounter.
- Issue: Only current, active problems in this encounter: a complaint the patient has now, how the patient looks now, or a treatment that failed during this encounter. A past complaint, a past appearance, and a past failed treatment stay out. A named diagnosis belongs to Diagnosis. A laboratory result or a numbered vital sign belongs to Exam.
- Exam: A vital sign, laboratory result, culture, assay, imaging study, procedure result, or other test result. Copy the name and the value as the chart gives them. A symptom belongs to Issue. A drug belongs to Medication. A device or a support in place belongs to Care fact.
- Care fact: A support that is in place or a lasting ability the chart states: breathing and the airway or oxygen support, feeding, a catheter, line, tube, or drain, isolation, code status, allergy, or a lasting ability such as communication, mobility, hearing, or vision. A named diagnosis belongs to Diagnosis. A measured lab or vital as its own row belongs to Exam. A named infusion drug belongs to Medication.
- Medication: A medication line listed for home use or a line in the current regimen. Copy the line, starting at the drug name. A prophylaxis label belongs to Prevention. A diagnosis named as a drug belongs to Diagnosis. A ventilator setting belongs to Care fact or Exam.

## SEGMENT [OUTPUT]
Return ONLY JSON: {"keep": true}.

## SEGMENT [CONTEXT]
ITEM:
- {name} | source: {source_text}

CURRENT:
{accepted_items}

CHART:
{clinical_note}
```

## Review — `vf.extract.list.prevention.review`

`list_collect._review_prompt`. Runs once for each accepted prevention item.

```text
## SEGMENT [DEFAULT]
Decide whether this prevention protocol fits this patient's medical context. The protocol is a prevention need. Do not ask whether a medicine treats a disease, and do not reject a prevention because the medicine is not a disease treatment. Leave the medicine's dose, contraindication, and overlap with another medicine out of this decision. reasonable is true when the conditions, risks, current situation, and goals in the chart support this prevention for this patient. A broader name is still reasonable when it is that same prevention. reasonable is false when this prevention does not fit the context: the chart supports a different prevention, the chart does not support this need, or the current situation contradicts it. Stroke, myocardial infarction, and atrial fibrillation support stroke prevention or cardiovascular prevention. They support venous thromboembolism prophylaxis only when the chart states that risk. Comfort care, best supportive care, or symptomatic management of advanced disease makes a prevention unreasonable when that prevention no longer fits the stated situation. Judge this protocol against the patient. Leave the dose alone. Do not propose a different protocol. Cite a fact from the chart.

## SEGMENT [FOCUS]
This review owns the prevention protocol only. The chart is the patient's medical context.

## SEGMENT [OUTPUT]
Return ONLY JSON: {"reasonable": true, "reason": "one sentence from the chart"}.

## SEGMENT [CONTEXT]
PROTOCOL:
- {name} | source: {source_text}

CHART:
{clinical_note}
```
