# Stock Price Forecasting with LSTM

This repository contains the implementation of a **stock forecasting model** inspired by the methodology described in the provided paper.  
The focus is on applying **deep learning (LSTM)** for time-series forecasting using publicly available stock data.

---

## 📊 Data
- Source: Yahoo Finance (`yfinance` library).
- Stock: **Tesla, Inc. (TSLA)**.
- Period: Historical daily data (Open, High, Low, Close, Volume).
- Preprocessing:
  - Missing values handled by forward fill.
  - Normalization using MinMaxScaler.
  - Train-test split (80:20).
  - Sliding window approach for sequence generation.

---

## ⚙️ Methodology
- Implemented **LSTM (Long Short-Term Memory)** for sequential modeling.
- Key steps:
  1. Data Collection from Yahoo Finance.
  2. Preprocessing (handling missing values, scaling).
  3. Sequence preparation with look-back window.
  4. LSTM model training.
  5. Evaluation against baseline models.

### 🔑 Simplifications
- Only **closing price** is used as target variable.
- Hyperparameter tuning is limited to a few iterations for time efficiency.
- Instead of ensemble/hybrid approaches, we focus on **core LSTM** as the essence of the paper.

---

## 🧮 Experimentation
### Models Compared
1. **Baseline: Naive Forecast (last value prediction)**  
2. **Baseline: ARIMA (5,1,0)**  
3. **Proposed: LSTM**

### Evaluation Metrics
- **RMSE (Root Mean Squared Error)**
- **MAE (Mean Absolute Error)**
- **MAPE (Mean Absolute Percentage Error)**
- **SMAPE (Symmetric Mean Absolute Percentage Error)**

### Results (Tesla Stock Example)

| Model           | RMSE   | MAE    | MAPE (%) | SMAPE (%) |
|-----------------|--------|--------|----------|-----------|
| **LSTM**        | 7.501  | 5.541  | 2.322    | 2.330     |
| Naive Forecast  | 27.425 | 21.832 | 9.657    | 8.950     |
| ARIMA (5,1,0)   | 27.425 | 21.832 | 9.657    | 9.657     |

👉 **LSTM significantly outperforms baseline models**, achieving **2.32% MAPE**, while Naive Forecast shows ~9.65%.  
👉 ARIMA encountered convergence issues for Tesla stock data under the chosen parameters.

---

## 📦 Dependencies
Install requirements with:
```bash
pip install -r requirements.txt
```

## 🚀 How to Run
Clone this repo
```bash
git clone https://github.com/<your-username>/mandiri-securities-stock-forecasting.git
cd mandiri-securities-stock-forecasting
```

### Option 1: Run Jupyter Notebook
```bash
test_mansek.ipynb
```

### 📈 Results (Tesla Stock Example)

| Model           | RMSE   | MAE    | MAPE (%) | SMAPE (%) |
|-----------------|--------|--------|----------|-----------|
| **LSTM**        | 7.501  | 5.541  | 2.322    | 2.330     |
| Naive Forecast  | 27.425 | 21.832 | 9.657    | 8.950     |
| ARIMA (5,1,0)   | 27.425 | 21.832 | 9.657    | 9.657     |

### 📊 Visualization: Actual vs Predicted

Below is the comparison between **Actual Tesla Prices** and **LSTM Predictions** on the test set:

![LSTM Predictions](newplot.png)
