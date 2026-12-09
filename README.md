# Mobile Money Financial Stress Prediction

## Project Overview

This project develops a machine learning solution for predicting whether a mobile money customer is likely to experience liquidity stress within the next 30 days using six months of historical transaction data.

The objective is to identify early behavioural warning signals that precede financial hardship, enabling financial institutions and mobile money providers to proactively support at-risk customers before severe financial distress occurs.

---

## Business Problem

Mobile money plays a critical role in everyday financial activity across Africa, facilitating deposits, withdrawals, transfers, merchant payments, and bill payments.

Customers often exhibit subtle behavioural changes before entering a period of financial stress. Detecting these patterns early can help financial institutions:

- Identify high-risk customers
- Reduce financial hardship
- Improve customer retention
- Support responsible lending decisions
- Enable proactive intervention strategies

---

## Dataset Description

The dataset contains six months of mobile money transaction history for 40,000 customers and includes:

- Customer demographic information
- Account activity metrics
- Deposit behaviour
- Withdrawal behaviour
- Incoming transaction activity
- Average account balances
- Mobile money usage patterns

### Target Variable

`liquidity_stress_next_30d`

- `1` = Customer experiences liquidity stress within the next 30 days
- `0` = Customer does not experience liquidity stress

---

## Project Workflow

### 1. Data Understanding and Exploration

Performed exploratory data analysis to:

- Understand customer behaviour
- Evaluate class distribution
- Examine transaction patterns
- Identify potential predictors of financial stress

### 2. Feature Engineering

Created behavioural indicators including:

- Balance Change
- Balance Ratio
- Deposit Change
- Received Funds Change
- Withdrawal-to-Deposit Ratio

These engineered features were designed to capture financial deterioration trends over time.

### 3. Model Development

Models evaluated:

- Logistic Regression (Baseline)
- Random Forest Classifier

### 4. Model Evaluation

The competition evaluation metric combines:

- Log Loss (60%)
- ROC-AUC (40%)

---

## Key Findings

Analysis revealed that customers who later experience liquidity stress often display:

- Declining account balances
- Reduced deposit activity
- Decreasing incoming funds
- Lower transaction activity
- Deteriorating financial trends over time

The strongest predictive signals were not absolute transaction values but behavioural changes across the six-month observation period.

---

## Results

| Model | ROC-AUC |
|---------|---------|
| Logistic Regression | 0.668 |
| Random Forest | 0.806 |

Feature engineering significantly improved predictive performance by exposing behavioural patterns associated with future liquidity stress.

---

## Repository Structure

```text
mobile-money-financial-stress-prediction/
│
├── financial_stress_prediction.ipynb
├── financial_stress_prediction.html
├── Train (1).csv
├── Test.csv
├── data_dictionary.csv
├── project description.txt
└── README.md
```

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Git & GitHub

---

## Author

Samuel Ajeh

Capstone Project – Data Science & Machine Learning
