![Plots Screenshot](images/Screenshot%202025-11-24%20165047.png)
# 📘 Holistic Data Preparer -- README

A complete end-to-end data preparation workflow for customer
credit-risk analysis, covering acquisition, cleaning, preprocessing,
transformation, and feature engineering.

This project processes datasets from multiple sources and prepares them
for high-performance machine-learning modeling.

## 🧩 Part A --- Conceptual Foundations

-   What is Data Analysis?\
    Systematic exploration of data to extract patterns, insights, and
    decisions.

-   Planning a Data Science Project\
    Goal-setting → data gathering → cleaning → EDA → modeling →
    evaluation → deployment.

-   Framing a Machine Learning Problem\
    Define target variable, objective (classification/regression),
    metrics, constraints.

-   Tensors (NumPy examples)\
    Explained multidimensional arrays, reshaping, indexing,
    broadcasting.

## 📥 Part B --- Data Acquisition

✔ CSV import (transactions dataset)\
✔ JSON parsing (customer metadata)\
✔ SQL extraction (loan repayment history)\
✔ API fetch (economic/market indicators)

## 🧹 Part C --- Data Understanding & Cleaning

✔ Pandas exploration (`info()`, `describe()`)\
✔ Automated profiling (ydata_profiling)

Missing value handling techniques: - Mean/Median\
- Most Frequent\
- Missing Indicator\
- Random Sample Imputation\
- KNN Imputer\
- MICE\
- Complete Case Removal

## 📊 Part D --- Outlier Handling

-   Z-Score\
-   IQR\
-   Percentile Method\
-   Winsorization

## 🛠 Part E --- Feature Engineering

-   Mixed variable handling\
-   Date features (Year, Month, Day, Weekday)\
-   Encodings:
    -   Ordinal\
    -   Label\
    -   One-Hot\
-   Numerical encodings:
    -   Binning\
    -   Binarization\
    -   Quantile Binning\
    -   K-Means Binning

## 📏 Part F --- Feature Scaling

-   StandardScaler\
-   Min-Max\
-   MaxAbs\
-   Normalization\
-   RobustScaler

## 🔧 Part G --- Feature Construction & Transformation

-   Log, sqrt, reciprocal transforms\
-   Box-Cox & Yeo-Johnson (PowerTransformer)\
-   ColumnTransformer\
-   New features:
    -   Debt-to-Income Ratio\
    -   Avg. Monthly Transactions\
    -   Spending-to-Income Ratio

## ✔ Final Output

A fully engineered, cleaned, enriched dataset ready for machine-learning
modeling and credit-risk analysis.

# 🧰 Tools Used

🐍 Python\
🧮 NumPy & Pandas\
⚙️ Scikit-learn, SciPy\
📊 ydata_profiling\
🗃️ SQLite, Requests (API calls)

# 🚀 Short Project Summary

This project integrates data from CSV, JSON, SQL, and APIs, cleans
missing and inconsistent values using advanced techniques, handles
outliers, encodes and scales features, performs transformations, and
engineers meaningful domain features.\
The final result is a clean, structured, and ML-ready dataset
optimized for credit-risk prediction and statistical modeling.
