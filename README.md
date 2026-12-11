# NYC Taxi - Business Intelligence Project

## Stage 1 - Discovering the Insights

This project analyzes historical NYC Yellow Taxi trip records to explore financial activity, operational performance, geographical patterns, and directional route activity. Stage 1 prepares analytical reference data for the subsequent PostgreSQL data warehouse and Power BI reporting stages.

## Data source and preparation

The source is the [official NYC Taxi and Limousine Commission (TLC) Yellow Taxi Trip Records](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page), covering January 2019 through December 2020. All 24 monthly Parquet files are sampled systematically by selecting every 200th source record (one-based row numbering). Sampling precedes cleaning to reduce memory and processing requirements. The observed sample is not guaranteed to be statistically representative.

The preparation notebook recorded 109,247,536 source rows and produced 546,227 sampled rows with 20 columns, including `source_file` and `source_row_number`. The `airport_fee` column is omitted after checking that no nonzero values occur in the downloaded source files. The raw sample preserves the original trip values and data quality issues, except for schema harmonization. Duplicate detection in Stage 1 covers the sample, not the full source population.

Additional references:

- [TLC Yellow Taxi data dictionary](https://www.nyc.gov/assets/tlc/downloads/pdf/data_dictionary_trip_records_yellow.pdf)
- [TLC taxi zone lookup](https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv)
- [NYC Open Data taxi zone geometries](https://data.cityofnewyork.us/Transportation/NYC-Taxi-Zones/8meu-9t5y)
- [Congestion surcharge collection notice](https://www.tax.ny.gov/pdf/notices/n19-2.pdf)
- [TLC COVID-19 impact report](https://www.nyc.gov/assets/tlc/downloads/pdf/covid-impact-report.pdf)

## Repository structure

```text
.
├── 00_data_preparation.ipynb
├── 01_stage_1.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

Large datasets, generated reports, and geographical reference files are not committed to Git. The notebooks download the required source data and generate the analytical outputs described below.

## Environment and execution

The recorded Stage 1 execution environment used Python 3.13.18 and the direct dependency versions listed in `requirements.txt`. The versions are taken from the successful notebook session; a fresh installation and complete rerun should be verified before submission.

### Google Colab

1. Open the notebooks in Colab. The data directory is `/content/drive/MyDrive/NYC_Taxi_TLC`.
2. If the required raw sample is unavailable, execute `00_data_preparation.ipynb` to download the 24 official monthly files and build the sample. This downloads and processes the full source files, although only sampled rows are saved permanently.
3. Alternatively, if these files have already been generated, copy `nyc_taxi_raw_sample.csv`, `monthly_raw_counts.csv`, `taxi_zone_lookup.csv`, and `taxi_zones.geojson` to that directory. This avoids repeating the full data preparation and preserves the exact reference snapshots used for analysis.
4. Install the dependencies in the notebook's first code cell. If NumPy or another imported dependency changes, restart the runtime before executing the remaining cells. Run `01_stage_1.ipynb` from top to bottom.
5. The final validation cell should print `Final data validation: PASSED`.

### Local Jupyter

Use a compatible Python 3.13 environment and start Jupyter from the repository root:

```bash
python -m venv .venv
```

Activate the virtual environment (`source .venv/bin/activate` on macOS/Linux, or `.venv\Scripts\Activate.ps1` in Windows PowerShell), then run:

```bash
python -m pip install -r requirements.txt
python -m pip install jupyterlab
python -m jupyter lab
```

The notebooks use `data/NYC_Taxi_TLC/` when running outside Colab. Copy the reference inputs into that directory, or run the preparation notebook first. Then run the Stage 1 notebook. The online map basemap requires internet access. Local execution has not yet been independently verified.

## Analytical methodology

- Financial population: all sampled records with pickup dates inside the study period, including signed adjustments and records with unreliable physical trip parameters. `total_amount` is a reported amount, not net revenue or profit; cash tips are not captured by `tip_amount`.
- Operational population: records with positive duration up to 180 minutes, positive distance up to 100 miles, speed between 0 and 80 mph, and no negative fare or total amount. These are analytical thresholds, not legal limits. Use `operational_eligible` when aggregating physical trip metrics.
- Route analysis population: operationally eligible, positive-value records with known pickup and drop-off zones. Routes are directional (`pickup_id_dropoff_id`); they are not customer identifiers.
- Cohorts: all eligible routes form the main analysis. A secondary matrix uses routes with at least five trips observed across the whole study period, which introduces look-ahead selection bias. Retention is monthly observed recurrence, not permanent churn, and aggregate rates are weighted by cohort size.
- RFM: routes with five or more eligible observations; reference date January 1, 2021; quartile scores from 1 to 4, with reversed recency scores. Segments are Champions, Active Potential, Promising, At Risk, and Sleeping. Thresholds are exported for reproducibility.
- Managers: fictional assignments by pickup zone, created for analysis and subsequent SCD Type 2 simulation. They do not represent actual TLC employees.

## Stage 1 exports

The notebook writes the following files under `stage_1_exports/` within the data directory:

| File | Description |
| --- | --- |
| `nyc_taxi_cleaned.csv` | Retained financial records with engineered features, geography, manager assignments and eligibility flags |
| `rfm_routes.csv` | Route-level RFM metrics, scores, segments and reference date |
| `rejected_trips.csv` | Rejected out-of-period records and reason |
| `manager_lookup.csv` | Simulated manager assignments by zone |
| `rfm_scoring_thresholds.csv` | Quartile thresholds for the three RFM metrics |
| `stage_1_validation.csv` | Reference metrics for validating the subsequent SQL pipeline |

The following files are stored directly in the data directory: `nyc_taxi_raw_sample.csv`, `monthly_raw_counts.csv`, `taxi_zone_lookup.csv`, `taxi_zones.geojson`, and `raw_data_profiling.html`. The preparation notebook also creates 24 monthly sample CSVs.

## Recorded validation results

| Metric | Value |
| --- | ---: |
| Raw sample records | 546,227 |
| Rejected records | 3 |
| Financial records | 546,224 |
| Operational records | 537,713 |
| Route analysis records | 531,698 |
| Unique eligible routes | 15,303 |
| RFM routes | 5,549 |
| RFM trips | 515,837 |
| Total reported amount (USD) | 10,354,773.67 |
| RFM monetary value (USD) | 9,347,452.77 |

These are the recorded reference results for the generated sample and reference snapshots, not hardcoded row-count requirements for other inputs. Stage 2 must start from the original **raw sampled dataset**, not the cleaned export. Stage 1 exports are reference targets for the SQL ETL pipeline; RFM output can also be used as a supplementary dimension.
