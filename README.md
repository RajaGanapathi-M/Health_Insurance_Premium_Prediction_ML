# 🏥 Health Insurance Premium Prediction


## Project Overview

This project focuses on predicting medical insurance charges using machine learning techniques. By analyzing demographic and health-related features, the model estimates how much an individual might need to pay for health insurance.
---

## Dataset Description
The dataset contains **1,338 customer records** with the following features:

| Feature | Type | Description |
| :--- | :--- | :--- |
| `age` | Numerical | Age of the primary beneficiary |
| `sex` | Categorical | Insurance contractor gender (`female`, `male`) |
| `bmi` | Numerical | Body Mass Index (kg/m²) |
| `children` | Numerical | Number of dependents covered by insurance |
| `smoker` | Categorical | Smoking status (`yes`, `no`) |
| `region` | Categorical | Beneficiary's residential region in the US |
| `charges` | Numerical | **Target Variable:** Individual medical costs billed by health insurance |

---

## Tech Stack & Libraries
* **Language:** Python 
* **Data Manipulation:** `pandas`, `numpy`
* **Data Visualization:** `matplotlib`, `seaborn`
* **Machine Learning & Preprocessing:** `scikit-learn`
  * `LinearRegression`
  * `StandardScaler`
  * `OneHotEncoder`
  * `train_test_split`
  * Metrics: R² Score, Mean Squared Error (MSE)

---

## Workflow & Key Steps
1. **Data Ingestion & Inspection:** 
   * Checking data types, distributions, and verifying no missing values are present.
2. **Exploratory Data Analysis (EDA):**
   * **Univariate Analysis:** Analyzing individual distributions for `age`, `bmi`, and target variable `charges`.
   * **Bivariate Analysis:** Investigating key relationships (e.g., impact of `smoker` status and `bmi` on insurance charges).
3. **Data Preprocessing & Feature Engineering:**
   * One-Hot Encoding categorical variables (`sex`, `smoker`, `region`).
   * Feature scaling numerical inputs using `StandardScaler`.
4. **Model Building & Evaluation:**
   * Splitting data into training and testing sets (80/20).
   * Training a `LinearRegression` model.
   * Evaluating performance using R² score and MSE.
  
  ## Conclusion
  *   This project demonstrates how machine learning can be used to predict healthcare costs and identify the key factors influencing insurance premiums—        especially smoking and BMI.
