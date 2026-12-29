# Linking — medication → diagnosis

Git `57014fe1` · `chart_links._list_prompt` · pair `medication_diagnosis`

## List — `link.list`

```text
Assign one relation to every target from the chart lines below. Return one row per target id.
The relation is the link from the focus to that target. Do not use a label outside the list.
Relations:
- treats: the focus medication is used to treat the target diagnosis or prevention.
- prevents: the focus medication is used to prevent the target diagnosis or prevention, or a complication of it.
- manages: the focus medication is used for symptom control or supportive care of the target diagnosis or prevention.
- worsens: the focus medication aggravates the target diagnosis or prevention.
- causes: the focus medication causes or contributes to the target diagnosis or prevention.
- unrelated: none of the relations above apply. A true statement about only one item, or a generic description that does not tie these two items together, is unrelated.
Focus (medication): {focus_name}. {focus_detail}
Targets:
- {target_id}: {target_name} {target_detail}
Return JSON: {"rows":[{"id":"<target id>","relation":"<label>","reason":"one sentence from these chart lines, or empty when unrelated"}]}
```

## Handshake values

Inserted into the [Handshake template](handshake.md).

| `{relation}` | `{inverse}` | `{inverse_meaning}` |
|---|---|---|
| `treats` | `treats` | the focus medication is used to treat this diagnosis or prevention |
| `prevents` | `prevents` | the focus medication is used to prevent this diagnosis or prevention, or a complication of it |
| `manages` | `manages` | the focus medication is used for symptom control or supportive care of this diagnosis or prevention |
| `worsens` | `worsens` | the focus medication aggravates this diagnosis or prevention |
| `causes` | `causes` | the focus medication causes or contributes to this diagnosis or prevention |
