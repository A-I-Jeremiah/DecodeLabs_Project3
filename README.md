# Bank Customer Churn Analysis

## Project Overview
This project explores customer churn behavior for a financial institution using a bank customer dataset. It combines exploratory data analysis, feature engineering, and machine learning to identify churn drivers and build a predictive model.

## Dataset
The dataset used is `Customer-Churn-Records.csv`, containing customer demographics, account attributes, and churn labels (`Exited`). Key features include:
- `CreditScore`
- `Age`
- `Tenure`
- `Balance`
- `NumOfProducts`
- `IsActiveMember`
- `EstimatedSalary`
- `Satisfaction Score`
- `Point Earned`
- `Geography`, `Gender`, `Card Type`

## Objective
The goal is to:
1. Understand customer churn patterns.
2. Identify the most important factors contributing to churn.
3. Train and evaluate classification models to predict which customers are likely to exit.

## Approach
The notebook performs the following steps:
- Load and validate the customer churn dataset
- Explore data distributions and churn rates by customer segment
- Analyze correlations and feature relationships
- Preprocess numerical and categorical data with standard scaling and one-hot encoding
- Train and compare multiple classification models, including Random Forest, Gradient Boosting, Logistic Regression, and XGBoost
- Evaluate model performance using accuracy, precision, recall, F1-score, and confusion matrix
- Report feature importance for the final model

## Key Findings
- Customers from Germany demonstrate the highest churn rates.
- Older customers and customers with higher account balances are more likely to churn.
- Customer satisfaction, number of products, active member status, and card type have important effects on churn behavior.
- A tree-based ensemble model delivered the strongest predictive performance in this dataset.

## Results
The notebook identifies the best-performing model and displays:
- model accuracy and classification metrics
- top predictive features
- confusion matrix for evaluation

## Files
- `decodelbas_project3.ipynb` — Jupyter notebook with the full analysis and modeling workflow
- `Customer-Churn-Records.csv` — dataset used for analysis
- `README.md` — project summary and usage notes

## Requirements
Python packages used include:
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- xgboost

## How to Run
1. Open `decodelbas_project3.ipynb` in Jupyter Notebook or JupyterLab.
2. Ensure `Customer-Churn-Records.csv` is in the same directory.
3. Run the notebook cells sequentially to reproduce the analysis and model results.

## Notes
This analysis is designed to support business decisions around customer retention and targeted interventions for reducing churn.