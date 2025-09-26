# 🛢️ Oil Demand Forecasting by Product

This project analyzes and forecasts **global oil demand and supply indicators** using time series models.  
The dataset comes from the [KAPSARC World Oil Demand & Supply](https://datasource.kapsarc.org/explore/dataset/world-oil-demand-supply/export/?disjunctive.indicator) database.  

---

## 📌 Project Objectives
- Perform **data exploration** on oil demand and supply indicators.  
- Identify **trends, seasonality, and volatility** in oil-related time series.  
- Apply **time series forecasting models** (SARIMA & Holt-Winters) to predict future demand.  
- Evaluate models with metrics: **MAE, RMSE, MAPE**.  
- Provide insights for **policy makers, energy planners, and businesses**.

---

## 📂 Dataset
- **Source**: [KAPSARC World Oil Demand & Supply](https://datasource.kapsarc.org/explore/dataset/world-oil-demand-supply/export/?disjunctive.indicator)  
- **Features**:
  - `World Consumption`
  - `World Production`
  - `Stock Change`
  - `Build`
  - `Draw`
- **Time Range**: Monthly data across multiple years.

---

## 🛠️ Methods
1. **Data Cleaning & Preprocessing**  
   - Handled missing values and reformatted dates.  
   - Converted indicators into time series for analysis.  

2. **Exploratory Data Analysis (EDA)**  
   - Visualized trends and seasonal effects.  
   - Compared consumption vs production.  
   - Observed volatility in stock change, build, and draw.  

3. **Forecasting Models**  
   - **SARIMA**: Autoregressive statistical model capturing trend + seasonality.  
   - **Holt-Winters Exponential Smoothing (HWES)**: Better at handling seasonal effects.  

4. **Evaluation Metrics**  
   - MAE (Mean Absolute Error)  
   - RMSE (Root Mean Squared Error)  
   - MAPE (Mean Absolute Percentage Error)  

---

## 📊 Results & Insights

### 🔹 World Consumption
- **Best Model**: SARIMA  
- **Error**: Lowest RMSE (~0.23).  
- **Insight**: Consumption follows a **stable growth trend** → highly predictable.  

### 🔹 World Production
- **Best Model**: Holt-Winters  
- **Error**: RMSE ~0.65 (better than SARIMA’s ~1.07).  
- **Insight**: Production has **seasonality** (OPEC adjustments, cyclical changes).  

### 🔹 Stock Change
- **Best Model**: SARIMA  
- **Error**: Higher than consumption/production.  
- **Insight**: **Volatile series**, difficult to forecast with basic models.  

### 🔹 Build
- **Best Model**: Holt-Winters  
- **Error**: MAE ~0.08.  
- **Insight**: Short-term seasonal patterns captured well.  

### 🔹 Draw
- **Best Model**: Neither performed well.  
- **Error**: High for both models.  
- **Insight**: **Strongly influenced by external shocks** (wars, crises, price spikes).  

---

## 🚀 Key Takeaways
1. **World Consumption forecasting is reliable** → steady demand growth.  
2. **Production best captured by Holt-Winters** → cyclical and seasonal.  
3. **Stock/Inventory flows are volatile** → require advanced ML (Prophet, LSTM) or exogenous variables (GDP, crude prices, OPEC decisions).  
4. **Policy & Business Implications**:
   - Governments can plan energy imports/infrastructure.  
   - Companies can align supply chain and refinery operations with demand forecasts.  

---

## 📈 Next Steps
- Incorporate **external drivers** (GDP, crude oil price, OPEC quotas).  
- Experiment with **Prophet, LSTM, or hybrid ARIMA-X models**.  
- Build an **interactive dashboard** (Plotly/Dash/Streamlit) for visualization.  

---

## 🧑‍💻 Tech Stack
- **Python**: pandas, numpy, matplotlib, seaborn  
- **Statsmodels**: SARIMA, Holt-Winters  
- **Scikit-learn**: model evaluation  
- **Jupyter Notebook** for analysis  

---


