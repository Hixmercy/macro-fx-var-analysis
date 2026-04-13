# Macroeconomic Drivers of Exchange Rates: VAR and Machine Learning Analysis

## Overview

This project investigates the relationship between key macroeconomic variables and exchange rate movements using time series econometrics and machine learning techniques. The goal is to understand how inflation, interest rates, and oil prices influence currency dynamics and assess their predictive power.

## Objectives

- Analyze the relationship between macroeconomic indicators and exchange rates  
- Identify significant drivers of currency movements  
- Build econometric and machine learning models for forecasting  
- Compare model performance and interpret economic implications  



## Dataset

The dataset was sourced from reliable macroeconomic databases including:

- Federal Reserve Economic Data (FRED)  
- World Bank  
- IMF Data Portal  

Variables used:
- Exchange Rate (FX)  
- Inflation Rate (CPI)  
- Interest Rate (FED Funds Rate)  
- Oil Prices (WTI Crude)

## Methodology

The project follows a structured pipeline:

1. Data collection and preprocessing  
2. Stationarity testing (ADF test)  
3. Data transformation (differencing and log transformation)  
4. Feature engineering (lag variables)  
5. Econometric modeling (OLS Regression, VAR model)  
6. Machine learning modeling (Random Forest)  
7. Model evaluation using RMSE and MAE  
8. Economic interpretation of results  


## Key Models

- **OLS Regression**: For baseline linear relationships  
- **Vector Autoregression (VAR)**: For dynamic interdependencies  
- **Random Forest**: For non-linear predictive modeling  


## Key Findings

- Macroeconomic variables show weak short-term predictive power in simple regression models  
- VAR results reveal dynamic interactions between exchange rates and macroeconomic shocks  
- Oil prices and interest rates exhibit delayed but meaningful effects on exchange rate movements  
- Machine learning models do not significantly outperform econometric models in this dataset  


## Tools & Technologies

- Python (Pandas, NumPy, Statsmodels, Scikit-learn)  
- Time Series Econometrics  
- Machine Learning  
- Data Visualization (Matplotlib, Seaborn)

## Conclusion

Exchange rate dynamics are complex and cannot be fully explained by simple linear models. A dynamic system-based approach such as VAR provides better insights into the interdependence between macroeconomic variables. Future work could include additional global financial indicators and advanced forecasting models such as ARIMA or LSTM.


This project was developed as part of a financial engineering and data science portfolio focused on macro-financial modeling and quantitative analysis.
