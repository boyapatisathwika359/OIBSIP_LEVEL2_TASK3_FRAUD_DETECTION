# Fraud Detection Using Machine Learning

## Project Overview

Fraud detection is a critical challenge in the financial industry because fraudulent transactions can cause significant financial losses. This project focuses on building a machine learning pipeline to identify fraudulent credit card transactions using classification algorithms.

The project handles the major challenge of **highly imbalanced datasets**, where fraudulent transactions represent a very small portion compared to legitimate transactions. Multiple evaluation metrics are used to measure model performance because accuracy alone is not suitable for fraud detection problems.

---

## Problem Statement

Develop a machine learning model that can accurately identify fraudulent transactions while minimizing false alarms. The objective is to maximize fraud detection capability by focusing on important metrics such as Recall, Precision, F1-Score, and ROC-AUC.

---

## Objectives

- Analyze and understand transaction data.
- Perform Exploratory Data Analysis (EDA).
- Identify class imbalance issues.
- Apply techniques to handle imbalanced data.
- Build machine learning classification models.
- Compare model performance using appropriate evaluation metrics.
- Identify important features influencing fraud detection.

---

## Dataset Description

**Dataset:** Credit Card Fraud Detection Dataset

The dataset contains credit card transactions with anonymized features.

### Features:
- Transaction features (V1 - V28)
- Transaction Amount
- Time
- Class (Target Variable)

### Target Variable:
- `0` → Normal Transaction
- `1` → Fraudulent Transaction

The dataset is highly imbalanced, with fraudulent transactions representing a very small percentage of total transactions.

---

## Technologies Used

### Programming Language
- Python

### Libraries
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

### Environment
- Jupyter Notebook

---

## Project Workflow

### 1. Data Loading
- Imported dataset using Pandas.
- Checked dataset structure and information.

### 2. Data Exploration & Analysis
Performed:
- Dataset shape analysis
- Missing value checking
- Statistical analysis
- Fraud distribution visualization
- Correlation analysis

### 3. Handling Class Imbalance

Since fraud cases are much fewer than normal transactions, accuracy can give misleading results.

Applied:

- `class_weight='balanced'`

to give more importance to fraudulent transactions during model training.

---

## Machine Learning Models Implemented

### 1. Logistic Regression

A classification algorithm used as a baseline model.

Parameters:
- Balanced class weights
- Liblinear solver
- Maximum iterations: 500


### 2. Random Forest Classifier

An ensemble learning algorithm used to improve fraud detection performance.

Advantages:
- Handles complex patterns
- Provides feature importance
- Reduces overfitting

---

## Model Evaluation Metrics

Accuracy is not considered the primary metric because the dataset is imbalanced.

The models are evaluated using:

### Precision
Measures how many predicted fraud cases are actually fraudulent.

### Recall
Measures how many actual fraud cases are successfully detected.

### F1-Score
Provides a balance between Precision and Recall.

### ROC-AUC Score
Measures the model's ability to distinguish between fraudulent and normal transactions.

---

## Results Analysis

The models were compared based on:

- Precision
- Recall
- F1-Score
- ROC-AUC Score

For fraud detection systems, a model with higher Recall and F1-Score is preferred because detecting fraudulent transactions is more important than achieving high overall accuracy.

---

## Feature Importance

Feature importance analysis was performed to identify the variables that contribute most to fraud prediction.

This helps in understanding which transaction characteristics influence the model's decisions.

---

## Scalability

For handling millions of transactions in real-time environments, this model can be enhanced by:

- Deploying using Flask or FastAPI.
- Using Apache Kafka for transaction streaming.
- Processing large-scale data using Apache Spark.
- Deploying on cloud platforms such as AWS, Azure, or Google Cloud.
- Regular model retraining to adapt to new fraud patterns.
- Using distributed systems for high-volume predictions.

---

## Project Structure
