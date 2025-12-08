# IntroMLCapstone

## Overview
The goal of this capstone project is to implement and compare multiple machine leanring regression models using the Ames Housing Dataset from Kaggle.

## This project contains:
- Preprocessing of the loaded datasets
- Implementation of classic regression models: Linear, Polynomial, Neural networks regressions
- Re-implementation of two peer-review papers: Support Vector Regression and XGBoost Refression
- Cross validation performance algorithm for comparison
- Result csvs of each regression

All models were conducted in Jupyter Notebooks

## Program Structure:
Run the following notebooks in this order:
1. run model_preprocessing.ipynb
   - Loads training and test datasets
   - Summarizes the features and target variable
   - Explores basic statistics and performs data cleaning

2. run model1_linear_regression.ipynb
- Linear regression with Ordinary Least Squares (OLS) and Least Mean Squares (LMS / Gradient Descent) with True vs Predicted graphs

3. run model2_polynomial_regression.ipynb
- Polynomial regression with Ordinary Least Squares (OLS) and regularization with True vs Predicted graphs
   
4. run model3_neural_network.ipynb
- Neural Network Regression with True vs Predicted graphs
   
5. run model4_support_vector_regression.ipynb
- Utilized [Paper 1]([(https://arxiv.org/abs/2402.04082)])
- Support Vector Regression with True vs Predicted graph
   
6. run model5_xgboost_regression.ipynb
- Utilized [Paper 2]([(https://arxiv.org/abs/2008.09922)])
- XGBoost Regression with True vs Predicted graph
   
7. run model_comparison.ipynb: Runs full evaluation of all models
- Finds the best model based on RMSE, MAE, R^2 metrics
- Runs True vs Predicted plots
- Residual plots
- Error bar visualization across models
- Highlights XGBoost as the best performing model
  


