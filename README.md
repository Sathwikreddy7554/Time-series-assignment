# Short-Term Autocorrelation and Electricity Demand Forecasting

## Project Overview
This project investigates how short-term autocorrelation and historical electricity usage patterns influence 24-hour household electricity demand forecasting.

## Dataset
**Source:** [UCI Individual Household Electric Power Consumption](https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption)

Minute-level electricity measurements are aggregated into hourly averages. The target variable is `Global_active_power` (kW).

## Methodology
- Data cleaning, missing-value treatment and exploratory analysis
- Stationarity testing using ADF, KPSS, ACF and PACF
- Daily and weekly seasonal decomposition
- Five benchmark forecasting models
- ARIMA, SARIMA and SARIMAX with AIC-based parameter selection
- Electrical, calendar, lag and rolling-window features
- LightGBM recursive and direct forecasting
- Chronos foundation model with context-length experiments


## How to Run
1. Open Google Colab and upload `24143945.ipynb`.
2. Run all cells sequentially.
3. The notebook downloads the dataset and installs required packages where necessary.
4. Review the generated plots and model comparison results.

## Conclusion
The project compares statistical, machine-learning and foundation-model approaches to assess the usefulness of short-term demand history, seasonal patterns and additional electrical features for electricity forecasting.
