# NYC Yellow Taxi | Stage 1

How did taxi demand change in 2019–2020, where should vehicles be available, and which records need investigation? The [analysis notebook](01_stage_1.ipynb) covers data quality, visual exploration, interactive maps, monthly activity, route cohorts, RFM and validated exports.

## Five points for the demo

1. **Month 1** has the largest initial drop. Only 30.64% of observable routes appear again. A missing observation in this sample cannot establish permanent churn.
2. **April 2020** had the steepest year-over-year decline in reported amounts, down 97.32% (USD 703,393.16). Compare calendar months before attributing changes to route activity.
3. **Champions** contribute 76.68% of RFM value. Protect peak-hour coverage on the busiest routes and track weekly trips.
4. **At Risk** includes 790 routes with USD 1.34 million in historical value. Pilot airport pickup coverage and compare weekly trip counts with similar routes.
5. **Manager A, Queens, Low** has the highest excluded share of positive amounts among named groups with at least 100 records (45.46%). Check distance reporting first. It fails on 368 of the 389 excluded records.

## Review the submitted results

All inputs and outputs are in [data/NYC_Taxi_TLC](data/NYC_Taxi_TLC/). Download the project as a ZIP and extract it before opening the HTML files. Both Plotly charts include their JavaScript. The street basemap needs an internet connection.

| What to inspect | Files |
| --- | --- |
| Original sample | [Raw CSV, gzip](data/NYC_Taxi_TLC/nyc_taxi_raw_sample.csv.gz) · [SHA-256 of the uncompressed CSV](data/NYC_Taxi_TLC/nyc_taxi_raw_sample.csv.sha256) · [Monthly counts and source URLs](data/NYC_Taxi_TLC/monthly_raw_counts.csv) |
| Geography | [Zone lookup](data/NYC_Taxi_TLC/taxi_zone_lookup.csv) · [Zone boundaries](data/NYC_Taxi_TLC/taxi_zones.geojson) |
| Profiling and charts | [Raw profile](data/NYC_Taxi_TLC/raw_data_profiling.html) · [Pickup map](data/NYC_Taxi_TLC/stage_1_pickup_map.html) · [Manager treemap](data/NYC_Taxi_TLC/stage_1_manager_treemap.html) |
| Trip-level results | [Cleaned CSV, gzip](data/NYC_Taxi_TLC/stage_1_exports/nyc_taxi_cleaned.csv.gz) · [Rejected rows](data/NYC_Taxi_TLC/stage_1_exports/rejected_trips.csv) · [Manager lookup](data/NYC_Taxi_TLC/stage_1_exports/manager_lookup.csv) |
| Route analysis | [RFM](data/NYC_Taxi_TLC/stage_1_exports/rfm_routes.csv) · [Scoring thresholds](data/NYC_Taxi_TLC/stage_1_exports/rfm_scoring_thresholds.csv) · [Cohort comparison](data/NYC_Taxi_TLC/stage_1_exports/retention_comparison.csv) |
| Reconciliation | [Validation metrics](data/NYC_Taxi_TLC/stage_1_exports/stage_1_validation.csv) · [Monthly card tips](data/NYC_Taxi_TLC/stage_1_exports/monthly_card_tips.csv) |

## Run the project

Use Python 3.12 and start in the project root. Dependencies are in [requirements.txt](requirements.txt). The notebooks contain no installation commands.

```bash
python -m venv .venv
```

Activate the environment with `source .venv/bin/activate` on macOS or Linux, or `.venv\Scripts\Activate.ps1` in Windows PowerShell. Then run the following commands.

```bash
python -m pip install -r requirements.txt
python -m pip check
python -m jupyter lab
```

- **Use the included data.** Run [01_stage_1.ipynb](01_stage_1.ipynb) from a fresh kernel. It expands the raw CSV automatically, verifies its SHA-256 and checks every monthly count. Step 5 writes both plain and compressed cleaned CSVs and reloads the exports. Look for `Final data validation: PASSED`.
- **Rebuild from the source.** Run [00_data_preparation.ipynb](00_data_preparation.ipynb) and then 01. Notebook 00 downloads the 24 monthly Parquet files one at a time. To use previously downloaded files, set `TLC_PARQUET_DIR` to their folder before starting Jupyter. If the rebuilt sample differs from the saved one, 00 stops before replacing it. Use a separate `NYC_TAXI_DATA_DIR` for a new snapshot.
- **Colab.** Use a runtime with the dependencies installed from the same requirements file. Restart the session after installing packages, then run all cells. Both notebooks look for the local data tree first. If the local folder is absent, Colab mounts your own storage and checks `MyDrive/Stage 1/data/NYC_Taxi_TLC`, then `MyDrive/NYC_Taxi_TLC`. The environment variable `NYC_TAXI_DATA_DIR` takes priority.

The two largest CSVs are stored losslessly as `.csv.gz` in Git. Pandas reads them directly. Keep the **uncompressed** raw CSV and its checksum together for Stage 2.

The reference SHA-256 for the uncompressed sample is `a4ae1fdf8add4616ccb25c89cdd73ed702059a82d992d36d663b516021abefcd`.

## Data and decision rules

The [NYC TLC Yellow Taxi data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) contain 109,247,536 rows across 24 files. Sampling every 200th row separately in each file, starting at row 200, gives 546,227 rows. Sampling before cleaning keeps memory use manageable in Colab and shortens PostgreSQL loads. It can miss rare routes or mirror patterns in the source order. The duplicate check covers the sample only.

**Financial records.** Retain 546,224 pickups from January 2019 through December 2020, including signed adjustments and zero totals. Three out-of-period rows are set aside. The reported total is USD 10,354,773.67. The data lack costs, so this figure cannot establish profit.

**Trip quality.** Keep zero passenger counts (10,235) as recorded and flag them as unreliable for occupancy. Keep missing passenger counts (6,272) null and flag them separately. All 6,272 nulls belong to payment type 0. Those records have a higher mean fare than the rest. Dropping them would bias financial comparisons. Exclude both groups from occupancy calculations.

**Transaction tiers.** The middle half of positive amounts spans USD 11.16–20.54. Rounding outward to multiples of USD 5 gives stable cutoffs across months. Low covers (0, 10], Medium (10, 25] and High above 25. Exactly USD 10 belongs to Low and USD 25 to Medium. Negative adjustments and zero totals are outside the tiers.

**Managers and geography.** For pickup IDs 1–263, the remainder of `(location_id - 1) % 8` selects simulated Manager A through H. IDs 264 and 265 go to Data Quality. Managers can share a borough. These assignments illustrate data ownership and future row-level access. An operational exclusion leaves the reported amount in financial totals. The map displays 533,215 of 533,216 known operational pickups because the geometry snapshot lacks ID 57.

**Routes and cohorts.** An ordered pickup–drop-off pair is an operational proxy. No rider IDs are available. Recurrence means a route appears in the sample again. January 2019 includes routes active before observation began. Each month’s aggregate weights observable cohorts by original route count. The main matrix covers 15,303 routes and 531,698 trips, excluding 14,526 financial records.

**RFM.** Requiring five eligible trips excludes a further 9,754 routes and 15,861 trips. The remaining 5,549 routes cover 515,837 trips and USD 9,347,452.77. This reduces the influence of occasional observations on segmentation. Applying the same rule to cohorts uses future activity and raises Month 1 recurrence from 30.64% to 73.69%. The restricted matrix is a sensitivity check. RFM uses 1 January 2021, quartiles and reversed recency scores.

## Warehouse handoff

The cleaned export has 33 business fields including the trip key, plus 12 flags. It excludes the source filename, source row number and temporary amount difference. Recreate `trip_id` as YYYYMM from the source filename, a hyphen and the unpadded source row number. Preserve the original source keys in staging. Reconcile against the validation CSV after the initial and delta loads.

| Flag to reproduce in SQL | Rule on retained rows |
| --- | --- |
| `operational_eligible` | Duration in (0, 180] minutes, distance in (0, 100] miles, speed in [0, 80] mph, fare and total both at least zero. Reject missing physical measures for this flag. |
| `route_analysis_eligible` | Operationally eligible, positive total, both zone IDs matched to named zones other than 264 and 265. |
| `card_tip_eligible` | Card payment only (`payment_type = 1`), nonnegative fare and positive total. Include zero card tips. Cash tips are unobserved. |

**SCD Type 2** tracks the manager assigned to a pickup zone over time. Preserve the assignment in effect at pickup time. Use this dimension for row-level security.

**Secondary efficiency metric** is card tip share. Divide the sum of recorded tips by the sum of reported totals on the same eligible card rows. The sample gives 15.09% on 390,460 payments. Compare the ratio of sums across periods, avoiding averages of monthly percentages.

### Proposed Stage 2 test cases

These are planned injections for the later warehouse exercise. Stage 1 preserves the original sample. Use the original **raw** CSV as the input and keep the cleaned export as the reference.

- **Initial load** includes 486,507 raw rows with pickup before 1 March 2020, including the three rows later rejected.
- **New records** include 59,720 held-out raw rows from 1 March onward. Reserve 10 of those for explicit insertion into the delta as new-row test cases. They are part of the 59,720.
- **SCD Type 1** corrects three simulated zone-name typos in place. Restore the official spelling.
- **SCD Type 2** changes the simulated manager of three zones. Keep the old versions and ensure exactly one current row per zone.
- **Exact duplicates** replay 10 initial rows unchanged. Drop repeated source keys before aggregating. Replaying the same delta must produce no additional facts.

The expected raw count is 486,507 + 59,720 + 10 − 10 = 546,227. Dimension changes add no trips. After the same three rejections, reconcile 546,224 financial records, 537,713 operational records and 531,698 eligible route records. Test historical manager assignments separately from the static Stage 1 lookup.

## Reference material

[TLC dictionary](https://www.nyc.gov/assets/tlc/downloads/pdf/data_dictionary_trip_records_yellow.pdf) · [Zone lookup](https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv) · [Zone geometry](https://data.cityofnewyork.us/Transportation/NYC-Taxi-Zones/8meu-9t5y) · [Surcharge notice](https://www.tax.ny.gov/pdf/notices/n19-2.pdf) · [COVID-19 impact report](https://www.nyc.gov/assets/tlc/downloads/pdf/covid-impact-report.pdf)
