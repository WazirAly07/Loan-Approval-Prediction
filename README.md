# 🏦 Loan Approval Prediction — My First AI Project

An end-to-end **Machine Learning** project that predicts whether a loan application will be **Approved ✅** or **Not Approved ❌**, complete with an interactive **ipywidgets** form for real-time predictions.

> 🚀 **This is my first AI / Machine Learning project**, built while learning Data Science & Machine Learning with Python (Day 27 — Prime Classes).

![Loan Approval Prediction Screenshot](screenshot.png)

---

## ✨ Features

- 🧹 **Data Cleaning** — missing values handled with `SimpleImputer` (mean for numerical, most-frequent for categorical)
- 📊 **Exploratory Data Analysis (EDA)** — pie chart, bar plots, histograms, box plots and correlation heatmap
- 🔤 **Encoding** — `LabelEncoder` for Education Level & Target, `OneHotEncoder` for categorical features
- 🛠️ **Feature Engineering** — `DTI_Ratio__sq`, `Credit_Score__sq`, `Applicant_Income_lpg`
- ⚖️ **Feature Scaling** — `StandardScaler`
- 🤖 **Model Comparison** — Logistic Regression, K-Nearest Neighbors (KNN), Gaussian Naive Bayes
- 🎛️ **Interactive Prediction Form** — 18 input boxes + Predict button using `ipywidgets`

---

## 📂 Dataset

`loan_approval_data.csv` — **1,000 loan applications** with **20 columns**, including:

| Type | Columns |
|------|---------|
| Numerical | `Applicant_Income`, `Coapplicant_Income`, `Age`, `Dependents`, `Credit_Score`, `Existing_Loans`, `DTI_Ratio`, `Savings`, `Collateral_Value`, `Loan_Amount`, `Loan_Term` |
| Categorical | `Employment_Status`, `Marital_Status`, `Loan_Purpose`, `Property_Area`, `Education_Level`, `Gender`, `Employer_Category` |
| Target | `Loan_Approved` (`Yes` / `No`) |

---

## 📈 Model Results

| Model | Accuracy |
|-------|----------|
| Logistic Regression (with feature engineering) | **88%** |
| Gaussian Naive Bayes | 85.5% |
| K-Nearest Neighbors (KNN) | 76.5% |

**Logistic Regression** performed best after feature engineering.

---

## 🚀 How to Run

```bash
# 1. Install dependencies
pip install pandas numpy scikit-learn matplotlib seaborn ipywidgets jupyterlab

# 2. Open the notebook
jupyter lab Loan_Approval_Prediction.ipynb
```

Run all cells from top to bottom. The last cell shows the **interactive Loan Approval Prediction form** — change the values and click **Predict Loan Approval** to see the result and approval probability.

---

## 🧰 Tech Stack

- **Language:** Python
- **Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, ipywidgets
- **Environment:** JupyterLab

---

## 👤 Author

**Muhammad Ali (WazirAly07)**
- GitHub: [@WazirAly07](https://github.com/WazirAly07)
