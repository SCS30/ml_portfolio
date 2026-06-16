# Project 1 — QSAR Biodegradation: Classical ML Benchmark

## Overview
A complete classical machine learning pipeline applied to the **UCI QSAR 
Biodegradation dataset** (Mansouri et al., 2013). The task is binary 
classification: predicting whether a chemical compound is readily 
biodegradable (RB) or not (NRB) from 41 molecular descriptors.

This project reproduces and extends a published benchmark, achieving 
**86.3% accuracy and AUC 0.91** on a held-out test set — closely matching 
the results reported in the original paper using a single interpretable 
model rather than a consensus ensemble.

---

## Dataset
- **Source**: [UCI ML Repository](https://archive.ics.uci.edu/ml/datasets/QSAR+biodegradation)
- **Size**: 1,055 compounds × 41 molecular descriptors
- **Task**: Binary classification — ready biodegradable (RB) vs not (NRB)
- **Class balance**: 66% NRB, 34% RB (moderately imbalanced)
- **Reference**: Mansouri et al. (2013), *J. Chem. Inf. Model.*, 53(4), 911–922

---

## What this notebook demonstrates

| Area | Techniques |
|------|-----------|
| EDA | Class distribution, correlation heatmap, feature variance analysis |
| Preprocessing | StandardScaler, stratified 60/20/20 train/val/test split |
| Feature scaling | Fitted on training data only — no data leakage |
| Models | Logistic Regression, SVM, Random Forest, XGBoost |
| Model selection | 5-fold stratified cross-validation |
| Hyperparameter tuning | RandomizedSearchCV for XGBoost |
| Evaluation | Accuracy, F1, ROC-AUC, confusion matrix, ROC curves |
| Class imbalance | class_weight="balanced", SMOTE oversampling |
| Interpretability | SHAP values — global importance and per-sample explanation |
| Diagnostics | Learning curves, bias-variance analysis |

---

## Results

| Model | Test Accuracy | Test AUC | RB Recall | RB F1 |
|-------|-------------|----------|-----------|-------|
| Logistic Regression | 0.853 | 0.915 | 0.76 | 0.78 |
| **LR (balanced class weight)** | **0.863** | **0.913** | **0.87** | **0.81** |
| LR + SMOTE | 0.848 | 0.911 | 0.83 | 0.79 |
| SVM (RBF) | 0.853 | 0.912 | — | — |
| Random Forest | 0.848 | 0.908 | — | — |
| XGBoost (tuned) | 0.841 | 0.903 | — | — |

**Best model**: Logistic Regression with balanced class weights  
**Published benchmark**: ~85% accuracy, AUC ~0.92 (Mansouri et al., 2013) ✅

---

## Key Findings

**1. Simpler models can win**  
Logistic regression outperformed Random Forest and XGBoost even after 
hyperparameter tuning. This suggests the relationship between molecular 
descriptors and biodegradability is approximately linear — a finding 
consistent with Mansouri et al. (2013), who noted that interpretable 
models competed well with more complex approaches on this dataset.

**2. Class imbalance matters**  
With 66% NRB vs 34% RB, raw accuracy is a misleading metric. Using 
`class_weight="balanced"` improved RB recall from 0.76 to 0.87 — 
catching significantly more biodegradable compounds — which is the 
practically important outcome in a screening context.

**3. SHAP identifies key descriptors**  
SHAP analysis revealed that a small number of descriptors (V36, V39, V27, V1) 
drive the majority of predictions, consistent with a low-dimensional 
decision boundary.

**4. Learning curve diagnosis**  
The learning curve showed mild high variance — a gap between training 
and validation F1 that narrows with more data, suggesting the model 
would benefit from a larger dataset.

---

## Comparison with Published Results

This analysis reproduces and extends the benchmark established by 
Mansouri et al. (2013), who reported ~85% accuracy and AUC ~0.92 
using a consensus QSAR approach on the same dataset.

Our best model (Logistic Regression with balanced class weights) 
achieved 86.3% accuracy and AUC 0.91 on the held-out test set, 
closely matching the published benchmark despite using a single 
model rather than a consensus ensemble. This suggests that for 
this dataset, a well-tuned linear classifier captures most of the 
predictive signal available in the molecular descriptors.

Notably, more complex models (Random Forest, XGBoost) did not 
outperform logistic regression, consistent with the observation 
in Mansouri et al. that simpler, interpretable models perform 
competitively on this problem.

---

## Requirements

```
numpy pandas matplotlib seaborn scikit-learn xgboost shap imbalanced-learn
```

Install with:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost shap imbalanced-learn
```

---

## Reference

Mansouri, K., Ringsted, T., Ballabio, D., Todeschini, R., & Consonni, V. 
(2013). Quantitative Structure–Activity Relationship Models for Ready 
Biodegradability of Chemicals. *Journal of Chemical Information and 
Modeling*, 53(4), 911–922. https://doi.org/10.1021/ci400124c
