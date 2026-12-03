# Online Retail – Cleaning, EDA & Interactive Dashboard

Analysis of the UCI *Online Retail* dataset (541,909 invoice lines, Dec 2010 – Dec 2011).

## Contents
- `online_retail_analysis.ipynb` – the full project:
  1. Data assessment & cleaning (each decision justified in business terms, with an audit trail)
  2. EDA with static charts (line, bar, histogram, scatter, Pareto)
  3. Interactive dashboard (ipywidgets + matplotlib): date range, region, country, customer type, minimum order value, top-N products
  4. Conclusions, limitations and method choices
- `data/Online Retail.xlsx` – raw data (not included in the repository: download it from the module Moodle page and place it in `data/`)
- `data/online_retail_clean.csv.gz` – cleaned line-level output (created by the notebook)

## Run
```bash
pip install pandas numpy matplotlib ipywidgets openpyxl jupyter
jupyter lab online_retail_analysis.ipynb
```
Run all cells (loading the Excel file takes ~1 minute). The widgets need a live kernel; static snapshots of the dashboard are included in section 3.4.
