# Bitcoin Price Forecasting: Comparing Statistical and Machine Learning Models (ARIMA, Prophet, XGBoost)

This repository is part of my **Road to Quant Trader** journey — exploring how quantitative methods and data-driven modeling can uncover insights in financial markets.

In this project, I compare three forecasting approaches — **ARIMA**, **Prophet**, and **XGBoost** — to predict short-term Bitcoin (BTC-USD) prices and evaluate their predictive and trading performance.

---

## 🧠 Objective
To assess how well different forecasting models capture Bitcoin’s price dynamics and whether these forecasts can be translated into profitable, risk-adjusted trading strategies.

---

## ⚙️ Methodology

1. **Data Source:**  
   Historical daily closing prices for Bitcoin (BTC-USD) from 2017–2024.

2. **Models Implemented:**
   - **ARIMA:** Classical time-series model for linear trend and seasonality.
   - **Prophet:** Additive model developed by Meta, suitable for time-based decomposition.
   - **XGBoost:** Gradient-boosted regression tree capturing complex, non-linear relationships.

3. **Evaluation Metrics:**
   - **MAE:** Mean Absolute Error  
   - **RMSE:** Root Mean Squared Error  
   - **Directional Accuracy (DirAcc):** % of correct price-direction predictions  
   - **Cumulative Return:** Simulated return from long/short strategy  
   - **Sharpe Ratio:** Risk-adjusted performance measure

4. **Trading Simulation Logic:**
   - Long position when next-day prediction > current price.  
   - Short position when prediction < current price.  
   - Calculate daily returns and cumulative performance.

---

## 📊 Model Performance Comparison

| Model   | MAE      | RMSE     | Directional Accuracy | Cumulative Return | Sharpe Ratio |
|----------|-----------|----------|----------------------|------------------|--------------|
| ARIMA    | 915.11    | 919.80   | 0.33                 | 0.0148           | — |
| Prophet  | 3459.92   | 3548.87  | 0.00                 | 0.0000           | — |
| XGBoost  | **555.63**| **612.37**| **1.00**             | **0.0245**       | **19.23** |

### 📈 Interpretation
- The **XGBoost model** achieved the lowest error (MAE/RMSE) and perfect directional accuracy.  
- **ARIMA** captured general trends but lagged during volatility shifts.  
- **Prophet** underperformed due to Bitcoin’s non-seasonal, high-volatility structure.  
- The high Sharpe ratio for XGBoost indicates stronger risk-adjusted performance under this backtest.  
- Machine learning approaches can adapt better to **non-linear, noisy financial time series** like cryptocurrencies.

---

## 📉 Visualization

Below: Actual vs. Predicted Bitcoin Prices (XGBoost Model)

![BTC Forecast](plots/btc_predictions.png)

---

## 🧩 Key Insights

- Non-linear models such as **XGBoost** outperform classical approaches on volatile assets like BTC.  
- Forecasting accuracy does not directly imply trading profitability — the link between prediction, signal generation, and transaction costs must be considered.  
- Feature engineering (technical indicators, lagged returns) could further improve model robustness.  
- Extending this framework to equities, ETFs, or FX can test model generalizability.

---

## 🧮 Tools & Libraries

- **Languages:** Python  
- **Libraries:** pandas, NumPy, matplotlib, scikit-learn, xgboost, yfinance, statsmodels, fbprophet  
- **Environment:** Jupyter Notebook / Google Colab

---

## 📚 Next Steps

- Add feature engineering (RSI, MACD, volatility features)  
- Hyperparameter optimization for XGBoost  
- Cross-validation on rolling windows  
- Include transaction cost modeling  
- Extend to multi-asset portfolios and ensemble modeling

---

## 📁 Repository Structure

