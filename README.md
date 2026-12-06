# Customer Churn Prediction & Retention Analytics

An end-to-end machine learning project that analyzes customer behavior, identifies key drivers of attrition, and predicts which customers are at high risk of churning so businesses can take proactive retention actions.

## Table of Contents
- [Project Overview](#project-overview)
- [Key Objectives](#key-objectives)
- [Tech Stack](#tech-stack)
- [Project Workflow](#project-workflow)
- [Getting Started](#getting-started)
- [Results & Key Insights](#results--key-insights)
- [Future Improvements](#future-improvements)

## Project Overview
Acquiring a new customer costs significantly more than retaining an existing one. This project leverages Python-based data analysis, statistical exploration, and supervised classification models to predict customer churn and surface actionable retention drivers.

## Key Objectives
1. **Data Cleaning & Preprocessing:** Handle missing values, encode categorical features, scale numerical attributes, and address class imbalance.
2. **Exploratory Data Analysis (EDA):** Visualize churn patterns across customer tenure, contract types, monthly charges, and service usage.
3. **Predictive Modeling & Evaluation:** Train and benchmark multiple classifiers (Logistic Regression, Random Forest, XGBoost) using Recall, F1-Score, and ROC-AUC.
4. **Actionable Visualization:** Translate feature importance and model predictions into clear visual insights for business decision-making.

## Tech Stack
- **Language:** Python 3.x
- **Data Manipulation:** `pandas`, `NumPy`
- **Visualization:** `Matplotlib`, `Seaborn`
- **Machine Learning:** `scikit-learn`, `XGBoost`, `imbalanced-learn`
- **Environment:** Jupyter Notebook / VS Code

## Project Workflow
1. **Data Ingestion & Inspection:** Load raw customer dataset and audit schema, distributions, and missing entries.
2. **Feature Engineering:** Create domain-specific ratios (e.g., average monthly spend, tenure cohorts) and encode categorical variables.
3. **Model Training & Tuning:** Split data with stratified sampling, apply cross-validation, and optimize hyperparameters.
4. **Evaluation & Interpretation:** Compare models via confusion matrices, ROC-AUC curves, and feature importance rankings.

## Getting Started

### 1. Clone the Repository
```bash
git clone [https://github.com/gautam21-nova/customer-churn-prediction.git](https://github.com/gautam21-nova/customer-churn-prediction.git)
cd customer-churn-prediction
