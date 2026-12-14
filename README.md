# Customer Classification

## Project Overview

Customer Classification is a Machine Learning project that predicts whether a customer will leave a telecom service or continue using it.

This project uses the Telco Customer Churn dataset and Logistic Regression algorithm to classify customer churn.

## Dataset

**Source:** [Telco Customer Churn Dataset - Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

## Objectives

1. Load the customer dataset.
2. Select customer tenure, monthly charges, and other suitable features.
3. Select Churn as the target variable.
4. Preprocess categorical data.
5. Train a Logistic Regression model.
6. Predict customer churn and calculate accuracy.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Machine Learning
- Logistic Regression

## Project Workflow

1. Dataset Loading
2. Feature Selection
3. Target Variable Selection
4. Data Preprocessing
5. Training and Testing Data Split
6. Logistic Regression Model Training
7. Customer Churn Prediction
8. Accuracy Calculation

## Project Structure

```text
Customer-Classification/
│
├── customer_classification.py
├── README.md
└── WA_Fn-UseC_-Telco-Customer-Churn.csv
```

## How to Run

### 1. Install Required Libraries

```bash
pip install pandas numpy scikit-learn
```

### 2. Run the Python File

```bash
python customer_classification.py
```

## Output

The project displays:
- Customer dataset records
- Selected customer features
- Predicted churn values
- Model accuracy

## Algorithm

**Logistic Regression** is used as the classification algorithm to predict customer churn.

## Author

Humairul Jashira M
