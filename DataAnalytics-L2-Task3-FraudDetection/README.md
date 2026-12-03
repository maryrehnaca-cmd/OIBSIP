# Credit Card Fraud Detection

A machine learning pipeline that detects fraudulent credit card transactions from a heavily imbalanced dataset (~0.17% fraud), with class imbalance handling (SMOTE) as the core challenge.


## Overview
Fraud detection is a classic imbalanced classification problem: fraudulent transactions are extremely rare, so a model that predicts "not fraud" every time can reach about 99.8% accuracy while catching no fraud at all. This project builds a pipeline that:

1. Analyses the class imbalance and explores fraud vs. non-fraud behaviour
2. Explains why accuracy is a misleading metric
3. Handles imbalance with **SMOTE** (applied to the training set only)
4. Trains and compares **Logistic Regression** and **Random Forest**
5. Evaluates with Precision, Recall, F1, AUC-ROC and AUC-PR
6. Interprets the models via coefficients and feature importances
7. Discusses how to scale the solution to 1 million transactions per hour

## Dataset
- **Source:** [Credit Card Fraud Detection - Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
- **Size:** 284,807 transactions, 492 fraudulent (about 0.172%)
- **Columns:**

| Column | Description |
|---|---|
| `Time` | Seconds elapsed since the first transaction in the dataset |
| `V1` - `V28` | PCA-transformed features (anonymised for confidentiality) |
| `Amount` | Transaction amount |
| `Class` | Target: `1` = fraud, `0` = legitimate |

> The dataset is not included in this repository because of its size. Download `creditcard.csv` from Kaggle and place it in the project root.

## Tech Stack
Python, pandas, NumPy, scikit-learn, imbalanced-learn (SMOTE), matplotlib, seaborn, Jupyter Notebook


## Methodology

### 1. Class imbalance analysis
Counted the fraud and legitimate classes, computed the fraud percentage and visualised the imbalance.

### 2. Exploratory data analysis
- Distribution of `Amount` for fraud vs. non-fraud transactions
- Time-of-day analysis (converting `Time` to hour of day) and fraud rate by hour
- Correlation of each feature with the fraud label

### 3. Why accuracy is misleading
A dummy classifier that always predicts "legitimate" achieves roughly 99.8% accuracy with 0% recall. The project therefore relies on **Precision, Recall, F1-score, AUC-ROC and AUC-PR**.

### 4. Preprocessing and split
- Stratified 80/20 train/test split so fraud cases appear in both sets at the same rate
- `Time` and `Amount` scaled with `StandardScaler` (fit on the training data only to avoid leakage)

### 5. Imbalance handling
**SMOTE** oversampling on the training set only. The test set keeps the real-world class distribution so the evaluation stays realistic.

### 6. Models
| Model | Role |
|---|---|
| Logistic Regression | Interpretable linear baseline |
| Random Forest | Non-linear ensemble capturing feature interactions |

### 7. Evaluation
Classification reports, confusion matrices, ROC curves, Precision-Recall curves, and decision-threshold tuning to maximise F1.

### 8. Interpretability
Logistic Regression coefficients (direction and magnitude) and Random Forest feature importances.

## Results
After running the notebook, fill in your own numbers:

| Model | Accuracy | Precision | Recall | F1-Score | AUC-ROC | AUC-PR |
|---|---|---|---|---|---|---|
| Logistic Regression | 0.9868 | 0.1060 | 0.8980 | 0.1897 | 0.9682 | 0.7156 |
| Random Forest | 0.9991 | 0.6917 | 0.8469 | 0.7615 | 0.9829 |	0.8591 |


## Key Takeaways
- **Recall is the priority metric.** A missed fraud (false negative) usually costs far more than a false alarm (false positive), but recall must be balanced against precision so the system stays usable.
- **Threshold tuning matters.** The default 0.5 cut-off is rarely optimal for fraud, so the operating threshold should reflect business costs.
- **SMOTE must only touch training data.** Applying it before the split leaks synthetic information into the test set.

## Scalability
Handling 1 million transactions per hour (about 280 per second on average) is realistic with:
- A stateless model-serving layer (for example FastAPI on Kubernetes) behind a load balancer with autoscaling
- A streaming pipeline (Kafka with Flink or Spark Structured Streaming) and an online feature store (for example Redis or Feast)
- Lightweight models, micro-batching and a cascade (cheap model first, heavier model for borderline cases)
- Scheduled retraining and drift monitoring, since fraud patterns change quickly
- Under-sampling or class weights instead of full SMOTE at very large scale
- Explainability (SHAP) and audit logging for analysts and regulators

The notebook includes a latency and throughput benchmark for the Random Forest.

