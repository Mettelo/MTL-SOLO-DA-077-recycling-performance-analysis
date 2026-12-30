# Data acquisition and preparation

**Start with [Download and access guide](DOWNLOAD_GUIDE.md).** It contains direct/alternative source links and the data readiness gate.


**Official dataset:** [Defra local authority collected waste management annual results](https://www.gov.uk/government/statistics/local-authority-collected-waste-management-annual-results)

Download 'Local authority collected waste generation annual results 2024/25 (England and regions) and local authority data annual results 2024/25' ODS and corresponding 2023/24 archived annual results via previous releases; consult 2024/25 methodology.

**Required scope:** Yorkshire and the Humber, unitary/metropolitan collection authorities with comparable responsibilities, 2024/25 vs 2023/24; do not mix disposal-only authorities with collection authorities.

**Fields to locate:** LA name/code; region; authority type; financial year; household waste recycling percentage; total household waste and recycled tonnage if available; boundary notes. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

## Steps
1. Open publisher landing page, select the specified file and edition using its title; download locally.
2. Confirm the licence notice and read the publisher notes. Place only local unmodified files in raw/.
3. Fill [source manifest](metadata/SOURCE_MANIFEST.md) with source URL, edition, exact filename, sheet/table, actual field mapping, size, hash, acquisition date and licence.
4. Open preview; document grain, types, missingness, exclusions and units. Follow the approved scope and keep quality counts.
5. Save cleaned data locally in processed/; export summary and quality evidence to outputs/. Do not guess missing fields or substitute an unrelated dataset.

## Data governance
Defra Crown copyright / OGL 3.0 unless stated; cite annual release and tables. Do not commit downloaded raw data unless Mettelo has separately verified the file-level licence and permission. No personal data, scraping behind access controls or claimed client endorsement.

## Key validation
- Rates 0–100
- unique LA/year
- stable matched boundary
- verify five source cells
- report excluded authority types and missing
- national rate separately sourced.