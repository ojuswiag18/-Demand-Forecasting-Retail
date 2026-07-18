# 📈 Demand Forecasting for Retail

## 📌 Project Overview

This project predicts future retail sales using historical sales data. Two forecasting models, **ARIMA** and **Facebook Prophet**, were implemented and compared to identify the best-performing model.

The objective is to help retailers optimize inventory management and improve demand planning.

---

## 🎯 Objectives

- Forecast future retail demand
- Analyze historical sales trends
- Compare multiple forecasting algorithms
- Evaluate prediction accuracy using RMSE and MAPE

---

## 📂 Dataset

Dataset: **Store Item Demand Forecasting Challenge (Kaggle)**

Features:

- Date
- Store
- Item
- Sales

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Prophet
- Scikit-learn
- Jupyter Notebook

---

## 📊 Exploratory Data Analysis

Performed:

- Data Cleaning
- Missing Value Analysis
- Feature Engineering
- Daily Sales Trend
- Monthly Sales Analysis
- Sales Distribution
- Time Series Visualization

---

## 🤖 Models Used

### ARIMA

- Stationarity checked using ADF Test
- Forecasted next 30 days
- Evaluated using RMSE and MAPE

Results:

- RMSE: **4885.80**
- MAPE: **19.64%**

---

### Prophet

- Automatic Trend Detection
- Seasonality Detection
- Forecasted next 30 days

Results:

- RMSE: **2034.60**
- MAPE: **7.21%**

---

## 🏆 Model Comparison

| Model | RMSE | MAPE |
|--------|------|------|
| ARIMA | 4885.80 | 19.64% |
| Prophet | 2034.60 | 7.21% |

### ✅ Best Model

**Prophet** achieved the best forecasting performance with the lowest RMSE and MAPE.

---

## 📁 Project Structure

```
Demand-Forecasting-Retail/
│
├── data/
├── images/
├── models/
├── notebooks/
├── reports/
├── README.md
├── requirements.txt
└── .gitignore
```

---

## ▶️ How to Run

1. Clone the repository

```
git clone <repository-link>
```

2. Install dependencies

```
pip install -r requirements.txt
```

3. Open

```
notebooks/Demand_Forecasting.ipynb
```

4. Run all cells.

---

## 📌 Future Improvements

- Add Holiday Effects
- Hyperparameter Optimization
- LSTM Forecasting
- SARIMA Model
- Real-time Dashboard

---

## 👩‍💻 Author

**Ojuswi Agrawal**

B.Tech Computer Science Engineering

DY Patil International University
