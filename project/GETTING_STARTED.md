# Getting started — guided walkthrough

## Day 1: establish your workspace and decision
Read the [business case](BUSINESS_CONTEXT.md) and [brief](PROJECT_BRIEF.md). Create a delivery repository and clone it using GitHub Desktop or `git clone <your-delivery-repo-url>`. Copy the master templates without overwriting your existing work. Write one sentence answering what decision your analyst will support.

**Official dataset:** [Defra local authority collected waste management annual results](https://www.gov.uk/government/statistics/local-authority-collected-waste-management-annual-results)

Download 'Local authority collected waste generation annual results 2024/25 (England and regions) and local authority data annual results 2024/25' ODS and corresponding 2023/24 archived annual results via previous releases; consult 2024/25 methodology.

**Required scope:** Yorkshire and the Humber, unitary/metropolitan collection authorities with comparable responsibilities, 2024/25 vs 2023/24; do not mix disposal-only authorities with collection authorities.

**Fields to locate:** LA name/code; region; authority type; financial year; household waste recycling percentage; total household waste and recycled tonnage if available; boundary notes. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

Save the files locally in `data/raw/`. Open a small preview first; do not try to load a huge file into a spreadsheet. Record filename, URL, release, date acquired, original column headings, unit, and licence in [source manifest](../data/metadata/SOURCE_MANIFEST.md). If a source is revised, select the specified edition or document the replacement and compare scope before continuing.

## Days 2–3: profile and prepare
Use Excel/LibreOffice or Python. Read publisher notes, inspect rows, identify header/footer and total rows (for published tables), create a field mapping for LA name/code; region; authority type; financial year; household waste recycling percentage; total household waste and recycled tonnage if available; boundary notes. Record the row grain and choose exactly the stated cohort. Keep the raw source unchanged and separate from your cleaned working table. Create a quality table with original, eligible, excluded and missing counts; for published tables count source cells/rows, not respondents.

## Days 4–5: compute your metrics
1. Read methodology and define household waste, including recycling/compost/reuse basis. Filter comparable LA types.
2. Match by stable code, flag boundary changes and missing prior years. Use published rates.
3. If verified compatible tonnages, recalculate check. Compare year gaps, rank and chart. No average of rates labelled national rate..

Pause and calculate one metric manually before charting. Illustrative: from 40% to 43% is +3 pp, not +3%. Work from the actual data rather than the example.

## Day 6: build the charts
Ranked rates against cohort median and year-on-year change chart, with type and year visible. Export the table to `outputs/recycling_summary.csv` with columns la_code,authority,authority_type,year,recycling_pct,prior_pct,change_pp,cohort_median_pct,gap_pp. Provide titles, units, dates, denominator and labels; avoid visual ranking of suppressed/unsupported cells. A dashboard is optional; a clearly labelled editable analytical report is sufficient.

## Day 7: validate
1. Rates 0–100.
2. unique LA/year.
3. stable matched boundary.
4. verify five source cells.
5. report excluded authority types and missing.
6. national rate separately sourced..

Complete [validation log](../docs/03-validation/test_results.csv) with actual and expected results. Re-run your calculations starting from the acquired files. If a required source is blocked, preserve the error and notify the reviewer rather than switching datasets without agreement.

## Days 8–10: communicate and submit
Three authority review priorities and specific evidence requests (collection service, contamination, housing profile) without causal claims or recommending service cuts.

For each finding state measure, period, comparison, source row/table, caveat and next step. Finish the [submission template](../submission/FINAL_SUBMISSION.md) and tag your final work. Ask a reviewer to reproduce one result from the instructions.

## Troubleshooting
- Blank or suppressed values are not zero: leave null and report exclusions.
- If a workbook has merged headings, inspect the table notes, then select the actual header row; do not import summary totals as detail.
- If totals disagree, check dimensions, duplicate keys, units, missingness and publisher rounding before presenting a result.
- If required denominators are unavailable, use the bounded fallback in the brief, and describe conclusions that are not supported.
- For Excel alternatives use [LibreOffice Calc](https://www.libreoffice.org/discover/calc/); for Python use [pandas IO](https://pandas.pydata.org/docs/user_guide/io.html), for SQL see [DuckDB import](https://duckdb.org/docs/stable/data/overview).