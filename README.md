# Household Recycling Performance Analysis

**MTL-SOLO-DA-077 · Mettelo Solo Project · Data Analytics · Beginner–Intermediate · 7–10 days (15–25 hours) · One participant**

## 1. What you are building

A regional council partnership wants to understand which comparable councils have lower household recycling performance and where a service review might help.

**Decision owner:** Council waste service improvement manager at a fictional organisation.

**Commissioned decision:** Which three comparable authorities should be investigated based on household waste recycling rate gaps and recent change?

This is a simulated professional engagement using public data, not a real client commission. No paid tools, AI model or team is required. You are responsible for analysis, validation and recommendations; no production deployment.

## 2. Start here: get the data

**Download first:** [Data download and access guide](data/DOWNLOAD_GUIDE.md) — direct file links, alternate publisher routes, exact file choices, large-file handling and first data check.

- [2024/25 LA and Regional ODS (2.04 MB)](https://assets.publishing.service.gov.uk/media/69c68a6578ca1aa5a63609c3/LA_and_Regional_Spreadsheet_2024-25.ods)
- [2023/24 LA and Regional ODS (1.9 MB)](https://assets.publishing.service.gov.uk/media/69c3ce55b66ff902f454414f/LA_and_Regional_Spreadsheet_2023-21_rev1.ods)



**Official dataset:** [Defra local authority collected waste management annual results](https://www.gov.uk/government/statistics/local-authority-collected-waste-management-annual-results)

Download 'Local authority collected waste generation annual results 2024/25 (England and regions) and local authority data annual results 2024/25' ODS and corresponding 2023/24 archived annual results via previous releases; consult 2024/25 methodology.

**Required scope:** Yorkshire and the Humber, unitary/metropolitan collection authorities with comparable responsibilities, 2024/25 vs 2023/24; do not mix disposal-only authorities with collection authorities.

**Fields to locate:** LA name/code; region; authority type; financial year; household waste recycling percentage; total household waste and recycled tonnage if available; boundary notes. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

**Licence and attribution:** Defra Crown copyright / OGL 3.0 unless stated; cite annual release and tables. Do not commit downloaded raw data unless Mettelo has separately verified the file-level licence and permission. No personal data, scraping behind access controls or claimed client endorsement.

Read [data guidance](data/README.md) and [Getting started](project/GETTING_STARTED.md). Raw files are not included in this master repository.

## 3. Questions your work must answer

1. Which peers have lowest recycling rates?
2. Which improved or deteriorated year-on-year?
3. Which three require a service improvement review?

## 4. How to complete it

1. Read methodology and define household waste, including recycling/compost/reuse basis. Filter comparable LA types.
2. Match by stable code, flag boundary changes and missing prior years. Use published rates.
3. If verified compatible tonnages, recalculate check. Compare year gaps, rank and chart. No average of rates labelled national rate..

**First checkpoint:** A populated source manifest, a small filtered preview with field mapping and a manually calculated metric from the approved data. Tools: Excel/LibreOffice or Python. See [local setup](project/LOCAL_BUILD_GUIDE.md).

## 5. What you must submit

| ID | Artifact | Required evidence |
|---|---|---|
| D1 | `data/metadata/SOURCE_MANIFEST.md`, `docs/01-discovery/requirements.md` | Exact files, source dates, scope, unit, cohort inclusion/exclusion, field mapping, licence, business question and stakeholder. |
| D2 | `analysis/analysis.sql`, `analysis/analysis.ipynb` or `analysis/analysis.xlsx` | Editable, repeatable preparation and calculation; retain raw data unmodified; document excluded and missing records. |
| D3 | `outputs/recycling_summary.csv`, `outputs/data_quality.csv`, `outputs/report.pdf` or editable report | Summary columns: la_code,authority,authority_type,year,recycling_pct,prior_pct,change_pp,cohort_median_pct,gap_pp. Quality table: check, input count, retained count, excluded/missing count, reason, unit. Ranked rates against cohort median and year-on-year change chart, with type and year visible. |
| D4 | `docs/03-validation/test_results.csv` | All 6 scenario-specific tests recorded with actual/expected, evidence and disposition. At least five traceable source spot checks; resolve material failures or explicitly block affected conclusions. |
| D5 | `docs/04-handover/recommendation.md` | Three authority review priorities and specific evidence requests (collection service, contamination, housing profile) without causal claims or recommending service cuts. Each recommendation links to a figure/table, scope, proposed next step, owner and measure to evaluate. |
| D6 | `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md` | Exact commit/tag, artifact links, reproduction instructions, limitations, assistance disclosure. |

## 6. How you know you have finished

- published recycling rate (%)
- gap (pp) against published England rate (context) and cohort median
- change (pp) vs prior year
- waste tonnage if comparable

- Rates 0–100.
- unique LA/year.
- stable matched boundary.
- verify five source cells.
- report excluded authority types and missing.
- national rate separately sourced..

**Example (invented solely to demonstrate calculation):** Illustrative: from 40% to 43% is +3 pp, not +3%.

Success means transparent, reproducible evidence, not a predetermined finding or achieved operational benefit. If a metric is unsupported, explain why and use the bounded fallback in the brief rather than fabricate results.

## 7. Detailed project pack

| Stage | Documents |
|---|---|
| Start | [Getting started](project/GETTING_STARTED.md) · [Business case](project/BUSINESS_CONTEXT.md) · [Project brief](project/PROJECT_BRIEF.md) |
| Data | [Data guide](data/README.md) · [Source register](data/SOURCE_REGISTER.md) · [Manifest](data/metadata/SOURCE_MANIFEST.md) |
| Build | [Build guide](project/LOCAL_BUILD_GUIDE.md) · [Deliverables](project/DELIVERABLES.md) · [Repository structure](project/REPOSITORY_STRUCTURE.md) |
| Review | [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md) · [Success metrics](project/SUCCESS_METRICS.md) · [Rubric](project/ASSESSMENT_RUBRIC.md) · [Traceability](project/REQUIREMENTS_TRACEABILITY.md) |
| Submit | [Submission guide](submission/SUBMISSION_GUIDE.md) · [Final template](submission/FINAL_SUBMISSION.md) |

## 8. Submit your own work

Create a personal delivery repository named `MTL-SOLO-DA-077-<your-handle>` or the assigned Mettelo repository. Follow the [contribution standard](CONTRIBUTIONS.md). Invite the designated reviewer if required; do not publish restricted materials. Tag your reviewed commit `v1.0-mettelo-submission` and submit the URL. Do not submit work to this master challenge repository.

---
**Mettelo — Built for What's Next**
