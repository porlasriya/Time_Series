# Electricity Demand Forecasting: Weekday and Weekend Analysis

## About the Project
This study explores whether household electricity consumption follows different patterns on weekdays and weekends, and how these differences affect 24-hour forecasting accuracy.

## Data Source
The [UCI Individual Household Electric Power Consumption dataset](https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption) provides minute-level electrical measurements, which are converted into hourly averages.

**Prediction target:** `Global_active_power` (kW).

## Modelling Workflow
The notebook includes:
- Exploratory analysis of daily, weekly and monthly consumption
- STL decomposition, ADF, KPSS, ACF and PACF tests
- Five traditional forecasting benchmarks
- ARIMA, SARIMA and SARIMAX with AIC-based model selection
- Electrical, calendar and historical demand features
- XGBoost regression with feature-group comparisons
- TimesFM 2.5 foundation model with context-length experiments

## Forecast Assessment
The final 14 days are used for testing through rolling 24-hour forecasts.

Performance is assessed using MAE, RMSE and forecast bias, with additional investigations into weekday/weekend differences, peak-demand errors and accuracy across the forecasting horizon.

## Execution
Open `24155168.ipynb` in Google Colab, provide `household_power_consumption.txt`, and execute the cells in order. Install additional dependencies where prompted.

## Research Goal
To determine whether advanced forecasting methods maintain consistent accuracy across different household usage patterns and whether their complexity is justified by improved predictions.
