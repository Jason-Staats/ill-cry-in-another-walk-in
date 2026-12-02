# I'll Cry in Another Walk-In

## Tracking Quit Rates in Accommodation and Food Services

**Author:** Jason Staats  
**Period:** January 2016 through October 2026  
**Updated:** December 2026

## Overview

This project examines monthly, seasonally adjusted quits rates in accommodation and food services using data from the U.S. Bureau of Labor Statistics Job Openings and Labor Turnover Survey.

The analysis tracks how quits rates have changed since the pandemic-era surge in voluntary separations and how recent observations compare with pre-pandemic levels. It also explores remaining seasonality, persistence, and the performance of several forecasting approaches.

The project serves as a companion to Up or On the Rocks?, which tracks employment in the food services and drinking places subsector.

## Data Source

- **Series:** JTS720000000000000QUR, Quits Rate, Accommodation and Food Services (NAICS 72)
- **Provider:** U.S. Bureau of Labor Statistics, Job Openings and Labor Turnover Survey (JOLTS)
- **Period:** January 2016 through October 2026
- **Frequency:** Monthly
- **Units:** Quits rate as a percentage of employment
- **Seasonal adjustment:** Applied by BLS
- **Access:** BLS Public Data API v2

The quits rate measures voluntary separations during the month as a percentage of employment. Layoffs are not counted as quits. The series can offer insight into workers’ willingness to leave their jobs without directly measuring their reasons for doing so.

The notebook checks that all 130 monthly observations in the analysis period are present, with no duplicate or unexpected dates.

JOLTS estimates are subject to revision. Rerunning the notebook can change historical observations and model results.

## COVID-19 Interpolation

The notebook replaces February through October 2020 quits rates with time-based linear interpolation between the January and November 2020 observations.

This modeling choice smooths the initial pandemic disruption for subsequent analysis. It does not reconstruct what quits rates would have been without the pandemic, and its effect on forecast accuracy has not been evaluated against models using the original observations.

The full-series chart uses original BLS observations. A separate chart compares the original and interpolated series. Subsequent seasonality, autocorrelation, decomposition, and forecasting analyses use the interpolated series.

Observations outside the February through October 2020 window remain unchanged.

## Analytical Framework

1. **Full series:** Historical quits rates with a linear trend overlay.
2. **Interpolation comparison:** Original observations alongside the interpolated series.
3. **Seasonality:** Calendar-month averages for the 10 complete years from 2016 through 2025, annual overlays through October 2026, and the seasonal component estimated by STL.
4. **Autocorrelation:** ACF through 36 monthly lags, with approximate 95% white-noise reference bounds.
5. **STL decomposition:** Interpolated input, estimated trend, estimated seasonal component, and residual.
6. **Model validation:** Forecasts for 2025 compared using mean absolute error.
7. **2026 forecast:** ARIMA(0,1,1) fitted through December 2025, with 80% and 95% prediction intervals. Monthly forecasts are compared with actual quits rates through October 2026.

## Forecasting Approach

The notebook uses January 2016 through December 2024 as the training period, containing 108 observations. January through December 2025 provides 12 validation observations.

The training series includes the 2020 interpolation.

Four approaches are evaluated:

- **ETS:** Additive trend with no seasonal component.
- **ARIMA:** Five nonseasonal specifications compared using validation MAE.
- **Naive:** The final training observation repeated across the forecast horizon.
- **OLS + month effects:** Linear regression with a time trend and 11 month indicators, using December as the reference month.

### ARIMA Candidate Results

| ARIMA order | Validation MAE (ppts) | Training AIC |
| --- | ---: | ---: |
| (0,1,1) | 0.637 | 32.775 |
| (1,1,1) | 0.647 | 34.288 |
| (2,1,1) | 0.648 | 35.766 |
| (1,1,0) | 0.705 | 37.186 |
| (1,1,2) | 0.725 | 32.099 |

The selection criterion is validation MAE, not AIC. ARIMA(0,1,1) is selected in the saved results.

### Model Comparison

| Model | 2025 validation MAE |
| --- | ---: |
| ETS | 1.037 ppts |
| ARIMA(0,1,1) | 0.637 ppts |
| Naive | 0.725 ppts |
| OLS + month effects | 1.045 ppts |

ARIMA(0,1,1) has the lowest validation MAE. Its error is approximately 12.1% lower than the Naive benchmark, based on the rounded results.

Because 2025 is used to select the ARIMA specification, these results describe model-selection performance rather than an independent final test. Several ARIMA candidates perform similarly, and the ranking may change in another evaluation period.

### 2026 Forecast

The notebook refits the selected ARIMA order on the interpolated series through December 2025 and produces forecasts for January through December 2026 with 80% and 95% prediction intervals.

Observed 2026 values are excluded from fitting. The saved ARIMA(0,1,1) point forecast is flat, reflecting the specification without a drift term.

The forecast uses the current historical data download, which may contain revisions. It does not necessarily reproduce the forecast that would have been available in December 2025.

## Key Findings

- The quits rate rose from **3.6% in August 2026 to 5.1% in September**, an increase of **1.5 percentage points**, before easing to **4.8% in October**. October remained near the upper end of the 2016–2019 range. It is still too early to tell whether the September rebound marks a sustained reversal.
- Calendar-month averages range from **4.65% in October to 4.92% in June**, a spread of **0.27 percentage points**. Each average uses one value per year from **2016 through 2025**. The February through October averages include interpolated values for 2020.
- The seasonally adjusted series shows no clear, stable remaining annual pattern. The seasonal component estimated by STL fluctuates more near the end of the sample.
- The ACF shows substantial persistence. Longer-term movements and smoothing from interpolation can both contribute to the gradual decline in autocorrelation across lags.
- The estimated STL trend rose gradually from **4.24% in January 2026 to 4.37% in October**. The observed rates in September and October exceeded the sum of their estimated trend and seasonal components by **0.68** and **0.51 percentage points**, respectively.
- **ARIMA(0,1,1)** had the lowest 2025 validation MAE at **0.637 percentage points**, about **12.1% lower** than the Naive benchmark. None of the evaluated models captured the timing and magnitude of the 2025 swings.
- The fixed 2026 forecast was **4.53%** each month. October’s observed rate was **0.27 percentage points above forecast**, and the January through October MAE was **0.48 percentage points**. Eight of ten observations fell within the 80% prediction intervals, with July and August below their lower bounds. All ten fell within the 95% intervals.

## Tools and Dependencies

- **Data handling:** pandas, NumPy
- **Visualization and styling:** Plotly, Matplotlib, Seaborn
- **Time-series analysis:** statsmodels
- **Regression and evaluation:** scikit-learn
- **API access:** requests
- **Certificate bundle:** certifi
- **Environment:** Jupyter Notebook

The notebook also imports Python’s built-in `json` module, which does not require installation.

## Reproducing the Analysis

1. Clone or download the repository and open `walk_in_october.ipynb` in Jupyter Notebook.

2. Install the required packages in the notebook’s Python environment:

   ```bash
   pip install pandas numpy matplotlib seaborn plotly statsmodels scikit-learn requests certifi
   ```

3. Obtain a BLS API key and enter it in the first code cell:

   ```python
   API_KEY = "Your Key Here"
   ```

4. Restart the kernel and run all cells in order.

5. After all cells finish running, restore the API-key placeholder in the first code cell. Then save the notebook with its outputs before sharing or committing it.

The saved notebook explicitly uses `verify=certifi.where()` in the API request to select a certificate bundle while keeping TLS verification enabled.

The analysis runs through October 2026. The first code cell sets `data_end = pd.Timestamp("2026-10-01")` and uses that value both to filter the observations and to validate the expected monthly dates. To include a later month in 2026, change `data_end` to the first day of that month and rerun the notebook. For a later year, also update `endyear` in the BLS API request. Review the narrative and chart labels against the new outputs.

## Interpretation and Limitations

- BLS revisions can change historical values and results when the notebook is rerun.
- Interpolation replaces nine observed values with an assumed path and can influence subsequent analysis.
- Monthly averages alone do not demonstrate a recurring seasonal pattern.
- ACF and STL results are descriptive tools, not independent evidence of a particular forecasting model’s superiority.
- Model selection uses a single validation year.
- The January through October 2026 MAE is **0.48 percentage points**. Eight of the ten observations fell within the 80% prediction intervals, and all ten fell within the 95% intervals. These results cover the first ten months of the 12-month forecast.
- Forecast intervals reflect the fitted model and its assumptions.

## Future Updates

Future editions can extend the forecast comparison through November and December 2026 as those observations become available.

The 2026 forecast uses data through December 2025. Each rerun repeats model selection and fitting using the latest historical data, so BLS revisions can change the forecast. To evaluate the same forecast across editions, compare new observations with the saved point forecast and its 80% and 95% prediction intervals. Label any revised forecast separately.

**Jason Staats**
