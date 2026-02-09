# Student Math Score Prediction (Regression)

## Overview
This project builds and evaluates machine learning models to predict students’ **math exam scores** using demographic, socioeconomic, and academic preparation features. The work follows a structured, reproducible ML workflow suitable for reusable evaluation.

The project emphasizes:
- Data cleanliness and explicit target leakage prevention
- Transparent evaluation using multiple error metrics
- Evidence-based model comparison and selection
- Segment-level performance analysis
- Reproducibility from a clean environment

---

## Problem Statement
Accurately predicting student performance can help educators and policymakers identify learning gaps and allocate support resources effectively. This project focuses on **leakage-free prediction**, using only features that are realistically available *before* exam outcomes are known.

---



## Dataset
- **Name:** Students Performance in Exams
- **Type:** Tabular, supervised regression
- **Target Variable:** `math score` (continuous, range 0–100)
- **Features Used:**
  - gender
  - race/ethnicity
  - parental level of education
  - lunch
  - test preparation course

**Excluded Features (Target Leakage Prevention):**
- reading score
- writing score

These were excluded because they are outcomes from the same exam context and would not be available at prediction time.

---

## Workflow Summary

### Notebook 01 – Data Load and Cleaning
- Schema inspection and data typing
- Categorical value auditing
- Missing value analysis
- Duplicate detection
- Outlier detection using IQR
- Exploratory data analysis (EDA)
- Correlation and leakage checks
- Feature inclusion/exclusion decisions
- Export of a clean, modeling-ready dataset

Output:
- `data/processed/processed_cleaned_data.csv`

---

### Notebook 02 – Baseline Models and Evaluation
- Train / validation / test split (70/15/15)
- Fixed random seed for reproducibility
- Pipeline-based preprocessing
- Baseline models:
  - Dummy Regressor
  - Linear Regression
- Improved models:
  - Ridge Regression (tuned)
  - Lasso Regression (tuned)
  - Random Forest Regressor (tuned)
  - Gradient Boosting Regressor (tuned)
- Hyperparameter tuning using GridSearchCV
- Evaluation metrics:
  - MAE
  - RMSE (primary metric)
  - R²
  - SMAPE
- Model comparison via tables and plots
- Segment-level error analysis
- Best model selection based on validation RMSE
- Final test set evaluation
- Model artifact saving

Outputs:
- `reports/model_comparison_metrics.csv`
- `models/best_math_score_model.pkl`

---

## Metrics and Evaluation
- **RMSE** was used as the primary model selection metric because it penalizes large errors more heavily.
- **MAE** provides interpretable error magnitude in score points.
- **R²** is reported as a secondary metric due to high intrinsic variance in student performance.
- **SMAPE** provides a scale-relative error metric for bounded scores.

---

## Segment Analysis
Model errors were analyzed across multiple segments to assess performance variability:
- Lunch type (standard vs free/reduced)
- Test preparation course (completed vs none)

This analysis helps identify disparities and limitations of the model across different student groups.

---

## Reproducibility
- Fixed random seed (`RANDOM_STATE = 42`)
- Deterministic data splits
- All preprocessing handled within sklearn pipelines
- Explicit environment dependency tracking
- Saved datasets and model artifacts

---

## How to Run

1. Install dependencies:
```bash
pip install -r requirements.txt

2. Run notebooks in order:

notebooks/01_data_load_and_clean.ipynb

notebooks/02_baseline_models.ipynb
