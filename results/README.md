# Results

| Path | Contents |
|------|----------|
| [`rows_remedia.csv`](rows_remedia.csv) | 305 graded RemedIA recommendations; grade column `rec_evaluation` (four labels). Covers 25 cases — no graded rows for `scot_09_15`. |
| [`rows_baseline.csv`](rows_baseline.csv) | 306 graded baseline recommendations; same grade column. All 26 cases. The article uses 305 of them (see below). |
| [`handoffs/`](handoffs/) | Handoff candidates, keep/reject decisions with reasons, class of each kept recommendation, summary counts |
| [`care_plans/`](care_plans/) | Raw pre-grade exports; one sheet per case for each arm |
| [`gaps.csv`](gaps.csv) | Specialist notes on missed problems for selected cases (Portuguese) |

## Baseline rows used in the article

The article reports 305 baseline recommendations, while `rows_baseline.csv` has 306 rows.

The excluded row is `case` `scot_09_15`, `order` 1. Its target medication is "None" and it recommends not starting pharmacotherapy. It is classed as `keep` and graded `Correct`. It was left out because the evaluation compares recommendations tied to a medication, and this one names no medication. RemedIA produced no recommendations for the same case.

To reproduce the baseline numbers in the article, drop that row. The remaining 305 rows cover 25 cases: 193 changes and 112 keeps, of which 259 were graded Correct or Acceptable.
