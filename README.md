# Employee Attrition Prediction (CRISP-DM Approach)

This project predicts employee attrition among young employees (age 18–24) using Machine Learning based on the CRISP-DM methodology. The goal is to help companies identify early attrition risks while supporting young professionals in understanding career sustainability factors.

## Project Overview

* Dataset: IBM HR Analytics Employee Attrition & Performance (Kaggle)
* Total data: 1,470 employees
* Focused subset: 97 employees aged 18–24
* Final dataset after SMOTE & augmentation: 141 records
* Target variable: Attrition (Yes/No)

## Methodology

CRISP-DM framework:

1. Business Understanding
2. Data Understanding
3. Data Preparation
4. Modeling
5. Evaluation
6. Deployment

## Data Preparation

* Removed irrelevant columns (EmployeeNumber, EmployeeCount, StandardHours, Over18)
* Filtered age 18–24
* Encoding categorical variables
* Train-test split (80:20)
* Handling class imbalance using SMOTENC
* Data augmentation to improve robustness

## Models Implemented

* K-Nearest Neighbors (KNN)
* Decision Tree
* Logistic Regression
* Naive Bayes
* XGBoost

Each model was tested using:

* Default parameters
* Hyperparameter tuning (GridSearchCV)
* Feature importance analysis (for tree-based models)

## Evaluation Metrics

* Accuracy
* Precision
* Recall
* F1-Score

## Results

Best Model: **KNN with hyperparameter tuning**

Performance:

* Accuracy: 90%
* F1-Score: 90%

Best Parameters:

* n_neighbors = 3
* metric = manhattan
* weights = distance

Other models showed moderate performance, but KNN consistently outperformed after tuning.

## Key Insights

* OverTime (+0.47 correlation) strongly increases attrition risk
* YearsWithCurrManager (−0.43 correlation) reduces attrition risk
* YearsAtCompany and TotalWorkingYears negatively correlate with attrition
* Excessive overtime is the strongest predictor of young employee turnover

## Business Impact

For Companies:

* Enables early attrition risk detection
* Supports data-driven HR retention strategies
* Helps optimize recruitment and training decisions

For Young Professionals:

* Highlights importance of work-life balance
* Emphasizes role of managerial relationship and tenure
* Provides awareness of career sustainability factors

## Final Conclusion

KNN with tuning provides the most accurate and balanced model for predicting employee attrition among young employees. The model supports proactive retention strategies and aligns with data-driven HR decision-making in the digital era.
