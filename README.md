# Financial Fraud Detection with Machine Learning

## 📌 Project Overview
This project focuses on identifying fraudulent transactions within a massive dataset of over **6.3 million records**. Using specialized feature engineering and a balanced ensemble approach, the model achieves near-perfect recall and high precision, effectively minimizing financial loss while reducing customer friction.

## 🛠️ Technical Stack
* **Language:** Python 3.12
* **Libraries:** Pandas, NumPy, Scikit-Learn, XGBoost, Seaborn, Matplotlib
* **Models Evaluated:** Random Forest, XGBoost, K-Nearest Neighbors (KNN), Logistic Regression

## 🚀 Key Features & Engineering
Instead of relying solely on raw data, this project implements custom "Domain Logic" flags that serve as strong indicators of fraud:
* **`errorBalanceOrg` / `errorBalanceDest`**: Calculates the mathematical discrepancy between account balances and transaction amounts.
* **`is_org_logical`**: A binary flag identifying if the sender's account math is consistent.
* **`is_merchant`**: Separates merchant accounts (starting with 'M') which follow different balance rules in this simulation.
* **Memory Optimization**: Implemented specific `dtypes` (e.g., `float32`, `int8`) to reduce RAM usage by over 50%, allowing for efficient processing of millions of rows.

## 📊 Modeling Strategy: 1:3 Balanced Ensemble
To combat extreme class imbalance (where fraud is less than 0.2% of data), a **1:3 Ratio Strategy** was utilized:
1. **Sampling:** Every fraud case was paired with 3 randomly sampled normal transactions.
2. **Validation:** Models were trained on an 80/20 split of this balanced set.
3. **Real-World Test:** The final "Gold Standard" model was validated against the **entire original dataset (4M+ rows)** to ensure low False Positive rates.

## 📈 Performance Results (Random Forest)
The model demonstrated elite performance on the full imbalanced dataset:

| Metric | Result |
| :--- | :--- |
| **Total Transactions** | 4,074,523 |
| **Fraud Caught (Recall)** | 99.91% (8,206 / 8,213) |
| **False Positives** | 159 |
| **Precision** | 98.10% |



## 📝 Conclusion
The **Random Forest** model emerged as the superior choice due to its ability to leverage non-linear logical flags. By prioritizing **Recall** without sacrificing **Precision**, this system ensures that 99.9% of fraud is stopped while only 0.003% of legitimate users are affected.

---
*Developed as part of a Flutter & Data Science Internship.*
