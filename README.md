## 📌 Problem Statement

The goal of this project was to predict household financial outcomes as **Improved**, **Stayed the Same**, or **Worsened** using demographic, financial inclusion, financial literacy, and household well-being indicators.

The project seeks to identify the key factors associated with financial resilience and financial well-being among Kenyan households.

---

## 📂 Dataset

| Attribute           | Details                                              |
| ------------------- | ---------------------------------------------------- |
| **Source**          | DataSprint 2026 Competition Dataset (FinAccess 2024) |
| **Coverage**        | 47 Counties in Kenya                                 |
| **Target Variable** | `financial_status`                                   |
| **Classes**         | Improved, Stayed the Same, Worsened                  |

### Key Variables

* `monthly_income` – Monthly household income
* `education_level` – Highest education level attained
* `county` – County of residence
* `food_secure_12m` – Food security indicator
* `Savings_formal` – Formal savings participation
* `fl_score` – Financial literacy score
* `barriers_bank` – Main banking access barrier
* `formal_service_use` – Use of formal financial services

---

## 🔬 Methodology

### 1. Data Cleaning

* Removed duplicate records
* Standardized education level categories
* Standardized marital status categories
* Renamed financial health variables for clarity
* Converted categorical survey responses into machine-readable numerical values
* Filled missing values in `barriers_bank` using the category **Unknown**

### 2. Exploratory Data Analysis

Key findings from EDA:

1. Financial outcomes generally worsened with age, with respondents aged 55+ reporting the highest rates of financial deterioration.
2. Affordability was the most common banking barrier, accounting for more than 10,000 responses.
3. Education level showed a clear relationship with financial outcomes and income levels.
4. Financial literacy increased consistently with education attainment.
5. Significant county-level differences were observed across financial outcomes.

### 3. Feature Engineering

Several domain-specific features were engineered:

#### Financial Resilience Score

Measures a household's ability to withstand financial shocks.

```python
resilience_score =
food_secure_12m +
emergency_fund_access +
no_debt_stress_3m +
accessto_13k_1month
```

#### Income Per Person

```python
income_per_person =
monthly_income / household_size
```

#### Financial Inclusion Score

```python
inclusion_score =
Savings_formal +
Loan_formal +
formal_service_use +
mobile_money_access
```

#### Additional Engineered Features

* Product Usage Score (`prodsum1`)
* Total Loans
* Digital Finance Score
* Shock Vulnerability Score
* Household Financial Pressure
* Formal Product Count
* Informal Product Count

### 4. Modelling

Models trained and evaluated:

| Model               | Purpose                 |
| ------------------- | ----------------------- |
| Logistic Regression | Linear baseline         |
| Random Forest       | Ensemble baseline       |
| XGBoost             | Gradient boosting model |
| Tuned XGBoost       | Final optimized model   |

### 5. Evaluation

Primary evaluation metric:

* **Weighted F1 Score**

Additional metrics:

* Accuracy
* Precision
* Recall
* Confusion Matrix
* SHAP Feature Importance Analysis

---

## 💡 Key Findings

1. The engineered **Financial Resilience Score** emerged as the most influential predictor of financial outcomes.

2. Households with similar income levels often experienced different financial outcomes, suggesting that resilience and financial behaviour are as important as income itself.

3. Affordability was the dominant banking barrier, affecting more respondents than all other identified barriers combined.

4. Financial outcomes generally worsened with age, with older respondents significantly more likely to report financial decline.

5. Higher levels of education were associated with stronger financial outcomes and higher financial literacy.

---

## 🔑 Key Drivers

SHAP analysis identified the following major drivers:

1. **Financial Resilience Score** – Ability to withstand and recover from financial shocks.
2. **Monthly Income** – Higher income was associated with improved outcomes.
3. **Food Security** – Food-secure households were generally more financially stable.
4. **Financial Pressure** – Debt and household pressure negatively affected outcomes.
5. **Financial Inclusion Indicators** – Savings, financial literacy, and access to financial products contributed positively to financial well-being.

### Notable Insight

The Financial Resilience Score, engineered during feature engineering rather than collected directly from the survey, became the strongest predictor in the final model, highlighting the importance of preparedness and stability in determining financial outcomes.
