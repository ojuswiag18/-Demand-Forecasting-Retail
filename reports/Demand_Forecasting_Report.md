# Demand Forecasting for Retail using ARIMA and Prophet

## Abstract

Demand forecasting plays a crucial role in inventory management and business planning. This project predicts future retail sales using historical sales data. Two forecasting techniques, ARIMA and Facebook Prophet, were implemented and compared to determine the better-performing model.

---

## Dataset

Source:
Store Item Demand Forecasting Challenge (Kaggle)

Columns:

- Date
- Store
- Item
- Sales

Dataset Size:

- 913,000 records

---

## Methodology

### Data Preprocessing

- Missing value check
- Data type conversion
- Feature engineering
- Monthly aggregation

### Exploratory Data Analysis

Performed:

- Daily sales trend
- Monthly sales trend
- Sales distribution
- Boxplot
- Time Series visualization

---

## Models Used

### ARIMA

Advantages:

- Good for stationary time series
- Statistical forecasting

Performance:

- RMSE = 4885.80
- MAPE = 19.64%

---

### Facebook Prophet

Advantages:

- Handles trend automatically
- Handles seasonality
- Robust forecasting

Performance:

- RMSE = 2034.60
- MAPE = 7.21%

---

## Results

| Model | RMSE | MAPE |
|--------|------|------|
| ARIMA | 4885.80 | 19.64% |
| Prophet | 2034.60 | 7.21% |

The Prophet model achieved better forecasting accuracy than ARIMA.

---

## Conclusion

The project successfully forecasted retail sales using two different forecasting approaches. Prophet significantly outperformed ARIMA in terms of prediction accuracy, making it the preferred model for this dataset.

---

## Future Scope

- SARIMA
- LSTM Forecasting
- XGBoost Regression
- Real-time Dashboard
- Streamlit Deployment