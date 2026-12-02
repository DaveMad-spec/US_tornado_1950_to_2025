# Inference and Monte Carlo on US Tornado Counts, 1950–2025

Course project for **Statistical Inference and Machine Learning**.

## Description

We model tornado counts per US state and month (45,600 state-months, 73,421 tornadoes) with Poisson and negative-binomial models. We check every estimator and test with Monte Carlo simulation, compare a GLM with machine-learning models, and simulate the yearly total tornado path length.

## Data

The two tables used by the notebook are included in this repository. They were built from these original sources:

- NOAA Storm Prediction Center, severe weather database 1950–2025: https://www.spc.noaa.gov/wcm/ (retrieved October 20, 2026)
- NOAA Climate Prediction Center, Oceanic Niño Index (ONI): https://www.cpc.ncep.noaa.gov/products/analysis_monitoring/enso/oni/v6/index.php (retrieved October 20, 2026)
- US Census Bureau, 2024 Gazetteer files (state land area and center points) (retrieved October 25, 2026)

| File | Content |
|---|---|
| `state_month_counts.csv` | One row per state-month, with `Y` (tornado count) and `e` (exposure = land area in thousand sq mi × days in the month) |
| `tornado_events_final.csv` | One row per tornado (used for path length) |

## Files

| File | Content |
|---|---|
| `MC Project _Tornado.ipynb` | All the code: analysis, simulations and results |
| `Requirements.txt` | Python packages |
| `Tornado_Report.docx` | Final report |
| `Tornado_Presentation.pptx` | Presentation slides |
| `state_month_counts.csv` | Data table (see above) |
| `tornado_events_final.csv` | Data table (see above) |

## How to run

1. Install the packages:
   ```
   pip install -r Requirements.txt
   ```
2. Open `MC Project _Tornado.ipynb` (we ran it in Google Colab) and run it from top to bottom. The notebook asks for the two CSV files at the start.

All random numbers use `np.random.default_rng(seed)` with fixed seeds (2026 to 2047). They are listed in Appendix B of the report.

## AI use

The Python code was written with help from Claude (Anthropic). We ran the code ourselves in Google Colab and checked the results.

## Authors

Group: *(add names here)*
