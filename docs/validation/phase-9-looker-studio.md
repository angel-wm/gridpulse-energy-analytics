# Phase 9 Looker Studio validation

Started November 27, 2026. The experiment uses the historical ERCO
snapshot and free CSV upload. The [Phase 8 handoff](../handoffs/phase-8-release.md)
records the predecessor closure. Track progress in
[GRID-10](https://angel231995.atlassian.net/browse/GRID-10).

## Local input verified

Use the [bounded curated export](phase-6-power-bi.md#reproduce-the-local-export)
and run `python docs/validation/check_erco_history_export.py <csv-path>`.
The existing export passed on November 27. Its SHA-256
`f60458ea7e18273df28baaca2cbc3d8ef41b6aa1984761f374fa88dce4477d9f`
matches the [Phase 8 baseline](phase-8-release.md). It is 2,746,594 bytes
and contains 26,304 unique UTC hours and 26,232 hours with paired observations.
The reporting dates span 2023-01-01 through 2025-12-31. No warehouse job was
needed for this check.

## Results in Data Studio

On November 27, Data Studio accepted one file and detected all 12 columns.
The initial record-count card returned 26,304 rows. The report's date-prefix
and local-hour filters updated the cards and both hourly bar tables. The
tables displayed all 24 hours in the unfiltered view. Standard column charts
were blank in that browser session. Native tables with bars displayed the
hour and metric values during the initial validation.

View-mode results agree at displayed precision with the
[Power BI validation scenarios](phase-6-power-bi.md#local-report-project).

| Selection | Peak demand (MW) | MAE (MW) | Signed bias (MW) | Paired coverage |
| --- | ---: | ---: | ---: | ---: |
| Full history | 85,544 | 1,268.02 | +374.61 | 99.73% |
| March 2025 | 62,827 | 1,034.65 | +505.58 | 100% |
| Local start hour 17 | 85,544 | 1,512.80 | +579.34 | 99.73% |
| December 4–6, 2025 | 51,172 | No data | No data | 0% |

Use `2025-03` with **Starts with**, choose **Only** for hour `17`, and use
`^2025-12-0[456]$` with **Regex** for the date range containing all 72 unpaired
hours. Reset between checks. The report identifies the 2023–2025 reporting
period and November 25, 2026 source verification date. Data Studio's update
time reflects query execution. The report source is the fixed historical file.

### November 28 report redesign

The dark layout uses a standard line chart for mean observed demand across all
36 reporting months and standard columns for forecast MAE across all 24 local
hours. Both rendered in view mode after disabling the Modern charts preview.
The date filter reduced the line to March 2025, and the hour filter reduced
the columns to hour 17. The cards continued to agree with the full-history,
March, hour 17, and unpaired results above. After verifying the filters, the
report was returned to its unfiltered view.

### November 28 analytical pages

Checked all three tabs in view mode. Overview retained the full-history
results above. The new results were compared with independent calculations
from the same fingerprinted CSV.

| Page and selection | Observed result |
| --- | --- |
| Demand patterns, full history | Highest daily peak 85,544 MW on 2024-08-20. The ten ranked dates and peaks matched the CSV. Mean demand was 53,165.46 MW, with 1,473 hours across 241 dates at or above 75 GW. The highest hourly mean was 60,674.43 MW at 17:00 CT. |
| Demand patterns, March 2025 | The first ranked date changed to 2025-03-25. Peak demand was 62,827 MW. The 75 GW counts both returned zero. |
| Forecast diagnostics, full history | WAPE 2.38%, MAE 1,268.02 MW, signed bias +374.61 MW, and 72 unpaired hours. The two monthly series share a single MW axis. Overforecast share is displayed across 24 hours on a 0–100% axis with a 50% reference. |
| Forecast diagnostics, March 2025 | WAPE 2.22%, MAE 1,034.65 MW, signed bias +505.58 MW, and zero unpaired hours. |
| Forecast diagnostics, December 4–6, 2025 | The 72 unpaired hours were counted and the three forecast-error KPIs displayed No data. |

The 75 GW cutoff is an exploratory threshold. WAPE and overforecast share
are additional Data Studio metrics calculated from the curated export.

### November 28 portfolio review

Compared the view-mode chart data against independent calculations from the
fingerprinted CSV. All 180 plotted metric values matched at the displayed
precision across the 36 months and 24 local hours. All ten ranked dates and
peaks matched. The July 2025 MAE is exactly 1,423.125 MW and displays as
1,423.13 MW with half-up rounding.

| Review case | Result after correction |
| --- | --- |
| Overview filtered to July 8, 2024 | The hourly MAE axis expanded to 15,000 MW and displayed the 13,174 MW value at 12:00 CT. The previous fixed 1,800 MW limit clipped those bars. The day-level mean error was +7,844.25 MW. |
| Demand patterns filtered to December 4, 2025 | With zero observed demand values, the four cards and Top 10 displayed No data. The ranked row with a null peak was excluded. |
| Demand patterns filtered to March 2025 | The observed 62,827 MW peak remained visible and both 75 GW counts displayed zero. |
| Forecast diagnostics filtered to December 4, 2025 | The error cards displayed No data and the unpaired-hour card showed 24. The monthly series and hourly chart had zero data rows, and the hourly chart omitted the 50% reference. |

The [README captures](../../README.md#looker-studio-dashboard) show the
unfiltered report in reading mode, cropped to the canvas.

## Refresh and duplicate validation

Use a separate dataset for each replacement snapshot. The live test used a
separate QA report and two test datasets. Two 10-row files overlapped on five
UTC keys. A single replacement file contained the same 15 unique hours.

| Test dataset | Successful files | Rows in Data Studio | Distinct UTC keys in Data Studio |
| --- | ---: | ---: | ---: |
| Overlapping append | 2 | 20 | 15 |
| Clean replacement | 1 | 15 | 15 |

Locally, byte-identical inputs produced the same SHA-256. The historical
validator rejected a combined file with a repeated UTC key at its second data
row. Skip an upload when its checksum matches the active file. For a changed
full snapshot, validate UTC uniqueness locally, upload to a new dataset,
compare row counts with distinct UTC counts, then switch the report source.
Recheck the four report results after the switch.

Data Studio lists a 100 MB per-dataset limit for free uploads. The historical
file fits within it. The phase used the free CSV connector and required no
new BigQuery jobs, linked billing, or paid subscription. See the
[CSV connector documentation](https://docs.cloud.google.com/data-studio/upload-csv-files).
