# Credit-Card-Fraud-Detection-PowerBI

Credit Card Fraud Detection & Transaction Risk Analysis

Project Overview

This project analyses credit card transactions using Microsoft Power BI to identify fraudulent transaction patterns and understand financial risks.

The objective is to help financial institutions monitor suspicious transactions and improve fraud prevention strategies.

Business Problem

Credit card fraud creates financial losses and risks for financial institutions. This project explores transaction data to understand fraud patterns and support better monitoring decisions.

Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX
- Excel/CSV
- GitHub

Dataset

Source: Kaggle – Credit Card Fraud Detection (ULB)

Dataset Link: https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

Data Cleaning & Transformation

- Checked missing values and data quality.
- Verified column data types.
- Created transaction status categories.
- Created transaction amount categories.
- Created transaction time categories.

Data Modelling

Created a star-schema model with:

- Transactions (Fact Table)
- DimStatus
- DimAmount
- DimTime

Key DAX Measures

- Total Transactions
- Fraud Transactions
- Genuine Transactions
- Fraud Percentage
- Fraud Amount
- Average Fraud Amount

Dashboard Pages

1. Fraud Overview
2. Transaction Analysis
3. Fraud Risk Analysis

Business Insights

-Fraudulent transactions account for approximately 0.173% of total transactions.
-The dataset contains 492 fraudulent transactions.
-Fraudulent and genuine transactions can be compared based on transaction amount.
-Fraud distribution can be examined across the two observation periods.

Recommendations

- Strengthen suspicious transaction monitoring.
- Introduce additional verification for high-risk transactions.
- Monitor fraud patterns regularly.

<img width="755" height="456" alt="Screenshot 2026-12-06 213736" src="https://github.com/user-attachments/assets/a6da5ca5-ac63-4899-854d-a1e552c50c39" />
<img width="755" height="435" alt="Screenshot 2026-12-06 213755" src="https://github.com/user-attachments/assets/93f0ee73-7a3a-4825-9576-fa6abaa594d4" />
<img width="758" height="427" alt="Screenshot 2026-12-06 213807" src="https://github.com/user-attachments/assets/080c3312-f5de-4077-bdf7-c1e1e585174f" />
