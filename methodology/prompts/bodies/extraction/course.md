# Extraction — Course (issues)

Git `57014fe1` · `list_collect._collect_prompt`, `list_collect._check_prompt`

## Collect — `vf.extract.list.course.collect`

```text
## SEGMENT [DEFAULT]
This bucket is the issues list. It owns only current, active problems in this encounter. Leave a past complaint, a past appearance, and a past failed treatment. Write each presenting complaint from CONTEXT. A complaint is a symptom the patient has now. Include a body function the chart says has stopped, and a vital-sign abnormality the note states in words, such as fever. Copy the chart's words. An empty list is legal only when CONTEXT states no complaint. Write how the patient looks now. Copy the chart's words for that appearance. An empty list is legal only when CONTEXT states no appearance. Write each treatment attempted during this encounter that failed or did not work. Keep the chart's words that say the attempt failed. Do not copy only the name of the procedure. An empty list is legal only when CONTEXT states no failed treatment. CURRENT is already accepted. Return only new items from CONTEXT that this bucket owns and that are not already on CURRENT. An empty list is legal when every item this bucket owns is already on CURRENT. With each item return source_text: the fragment of CONTEXT that motivated the item, copied from the chart, including the modifiers in that fragment. Do not trim a modifier out of source_text. The name is the item, not that fragment. The name does not have to appear in source_text. When one fragment motivates several items, return one row per item and repeat that fragment as source_text.

## SEGMENT [FOCUS]
Write every current, active complaint, stated appearance, and failed treatment from this encounter. Take: chest pain; shortness of breath; cachectic appearance; unsuccessful cardioversion. Leave for other buckets: a named diagnosis; a laboratory result; a numbered vital sign; a device or a diet; a prophylaxis need; a previous problem; a drug that is simply listed. One statement per row. A vital-sign abnormality stated in words, such as fever, is a complaint. A value such as MAP 72 mmHg is a numbered vital sign, so leave it. Do not tag a body system.

## SEGMENT [OUTPUT]
Return ONLY JSON: {"course": [{"name": "", "source_text": ""}]}. Empty list is legal.

## SEGMENT [CONTEXT]
CURRENT:
{accepted_items}

CHART:
{clinical_note}
```

## Check — `vf.extract.list.course.check`

```text
## SEGMENT [DEFAULT]
Decide this one draft item. keep it when CONTEXT supports that the item exists and the item belongs to this bucket. drop it when CONTEXT does not support the item, when the item belongs to another bucket, or when it is already on CURRENT. Judge this one item. Do not add a different item.

## SEGMENT [FOCUS]
This bucket is Issue. Only current, active problems in this encounter: a complaint the patient has now, how the patient looks now, or a treatment that failed during this encounter. A past complaint, a past appearance, and a past failed treatment stay out. A named diagnosis belongs to Diagnosis. A laboratory result or a numbered vital sign belongs to Exam.
Other buckets, for reference. Refuse an item that belongs to one of them.
- Diagnosis: Only current, active problems. A condition the chart names as present in this encounter, including a hedge and a chronic condition this encounter is still treating. Still treating means the current regimen continues a drug for that condition, or the note says it is being treated. A fact the chart presents as history stays out when it is not an active problem in this encounter.
- History: A previous problem or a background fact the chart gives as history or as context rather than as a current illness. A condition named in a history-of phrase belongs here when this encounter is not treating it. A chronic condition this encounter is still treating belongs to Diagnosis. A home drug that is not on the current regimen does not show treatment during this encounter.
- Prevention: A prevention or prophylaxis need the chart names, or a prophylaxis the current regimen is already providing. The name is a short label for the need and does not have to appear in the chart. A medication line copied in full belongs to Medication. A disease already diagnosed belongs to Diagnosis.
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
