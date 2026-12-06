# Flag → action catalog

From git `57014fe1` (run `scottish_polypharmacy_full_20261014`).

| File | Contents |
|------|----------|
| [`prm_flag_action_map.md`](prm_flag_action_map.md) | By PRM: each `dtp_flag` and its stamped verb |
| [`flag_action_catalog.csv`](flag_action_catalog.csv) | Same rows as CSV |

Each flag has one action: the verb `v(f)` stamped into phase 2. Taken from the first entry of `FLAG_TO_ACTIONS` in `prm_dtp_catalog.py` at that revision (`dtp_locked_actions` keeps only that verb). `defer_to_prm` is set when the flag’s action is `none` and the finding is left for a later pass. PRM 8 is left out; that run did not schedule it.
