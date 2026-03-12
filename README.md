# 📞 Bank Marketing Term Deposit Prediction

## 📖 Project Overview

This project builds a machine learning pipeline to predict whether a customer will subscribe to a **term deposit** during a bank marketing campaign.

The objective is to analyze customer attributes, campaign information, and previous interaction history to identify customers most likely to subscribe, enabling **more efficient marketing strategies and reduced campaign costs**.

---

## 📊 Dataset Description

The dataset is based on the **Bank Marketing Dataset**, which contains customer and campaign information collected during direct marketing campaigns.

Key feature categories include:

### Customer Information
- Age
- Job
- Marital Status
- Education
- Balance
- Housing Loan
- Personal Loan

### Campaign Information
- Contact type
- Campaign duration
- Number of contacts
- Previous campaign outcome (`poutcome`)

### Target Variable
- `y` → Whether the customer subscribed to a term deposit

Each row represents a **customer interaction during a marketing campaign**.

---

## 🎯 Project Objective

- Predict customer subscription to term deposits
- Identify factors influencing subscription behavior
- Handle imbalanced classification problems
- Compare different machine learning models
- Optimize models using hyperparameter tuning
- Prepare deployment-ready models

---

## ⚙️ Project Workflow

### 1️⃣ Exploratory Data Analysis (EDA)

- Analyzed feature distributions
- Identified missing/unknown values
- Investigated relationships between customer attributes and subscription rates
- Generated correlation analysis for numerical variables

---

### 2️⃣ Data Cleaning & Preprocessing

- Replaced `"unknown"` values with `"missing"` where appropriate
- Preserved meaningful `"unknown"` values for `poutcome`
- Encoded categorical variables
- Prepared dataset for modeling
- Split dataset into **training and testing sets**

---

### 3️⃣ Logistic Regression Model

- Built a pipeline using **StandardScaler + Logistic Regression**
- Handled class imbalance using **class_weight = balanced**
- Evaluated model using:
  - Precision
  - Recall
  - F1 Score
  - Confusion Matrix
- Performed **threshold analysis using Precision–Recall curves**

---

### 4️⃣ Decision Tree Model

- Implemented **Decision Tree classifier**
- Controlled model complexity using:
  - `max_depth`
  - `min_samples_leaf`
- Evaluated performance on test data

---

### 5️⃣ Hyperparameter Tuning

Used **GridSearchCV** to optimize Decision Tree parameters:

- `max_depth`
- `min_samples_leaf`

Cross-validation ensured the model generalizes well and avoids overfitting.

---

### 6️⃣ Model Comparison

Compared the performance of:

- Logistic Regression
- Decision Tree (Untuned)
- Decision Tree (Tuned)

Evaluation metrics focused on **Precision, Recall, and F1-score** due to dataset imbalance.

---

### 7️⃣ Model Serialization

Saved trained models using **Joblib** for reuse and deployment:

- Logistic Regression Pipeline
- Tuned Decision Tree Pipeline

Models can be loaded and used for prediction without retraining.

---

## 📌 Final Model Selection

After evaluation and tuning:

**Tuned Decision Tree** provided the best balance between recall and precision for identifying potential subscribers.

---

## 💡 Key Insights

- Previous campaign outcome (`poutcome`) is one of the strongest predictors.
- Customers previously contacted with successful outcomes have a significantly higher probability of subscribing.
- Campaign duration strongly correlates with subscription likelihood.
- Class imbalance makes **F1-score and Recall more meaningful than accuracy**.

---

## 📈 Business Applications

This model can help banks:

- Target customers with higher subscription probability
- Reduce unnecessary marketing costs
- Improve campaign conversion rates
- Optimize customer outreach strategies

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Joblib

---
## 📌 Future Improvements

- Implement advanced ensemble models (**Random Forest / Gradient Boosting**)
- Feature importance analysis using **SHAP**
- Profit-based threshold optimization
- Model deployment with **API endpoints**
- Interactive dashboard for campaign insights

---

## 👨‍💻 Author

**Parth Jhanwar**  
Machine Learning & Data Analysis

## 🚀 How to Run the Project

1️⃣ Clone the repository

```bash
git clone https://github.com/ParthJhanwar449/bank-marketing-deposit-prediction.git



