# K-Nearest Neighbors for Medical Diagnosis

This project implements and evaluates a K-Nearest Neighbors (KNN) classifier
for breast cancer diagnosis using a public medical dataset.

The goal is not just high accuracy, but robust evaluation and
proper machine learning practices.

Problem Statement
Classify tumors as benign or malignant based on numerical diagnostic features.
In medical settings, minimizing false negatives (missed cancer cases)
is more important than raw accuracy.

Dataset
- Breast Cancer Wisconsin (Diagnostic)
- 569 samples, 30 numerical features
- Binary classification: benign (0), malignant (1)

Methodology
- Train–test split with stratification
- Feature scaling using StandardScaler
- KNN classification
- Bias–variance analysis by varying k
- Hyperparameter tuning using GridSearchCV
- Robust evaluation using ROC-AUC and cross-validation

Results
- Best parameters: k = 8, weights = distance
- Test Accuracy ≈ 97%
- ROC-AUC ≈ 0.99
- Recall (malignant) = 1.00
- Stable cross-validation performance

Key Insights
- KNN is highly sensitive to feature scaling
- Distance-weighted KNN improves medical recall
- Accuracy alone is insufficient for medical ML problems

Future Work
- Compare with Logistic Regression
- Threshold tuning for clinical settings
- Apply model to other medical datasets
