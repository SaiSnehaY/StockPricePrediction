# StockPricePrediction

# 📈 Stock Price Prediction using ML & Deep Learning

This project predicts stock prices using three different models:
1. **Linear Regression**
2. **Decision Tree Regression**
3. **LSTM Neural Network (Deep Learning)**

---

## 🔹 Features
- Fetches stock market data directly from **Yahoo Finance**
- Preprocesses and normalizes data for ML/DL models
- Implements:
  - Linear Regression (basic trend prediction)
  - Decision Tree Regression (non-linear prediction)
  - LSTM (captures sequential time-series patterns)
- Provides **Highest & Lowest historical stock price**
- Forecasts **future stock price (e.g., Dec 2025)**

---

## 🔹 Why LSTM?
Unlike Linear Regression or Decision Trees, LSTM is designed for **time-series forecasting**:
- Remembers past values (sequential dependency)
- Handles trends & volatility better
- Produces more reliable future predictions

---

## 🔹 Technologies Used
- **Python**
- **Libraries**:  
  - `pandas` → Data handling  
  - `numpy` → Numerical calculations  
  - `matplotlib` → Data visualization  
  - `scikit-learn` → Linear Regression & Decision Tree  
  - `tensorflow/keras` → LSTM Neural Network  
  - `yfinance` → Stock data collection  

---

## 🔹 How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/stock-prediction.git
   cd stock-prediction
