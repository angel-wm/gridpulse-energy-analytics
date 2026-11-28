# Phase 9 Looker Studio handoff

The optional experiment closed on November 27, 2026. The
[Phase 8 handoff](phase-8-release.md) remains the record for the core Power BI
release. The experiment used the same verified ERCO export under the
USD 0 cost constraint. Track closure in [GRID-10](https://angel231995.atlassian.net/browse/GRID-10).

## Delivery

The owner account holds **GridPulse | ERCO demand and forecast accuracy**
in Google Data Studio. Three tabs organize the report by analytical question.

| Page | What it shows | Data Studio techniques |
| --- | --- | --- |
| Overview | Four KPIs, monthly demand, and forecast error by hour | Calculated fields, scorecards, line and column charts |
| Demand patterns | Ten dates with the highest observed daily peaks, the 24-hour demand profile, and hours and days at or above 75 GW | Top N table, sorting on an aggregate, conditional counts, distinct dates |
| Forecast diagnostics | Monthly MAE and signed bias on one MW axis, overforecast share by hour, WAPE, and unpaired hours | Two-series chart, paired-hour calculations, percentage formatting, reference line |

Each page has reporting-date and local start-hour controls. The
[validation record](../validation/phase-9-looker-studio.md) contains the measured
Power BI parity and the isolated append and replacement results.
[Portfolio screenshots](../../README.md#looker-studio-dashboard) show the
unfiltered view of each page.

## Rebuild and refresh

1. Obtain the verified CSV through the
   [curated export instructions](../validation/phase-6-power-bi.md#reproduce-the-local-export).
   Run the historical validator and compare the SHA-256 with the release evidence.
2. Create a new dataset in the free **CSV File Upload** connector with one
   verified full file. Keep the existing dataset available for rollback. Use
   `Record Count` and `COUNT_DISTINCT(hour_ending_utc)` to confirm the same
   expected count before attaching the new source.
3. Recreate or rebind the report from that source and compare the four report
   selections against the [validation record](../validation/phase-9-looker-studio.md#results-in-data-studio).
   Use the text `reporting_date` for the date-prefix filter and numeric
   `local_start_hour` for the hour selection and the forecast error chart.

| Report field | Calculation |
| --- | --- |
| Peak demand (MW) | `MAX(CAST(demand_mw AS NUMBER))` |
| Mean absolute error (MW) | `AVG(CASE WHEN paired_hour = 1 THEN CAST(absolute_error_mw AS NUMBER) END)` |
| Signed forecast bias (MW) | `AVG(CASE WHEN paired_hour = 1 THEN CAST(forecast_error_mw AS NUMBER) END)` |
| Paired coverage (%) | `100 * AVG(paired_hour)` |
| Mean observed demand by month (MW) | `AVG(CASE WHEN demand_mw != "" THEN CAST(demand_mw AS NUMBER) END)` grouped by `SUBSTR(reporting_date, 1, 7)` |
| Forecast MAE by hour (MW) | Mean absolute error grouped by `local_start_hour` |
| Daily peak (MW) | Maximum observed demand grouped by `reporting_date`. Sort descending and keep the top ten. |
| Mean demand by hour (MW) | Mean observed demand grouped by `local_start_hour` |
| Hours and days at or above 75 GW | Count rows or distinct reporting dates meeting `CAST(demand_mw AS NUMBER) >= 75000` |
| Weighted absolute percentage error (WAPE) | 100 times the sum of absolute forecast errors divided by the sum of observed demand, using paired hours |
| Unpaired hours | `SUM(1 - paired_hour)` |
| Overforecast share | Percentage of paired hours with strictly positive signed forecast error. Compare by local hour to a 50% reference line. |

Sort months and local hours ascending. Keep the Overview forecast MAE axis on
automatic so date filters can display errors above the full-history scale.
For demand charts and the peak ranking, include numeric `demand_mw` values
only. The 75 GW counts return zero when demand is observed and no selected
hour reaches the threshold. Both cards display **No data** when the selection
contains no demand measurements.
Filter forecast charts to `paired_hour = 1`, including the chart with the 50%
reference, while keeping the coverage and unpaired-hour cards on all selected hours.

Use the standard chart renderer if the Modern charts preview leaves charts
blank. The report shows the historical period and source snapshot date.
Refreshing the source requires an explicit import. The CSV and editable
account-owned report stay outside Git.
