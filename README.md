# Mortgage Risk Prediction Model

## 📘 Overview
This project focuses on predicting the likelihood of **loan default** using borrower and financial information.  
It demonstrates a complete **machine learning workflow** — from data cleaning and feature engineering to model training, evaluation, and interpretation.

The dataset includes two files:
- `application_train.csv` — borrower data with the target variable (loan repayment status)
- `application_test.csv` — borrower data for generating predictions

---

## 🎯 Objectives
- Understand key factors driving mortgage default risk  
- Build and evaluate predictive models for accurate risk classification  
- Interpret model insights to support data-driven lending decisions  

---

## ⚙️ Workflow

### 1. Data Preprocessing
- Handled missing values, outliers, and inconsistent data  
- Encoded categorical variables using one-hot encoding  
- Scaled and normalized numerical features  

### 2. Exploratory Data Analysis (EDA)
- Explored data distributions, correlations, and feature relationships  
- Analyzed how income, employment, and loan characteristics affect default risk  
- Identified features with high predictive power  

### 3. Feature Engineering
- Created ratio-based features (income-to-credit, employment duration, etc.)  
- Simplified date variables like `DAYS_BIRTH` and `DAYS_EMPLOYED`  
- Selected key features using correlation and model-based importance  

### 4. Model Development
Implemented and compared multiple models:
- Logistic Regression  
- Random Forest Classifier  
- Gradient Boosting (XGBoost / LightGBM)  

### 5. Model Evaluation
Used standard metrics to compare model performance:
- Accuracy  
- Precision & Recall  
- AUC-ROC Curve  
- Confusion Matrix  

### 6. Insights
- Visualized feature importance to explain key drivers of mortgage risk  
- Highlighted interpretability vs. performance trade-offs  

---

## 🧠 Tech Stack
**Language:** Python  
**Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, XGBoost / LightGBM  


---

## 📊 Results
- Built a high-performing model to identify high-risk applicants  
- Improved interpretability and transparency in credit risk assessment  

---

