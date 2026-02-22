# Time Series Analysis: U.S. Trade Inventories

Forecasting and anomaly analysis for U.S. Real Manufacturing and Trade Inventories using ARIMA-based workflow.

## Project Goal
Build a reproducible time-series pipeline that:
- models monthly inventories,
- evaluates forecast performance,
- flags unusual periods (anomalies),
- and exports clean reporting outputs.

## Dataset
- Source file: `dataset/TradeInventories.csv`
- Series: `Inventories`
- Frequency: monthly (`MS`)

## Project Structure
- `dataset/` raw input data
- `notebooks/` analysis notebooks (`arima.ipynb`, `ets.ipynb`)
- `reports/` exported outputs (predictions, forecast, anomalies)
- `github/` supporting project docs/code
- `requirements.txt` Python dependencies

## Workflow Summary
1. Load and index monthly inventory data.
2. Check stationarity and decomposition diagnostics.
3. Select ARIMA order with `auto_arima`.
4. Fit ARIMA model and validate on train/test split.
5. Detect anomalies from standardized residuals (`|z| > 3`).
6. Forecast 12 months ahead.
7. Export outputs to `reports/`.

## Outputs
- `reports/arima_test_predictions.csv`
- `reports/arima_future_forecast.csv`
- `reports/arima_anomalies.csv`

## Environment
Install dependencies from the project root:

```bash
pip install -r requirements.txt
```
