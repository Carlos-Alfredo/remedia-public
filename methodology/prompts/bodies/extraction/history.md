# Extraction — History

Git `57014fe1` · `list_collect._collect_prompt`, `list_collect._check_prompt`

## Collect — `vf.extract.list.history.collect`

```text
## SEGMENT [DEFAULT]
Write the history list from CONTEXT. This bucket owns each previous problem and each background fact the chart gives as history or as context rather than as a current illness. A condition named in a history-of phrase is a previous problem when this encounter is not treating it. Leave out a chronic condition this encounter is still treating. Still treating means the current regimen continues a drug for that condition, or the note says it is being treated. A home drug that is not on the current regimen does not show treatment during this encounter. A background trait in that phrase is background context. Copy the chart's words. CURRENT is already accepted. Return only new items from CONTEXT that this bucket owns and that are not already on CURRENT. An empty list is legal when every item this bucket owns is already on CURRENT. With each item return source_text: the fragment of CONTEXT that motivated the item, copied from the chart, including the modifiers in that fragment. Do not trim a modifier out of source_text. The name is the item, not that fragment. The name does not have to appear in source_text. When one fragment motivates several items, return one row per item and repeat that fragment as source_text.

## SEGMENT [FOCUS]
Write every previous problem and every background fact. Take: prior stroke; childhood asthma; former smoker; lives alone. Leave for other buckets: a chronic condition this encounter is still treating; a current symptom; a prophylaxis need; a lab; a device, diet, or ability in place now; a treatment that failed during this encounter. One fact per row. Do not copy an example unless CONTEXT names it. Do not tag a body system.

## SEGMENT [OUTPUT]
Return ONLY JSON: {"history": [{"name": "", "source_text": ""}]}. Empty list is legal.

## SEGMENT [CONTEXT]
CURRENT:
{accepted_items}

CHART:
{clinical_note}
```

## Check — `vf.extract.list.history.check`

```text
## SEGMENT [DEFAULT]
Decide this one draft item. keep it when CONTEXT supports that the item exists and the item belongs to this bucket. drop it when CONTEXT does not support the item, when the item belongs to another bucket, or when it is already on CURRENT. Judge this one item. Do not add a different item.

## SEGMENT [FOCUS]
This bucket is History. A previous problem or a background fact the chart gives as history or as context rather than as a current illness. A condition named in a history-of phrase belongs here when this encounter is not treating it. A chronic condition this encounter is still treating belongs to Diagnosis. A home drug that is not on the current regimen does not show treatment during this encounter.
Other buckets, for reference. Refuse an item that belongs to one of them.
- Diagnosis: Only current, active problems. A condition the chart names as present in this encounter, including a hedge and a chronic condition this encounter is still treating. Still treating means the current regimen continues a drug for that condition, or the note says it is being treated. A fact the chart presents as history stays out when it is not an active problem in this encounter.
- Issue: Only current, active problems in this encounter: a complaint the patient has now, how the patient looks now, or a treatment that failed during this encounter. A past complaint, a past appearance, and a past failed treatment stay out. A named diagnosis belongs to Diagnosis. A laboratory result or a numbered vital sign belongs to Exam.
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
