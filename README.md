# Probability of Default Prediction - Credit Risk. 


A credit risk modelling project that predicts the probability of loan default using borrower and loan characteristics. The project compares Logistic Regression, Decision Tree, Random Forest, and XGBoost classification models and develops a simple Probability of Default calculator using the final selected model.

## Project Overview

Credit risk assessment is an important part of lending decisions. The objective of this project is to build a classification model that can distinguish between borrowers who are likely to default and those who are not.

The project follows a complete modelling workflow, including exploratory data analysis, data cleaning, feature preparation, model development, model evaluation, and application of the final model through a Probability of Default calculator.

## Business Problem

Financial institutions need to assess the likelihood that a borrower will default before approving a loan.

The objective of this project is to:

- Identify borrower and loan characteristics associated with default.
- Develop classification models for predicting loan default.
- Compare model performance using Accuracy, Precision, Recall, F1-score, and ROC-AUC.
- Select the best-performing model for Probability of Default estimation.
- Demonstrate how the model can be applied to an individual loan applicant.

## Dataset

The project uses the `credit_risk_dataset.csv` dataset containing **32,581 loan observations** and 12 variables.

The dataset contains information on:

- Age and income
- Home ownership
- Employment length
- Loan intent
- Loan grade
- Loan amount
- Interest rate
- Loan-to-income proportion
- Previous credit default history
- Credit history length
- Loan default status

The target variable is:

`loan_status`

where:

- `0` = No default
- `1` = Default

## Exploratory Data Analysis

Exploratory analysis was conducted to understand the structure and distribution of the dataset.

The analysis included:

- Descriptive statistics
- Missing-value analysis
- Numerical feature distributions
- Categorical feature distributions
- Feature distributions by loan status
- Skewness analysis
- Correlation analysis
- Outlier identification

### Distributions

![Categorical Variables Distributions](images/pd_distribution_curve.png)

![Categorical Variables Distributions](images/categorical_variables_distributions.png)

### Correlation Matrix

![Correlation Matrix](images/correlation_matrix.png)

## Data Processing

The following preprocessing steps were performed:

- Missing observations were removed.
- Extreme and practically infeasible observations were filtered.
- Numerical variables were standardized before model training.
- Categorical variables were converted into numerical dummy variables using one-hot encoding.
- The dataset was divided into training and testing sets using an 80/20 split.
- Stratified sampling was used to preserve the target class distribution between the training and testing datasets.

## Model Development

Four classification models were developed and evaluated:

### 1. Logistic Regression

Logistic Regression was used as an interpretable baseline classification model.

### 2. Decision Tree

A Decision Tree classifier was developed to capture non-linear relationships between borrower characteristics and default.

### 3. Random Forest

Random Forest was used as an ensemble approach combining multiple decision trees to improve predictive performance and reduce overfitting.

### 4. XGBoost

XGBoost was used as an advanced gradient boosting model capable of capturing complex non-linear relationships in the data.

## Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

The default class was given particular attention because correctly identifying potential defaulters is important in credit risk management.

### Model Comparison

![Model Comparison](images/model_comparison.png)

### ROC Curve Comparison

![ROC Curve Comparison](images/roc_curve_comparison.png)

The ROC curves compare the ability of the models to distinguish between default and non-default borrowers across different classification thresholds.

XGBoost achieved the strongest overall discriminatory performance, with a ROC-AUC of **0.951**.

## Final Model

### XGBoost

XGBoost was selected as the final model based on its overall predictive performance.

On the test dataset, XGBoost achieved:

| Metric | Score |
|---|---:|
| Accuracy | 93.8% |
| Precision – Default | 94% |
| Recall – Default | 76% |
| F1-score – Default | 84% |
| ROC-AUC | 0.951 |

The model demonstrated a strong ability to identify default cases while maintaining high precision.

### XGBoost Feature Importance

![XGBoost Feature Importance](images/xgb_confusion_matrix.png)

## XGBoost Confusion Matrix

![XGBoost Feature Importance](images/xgb_feature_importance.png)


## Probability of Default Calculator

A simple Probability of Default calculator was developed using the final XGBoost model.

The calculator allows a user to enter borrower and loan characteristics and returns the estimated probability of default for the applicant.

This demonstrates how a trained classification model can be applied to an individual loan application as a decision-support tool.

The calculator is intended to complement professional credit assessment rather than replace human judgement.

## Key Findings

- Machine learning models were able to distinguish between default and non-default borrowers.
- XGBoost achieved the strongest overall predictive performance among the evaluated models.
- XGBoost achieved a test accuracy of **93.8%** and ROC-AUC of **0.951**.
- The model achieved **76% recall for the default class**, indicating that it identified a substantial proportion of actual defaults.
- Feature importance analysis was used to examine which borrower and loan characteristics contributed most strongly to model predictions.

## Tools & Libraries

### Programming Language

- Python

### Libraries

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

## Project Structure

```text
probability-of-default/
│
├── README.md
├── Probability_of_Default.ipynb
├── credit_risk_dataset.csv
│
└── images/
    ├── categorical_variables_distributions.png
    ├── pd_distribution_curve.png
    ├── correlation_matrix.png
    ├── roc_curve_comparison.png
    ├── xgb_feature_importance.png
    ├── xgb_confusion_matrix.png
    └── model_comparison.png
