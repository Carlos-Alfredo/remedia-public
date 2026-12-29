# Extraction prompts

Git `57014fe1` · `app.vf.extract.list_collect`

Each bucket runs a Collect–Check loop of at most 6 rounds. Collect proposes new items and Check judges each proposed item in its own call. The loop stops early when Collect proposes nothing new or Check accepts nothing.

Placeholders such as `{clinical_note}` are filled at call time. `{accepted_items}` holds the items already accepted for that bucket, one per line in the same format as the `ITEM` line, or `(none)` when the list is empty. The `| {value}`, `| {name}`, and `| source: {source_text}` parts are left out when empty.

| File | Contents |
|------|----------|
| [`patient.md`](patient.md) | Age and sex |
| [`diagnoses.md`](diagnoses.md) | Diagnoses: Collect and Check |
| [`history.md`](history.md) | History: Collect and Check |
| [`course.md`](course.md) | Course (issues): Collect and Check |
| [`prevention.md`](prevention.md) | Preventions: Collect and Check, plus the prevention review |
| [`exams.md`](exams.md) | Exams: Collect and Check, plus exam banding |
| [`care_facts.md`](care_facts.md) | Care facts: Collect and Check |
| [`medications.md`](medications.md) | Medications: Collect and Check |
