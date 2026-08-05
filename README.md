# Customer Churn Prediction using Machine Learning

## Overview

Customer churn prediction is a binary classification problem that identifies customers who are likely to discontinue using a company's services. This project analyzes customer behavior using machine learning and deep learning techniques to predict churn and provide actionable insights for improving customer retention.

The project includes data preprocessing, exploratory data analysis, feature engineering, class imbalance handling using SMOTE, and the implementation of multiple classification models to compare their performance.

---

## Dataset

The project uses the **Credit Card Customer Churn Dataset**, which contains information about bank customers and whether they exited the bank.

### Dataset Summary

- 10,000 customer records
- 14 features
- Target Variable: **Exited**
  - 0 → Customer Retained
  - 1 → Customer Churned
- Binary Classification Problem

---

## Features

The dataset contains customer attributes including:

- Credit Score
- Geography
- Gender
- Age
- Tenure
- Balance
- Number of Products
- Has Credit Card
- Is Active Member
- Estimated Salary
- Exited (Target Variable)

---

## Project Workflow

1. Data Loading
2. Exploratory Data Analysis (EDA)
3. Data Cleaning
4. Feature Engineering
5. Label Encoding
6. Feature Scaling
7. Handling Class Imbalance using SMOTE
8. Train-Test Split
9. Model Training
10. Model Evaluation
11. Performance Comparison

---

## Exploratory Data Analysis

The analysis revealed several important patterns:

- Older customers have a higher tendency to churn.
- Customers with fewer products are more likely to leave.
- Inactive members exhibit higher churn rates.
- Customer churn varies across different geographic regions.
- Higher account balances do not necessarily indicate customer loyalty.

---

## Data Preprocessing

The following preprocessing steps were applied:

- Removed unnecessary columns:
  - RowNumber
  - CustomerId
  - Surname
- Label Encoding for categorical features
- Feature Scaling using StandardScaler
- Class imbalance handling using SMOTE
- 80-20 Train-Test Split

---

## Machine Learning Models

The following models were implemented:

- Logistic Regression
- Random Forest Classifier
- XGBoost Classifier
- Artificial Neural Network (TensorFlow/Keras)

---

## Model Performance

| Model | Accuracy | Precision | Recall | F1 Score |
|--------|---------:|----------:|--------:|----------:|
| Logistic Regression | 70.8% | 38.4% | 72.0% | 50.1% |
| Random Forest | 84.2% | 61.9% | 58.2% | 60.0% |
| XGBoost | **84.6%** | **64.2%** | 54.5% | 59.0% |
| Artificial Neural Network | 79.7% | N/A | N/A | N/A |

### Best Performing Model

XGBoost achieved the highest overall accuracy and precision, making it the recommended model for production deployment.

---

## Key Business Insights

- Age is the strongest predictor of customer churn.
- Customers owning multiple products are less likely to churn.
- Customer engagement plays a significant role in retention.
- Geographic differences suggest region-specific retention strategies.
- High-value customers should receive targeted retention efforts.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- TensorFlow / Keras
- imbalanced-learn (SMOTE)
- Jupyter Notebook

---

## Repository Structure

```
Customer-Churn-Prediction/
│
├── customer_churn_prediction.ipynb
├── ccp_updated_notebook.ipynb
├── Churn_Modelling.csv
├── requirements.txt
├── README.md
└── LICENSE
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/customer-churn-prediction.git
cd customer-churn-prediction
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open and run:

```
customer_churn_prediction.ipynb
```

---

## Future Improvements

- Hyperparameter tuning using GridSearchCV or Optuna
- Explainable AI using SHAP or LIME
- Deploy the model using Flask or FastAPI
- Build an interactive dashboard with Streamlit
- Implement automated model retraining
- Add real-time prediction support

---

## Results

- Successfully predicted customer churn using multiple machine learning algorithms.
- Compared traditional machine learning and deep learning approaches.
- Identified the most influential features affecting churn.
- Recommended XGBoost as the most suitable model for deployment based on overall performance.



