# Data-Driven-Climate-Change-Impact-Analysis
# Global Climate Change Impact Analysis (1901–2025)

An end-to-end data analytics and business intelligence project examining 125 years of historical climate data (CRU TS 4.10 via World Bank CCKP API) across 244 countries and territories using **Python** and **Microsoft Power BI**.

## Business & Analytical Problem
Raw historical climate datasets are large (369,000+ rows in nested JSON) and difficult to explore manually. This project builds a reproducible ETL pipeline, performs statistical trend analysis, and delivers an interactive dashboard for quick regional and temporal comparisons.

## Key Insights
- **Data Cleaning:** Processed 369,000 raw country-month records down to **366,000 complete records** (244 countries, 1901–2025) by purging 3,000 completely unpopulated territory rows—zero residual nulls.
- **Global Baseline (Unweighted Country Means):** Max Temp `23.93 °C` | Min Temp `14.49 °C` | Monthly Precipitation `105.28 mm`.
- **Correlation:** Strong positive correlation between Max & Min Temp (`r = 0.95`); weak correlation between Precipitation and Temperature (`r = 0.21` and `0.35`).
- **Warming Trend (OLS Linear Regression):** Average Max Temp rising at **`+0.0096 °C/year`** (~`+0.96 °C/century`) and Min Temp at **`+0.0112 °C/year`**, with sharp acceleration post-1980 (`1901–10`: `23.50 °C` vs `2021–25`: `25.01 °C`).
- **Regional Spotlight — India (`IND`):** Avg Max Temp **`30.73 °C`** (`+6.80 °C` above global country mean), Min Temp **`18.72 °C`**, and Monthly Precipitation **`93.68 mm`**.

## Tech Stack
- **Data Processing & EDA:** Python, pandas, NumPy (Google Colab)
- **Statistical Modelling:** scikit-learn (OLS Linear Regression)
- **Visualization & BI:** Matplotlib, Seaborn, Microsoft Power BI Desktop

## Repository Contents
- `final_project_2.ipynb` — Complete Python EDA, correlation, decadal & OLS regression notebook
- `Climate_Change_Impact_Analysis.pbix` — Interactive Power BI dashboard with KPI cards, Top-10 rankings & dynamic Year/Country slicers
- `Global_Climate_Change_Final.csv` — Cleaned dataset (366,000 × 7)
- `images/` — Dashboard screenshots & key analysis charts

## Author
**Ankush Singh**
