# paysim-fraud-detection
A machine learning project for detecting fraudulent mobile money transactions using the PaySim synthetic financial dataset.
# Banking Fraud Detection Using Machine Learning

## Project Overview

This project explores the detection of fraudulent mobile money transactions using machine learning and the PaySim synthetic financial dataset.

The objective is to identify suspicious transaction patterns and evaluate how effectively machine learning can distinguish fraudulent transactions from legitimate activity in a highly imbalanced dataset.

## Business Problem

Financial institutions face challenges identifying fraudulent transactions because fraudulent activities represent a very small proportion of total transactions.

An effective fraud detection system must identify suspicious activity while managing false positives and avoiding missed fraudulent transactions.

## Dataset

The project uses the PaySim synthetic mobile money dataset.

- Total transactions: 6,362,620
- Features: 11
- Fraudulent transactions: 8,213
- Fraud prevalence: approximately 0.1291%

## Project Methodology

The project followed an end-to-end machine learning workflow:

1. Business problem definition
2. Data understanding and profiling
3. Data quality assessment
4. Exploratory data analysis
5. Feature preparation
6. Model development and comparison
7. Model evaluation
8. Interpretation of results

## Machine Learning Approach

Gradient boosting was selected following validation-based model comparison using Precision-Recall AUC (PR-AUC).

The project placed particular emphasis on the challenges of class imbalance and the importance of evaluating fraud detection models beyond accuracy.

## Evaluation Considerations

Key evaluation considerations included:

- Precision
- Recall
- Precision-Recall AUC
- False positives and false negatives
- Data leakage prevention

## Key Learning Areas

- Fraud detection in financial transactions
- Imbalanced classification
- Machine learning model evaluation
- Financial data analytics
- Model validation and reliability## Exploratory Data Analysis

The analysis examined transaction distributions, fraud prevalence, transaction types, and relationships between numerical variables.

### Visualisations

**1. Class Distribution**

![Class Distribution](visualisations/class_distribution.png)

**2. Fraud Rate by Transaction Type**

![Fraud Rate by Type](visualisations/fraud_rate_by_type.png)

**3. Transaction Amount Distribution**

![Amount Distribution](visualisations/amount_distribution.png)

**4. Transaction Types**

![Transaction Types](visualisations/transaction_types.png)

**5. Numeric Relationships**

![Numeric Relationships](visualisations/numeric_relationships.png)

**6. Origin Balance Changes**

![Origin Balance Change](visualisations/origin_balance_change.png)

**7. Transactions Over Time**

![Transactions Over Time](visualisations/transactions_over_time.png)

### Technical Report

For the complete methodology, data quality assessment, model evaluation, findings, and limitations, see the [Technical Project Report](technical_report.md).



## Author

**Gloria Nkum**

Junior Data Scientist | Statistics | Financial Engineering

## Research and Professional Interests

Financial data science, fraud analytics, trustworthy AI, model evaluation, credit risk and AI applications in banking.

## Project Access

This repository provides a portfolio overview of the project. The full implementation is not publicly shared.

© Gloria Nkum. All rights reserved. No permission is granted to reproduce or redistribute proprietary project materials.
