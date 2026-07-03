# Customer Purchase Behavior Analyzer

Practical Exam | Set B — Data Preprocessing & Feature Engineering pipeline built with Python/pandas/scikit-learn,
combining customer, sales, and product data from CSV, JSON, and SQL sources into one clean, feature-rich dataset.

## Repository Structure

```
.
├── data/
│   ├── users.csv          # customer demographic & registration details
│   ├── sales.json         # daily sales transactions
│   └── inventory.sql      # product catalog (SQL script)
├── main.ipynb              # full pipeline notebook (all 8 steps, executed)
├── final_cleaned_dataset.csv   # final output dataset
├── Summary_Report.md       # theory + observations (max 1 page)
└── README.md
```

## Pipeline Steps (executed in this order in `main.ipynb`)

1. **Data Understanding & Loading** — load CSV/JSON/SQL, inspect shape, dtypes, missing values, inconsistencies
2. **Data Cleaning** — `SimpleImputer` (mean / most-frequent), `KNNImputer`, fix negative values & date formats
3. **Outlier Handling** — Z-score vs. IQR comparison, outlier removal, Winsorization
4. **Data Transformation** — date decomposition, Label/One-Hot/Ordinal encoding, spending-group binning, log/sqrt transforms
5. **Feature Scaling** — `StandardScaler` vs. `MinMaxScaler` comparison
6. **Feature Construction** — avg. monthly spend, purchase frequency, recency, category-wise spend
7. **Final Dataset Preparation** — merge everything, before/after report
8. **Bonus** — auto-generated EDA report via `ydata-profiling`

The notebook writes `final_cleaned_dataset.csv` to the repo root when run.

## Output

- **`final_cleaned_dataset.csv`** — 200 rows × 27 columns, one row per customer, merging cleaned
  demographic data with engineered purchase-behavior features.
- See `Summary_Report.md` for the before/after cleaning statistics and the reasoning behind each
  method choice (Z-score vs. IQR, StandardScaler vs. MinMaxScaler, etc.).
