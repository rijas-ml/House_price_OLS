#  House Price Prediction using OLS Linear Regression

--->  Overview
A simple linear regression project using the Bengaluru housing dataset to predict house prices based on total area, bathrooms, and balconies.

--->  Method
1. Cleaned data (handled NaNs, converted numeric)
2. Selected features: `total_sqft`, `bath`, `balcony`
3. Built OLS regression model
4. Evaluated with MAE, MSE, RMSE metrics

---> Tools
- Python (Pandas, NumPy, Statsmodels, Scikit-learn)
- Jupyter Notebook

---> Results
 ***  R² : 0.39  
 ***  MAE :  43.76  
 ***  RMSE :119.87  
 *** Key predictors: "total_sqft", "bath"
