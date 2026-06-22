# Medical Insurance Charges – Multiple Linear Regression

Predictive Modelling project (THI) analyzing medical insurance costs 
using multiple linear regression in Python.

## Dataset
Kaggle – Insurance dataset (mirichoi0218/insurance), 1338 observations.

## Key Findings
- Smoking status is by far the strongest predictor (+$23,650 in charges)
- Age and BMI are significant positive predictors
- Sex and region are statistically insignificant after controlling for other factors
- Model achieves R² ≈ 0.75 with no overfitting (train ≈ test)

## Concepts Covered
- Multiple linear regression (OLS)
- Dummy variable encoding (K−1 rule)
- Coefficient interpretation (partial effects)
- Residual analysis (heteroscedasticity, Q-Q plot)
- Adjusted R² 
- Train/test split & overfitting check


## Tools
Python · statsmodels · pandas · seaborn · scikit-learn
