# Household Electricity Demand Forecasting

## Project Overview
This project investigates how training history length affects household electricity demand forecasting using statistical, machine-learning and foundation models.

## Dataset
**Source:** [UCI Individual Household Electric Power Consumption](https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption)

Minute-level measurements are resampled into hourly averages. The forecasting target is `Global_active_power` (kW).

## Methodology
- Data cleaning, EDA and seasonal decomposition
- Stationarity testing using ADF, KPSS, ACF and PACF
- Five benchmark forecasting methods
- ARIMA, SARIMA and SARIMAX modelling
- Electrical and calendar feature engineering
- XGBoost regression with hyperparameter tuning
- Chronos-Bolt-Small foundation model
- Comparison of 30-, 90- and 365-day training histories

## Evaluation
The final 14 days are reserved for testing using 24-hour forecasts. Models are compared using MAE, RMSE, forecast bias, prediction intervals and peak-demand errors.

## How to Run
1. Open Google Colab and upload `24142137.ipynb`.
2. Install the required dependencies when prompted.
3. Run all cells sequentially.
4. Review the generated plots, forecasts and evaluation tables.

## Requirements
Python, NumPy, Pandas, Matplotlib, Statsmodels, Scikit-learn, XGBoost, PyTorch and Chronos Forecasting.

## Conclusion
The analysis compares different forecasting approaches and examines how the amount of historical training data influences prediction accuracy and model performance.
