# Customer Churn Prediction System

An end-to-end machine learning project that predicts customer churn probability and presents insights through an interactive Streamlit application and a Power BI dashboard.

---

## 📌 Project Overview

Customer churn is a critical business problem where customers discontinue using a service.  
This project builds a **predictive analytics system** that:

- Identifies customers likely to churn
- Quantifies churn probability
- Highlights high-risk customers
- Provides actionable insights through dashboards and an interactive app

---

## 🚀 Features

- End-to-end ML pipeline (data preprocessing → modeling → evaluation)
- Multiple models trained and compared:
  - Logistic Regression
  - Random Forest
  - XGBoost
- Final model selected based on performance metrics
- Feature importance analysis
- Interactive Streamlit web application
- Business-focused Power BI dashboard

---

## 🧠 Machine Learning Workflow

1. Data Cleaning & Preprocessing  
2. Encoding categorical variables  
3. Feature scaling using StandardScaler  
4. Model training & evaluation  
5. Model selection (Logistic Regression)  
6. Churn probability prediction  
7. Visualization & deployment  

---

## 📊 Model Performance (Final Model)

- **Model:** Logistic Regression  
- **ROC-AUC:** ~0.83  
- **Balanced precision and recall**
- Interpretable coefficients for business insights

---

## 🧾 Dataset

- **Telco Customer Churn Dataset**
- Features include:
  - Tenure
  - Monthly & Total Charges
  - Contract Type
  - Internet Service
  - Add-on services

---

## 🖥️ Streamlit Application

The Streamlit app allows users to:

- Enter customer details
- Predict churn probability in real-time
- Classify customers as Low / Medium / High risk

### Run Locally
```bash
pip install -r requirements.txt
streamlit run app/app.py
