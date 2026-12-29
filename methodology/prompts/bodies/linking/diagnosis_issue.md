# Linking — diagnosis → issue

Git `57014fe1` · `chart_links._list_prompt` · pair `diagnosis_issue`

## List — `link.list`

```text
Assign one relation to every target from the chart lines below. Return one row per target id.
The relation is the link from the focus to that target. Do not use a label outside the list.
Relations:
- manifestation: the issue is a symptom, sign, or clinical expression of the focus diagnosis.
- caused_by: the issue is an event or factor that caused or contributed to the focus diagnosis.
- intervention: the issue is a procedure or treatment attempt directed at the focus diagnosis.
- unrelated: none of the relations above apply. A true statement about only one item, or a generic description that does not tie these two items together, is unrelated.
Focus (diagnosis): {focus_name}. {focus_detail}
Targets:
- {target_id}: {target_name} {target_detail}
Return JSON: {"rows":[{"id":"<target id>","relation":"<label>","reason":"one sentence from these chart lines, or empty when unrelated"}]}
```

## Handshake

None. Links proposed by the List call are stored as they are.
