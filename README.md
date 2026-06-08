# EpiClassify — Epilepsy Severity Classification from EEG

> Binary classification of epilepsy severity (mild vs. mild–severe) from EEG signals, with rigorous preprocessing and feature selection on a small, noisy dataset.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![EEG](https://img.shields.io/badge/domain-EEG%20%2F%20Biosignals-2C5777)

<p align="center"><img src="assets/result.png" width="650"/></p>

## Overview
Classifies epilepsy severity from EEG features, distinguishing mild (class 3) from mild–severe
(class 4) patients. The focus is on robust preprocessing and feature selection to avoid overfitting
on a small dataset.

## Results
| Model | Configuration | Test accuracy |
|-------|---------------|---------------|
| Random Forest | SelectKBest + GridSearch | **0.95** |
| SVM | SelectKBest (K=50) | **0.90** |

## Approach
- **Preprocessing:** z-score normalization, outlier removal (Z-score threshold 2.5).
- **Feature selection:** PCA (95% variance) and SelectKBest (mutual information).
- **Models:** SVM (RBF) and Random Forest, tuned with GridSearchCV and stratified 5-fold CV.

## Dataset
EEG dataset of ~500 individuals × 4094 features; binary subset of severity classes.

## Tech stack
scikit-learn · pandas · NumPy · SciPy · seaborn · Google Colab

## Repository structure
```
healthcare_randomforest.ipynb   # main RF + SVM experiments
healthcare_svm.ipynb            # SVM-focused notebook
```

## Team
Yeşim Nur Tortop · Mustafa Soydan · Kerem Erciyes — supervised by Prof. Dr. Isabella Castiglioni
