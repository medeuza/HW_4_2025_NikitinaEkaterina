# Credit Risk Scorecard

An interpretable machine learning model for predicting borrower credit risk using the **Give Me Some Credit** dataset.

The project implements a classical credit scoring pipeline:

**EDA → Feature Engineering → WoE Binning → Logistic Regression → Credit Scorecard**

## Model

The model predicts the probability of serious delinquency within two years based on borrowers' financial and credit history.

- Dataset: 150,000 borrowers
- Model: Logistic Regression
- Feature transformation: Weight of Evidence (WoE)
- Feature selection: Information Value (IV)
- ROC-AUC: **0.846**

## Key Risk Factors

The strongest predictors of credit risk are:

- Previous delinquencies
- Credit utilization
- Age
- Income
- Number of open credit lines

## Result

The final model converts predicted default risk into an interpretable credit score, providing a simple and transparent alternative to black-box credit risk models.
