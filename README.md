# Chicago Food Safety Inspections (2021–2025)

STA141B Final Project, Fall 2026


## Project Overview

This project analyzes 89,498 Chicago food inspection records from 2021 to 2025 to answer three research questions:

1. How did Chicago's food inspection failure rate change from 2021 to 2025?
2. Which violation categories were most prevalent, and which were most strongly associated with inspection failure?
3. How did inspection failure rates vary across Chicago's community areas?

The unstructured `Violations` field is parsed into 286,442 individual violation records grouped into 11 categories, and inspection coordinates are matched to the official boundaries of Chicago's 77 community areas.

## Repository Structure

All files are in the repository root (flat layout):

```
├── README.md
├── requirements.txt
├── .gitignore
│
├── 01_data_acquisition.ipynb      # Socrata API retrieval → raw_food_inspections_2021_2025.csv
├── 02_cleaning_pipeline.ipynb      # Cleaning, violation parsing, SQLite storage
├── 03_annual_trends.ipynb           # Annual failure rate trend
├── 04_violation_analysis.ipynb      # Violation prevalence vs. failure rates
├── 05_community_map.ipynb           # Community-area rates and choropleth map
├── cleaning.py                      # Helper module imported by notebook 02
│
├── Boundaries_-_Community_Areas_20261204.geojson   # Chicago community area boundaries
│
├── annual_failure_rate.png         # Figure: annual trend
├── community_map.png               # Figure: geographic distribution
├── annual_inspection_summary.csv   # Annual counts and rates
├── community_rates.csv             # Failure rate per community area
├── unmatched.csv                   # Records not matched to a community area
└── violation_category_counts.csv   # Counts for the 11 violation categories
└── requirments.txt
```
# Except the Large csv files

## How to Run

1. Install dependencies (Python 3.10+ recommended):

   ```bash
   pip install -r requirements.txt
   ```

2. **Launch Jupyter from the repository root.** Notebook 02 imports `cleaning.py` via `sys.path.append(".")`, so the helper module must sit next to the notebook and the working directory must be the root.

3. Run the notebooks **in numerical order**, top to bottom (Restart & Run All):

   | Notebook | Reads | Produces |
   |---|---|---|
   | `01_data_acquisition.ipynb` | Socrata API (`4ijn-s7e5`) | `raw_food_inspections_2021_2025.csv` (89,498 rows) |
   | `02_cleaning_pipeline.ipynb` | raw CSV + `cleaning.py` | cleaned wide table, parsed violations long table, `chicago_food.db`, `violation_category_counts.csv` |
   | `03_annual_trends.ipynb` | cleaned data | `annual_inspection_summary.csv`, `annual_failure_rate.png` |
   | `04_violation_analysis.ipynb` | cleaned data + violations | violation frequency / failure-rate figures |
   | `05_community_map.ipynb` | `geo_inspections.csv` + boundary GeoJSON | `community_rates.csv`, `unmatched.csv`, `community_map.png` |

   Notebook 01 uses keyset pagination (1,000 records per request) with retry logic, so allow a few minutes. Notebook 02 contains assertion-based integrity checks that will stop the run if any parsing or merge step fails.

4. The boundary GeoJSON was downloaded from the Chicago Data Portal (Boundaries – Community Areas, current). Keep its filename exactly as committed; notebook 05 reads it with a relative path.

## Data Sources

- Food Inspections (dataset `4ijn-s7e5`): https://data.cityofchicago.org/Health-Human-Services/Food-Inspections/4ijn-s7e5
- Boundaries of Community Areas (current): https://data.cityofchicago.org/d/cauq-8yn6

## Notes

- Failure rate = failed inspections ÷ valid inspections. Valid inspections have results `Pass`, `Pass w/ Conditions`, or `Fail`; administrative outcomes (`Out of Business`, `No Entry`, `Not Ready`, `Business Not Located`) are excluded.
- The 11 violation categories were developed for this project and are not an official classification system.
- `unmatched.csv` documents inspection points that could not be assigned to a community area, supporting the join-match-rate check reported in the paper.
