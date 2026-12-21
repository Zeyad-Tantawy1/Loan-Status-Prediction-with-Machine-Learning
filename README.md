# 🏦 Loan Approval Prediction

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

Predicts whether a loan application is approved from applicant details (income, credit history, education, property area…), handling class imbalance with SMOTE.

## 📊 Results

| Model | Test accuracy (89 applications) |
|---|---|
| **Logistic Regression** | **83%** |
| Decision Tree | 80% |

## ⚙️ How it works

1. Cleaning: missing values filled, categorical columns encoded, outliers removed (445 applications kept).
2. 80/20 split, then **SMOTE** on the training set only (356 → 508 balanced samples).
3. Logistic regression and decision tree trained and compared with precision, recall, F1 and confusion matrices.

## 📁 Data

Save the loan prediction dataset as `data/loan_data_set.csv`
(columns such as `Gender, Married, Education, ApplicantIncome, LoanAmount, Credit_History, Loan_Status`).

## 🚀 Run it

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn imbalanced-learn jupyter
jupyter notebook "Task-4.ipynb"
```

---

Built by **Zeyad Tantawy** as part of the Elevvo Machine Learning internship (Task 4) · [LinkedIn](https://www.linkedin.com/in/zeyad-tantawy-6a5859314/) · [GitHub](https://github.com/Zeyad-Tantawy1)
