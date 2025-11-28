# 🛡️ FinGuardAITask1_Shubh_241IT076

## FinGuard AI Learning Phase Task 1: Financial Transaction Fraud Detection Preprocessing

### Project Goal
The objective of this task was to perform a complete **data preprocessing** and **Exploratory Data Analysis (EDA)** pipeline on a financial transaction dataset, preparing it for subsequent machine learning model training for fraud detection.

---

## 💾 Dataset Overview

The project utilized a simulated financial dataset designed to mimic digital payment transactions (similar to UPI/wallet fraud data).

| Characteristic | Detail |
| :--- | :--- |
| **Initial Size** | 500,000 Rows |
| **Target Variable** | `fraud_risk` (renamed to `isFraud`) |
| **Class Imbalance** | Severe (Fraud cases $\approx 15\%$, Non-Fraud $\approx 85\%$) |
| **Key Features** | `trans_amount`, `trans_hour`, `category`, `state`, `age` |

---

## 🛠️ Preprocessing Pipeline Summary

The following key steps were executed to transform the raw data into a clean, scaled, and balanced format:

### 1. Data Cleaning & Feature Engineering
* **Initial Cleanup:** Dropped non-predictive identifier columns (`upi_number`, `zip`).
* **Outlier/Skew Handling:** Applied **clipping** (to handle negative values) and **Log Transformation ($np.log1p$)** to the `trans_amount` feature to stabilize its distribution.
* **Temporal Features:** Engineered a **`trans_day_of_week`** feature from the original date components, and then dropped the redundant `trans_day`, `trans_month`, and `trans_year` columns.

### 2. Encoding and Scaling
* **Feature Encoding:** Applied **One-Hot Encoding** to nominal categorical features (`category`, `state`, `trans_day_of_week`) to convert them into a machine-readable binary format.
* **Scaling:** Applied **StandardScaler** to continuous features (`trans_hour`, `age`, `trans_amount_log`) to ensure they have zero mean and unit variance.

### 3. Data Splitting and Balancing
* **Train/Test Split:** The dataset was split **80% for training** and **20% for testing**, using **stratification** to preserve the rare fraud event proportion.
* **Imbalance Handling:** **SMOTE (Synthetic Minority Over-sampling Technique)** was applied exclusively to the training data. This balanced the training set, creating a 1:1 ratio of fraud to non-fraud cases for robust model training.

---

## 📊 Key EDA Findings

1.  **Severe Imbalance:** The most critical finding was the large difference between the fraud and non-fraud classes, validating the necessity of the **SMOTE** step.
2.  **Amount Distribution:** The `trans_amount` distribution was centered near zero and included negative values, justifying the use of clipping and log transformation.
3.  **Low Correlation:** The correlation heatmap showed that individual features have a very **low linear correlation** with the target variable, suggesting that fraud patterns are based on complex feature interactions rather than simple relationships.

---

## 🚀 Repository Contents

* `FinGuardAITask1_-Shubh-_-241IT076-.ipynb`: The Google Colab/Kaggle notebook containing all code, visualizations, and required Markdown documentation.

## 🤝 Submission Compliance

* **Repository Name:** `FinGuardAITask1_Shubh_241IT076` (Correctly formatted)
* **Collaborators Added:** The required collaborators (`sarayu-nar`, `sidsd7`, `vars-alt`) have been added to the repository.

---

*Thank you for reviewing the FinGuard AI Learning Phase Task 1 submission.*
