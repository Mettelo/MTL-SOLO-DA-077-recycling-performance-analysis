# Acceptance criteria

| Test | Pass condition | Evidence |
|---|---|---|
| T1 | Rates 0–100 | Record actual value, expected condition and evidence; pass/fail/blocked |
| T2 | unique LA/year | Record actual value, expected condition and evidence; pass/fail/blocked |
| T3 | stable matched boundary | Record actual value, expected condition and evidence; pass/fail/blocked |
| T4 | verify five source cells | Record actual value, expected condition and evidence; pass/fail/blocked |
| T5 | report excluded authority types and missing | Record actual value, expected condition and evidence; pass/fail/blocked |
| T6 | national rate separately sourced. | Record actual value, expected condition and evidence; pass/fail/blocked |

| Gate | Pass condition |
|---|---|
| A1 | Approved public source edition and licence notice recorded; real data, no fabricated rows. |
| A2 | Exact cohort and field mappings documented; analysis reruns from original data and yields the same summary. |
| A3 | Required summary CSV includes `la_code,authority,authority_type,year,recycling_pct,prior_pct,change_pp,cohort_median_pct,gap_pp` (unsupported optional values null with reason). |
| A4 | Ranked rates against cohort median and year-on-year change chart, with type and year visible. Report figures agree with summary; charts label scope, periods and measures. |
| A5 | Three authority review priorities and specific evidence requests (collection service, contamination, housing profile) without causal claims or recommending service cuts. |
| A6 | Final submission and contribution disclosure complete; no raw or personal data published without permission. |

Failed material gates prevent sign-off. Blocked tests must state why; revise or constrain conclusion accordingly. Do not mark tests as passed in advance.