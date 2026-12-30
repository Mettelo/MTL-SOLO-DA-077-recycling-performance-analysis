# Project brief — MTL-SOLO-DA-077

## Objective
Which three comparable authorities should be investigated based on household waste recycling rate gaps and recent change?

## Scope and data
**Official dataset:** [Defra local authority collected waste management annual results](https://www.gov.uk/government/statistics/local-authority-collected-waste-management-annual-results)

Download 'Local authority collected waste generation annual results 2024/25 (England and regions) and local authority data annual results 2024/25' ODS and corresponding 2023/24 archived annual results via previous releases; consult 2024/25 methodology.

**Required scope:** Yorkshire and the Humber, unitary/metropolitan collection authorities with comparable responsibilities, 2024/25 vs 2023/24; do not mix disposal-only authorities with collection authorities.

**Fields to locate:** LA name/code; region; authority type; financial year; household waste recycling percentage; total household waste and recycled tonnage if available; boundary notes. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

## Business questions
1. Which peers have lowest recycling rates?
2. Which improved or deteriorated year-on-year?
3. Which three require a service improvement review?

## Required output grain
`recycling_summary.csv`: la_code,authority,authority_type,year,recycling_pct,prior_pct,change_pp,cohort_median_pct,gap_pp. Use one row per explicitly defined comparison group/period; add source sheet or record reference where needed. Include missingness and count reconciliation in a separate quality output.

## Analytical workflow
1. Read methodology and define household waste, including recycling/compost/reuse basis. Filter comparable LA types.
2. Match by stable code, flag boundary changes and missing prior years. Use published rates.
3. If verified compatible tonnages, recalculate check. Compare year gaps, rank and chart. No average of rates labelled national rate..

## Metrics
- published recycling rate (%)
- gap (pp) against published England rate (context) and cohort median
- change (pp) vs prior year
- waste tonnage if comparable

## Required visualisations and decision
Ranked rates against cohort median and year-on-year change chart, with type and year visible.

Three authority review priorities and specific evidence requests (collection service, contamination, housing profile) without causal claims or recommending service cuts.

## Out of scope
Production deployment, predictive modelling, collecting personal records, expanding to additional years without a documented need, or claiming causation. Yorkshire and the Humber, unitary/metropolitan collection authorities with comparable responsibilities, 2024/25 vs 2023/24; do not mix disposal-only authorities with collection authorities.

See [deliverables](DELIVERABLES.md) and [acceptance](ACCEPTANCE_CRITERIA.md).