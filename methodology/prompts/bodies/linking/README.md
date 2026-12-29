# Linking prompts

Git `57014fe1` · `app.vf.link.chart_links`

Each diagnosis, prevention, and current medication is a focus. One List call (`link.list`) assigns a relation to every target of one type. Each proposed link then gets its own Handshake call (`link.handshake`), except links to issues, which are stored directly. The same prompts run again when an accepted recommendation adds a medication line.

Placeholders such as `{focus_name}` are filled at call time. The line under `Targets:` repeats once per target. Preventions use the diagnosis pairs and appear as `prevention` in the `(diagnosis)` position. When a medication is the focus, diagnoses and preventions go in separate List calls, and problems already linked to that medication are left out.

| File | Contents |
|------|----------|
| [`handshake.md`](handshake.md) | Handshake template shared by all pairs that use it |
| [`diagnosis_diagnosis.md`](diagnosis_diagnosis.md) | diagnosis → diagnosis: List and Handshake values |
| [`diagnosis_medication.md`](diagnosis_medication.md) | diagnosis → medication: List and Handshake values |
| [`diagnosis_issue.md`](diagnosis_issue.md) | diagnosis → issue: List only |
| [`diagnosis_exam.md`](diagnosis_exam.md) | diagnosis → exam: List and Handshake values |
| [`medication_diagnosis.md`](medication_diagnosis.md) | medication → diagnosis: List and Handshake values |
| [`medication_medication.md`](medication_medication.md) | medication → medication: List and Handshake values |
| [`medication_issue.md`](medication_issue.md) | medication → issue: List only |
| [`medication_exam.md`](medication_exam.md) | medication → exam: List and Handshake values |
| [`medication_history.md`](medication_history.md) | medication → history: List and Handshake values |
