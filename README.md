# Quantitative Strategy: Yield Curve Mean Reversion

## 📌 Project Overview
This project engineers an end-to-end data pipeline (ETL) and a quantitative trading backtest focused on the US Treasury Yield Curve (10Y - 2Y spread). Leveraging Python and SQL, I built an automated system to extract historical macroeconomic data, store it in a relational database, and backtest a mean-reversion algorithmic trading strategy.

## 🛠️ Tech Stack & Tools
* **Python:** Pandas (Data Manipulation), NumPy (Statistical Analysis), Matplotlib/Seaborn (Data Visualisation)
* **SQL:** MySQL, SQLAlchemy (Relational Database Management)
* **API:** FRED (Federal Reserve Economic Data)

## 📊 Methodology
1. **Data Ingestion (API):** Automated extraction of daily treasury yields from 2015 to Present via the FRED API.
2. **Data Storage (SQL):** Designed a local SQL schema to safely store and query historical time-series data.
3. **Signal Generation (Math):** Engineered a 30-day rolling Z-Score to identify statistical anomalies (2-sigma deviations) in the yield curve spread.
4. **Backtesting (Logic):** Simulated a trading strategy that enters "Steepener" or "Flattener" positions based on Z-Score signals, utilising forward-fill (`.ffill()`) logic to hold the trade until it crosses the historical mean, while avoiding look-ahead bias.

## 📉 Conclusion & Macroeconomic Insight
The backtest resulted in a net negative strategy P&L compared to a buy-and-hold approach. 

Upon analysing the trade logs, the mean-reversion assumption failed during the 2022-2023 macroeconomic regime. Aggressive FOMC rate hikes caused a prolonged, historic yield curve inversion. The model generated "Buy/Steepener" signals at -2 standard deviations, but the market trended lower rather than reverting. This confirms that short-term statistical arbitrage on the yield curve requires a macro-trend filter (momentum indicator) to avoid severe drawdowns during central bank tightening cycles. 

*(Note: This backtest represents gross P&L and does not account for execution slippage).*
