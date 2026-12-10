# Airline Customer Satisfaction — Classification Pipeline

Building and evaluating a basic machine learning pipeline to predict whether an airline customer is satisfied or dissatisfied with their flight experience.

**Author:** Su Myat Zaw


## Problem

Airlines want to know which parts of the journey — comfort, service, booking experience, delays, and more — drive a customer to be satisfied or dissatisfied, so they can prioritise investment and staff attention where it matters most.

- **Prediction task:** Predict `satisfaction`
- **Task type:** Binary classification — `satisfied` vs. `dissatisfied`
- **Input features:** 21 features covering demographics, trip attributes, delay times, and 14 service-rating features (0–5 Likert-style scores)

## Dataset

- **Dataset:** Airline Customer Satisfaction Dataset
- **Source:** Kaggle (uploaded by Ramin Huseyn; derived from the airline passenger satisfaction survey dataset)

## Pipeline

1. Exploratory data analysis and feature understanding — missing values, duplicates, target distribution, numeric and categorical distributions, correlation heatmap, age vs. satisfaction
2. Data cleaning and feature engineering
3. Data engineering comparison — imputation, encoding, and scaling strategies compared with cross-validated Logistic Regression. The chosen strategy (impute + encode + scale, no feature selection) gave the best accuracy and was carried forward for all models.
4. Train / validation / test split — training set used to fit models and to run GridSearchCV with internal cross-validation
5. Model training — K-Nearest Neighbors, Logistic Regression, Decision Tree Classifier, Random Forest Classifier, and Naive Bayes (GaussianNB)
6. Hyperparameter tuning — GridSearchCV (RandomizedSearchCV for Random Forest) with 3-fold stratified cross-validation, optimising accuracy
7. Evaluation — accuracy, precision, recall, F1, and ROC-AUC on held-out validation and test sets

## Results

**Best model on the test set (by F1-score): Random Forest**

| Class | Precision | Recall | F1-score | Support |
| --- | --- | --- | --- | --- |
| Dissatisfied | 0.94 | 0.96 | 0.95 | 11,759 |
| Satisfied | 0.97 | 0.95 | 0.96 | 14,217 |
| **Accuracy** | | | **0.95** | **25,976** |

## What drives satisfaction

The strongest satisfaction drivers were:

- Inflight entertainment
- Seat comfort
- Ease of online booking
- Online support
- Food and drink

Recommended priorities: upgrade in-flight entertainment, invest in seat comfort (particularly Economy and Economy Plus, where the satisfaction gap vs. Business class is largest), and simplify the online booking flow and strengthen online customer support.

## How to view

👉 [View the notebook in your browser](https://htmlpreview.github.io/?https://github.com/Sumyatzaw/airline-customer-satisfaction-ml/blob/main/airline-customer-satisfaction.html) — this renders the full notebook with code, tables, and charts.

Note: if you click the file in the repo file list above, GitHub shows the HTML code, not the rendered page. Use the link above, or download the file and open it locally.

## Files

| File | Description |
| --- | --- |
| [airline-customer-satisfaction.html](https://github.com/Sumyatzaw/airline-customer-satisfaction-ml/blob/main/airline-customer-satisfaction.html) | Full Jupyter notebook, exported as HTML |
| [README.md](https://github.com/Sumyatzaw/airline-customer-satisfaction-ml/blob/main/README.md) | This overview |
