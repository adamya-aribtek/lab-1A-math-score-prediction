# Experiment Log

## Experiment 01 – Baseline Models
**Date:**  
**Dataset:** processed_cleaned_data.csv  
**Target:** math score  

### Models
- Dummy Regressor
- Linear Regression

### Metrics (Validation)
- MAE
- RMSE
- R²
- SMAPE

### Outcome
Linear Regression significantly outperformed the dummy baseline, confirming the presence of predictive signal.

---

## Experiment 02 – Regularized Linear Models
**Models:** Ridge, Lasso  
**Tuning:** Alpha (GridSearchCV, 5-fold CV)

### Outcome
Regularization did not improve performance, indicating low harmful multicollinearity.

---

## Experiment 03 – Tree-Based Models
**Models:** Random Forest, Gradient Boosting  
**Tuning:** Estimators, depth, learning rate

### Outcome
Tree-based models underperformed linear models, suggesting limited nonlinear structure in the data.

---

## Experiment 04 – Final Model Selection
**Selected Model:** Linear Regression  

### Reason
- Lowest validation RMSE
- Stability across splits
- Interpretability
- Honest generalization performance
