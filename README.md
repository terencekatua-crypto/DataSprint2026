# 🏁 DataSprint 2026

> A competitive data science submission for DataSprint 2026.

---

## 👥 Team Members

| Name | Reg. No. |
|------|----------|
| Jeff Muroki | 221057 |
| Emmanuel Kanyiri | 198895 |
| Terence Katua | 220746 |

---

## 📌 Problem Statement

> _Briefly describe the challenge you were tasked with solving._

---

## 📂 Dataset

| Attribute | Details |
|-----------|---------|
| **Source** | _e.g. Kaggle / provided dataset / web scrape_ |
| **Records** | _e.g. 50,000 rows_ |
| **Features** | _e.g. 18 columns_ |
| **Target Variable** | _e.g. churn, price, fraud_label_ |

**Key Variables:**
- `variable_1` — description
- `variable_2` — description
- `variable_3` — description

---

## 🔬 Methodology

### 1. Data Cleaning
- Removed duplicate records
- Handled missing values via median imputation / forward fill / dropped columns _(specify)_
- Corrected data type mismatches
- Removed outliers using IQR / Z-score _(specify)_

### 2. Exploratory Data Analysis

Key findings from EDA:
1. _Finding 1 — e.g. Target class imbalance of 80/20_
2. _Finding 2 — e.g. Strong correlation between X and Y_
3. _Finding 3 — e.g. Seasonal trend observed in Z_

### 3. Feature Engineering
- _Feature 1_ — description and rationale
- _Feature 2_ — description and rationale
- _Feature 3_ — description and rationale

### 4. Modelling

Models trained and compared:

| Model | Notes |
|-------|-------|
| Random Forest | Baseline ensemble model |
| XGBoost | Gradient boosted trees, tuned with GridSearch |
| Logistic Regression | Linear baseline for comparison |

### 5. Evaluation

| Metric | Best Model Score |
|--------|-----------------|
| Accuracy | _e.g. 0.87_ |
| F1 Score | _e.g. 0.84_ |
| ROC AUC | _e.g. 0.91_ |

---

## 💡 Key Findings

- **Finding 1** — _e.g. XGBoost outperformed all models on F1 and AUC_
- **Finding 2** — _e.g. Feature X was the strongest predictor of the target_
- **Finding 3** — _e.g. Data from Q3 showed anomalous patterns requiring special handling_

---

## 🔑 Key Drivers

The most important variables influencing the target variable were:

1. **`feature_name`** — explanation of why this matters
2. **`feature_name`** — explanation of why this matters
3. **`feature_name`** — explanation of why this matters

> _Include a feature importance chart or SHAP plot in the `/visualizations` folder for reference._

---

## ✅ Recommendations

1. _Recommendation 1 — e.g. Deploy the XGBoost model with a decision threshold of 0.45 to optimise recall_
2. _Recommendation 2 — e.g. Collect more data on underrepresented segments to improve model fairness_
3. _Recommendation 3 — e.g. Re-train quarterly as new data becomes available_

---

## 📁 Repository Structure

```
DataSprint-2026/
│
├── notebook/
│   └── analysis.ipynb          # Main analysis and modelling notebook
│
├── visualizations/
│   ├── eda_plots.png           # EDA charts
│   └── feature_importance.png  # Model feature importance
│
├── slides/
│   └── presentation.pdf        # Final presentation slides
│
└── README.md
```

---

## 🛠️ Tech Stack

- **Language:** Python 3.x
- **Libraries:** pandas, numpy, scikit-learn, xgboost, matplotlib, seaborn
- **Environment:** Jupyter Notebook

---

*DataSprint 2026 — Strathmore University*# DataSprint2026
