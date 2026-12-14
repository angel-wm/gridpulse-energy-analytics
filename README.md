# GridPulse — Electricity demand and forecast accuracy

[Ver versión en español](README.es.md)

[![GridPulse local checks on main](https://github.com/angel-wm/gridpulse-energy-analytics/actions/workflows/local-checks.yml/badge.svg?branch=main&event=push)](https://github.com/angel-wm/gridpulse-energy-analytics/actions/workflows/local-checks.yml?query=branch%3Amain+event%3Apush) [![Python 3.12 for local checks](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](#data-flow-and-checks) [![License MIT](https://img.shields.io/badge/License-MIT-blue)](LICENSE)

GridPulse is an analytics engineering portfolio project using hourly
electricity data from **EIA-930** for the ERCO balancing authority in Texas
from 2023 to 2025. It uses BigQuery Sandbox and dbt Core to validate and model
the historical data. Power BI Desktop provides the core report, and a
three-page Looker Studio report explores the same verified export.

**Status: Complete and published.** The [project record](CURRENT_STATE.md) confirms closure of the Power BI release and the three-page Looker Studio report built from the verified CSV export.

## Dashboard

The two pages answer when demand peaks and where day-ahead forecast errors
are largest. Both can be filtered by EIA reporting date and local hour.

![GridPulse Color demand patterns page](docs/assets/gridpulse-demand-canvas.png)

![GridPulse Color day-ahead forecast accuracy page](docs/assets/gridpulse-forecast-canvas.png)

**Open an editable report in Power BI Desktop.**
[GridPulse Color](powerbi/GridPulse%20Color.pbip) and the
[original light design](powerbi/GridPulse.pbip) share the same model.
To refresh either report, follow the
[rebuild and refresh guide](docs/phase-8-release.md#reproduce-the-report).

## Looker Studio dashboard

The optional browser report uses the free CSV connector.

### Overview

The main demand and forecast indicators, with monthly demand and hourly error.

![Looker Studio overview with ERCO demand and forecast indicators](docs/assets/gridpulse-looker-overview.jpg)

### Demand patterns

The ten largest daily peaks and the demand profile by local hour.

![Looker Studio demand page with the top ten peak dates and the 24-hour demand profile](docs/assets/gridpulse-looker-demand.jpg)

### Forecast diagnostics

Monthly error and signed bias, the hourly share of overforecasts, and hours
without paired observations.

![Looker Studio forecast diagnostics with monthly MAE and bias and the hourly share of overforecasts](docs/assets/gridpulse-looker-forecast.jpg)

See the [Looker Studio build and refresh guide](docs/handoffs/phase-9-looker-studio.md)
and the [report review](docs/validation/phase-9-looker-studio.md#november-28-portfolio-review).

## Findings

| Measure | Verified result |
| --- | ---: |
| Hourly records | 26,304 |
| Hours with both demand and forecast | 26,232 (99.73%) |
| Observed peak demand | 85,544 MW on August 20, 2024 |
| Mean absolute day-ahead forecast error | 1,268.0 MW |
| Mean forecast minus demand | +374.6 MW |

The positive mean error indicates average overforecasting during paired
hours. Averages can hide variation by period and hour. The dashboard
shows how absolute error varies across months and local hours.
The results describe this historical ERCO snapshot.

## Data flow and checks

    Six EIA-930 Balance files → verified ERCO CSV → BigQuery raw table
        → dbt staging and hourly fact views → bounded CSV export
        → shared Import model and two Power BI reports

Python verifies the source hashes and prepares the warehouse input. dbt
checks UTC uniqueness, source coverage, reporting hours, and consistency
from raw to fact. Power BI uses a calendar and DAX measures to summarize
coverage, observed peak, and forecast error.

The BigQuery project used Sandbox with billing unlinked. The reports
were refreshed in Power BI Desktop. GitHub Actions uses the same
[offline check command](scripts/check_ci.py) that was tested from a clean
clone. Terraform and cloud-connected CI are deferred for the single
Sandbox. See the [validation record](docs/validation/phase-8-release.md)
for measured evidence and limitations.

## Where to read next

Use the document that matches your question:

| If you want to know... | Read |
| --- | --- |
| What is true right now? | [CURRENT_STATE.md](CURRENT_STATE.md) |
| What is this project supposed to become? | [PROJECT_SPEC.md](PROJECT_SPEC.md) |
| How is the system intended to work? | [ARCHITECTURE.md](ARCHITECTURE.md) |
| What phases are planned? | [ROADMAP.md](ROADMAP.md) |
| Why was a technical choice made? | [DECISIONS.md](DECISIONS.md) |
| How should an AI assistant work in this repo? | [AGENTS.md](AGENTS.md) |
| What should be loaded for a specific task? | [REPO_CONTEXT.md](REPO_CONTEXT.md) |

## Project documentation model

GridPulse uses the [AI Repository Context](REPO_CONTEXT.md) convention for cross-chat and cross-tool continuity.

The repository, not chat memory, is the durable source of truth.

The [GridPulse Jira project](https://angel231995.atlassian.net/browse/GRID)
tracks planned phase epics and tasks. The repository remains authoritative for
scope, decisions, phase state, authorization, and evidence. A Jira issue or
status does not start or close a phase; follow the [roadmap rules](ROADMAP.md#phase-rules).

Phase handoffs and validation evidence live under:

    docs/
    ├── handoffs/
    └── validation/

Repository documentation presentation follows the locally installed Repository Documentation Readability skill under:

    .agents/
    └── skills/
        └── repository-documentation-readability/

That guidance affects presentation only. GridPulse's own project semantics, authority rules, architecture, and lifecycle always take precedence.

## License

GridPulse's original code and documentation are available under the [MIT License](LICENSE).
Source data and third-party materials retain their own terms. See the
[source attribution and reuse notes](docs/phase-8-release.md#data-attribution).
