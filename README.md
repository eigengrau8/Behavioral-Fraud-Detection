# Behavioral Fraud Detection 🚨  
**A Real-Time, Cost-Sensitive Modeling Approach with Explainability**

This project tackles the challenge of detecting behavioral fraud in financial transactions. With a real-time perspective, the focus is on minimizing false negatives (missed frauds), addressing extreme class imbalance, and ensuring transparency through model explainability techniques like SHAP.

---

## 🔍 Problem Statement

In financial systems, fraudulent transactions are rare (~1%) but extremely costly when missed. This project simulates such a high-risk scenario with synthetic data to:

- Detect behavioral patterns in fraudulent transactions.
- Build a cost-sensitive model that balances precision and recall.
- Explain predictions using SHAP to improve model transparency.

---

## 📁 Dataset Overview

- **Rows**: 50,000  
- **Fraud Rate**: ~1%  
- **Target**: `IsFraud` (0 = Legitimate, 1 = Fraudulent)

### Key Features:
| Feature Name            | Description                                        |
|------------------------|----------------------------------------------------|
| TransactionID          | Unique identifier                                  |
| Timestamp              | Date and time of transaction                       |
| Amount                 | Transaction amount                                 |
| Device_Type            | Type of device used                                |
| IsForeignTransaction   | Flag for foreign transaction                       |
| CardPresent            | Whether card was physically present                |
| Merchant_Category      | Merchant category code                             |
| CustomerID             | Unique customer identifier                         |
| IsFraud                | Target variable (0/1)  
| Anomaly Score

### Engineered Features:
- `TimeSinceLastTransaction`     
- `DeviationFromAvg`  
- `TransactionHour`  
- `CustomerAvgAmount`  
- `DailyTxnCount`

---

## 🛠️ Tools & Libraries

- **Python**
- **XGBoost**, **Logistic Regression**, **Random Forest**
- **Imbalanced-learn (SMOTE)**
- **SHAP** for explainability
- **Matplotlib**, **Seaborn** for visualization
- **Scikit-learn** for model building

---

## 📊 Exploratory Data Analysis (EDA)

- Class imbalance visualization  
- Distribution of `Amount`, `Hour`, `Device_Type`, etc.  
- Relationship between fraud and categorical flags  
- Outlier analysis and log transformations  
- Feature importance insights via SHAP plots

---

## ⚙️ Modeling Workflow

1. **Preprocessing**:
   - Label Encoding for categorical features
   - Feature engineering
   - Train-test split
   - SMOTE applied on training data only

2. **Model Training**:
   - Baseline models → XGBoost chosen for best performance
   - Threshold tuning based on F1-score and Precision-Recall AUC

3. **Evaluation Metrics**:
   - **Recall**: Focus on catching as many frauds as possible  
   - **F1-score**: Balance between precision and recall  
   - **PR-AUC**: Robust for imbalanced data  
   - Confusion matrix to analyze cost implications

4. **Explainability**:
   - SHAP value plots to identify top contributing features  
   - Insight into behavioral patterns (e.g. time, device, transaction deviation)

---

## ✅ Results

| Metric        | Value    |
|---------------|----------|
| Recall        | ~55%     |
| F1-Score      | ~60%     |
| Precision     | ~67%     |
| PR-AUC        | ~0.58+   |
| Top Features  | `TransactionHour`, `IsForeignTransaction`, `DeviationFromAvg`, `TimeSinceLastTransaction` |

---

## 🤖 Why This Approach?

This project emphasizes:

- **Behavioral** indicators of fraud, not just rule-based or static features.  
- **Real-time modeling** by respecting temporal splits (no data leakage).  
- **Cost-sensitive metrics** by optimizing for recall and PR-AUC.  
- **Model transparency** with SHAP, making predictions interpretable.

---


