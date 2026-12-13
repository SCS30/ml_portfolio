# Project 1: QSAR biodegradation, a classical machine learning benchmark

## Overview

Can a chemical's ready biodegradability be predicted from a handful of molecular descriptors? This project works through a full classical machine learning pipeline on the **UCI QSAR Biodegradation dataset** (Mansouri et al., 2013): a binary classification of 1,055 compounds as readily biodegradable (RB) or not (NRB) from 41 descriptors. I then compare the results with the models published alongside the dataset.

## Dataset

- **Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/QSAR+biodegradation)
- **Size:** 1,055 compounds, 41 molecular descriptors
- **Task:** binary classification, readily biodegradable (RB) or not (NRB)
- **Class balance:** 66% NRB, 34% RB, so moderately imbalanced
- **Reference:** Mansouri et al. (2013), *J. Chem. Inf. Model.*, 53, 867–878

## What the notebook covers

| Area | Techniques |
|------|-----------|
| Exploratory analysis | Class distribution, correlation heatmap, feature variance |
| Preprocessing | StandardScaler; stratified 60/20/20 train, validation and test split |
| Avoiding leakage | Scaler fitted on the training data only |
| Models | Logistic regression, SVM, random forest, XGBoost |
| Model selection | 5-fold stratified cross-validation |
| Tuning | RandomizedSearchCV for XGBoost |
| Evaluation | Accuracy, F1, ROC-AUC, confusion matrices, ROC curves |
| Class imbalance | `class_weight="balanced"` and SMOTE oversampling |
| Interpretability | SHAP values, globally and for individual compounds |
| Diagnostics | Learning curves and a bias-variance check |

## Results

| Model | Test accuracy | Test AUC | RB recall | RB F1 |
|-------|---------------|----------|-----------|-------|
| Logistic regression | 0.853 | 0.915 | 0.76 | 0.78 |
| **Logistic regression, balanced class weights** | **0.863** | **0.913** | **0.87** | **0.81** |
| Logistic regression with SMOTE | 0.848 | 0.911 | 0.83 | 0.79 |
| SVM (RBF kernel) | 0.853 | 0.912 | n/a | n/a |
| Random forest | 0.848 | 0.908 | n/a | n/a |
| XGBoost (tuned) | 0.841 | 0.903 | n/a | n/a |

The best model was logistic regression with balanced class weights.

## Key findings

**The simplest model won.** Logistic regression beat random forest and XGBoost, even after tuning XGBoost. That points to a roughly linear relationship between these descriptors and biodegradability, which fits Mansouri et al.'s observation that interpretable models held their own against more complex ones on this dataset.

**Class imbalance matters more than the choice of algorithm.** With twice as many NRB as RB compounds, raw accuracy flatters a model that leans towards NRB. Balancing the class weights raised RB recall from 0.76 to 0.87, so far fewer biodegradable compounds were missed, and in a screening setting that is the number that counts.

**A few descriptors do most of the work.** SHAP analysis showed that a small number of descriptors (V36, V39, V27 and V1) drive most of the predictions, consistent with a low-dimensional decision boundary.

**More data would help.** The learning curve shows mild overfitting: the gap between training and validation F1 narrows as the training set grows, so the model would benefit from a larger dataset.

## Comparison with the published results

Mansouri et al. (2013) report classification performance as error rate (ER), sensitivity (Sn) and specificity (Sp), not accuracy in the scikit-learn sense. Their best individual model (SVM) reached ER = 0.14 on a held-out test set of 218 molecules, equivalent to a non-error rate (NER) of 0.86. Their consensus model (consensus 1, combining kNN, PLSDA and SVM) reached ER = 0.13.

A direct numerical comparison is complicated by three differences in method:

- **Descriptors:** Mansouri et al. calculated 781 DRAGON descriptors and used genetic algorithms to select 12–23 for each model. I used the 41 pre-selected descriptors supplied with the UCI dataset.
- **Training set size:** their calibration set had 837 molecules (an 80/20 split); mine had 633 (a 60/20/20 split).
- **Metrics:** they report NER, the average of Sn and Sp, which weights both classes equally whatever their prevalence. I report standard accuracy and AUC.

With those caveats, my balanced logistic regression (86.3% accuracy, AUC 0.91) performs broadly in line with their individual models, while using far fewer descriptors and a simpler model. The 41 pre-selected UCI descriptors seem to capture most of the predictive signal available in the full 781-descriptor set for this task.

## Requirements

```
numpy pandas matplotlib seaborn scikit-learn xgboost shap imbalanced-learn
```

Install with:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost shap imbalanced-learn
```

## Reference

Mansouri, K., Ringsted, T., Ballabio, D., Todeschini, R. and Consonni, V. (2013). Quantitative Structure–Activity Relationship Models for Ready Biodegradability of Chemicals. *Journal of Chemical Information and Modeling*, 53, 867–878. https://doi.org/10.1021/ci4000213
