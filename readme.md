# 🇩🇪 German Day-Ahead Electricity Price Forecasting (2023–2026)



Forecasting hourly German day-ahead electricity prices using multi-source market, generation, demand, and weather data.



#### 📌 Project Overview



This project develops a **leakage-free time-series forecasting framework** to predict hourly German day-ahead electricity prices.



Electricity prices are determined via a uniform-price auction under the merit-order principle, where renewable generation, demand fluctuations, and fuel-based supply interact dynamically. The goal was to model these non-linear interactions using structured market data.



#### 📊 Dataset



**Time Range:** January 2023 – January 2026

**Frequency:** Hourly

**Observations:** 26,686



##### Data Sources



**SMARD (Bundesnetzagentur)**



* Day-ahead prices (target variable)
* Electricity consumption
* Generation by source (renewables \& fossil)



**Open-Meteo**



* Wind speed (100m)
* Solar radiation
* Temperature (2m)



All datasets were aligned to hourly resolution and merged into a unified modeling dataset.





#### ⚙️ Feature Engineering



To capture structural market dynamics, the following features were engineered:



**🔁 Temporal Features**



* Hour, day-of-week, month
* Weekend indicator
* Cyclical encodings (sin/cos)



**🔄 Lag \& Memory Features**



* 24-hour lag
* 168-hour (weekly) lag
* Rolling weekly averages



#### ⚡ Market \& Regime Features



* Renewable share
* High-demand indicator
* Low-wind regime
* Low renewable penetration regime



These features allow the model to capture:



* Intraday cycles
* Weekly seasonality
* Renewable price suppression
* Scarcity pricing dynamics



#### 📈 Modeling Approach



A strict chronological split was used:



**Training:** Jan 2023 – Dec 2025



**Testing:** 11 Jan 2026 - 24 Jan 2026



No look-ahead bias was introduced.



##### **Models Compared**





|**Model**|**MAE (€/MWh)**|**R²**|
|-|-|-|
|Linear Regression|12.909 |0.6418|
|Ridge Regression|11.584|0.6974|
|XGBoost|9.353|0.7980|





XGBoost significantly outperformed linear baselines by capturing non-linear and regime-dependent price behavior.





#### 📊 Evaluation Metrics



* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)
* R² Score
* Symmetric MAPE (sMAPE)
* Bias



MAE was selected as the primary metric due to the high volatility and skewness of electricity prices.



#### 🛠 Tech Stack



* Python
* Pandas \& NumPy
* Scikit-learn
* XGBoost
* Matplotlib \& Seaborn
