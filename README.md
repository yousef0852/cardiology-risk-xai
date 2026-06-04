# Cardiology Risk — Interpretable Modeling (Stats vs ML + XAI)

Predicting 10-year coronary heart disease (CHD) risk on the Framingham dataset, and
asking a question most tutorials skip: **do classical statistics and machine learning
agree on what actually drives risk — and which should you trust on imbalanced clinical data?**

The project runs three lenses on the *same* data and compares them:

| Lens | Methods |
|---|---|
| **Classical statistics** | Logistic Regression · odds ratios · confidence intervals · VIF (multicollinearity) · normality tests |
| **Machine learning** | Random Forest · cross-validation · ROC analysis |
| **Explainability** | SHAP (global + local) · Bayesian Logistic Regression (PyMC) with posteriors & credible intervals · subgroup analysis by sex and age · SMOTE for class imbalance |

## Key finding — why accuracy lies on imbalanced data

| Model | Accuracy | Recall (CHD) | ROC-AUC |
|---|---|---|---|
| Logistic Regression | 0.69 | **0.70** | 0.765 |
| Random Forest | **0.85** | **0.06** | 0.713 |

The Random Forest looks better on accuracy (0.85 vs 0.69) but is **clinically useless**: it
catches only **6%** of true CHD cases because it learns to predict the majority "no-disease"
class. Logistic Regression, with far lower accuracy, recalls **70%** of real cases and has the
higher ROC-AUC. This is the project's core lesson — **on imbalanced medical data, accuracy is
the wrong metric; recall and AUC matter.** SMOTE and class weighting are explored to address it.

## Project structure

```
notebooks/
├── 01-eda.ipynb              # EDA, VIF multicollinearity, normality tests
├── 02-preprocessing.ipynb    # imputation, scaling, train/test split
├── 03-modeling.ipynb         # Logistic Regression vs Random Forest, ROC/CV
└── 04-interpretability.ipynb # SHAP + Bayesian (PyMC) + subgroup analysis
mlvsstats/utils.py            # artifact save/load helpers
data/artifacts/baseline_metrics.json   # saved metrics (above)
```

## Reproduce

```bash
pip install -r requirements.txt
jupyter lab    # run notebooks 01 → 04 in order
```

> Trained model binaries are **not** committed (they regenerate from the notebooks).

## Stack

scikit-learn · statsmodels · PyMC · arviz · SHAP · imbalanced-learn · pandas · numpy
