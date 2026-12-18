# Household-Electric-Power-Consumption-Analysis
This notebook presents an end-to-end comparison of time-series forecasting approaches on daily household energy consumption (Global_active_power and target_next_day), evaluating both statistical and tree-based models on an 80/20 chronological split.

---

## Results Summary

| Model | Dataset / Input | MAE | RMSE | MAPE | Notes |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Naive Baseline** | `daily_energy.csv` (Raw daily series) | ~0.204 | ~0.286 | ~20.72% | Uses the previous day's value as the forecast |
| **SARIMA (`SARIMAX`)** | `daily_energy.csv` (`order=(1,1,1)`, `seasonal_order=(1,1,1,7)`) | ~1.025 | ~1.112 | ~130.59% | Raised a `ConvergenceWarning` during fitting |
| **Random Forest Regressor** | `daily_features.csv` (`n_estimators=300`, `max_depth=12`, `min_samples_split=5`) | **~0.172** | **~0.234** | **~20.17%** | **Best overall performance** across all metrics |

---

## Project Structure

```text
energy-forecasting/
├── data/
│   ├── daily_energy.csv          # Raw daily time series
│   └── daily_features.csv        # Feature-engineered dataset
├── outputs/
│   └── figures/
│       └── sarima_forecast_vs_actual.png
├── notebooks/
│   └── forecasting.ipynb
└── README.md
Methodology
Part 1 — Raw Daily Series (daily_energy.csv)

Naive Baseline: Predicts the next day's energy consumption using the previous day's observed value to establish a reference benchmark.

SARIMA (SARIMAX): Fitted with non-seasonal order (1, 1, 1) and weekly seasonality (1, 1, 1, 7). A forecast-vs-actual comparison plot is saved to outputs/figures/sarima_forecast_vs_actual.png.

Part 2 — Feature-Engineered Dataset (daily_features.csv)

Random Forest Regressor: Trained on engineered features with n_estimators=300, max_depth=12, and min_samples_split=5, outperforming both the Naive Baseline and SARIMA.

Tech Stack
Data Processing: pandas, numpy

Modeling: statsmodels (SARIMAX), scikit-learn (RandomForestRegressor)

Visualization: matplotlib

Limitations & Notes
SARIMA Convergence: A ConvergenceWarning occurred during model fitting, and error metrics were significantly higher than the Naive Baseline. Future iterations should explore parameter tuning (e.g., grid search / auto_arima), stationarity checks, or scaling/outlier handling.

Notebook Integrity: Ensure the complete, untruncated .ipynb file is saved from Jupyter/VS Code before publishing.

Relative Paths: Replace any absolute local file paths (e.g., C:\Users\...) with relative paths (e.g., data/daily_energy.csv) to ensure reproducibility across environments.

Evaluation Consistency: Verify MAPE behavior when actual values approach zero and confirm identical test windows when comparing models directly.

How to Run
Install dependencies:

Bash
pip install pandas numpy matplotlib scikit-learn statsmodels
Place daily_energy.csv and daily_features.csv inside the data/ directory and update paths in the notebook to relative paths.

Run the notebook cells sequentially to reproduce the evaluation metrics and generate outputs/figures/sarima_forecast_vs_actual.png.
