# Telecom Customer Churn Analysis and Prediction Using Machine Learning

## Project Overview

Customer churn is one of the major challenges faced by telecommunications companies. It refers to customers discontinuing their subscriptions and switching to another service provider.

This project focuses on analyzing telecom customer data to identify the factors influencing customer churn and predict customers who are likely to leave the company.

Using Exploratory Data Analysis (EDA), data visualization, and machine learning algorithms, the project identifies customer behavior patterns, evaluates churn trends, and segments customers based on their predicted churn risk.

The objective is to help telecom companies improve customer retention, reduce customer loss, and make data-driven business decisions.

## Objectives

- Analyze customer data to understand churn behavior.
- Identify the major factors associated with customer churn.
- Explore trends based on contract type, customer tenure, internet service, payment methods, and monthly charges.
- Calculate important business KPIs such as churn rate and retention rate.
- Build machine learning models to predict customer churn.
- Compare model performance using classification evaluation metrics.
- Identify high-risk customers for targeted retention strategies.

## Dataset

**Dataset:** IBM Telco Customer Churn Dataset

**Source:** [IBM Telco Customer Churn Dataset](https://github.com/IBM/telco-customer-churn-on-icp4d/blob/master/data/Telco-Customer-Churn.csv)

Dataset URL used in the notebook:

`https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv`

### Dataset Information

| Attribute | Description |
|---|---|
| Total Records | 7,043 |
| Total Features | 21 |
| Target Variable | Churn |
| Numerical Features | Tenure, MonthlyCharges, TotalCharges |
| Categorical Features | Contract, InternetService, PaymentMethod, etc. |

### Important Features

- `customerID` – Unique customer identification.
- `gender` – Customer gender.
- `SeniorCitizen` – Indicates whether the customer is a senior citizen.
- `Partner` – Indicates whether the customer has a partner.
- `Dependents` – Indicates whether the customer has dependents.
- `tenure` – Number of months the customer has stayed with the company.
- `Contract` – Type of customer contract.
- `InternetService` – Internet service subscribed by the customer.
- `PaymentMethod` – Customer payment method.
- `MonthlyCharges` – Monthly subscription charges.
- `TotalCharges` – Total charges accumulated.
- `Churn` – Indicates whether the customer discontinued the service.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Google Colab | Development environment |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning and model evaluation |

## Project Workflow

### 1. Data Collection
- Downloaded the IBM Telco Customer Churn dataset directly from GitHub.
- Loaded the dataset using Pandas.

### 2. Data Cleaning and Preprocessing
- Examined dataset structure and statistical information.
- Checked missing values and duplicate records.
- Removed duplicate records and customer IDs.
- Converted `TotalCharges` into numerical format.
- Handled missing values in the `TotalCharges` column.

### 3. Exploratory Data Analysis (EDA)

Performed exploratory analysis to understand customer behavior and churn patterns.

Visualizations include:

- Overall customer churn distribution.
- Customer churn by contract type.
- Customer tenure versus churn.
- Monthly charges versus churn.
- Customer churn by internet service.
- Customer churn by payment method.
- Churn rate across different tenure groups.

### 4. Business KPI Analysis

Calculated important business performance indicators:

- Total customers.
- Churned customers.
- Retained customers.
- Churn rate.
- Retention rate.
- Average monthly charges.
- Average customer tenure.
- Monthly revenue at risk.

### 5. Machine Learning Model Development

Two classification algorithms were implemented:

**Logistic Regression**
- Used for binary customer churn classification.
- Predicts the probability of customers leaving the company.

**Random Forest Classifier**
- Uses multiple decision trees for classification.
- Captures complex relationships between customer features and churn.

### 6. Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Confusion Matrix

The model with the highest ROC-AUC score is selected as the final model.

### 7. Customer Risk Segmentation

Customers are classified into three risk categories using predicted churn probabilities:

| Risk Category | Probability Range |
|---|---|
| Low Risk | 0%–30% |
| Medium Risk | 30%–60% |
| High Risk | 60%–100% |

This helps identify customers who may require additional attention from the company's retention team.

## Key Business Insights and Findings

The analysis revealed the following important patterns:

### Overall Customer Churn

| Metric | Result |
|---|---:|
| Total Customers | 7,043 |
| Churned Customers | 1,869 |
| Retained Customers | 5,174 |
| Churn Rate | 26.54% |
| Retention Rate | 73.46% |

### Contract-Wise Churn Analysis

| Contract Type | Churn Rate |
|---|---:|
| Month-to-Month | 42.71% |
| One Year | 11.27% |
| Two Year | 2.83% |

**Insight:** Month-to-month contracts have the highest churn rate, whereas two-year contracts have the lowest churn rate.

### Tenure-Wise Churn Analysis

| Customer Tenure | Churn Rate |
|---|---:|
| 0–12 Months | 47.44% |
| 13–24 Months | 28.71% |
| 25–48 Months | 20.39% |
| 49–72 Months | 9.51% |

**Insight:** New customers are more likely to leave the company. Churn decreases as customer tenure increases.

### Other Analysis

