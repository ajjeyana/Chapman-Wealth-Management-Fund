# Chapman-Wealth-Management-Fund
# # Target Corp Quarterly Revenue Forecast

Time-series regression model that forecasts Target Corporation's (NYSE: TGT) quarterly revenue using historical financial data, a linear time trend, and seasonal dummy variables for the holiday quarter.

## Overview

Retailers show strong seasonality, revenue spikes in Q4 (holiday shopping) and dips in the following Q1. This project quantifies that pattern with an OLS regression and tests how well it predicts revenue out of sample.

**Approach:** Ordinary Least Squares regression with:
- A linear time trend to capture underlying growth
- A Q4 holiday dummy variable
- A Q1 post-holiday dummy variable

**Result:** ~11.97% Mean Absolute Percentage Error (MAPE) on the holdout test set. Treat this as approximate — re-run the notebook to confirm the exact figure for your environment/data vintage.

## Data

- **Source file:** `qSales_2024.csv`
- The column structure (`gvkey`, `indfmt`, `consol`, `popsrc`, `datafmt`, `curcdq`, `datacqtr`, `datafqtr`) is consistent with a Compustat Fundamentals Quarterly extract (commonly pulled via WRDS). I'm inferring this from the field names alone — confirm your actual data source before citing it in a portfolio writeup.
- The raw file contains multiple companies (e.g., Apple, Nintendo); the notebook filters down to Target Corp using `tic == 'TGT'`.
- Key field used: `saleq` (quarterly sales/revenue).

## Methodology

1. **Load and filter data** — read `qSales_2024.csv`, subset to Target Corp.
2. **Parse dates** — convert `datadate` to a proper datetime type.
3. **Exploratory plot** — plot quarterly revenue over time. A clear recurring annual spike is visible, consistent with holiday-season retail demand.
4. **Seasonality check** — group by fiscal quarter (`fqtr`) and compare mean/median/std. Q4 has the highest average revenue, Q1 the lowest, with Q2 and Q3 in between and close to each other.
5. **Feature engineering:**
   - `time`: a sequential integer index used as the trend variable (each row = one time period)
   - `q4_holiday_dummy`: 1 if the quarter is Q4, else 0
   - `q1_postholiday_dummy`: 1 if the quarter is Q1, else 0
6. **Train/test split** — chronological (not random) 75/25 split, which is the correct approach for time series to avoid leaking future information into training.
7. **Model** — OLS via `statsmodels`:
   `saleq ~ time + q4_holiday_dummy + q1_postholiday_dummy`
8. **Prediction intervals** — generated via `model.get_prediction(x_test).summary_frame(alpha=0.2)`, giving 80% confidence and prediction intervals alongside point forecasts.
9. **Evaluation** — Mean Absolute Percentage Error (MAPE) computed on the test set.
10. **Visualization** — actual vs. predicted revenue plotted for the test period.

## Requirements

```
pandas
numpy
statsmodels
matplotlib
```

## How to Run

1. Place `qSales_2024.csv` in the same directory as the notebook.
2. Run all cells in order (top to bottom) — later cells depend on dataframes created earlier (`qSales`, `target_sales`, `dt4training`, `dt4testing`).
3. Review the printed model summary, MAPE, and the actual-vs-predicted chart at the end.

## Limitations / Possible Extensions

- Only two seasonal dummies are used (Q4, Q1). Full quarterly fixed effects (dummies for all four quarters, or three plus intercept) could capture Q2/Q3 patterns more precisely.
- OLS assumes a linear trend; growth may not be linear over the full sample period. SARIMA, exponential smoothing, or a log-linear specification are natural next steps.
- Single chronological train/test split rather than rolling-window or expanding-window cross-validation, which would give a more robust estimate of out-of-sample accuracy.
- Sample size is modest (roughly 90 quarters), which limits the model's ability to detect structural breaks (e.g., COVID-19 demand shifts).
- No external regressors (e.g., consumer spending indices, competitor performance) are included.

## File Structure

```
.
├── qSales_2024.csv       # Input data (not included, source separately)
├── notebook.ipynb        # Analysis notebook
└── README.md              # This file
```
