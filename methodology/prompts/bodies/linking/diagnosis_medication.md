# Linking — diagnosis → medication

Git `57014fe1` · `chart_links._list_prompt` · pair `diagnosis_medication`

## List — `link.list`

```text
Assign one relation to every target from the chart lines below. Return one row per target id.
The relation is the link from the focus to that target. Do not use a label outside the list.
Relations:
- treats: the target medication is used to treat the focus diagnosis.
- prevents: the target medication is used to prevent the focus diagnosis or a complication of it.
- manages: the target medication is used for symptom control or supportive care of the focus diagnosis.
- worsens: the target medication aggravates the focus diagnosis.
- causes: the target medication causes or contributes to the focus diagnosis.
- unrelated: none of the relations above apply. A true statement about only one item, or a generic description that does not tie these two items together, is unrelated.
Focus (diagnosis): {focus_name}. {focus_detail}
Targets:
- {target_id}: {target_name} {target_detail}
Return JSON: {"rows":[{"id":"<target id>","relation":"<label>","reason":"one sentence from these chart lines, or empty when unrelated"}]}
```

## Handshake values

Inserted into the [Handshake template](handshake.md).

| `{relation}` | `{inverse}` | `{inverse_meaning}` |
|---|---|---|
| `treats` | `treats` | this medication is used to treat the focus diagnosis |
| `prevents` | `prevents` | this medication is used to prevent the focus diagnosis or a complication of it |
| `manages` | `manages` | this medication is used for symptom control or supportive care of the focus diagnosis |
| `worsens` | `worsens` | this medication aggravates the focus diagnosis |
| `causes` | `causes` | this medication causes or contributes to the focus diagnosis |
