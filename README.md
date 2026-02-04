# Fraud Detection Analysis in Financial Transactions

## Beginner-Level Data Analytics Project

---

## 📌 Project Overview

This project focuses on analyzing financial transaction data to identify fraudulent activities.  
The objective is to perform data cleaning, exploratory data analysis, build a fraud detection model, and present insights through a business-focused Power BI dashboard.

This project is designed as a **beginner-friendly, end-to-end data analytics project**, suitable for entry-level Data Analyst roles.

---

## 🎯 Business Objective

Financial institutions face significant losses due to fraudulent transactions.  
The goal of this project is to:

- Analyze transaction patterns associated with fraud  
- Build a predictive model to flag high-risk transactions  
- Provide actionable fraud prevention recommendations  
- Visualize fraud trends for business monitoring  

---

## 📊 Dataset Description

- Domain: Financial Transactions
- Records: ~6.3 million transactions
- Features: 10 columns
- Target Variable: `isFraud`  
  - `1` → Fraudulent transaction  
  - `0` → Non-fraudulent transaction  

### ⚠️ Dataset Availability
Due to large file size limitations on GitHub, the raw and cleaned CSV files are **not included** in this repository.  
The dataset was used locally for analysis and modeling.

---

## 🛠️ Tools & Technologies Used

- Python  
- Jupyter Notebook  
- Pandas & NumPy  
- Matplotlib & Seaborn  
- Scikit-learn  
- Power BI  

---

## 🧪 Project Workflow

1. Business Understanding  
2. Data Cleaning & Preparation  
3. Exploratory Data Analysis (EDA)  
4. Feature Encoding & Selection  
5. Fraud Detection Model (Logistic Regression)  
6. Model Evaluation (Recall, Precision, ROC-AUC)  
7. Key Fraud Driver Analysis  
8. Fraud Prevention Recommendations  
9. Power BI Dashboard for Business Insights  

---

## 🤖 Fraud Detection Model

- Model Used: **Logistic Regression**
- Reason for Selection:
  - Easy to interpret
  - Suitable for binary classification
  - Commonly used in financial risk analysis
- Class imbalance handled using `class_weight = balanced`

### Evaluation Metrics:
- Confusion Matrix  
- Precision & Recall  
- F1-Score  
- ROC-AUC Curve  

Recall and ROC-AUC were prioritized due to the highly imbalanced nature of fraud data.

---

## 🔑 Key Fraud Indicators Identified

- High-risk transaction types (TRANSFER, CASH_OUT)
- Large transaction amounts
- Sudden drop in account balances
- Abnormal destination account behavior

These indicators align with real-world fraud patterns.

---

## 🛡️ Fraud Prevention Recommendations

- Real-time monitoring of high-risk transactions  
- Additional verification for large transaction amounts  
- Multi-factor authentication for sensitive transaction types  
- Flagging suspicious transactions for manual review  
- Continuous monitoring of account behavior  

---

## 📊 Power BI Dashboard

A Power BI dashboard was created to visualize:

- Total transactions vs fraudulent transactions  
- Fraud rate percentage  
- Fraud distribution by transaction type  
- High-risk transaction patterns  

⚠️ Due to GitHub file size restrictions, the `.pbix` file is not uploaded.  
Dashboard screenshots can be shared upon request.

---

## 📁 Repository Structure

Fraud-Detection-Analysis
│
├── notebooks
│ └── Fraud_Detection_Analysis.ipynb
│
├── data
│ └── data_placeholder.txt
│
├── power_bi
│ └── dashboard_preview.png
│
├── images
├── .gitignore
└── README.md


# 👩‍💻 Author

**Smita Tanwar**  
Aspiring Data Analyst  
Skills: Python | Data Analysis | Machine Learning | Power BI  

---

