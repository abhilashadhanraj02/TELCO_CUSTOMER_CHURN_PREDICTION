# Telco Customer Churn Prediction

## 📌 Project Overview

Customer churn is one of the biggest challenges faced by telecom companies. Acquiring a new customer costs significantly more than retaining an existing one. This project focuses on building a **machine learning model to predict customer churn** based on customer demographics, service usage, and billing information.

The goal is to identify customers who are likely to leave the service so that proactive retention strategies can be applied.

---

## 🎯 Problem Statement

Predict whether a telecom customer will **churn (Yes/No)** based on historical customer data.

**Target Variable:** `Churn`

---

## 📊 Dataset

* **Dataset Name:** WA_Fn-UseC_-Telco-Customer-Churn_R2.csv
* **Source:** IBM Sample Dataset (Telco Customer Churn)
* **Records:** ~7,000 customers
* **Features Include:**

  * Customer demographics (gender, senior citizen)
  * Account information (tenure, contract type, payment method)
  * Services subscribed (internet, phone, streaming)
  * Billing details (monthly charges, total charges)

---

## 🧠 Project Workflow

The project is structured as a clear, step-by-step ML pipeline:

1. **Exploratory Data Analysis (EDA)**

   * Understanding feature distributions
   * Identifying missing values
   * Analyzing churn patterns

2. **Data Cleaning & Preprocessing**

   * Handling missing values
   * Encoding categorical variables
   * Feature scaling (where required)

3. **Model Building & Evaluation**

   * Logistic Regression (baseline model)
   * Random Forest Classifier (final model)
   * Model comparison using evaluation metrics

4. **Prediction on New Data**

   * Loading trained model (.pkl)
   * Predicting churn for new/unseen customers

---

## 🤖 Models Used

| Model                    | Purpose                               |
| ------------------------ | ------------------------------------- |
| Logistic Regression      | Baseline classification model         |
| Random Forest Classifier | Final model with improved performance |

---

## 📈 Model Performance

Evaluation metrics used:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

**Random Forest** was selected as the final model due to better overall performance and robustness.

---

## 🗂️ Project Structure

```
Telco_Customer_Churn_Prediction/
│
├── Data/
│   ├── WA_Fn-UseC_-Telco-Customer-Churn_R2.csv
│   ├── WA_Fn-UseC_-Telco-Customer-Churn_Cleaned.csv
│   ├── X_train.csv
│   ├── X_test.csv
│   ├── y_train.csv
│   └── y_test.csv
│
├── Notebooks/
│   ├── 01_EDA_and_Cleaning.ipynb
│   ├── 02_Preprocessing_Encoding.ipynb
│   ├── 03_Model_Building_Evaluation.ipynb
│   └── 04_Predict_Churn.ipynb
│
└── Output/
    ├── models/
    │   └── random_forest_model.pkl
    └── predictions/
        └── churn_predictions.csv
```

---

## ▶️ How to Run the Project

1. Clone the repository or download the project folder
2. Open **Visual Studio Code**
3. Navigate to the `Notebooks/` folder
4. Run notebooks in the following order:

   * `01_EDA_and_Cleaning.ipynb`
   * `02_Preprocessing_Encoding.ipynb`
   * `03_Model_Building_Evaluation.ipynb`
   * `04_Predict_Churn.ipynb`

Ensure required libraries are installed:

* pandas
* numpy
* matplotlib
* seaborn
* scikit-learn

---

## 💡 Key Insights

* Customers on **month-to-month contracts** are more likely to churn
* **Higher monthly charges** increase churn probability
* **Longer tenure** customers are less likely to churn

---

## 🚀 Future Improvements

* Hyperparameter tuning (GridSearchCV)
* Feature importance visualization
* Model deployment using Flask or FastAPI
* Real-time churn prediction dashboard

---

## 🧑‍💻 Author

**Abhilasha Dhanraj**
Machine Learning Enthusiast | Aspiring Data Scientist

---

## ⭐ Acknowledgements

* IBM Sample Datasets
* Scikit-learn documentation

---
## 🧠 Skills Demonstrated
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Supervised Machine Learning
- Model Evaluation & Selection
- Python (pandas, scikit-learn, matplotlib)
- End-to-end ML workflow


*This project is built for learning and demonstrating end-to-end machine learning workflow.*
