# End-to-End Customer Churn Analysis

## Overview

An end-to-end customer analytics project that combines SQL-based data transformation, business intelligence dashboards and machine learning to analyze customer churn and identify potential retention opportunities.

## Business Objective

Identify factors associated with customer churn, predict at-risk customers and support targeted customer retention strategies.

## Project Workflow

1. Data extraction, cleaning and transformation using SQL.
2. Exploratory data analysis and customer segmentation.
3. Interactive churn analysis dashboards using Power BI.
4. Categorical feature encoding and data preprocessing.
5. Predictive modeling using Random Forest, Logistic Regression and XGBoost.
6. Feature importance analysis and dimensionality reduction.
7. Churn prediction for newly joined customers.

## Model Performance

| Model | Accuracy | Churn Precision | Churn Recall | Churn F1 |
|---|---:|---:|---:|---:|
| Random Forest | 84% | 78% | 65% | 0.71 |
| Random Forest (Reduced Features) | 84% | 77% | 65% | 0.70 |
| Logistic Regression | 78% | 63% | 64% | 0.64 |
| XGBoost | 83% | 75% | 67% | 0.70 |

The models were evaluated using an 80/20 train-test split, with 1,202 observations in the test set.

## Key Findings

- Random Forest achieved the highest churn-class F1-score of 0.71.
- XGBoost achieved the highest churn recall of 67%.
- Feature importance analysis identified contract type, total revenue, total charges and monthly charges as influential predictors.
- Reducing the feature set from 28 to 17 features maintained approximately 84% test accuracy with Random Forest.
- The initial model flagged approximately 400 newly joined customers as potential churn risks.

## Business Intelligence

Power BI dashboards visualize customer churn patterns, demographic characteristics, service usage, contract types and predicted churn risk.

- [Churn Analysis Dashboard](Visualizations/Churn%20Analysis%20Report.pdf)
- [Churn Analysis Summary](Reports/Churn%20Analysis%20Summary.pdf)
- [Churn Prediction Report](Reports/Churn%20Analysis%20Prediction.pdf)

## Technology Stack

- Python
- Pandas and NumPy
- Scikit-learn
- XGBoost
- SQL
- Power BI
- Matplotlib and Seaborn
- Jupyter Notebook

## Repository Structure

- `Data/` — Customer datasets and prediction data
- `ETL/` — SQL data cleaning and transformation scripts
- `Notebooks/` — Machine learning implementation
- `Reports/` — Analysis and prediction reports
- `Visualizations/` — Power BI dashboard exports
- `requirements.txt` — Python dependencies

## Limitations

Model predictions identify potential churn risk rather than confirmed future customer churn. Further validation using cross-validation and time-based data splits would strengthen the reliability of the predictions.
