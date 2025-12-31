# 🔄 Customer Churn Prediction System

## 📌 Project Overview

Customer churn prediction helps businesses identify customers who are likely to stop using a service. Retaining existing customers is significantly more cost-effective than acquiring new ones, making churn analysis critical in industries such as **telecom, banking, SaaS, and subscription-based platforms**.

This project implements an **end-to-end Machine Learning–based Customer Churn Prediction System** using real-world customer data. The goal is to predict churn and extract **actionable business insights** that can support retention strategies.

---

## 🎯 Objectives

* Predict whether a customer is likely to churn
* Compare multiple classification models
* Identify key factors driving customer churn
* Translate model results into business insights

---

## 📂 Dataset

* **Dataset Used:** Telco Customer Churn Dataset (Kaggle)
* **Target Variable:** `Churn` (Yes / No)
* **Problem Type:** Binary Classification

---

## 🧹 Data Preprocessing

* Removed irrelevant identifiers
* Converted target variable into binary format (Yes → 1, No → 0)
* Encoded categorical features
* Analyzed and addressed class imbalance

---

## 🧠 Feature Engineering

Key features considered in the model include:

* Customer tenure
* Contract type
* Payment method
* Monthly and total charges
* Service usage indicators

---

## 🤖 Models Implemented

The following classification models were trained and evaluated:

* **Logistic Regression** (baseline model)
* **Random Forest Classifier**
* **XGBoost Classifier**

To handle class imbalance, **SMOTE (Synthetic Minority Over-sampling Technique)** was applied on the training data.

---

## 📊 Model Evaluation

Models were evaluated using multiple performance metrics:

* Accuracy
* Precision
* Recall
* F1-score
* Support
* Confusion Matrix

Cross-validation was used to ensure model robustness.

---

## 🔍 Key Insights

* Customers on **month-to-month contracts** have a higher churn probability
* **Low-tenure customers** are more likely to churn
* **Payment method** and **monthly charges** significantly impact churn behavior
* Ensemble models (Random Forest, XGBoost) outperform baseline models

---

## 🛠️ Tech Stack

| Category           | Tools                    |
| ------------------ | ------------------------ |
| Programming        | Python                   |
| Data Analysis      | Pandas, NumPy            |
| Machine Learning   | Scikit-learn, XGBoost    |
| Imbalance Handling | SMOTE (imbalanced-learn) |
| Visualization      | Matplotlib               |

---

## 📁 Project Structure

```
├── Telco_churn_prediction.ipynb
├── README.md
├── requirements.txt
└── WA_Fn-UseC_-Telco-Customer-Churn.csv
```

---

## 📈 Business Impact

* Early identification of **high-risk customers**
* Supports **targeted retention strategies**
* Helps reduce customer acquisition costs
* Improves customer lifetime value

---

## 🚀 Future Improvements

* Hyperparameter tuning for model optimization
* Advanced feature engineering
* Deployment as a web application
* Integration with real-time customer data

---

## 👤 Author

Developed as part of a **Machine Learning Internship / Academic Project**

---

⭐ *If you found this project useful, feel free to explore the repository and share feedback!*
