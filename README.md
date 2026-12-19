# Air Quality Analysis in Major Indian Cities — Exploratory Data Analysis

A single Jupyter notebook, `air_quality_eda.ipynb`, that loads five air-quality CSV files, cleans the
daily city-level table, and builds a set of exploratory charts and summary statistics about AQI
(Air Quality Index) across five Indian cities. It is submitted coursework; this README describes the
notebook **as it was submitted** and does not change it.

## The problem

Which cities have the worst and best air quality, how does AQI move over time, and which pollutants
move with AQI? The notebook's own objectives are: load and clean the data, explore it, visualise it,
identify patterns, and determine the worst and best performing cities.

## Data

All CSVs sit at the repository root (the notebook reads them from there) and are duplicated,
byte-for-byte, under `Datasets/`. See [Root vs `Datasets/`](#root-vs-datasets) below.

| File | Rows | Columns | Grain |
|---|---|---|---|
| `city_day.csv` | 18,265 | 16 | one row per city per day |
| `city_hour.csv` | 438,245 | 16 | one row per city per hour |
| `station_day.csv` | 36,530 | 17 | one row per station per day |
| `station_hour.csv` | 7,210 | 17 | one row per station per hour |
| `stations.csv` | 10 | 2 | `City`, `Station` lookup |

Row counts exclude the header and match the shapes printed in the notebook's stored output.

Columns: `City`, `Datetime`, (`Station` in the station files), the pollutants `PM2.5`, `PM10`, `NO`,
`NO2`, `NOx`, `NH3`, `CO`, `SO2`, `O3`, `Benzene`, `Toluene`, `Xylene`, then `AQI` and `AQI_Bucket`.

Cities (from `stations.csv`): Delhi, Mumbai, Chennai, Kolkata, Bangalore — two stations each, named
`Station_D1`, `Station_D2`, `Station_M1`, … `Station_B2`. `city_day.csv` spans 2015-01-01 to
2024-12-31; `station_hour.csv` covers only January 2015.

**Source and licence: not recorded in this repository.** Station names such as `Station_D1` are
generic, so do not assume these are real monitoring-station readings or a public dataset until the
author confirms where the files came from.

## Running the notebook

Run it **from the repository root**: every file is opened by bare relative name
(`pd.read_csv('city_day.csv')`, …).

```bash
jupyter notebook air_quality_eda.ipynb
```

The notebook imports `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly` (and `warnings`). It was
saved from a Python 3.10.11 kernel; its stored output records pandas 2.3.2, NumPy 2.3.3,
Matplotlib 3.10.6 and Seaborn 0.13.2. There is no `requirements.txt` yet.

## What is in the notebook

Section headings as written in the notebook (27 cells):

1. Import Libraries and Setup
2. Load Datasets
3. Data Exploration and Initial Inspection
4. Data Cleaning (de-duplicate, fill AQI per city, fill pollutant gaps with the per-city median)
5. Exploratory Data Analysis (summary statistics)
6. Data Visualizations (AQI trend, AQI distribution, top-10 polluted cities, pollutant correlation
   heatmap, interactive PM2.5 vs PM10 scatter)
7. Key Findings and Analysis
9. Save Cleaned Dataset (would write `city_day_cleaned.csv`)
10. Summary and Conclusions
8. Additional Visualizations (placed at the very end, after section 10)

## State of the stored notebook — read this before trusting its conclusions

The notebook was saved part-way through a run, so not everything in it is backed by stored output:

- Cells with stored output: imports, data load, inspection, missing-value check, cleaning, summary
  statistics, and the first plotting cell (AQI trend over time).
- The AQI distribution cell (second plot) stored a `NameError: name 'plt' is not defined` — it was
  executed out of order.
- The remaining plotting and analysis cells (top-10 cities, correlation heatmap, Plotly scatter, key
  findings, additional visualisations, save, final summary) have **no stored output**.
- Several of those later cells refer to a `Date` column (and `Year`/`Month`) that the earlier cells do
  not create — the data's column is `Datetime` — so a top-to-bottom re-run is likely to hit a
  `KeyError` there.
- The prose in "Summary and Conclusions" is therefore not supported by results stored in the notebook.

These were left exactly as submitted, because the work was assessed in this form.

## Root vs `Datasets/`

The five CSVs exist twice: at the root (what the notebook reads) and in `Datasets/`. They are
identical copies. Neither set has been removed; that is a decision for the repository owner.

## Related repository

`DEV-AAT` holds a closely related air-quality EDA notebook; the two are not byte-identical.
