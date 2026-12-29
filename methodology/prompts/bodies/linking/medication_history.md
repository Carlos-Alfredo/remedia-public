# Linking — medication → history

Git `57014fe1` · `chart_links._list_prompt` · pair `medication_history`

## List — `link.list`

```text
Assign one relation to every target from the chart lines below. Return one row per target id.
The relation is the link from the focus to that target. Do not use a label outside the list.
Relations:
- prevents: the focus medication is used to prevent a recurrence, a complication, or a consequence of this historical problem for this patient. History is a past problem or background fact, not a current diagnosis. Use prevents only when that past fact still supplies a current preventive reason for this medication.
- started_for: this historical problem is why the focus medication was started, and the chart does not show a current preventive role for that fact. started_for names a remnant. Do not use started_for when prevents fits.
- worsens: the focus medication increases a risk this historical problem left for the patient. This is not a reason to keep the medication.
- causes: the focus medication caused or contributed to this past event, and it is still prescribed. Use causes only when these chart lines support that this medication produced the event. This is not a reason to keep the medication.
A social, administrative, or resolved fact with no tie to this medication is unrelated.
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
| `prevents` | `prevents` | the focus medication is used to prevent a recurrence, a complication, or a consequence of this historical problem |
| `started_for` | `started_for` | this historical problem is why the focus medication was started, and the chart does not show a current preventive role for that fact |
| `worsens` | `worsens` | the focus medication increases a risk this historical problem left for the patient |
| `causes` | `causes` | the focus medication caused or contributed to this past event |
