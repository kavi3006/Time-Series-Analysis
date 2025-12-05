📈 Stock Price Time Series Forecasting

Forecasting future stock prices using Moving Average, Exponential Smoothing, and SARIMA models.

This project performs end-to-end time series analysis on any stock (example used: RELIANCE.NS), including decomposition, forecasting, visualization, and performance evaluation.

📌 Project Description

The goal of this project is to analyze historical stock price data and build forecasting models using classical time series techniques.

What this project does:

Downloads historical stock price data using yfinance

Cleans and prepares the time series

Performs trend–seasonality–residual decomposition

Implements:
✔ Moving Average Model
✔ Holt-Winters Exponential Smoothing
✔ SARIMA (Seasonal ARIMA)

Evaluates each model using RMSE

Visualizes forecasts vs actual values

🎯 Objectives
1️⃣ Time Series Visualization & Decomposition

Plot the closing price

Decompose into:

Trend

Seasonality

Residuals

2️⃣ Forecasting Techniques

Moving Average (baseline model)

Exponential Smoothing (Holt-Winters)

SARIMA (Seasonal ARIMA model)

3️⃣ Model Evaluation

Use RMSE (Root Mean Squared Error) to compare models

Visualize predictions vs actual data

🛠️ Tools & Libraries Used
Tool	Purpose
Python	Primary language
pandas	Data manipulation
numpy	Numerical operations
yfinance	Fetch stock price data
matplotlib	Plotting & visualization
statsmodels	Time-series modeling (HW, SARIMA)
sklearn	RMSE calculation

📂 Project Structure
📁 Stock-Forecasting-Project/
│
├── stock_price_forecasting.ipynb   
├── README.md           # Project documentation

▶️ How to Run the Project
1. Install Dependencies
pip install pandas numpy yfinance matplotlib statsmodels scikit-learn

2. Run the Jupyter Notebook
jupyter notebook

3. Select your stock ticker

Inside the code:

TICKER = "RELIANCE.NS"


Replace with any NSE or global ticker (e.g., TCS.NS, AAPL, HDFCBANK.NS).

📊 Models Compared
Model	Description	Pros
Moving Average	Simple rolling-window mean	Good baseline
Exponential Smoothing	Trend-aware smoothing	Captures short-term trends well
SARIMA	Seasonal ARIMA model	Strong for complex time series
📉 Evaluation Metric
RMSE – Root Mean Squared Error

Lower RMSE = better model.

The script outputs all 3 model errors:

Moving Average: X.XXXX
Holt-Winters : X.XXXX
SARIMA       : X.XXXX

📌 Results

Forecasts and actual values are plotted for comparison

SARIMA usually performs best for stock series

Moving Average serves as baseline

Holt-Winters captures trend well
