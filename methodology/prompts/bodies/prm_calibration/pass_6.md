# PRM calibration — pass 6

Git `57014fe1` · `build_prm_detection_calibration_body`

Used on detection when non-empty.

```text
## SEGMENT [PRM]
PRM 6 DETECTION CALIBRATION (phase 1 only):
- Scope is **excess exposure to the same medication** (amount, interval, duration, or administration rate more intensive than appropriate for its indication(s)).
- Flag a cause only when chart + indication context show the regimen is **above indication-appropriate intensity**, or there is toxicity / adverse effect **attributable to excess dose or frequency of {medication}**.
- **Indication-intensity ladder** (judge the charted role(s) for {medication}; do not invent a more intensive role from comorbidities alone):
  • Maintenance / ordinary prevention: prefer the lowest standard schedule that covers that role.
  • High-risk prophylaxis without active target disease: may use the upper end of the **prophylactic** range when that prevention risk is chart-supported — not active-treatment / rescue intensity by default.
  • Active disease or labeled rescue intensity: higher amount, shorter interval, or continuous/rapid regimens only with chart support for that acuity (or an explicit labeled high-intensity regimen for that role).
- Dual or stacked indication labels on the same line do **not** automatically authorize the more intensive schedule; use the higher schedule only when chart acuity or labeled guidance for that role supports it.
- Critical illness, organ impairment, frailty, or elevated adverse-effect risk alone does **not** upgrade a maintenance/prevention role to active-treatment intensity.
- **Do not** flag solely because the patient has risk factors for adverse effects (e.g. advanced age, frailty, anemia, hypoalbuminemia, organ impairment, polypharmacy) while the dose/frequency remains within standard indication-appropriate intensity. Risk factors alone are not proof of dosage-too-high.
- A dose at the **high end of a standard prophylactic or therapeutic range** is not ``dose_too_high`` when that intensity is appropriate for the **charted** indication's severity or prevention risk under the ladder above.
- Prefer ``frequency_too_short`` when the problem is an overly short interval (excess daily exposure) rather than a single-administration amount.
- Prefer ``duration_too_long`` when the amount/interval would be fine but therapy has continued beyond an appropriate course.
- Prefer ``interaction_toxic_reaction`` only when a documented interaction makes the **current** intensity of {medication} toxic and dose reduction of this same agent is the PRM 6 issue.
- Weigh associated labs/levels that document toxicity or excess exposure to {medication}; do not invent toxicity from unrelated labs.
- Indication-appropriate intensity is not a dosage-too-high cause, even when adverse-effect risk is elevated and monitoring is needed.
```
