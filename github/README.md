# Manufacturing and Trade Inventories Forecasting Project

## Project Statement
This project focuses on forecasting U.S. manufacturing and trade inventories using seasonally adjusted economic time-series data sourced from FRED and stored locally. The goal is to build reliable univariate forecasting baselines, compare model performance, and produce practical short- to medium-term inventory forecasts.

## Objectives
- Develop robust forecasting workflows for monthly inventory series.
- Establish ARIMA and ETS as core benchmark models.
- Evaluate alternative models where needed for trend shifts or nonlinear behavior.
- Use transparent error metrics to compare performance across methods.
- Identify and flag anomalies to improve data reliability and forecast trust.

## Scope
- Data source: local copies of FRED seasonally adjusted inventory-related series.
- Primary modeling focus: ARIMA-family and ETS methods.
- Evaluation focus: forecast accuracy and model stability over time.
- Secondary analysis: anomaly detection using model residuals and statistical thresholds.

## Why Anomaly Detection Matters in This Dataset
Anomaly detection is not only for fraud datasets. In economic inventory series, anomalies help identify unusual observations that can affect interpretation and forecasting quality.

### What we are detecting
- Sudden spikes or drops not consistent with normal inventory dynamics.
- Structural shifts caused by macroeconomic shocks, policy changes, or supply-chain disruptions.
- Potential data-quality issues such as reporting errors or one-off revisions.

### Why detect anomalies here
- Improve model robustness by understanding whether unusual points should be modeled, transformed, or handled separately.
- Support decision context by highlighting abnormal inventory behavior that may reflect real economic events.
- Reduce misleading forecasts caused by extreme residual errors.

### Typical use in this project
- Fit ARIMA/ETS as baseline forecasting models.
- Inspect residuals and flag large standardized residuals (for example, |z| > 3).
- Review flagged periods as business events vs. possible data issues before final forecast reporting.

## Expected Outcome
The project will deliver a reproducible forecasting framework that supports model comparison, interpretable reporting, and future extension to additional economic indicators.
