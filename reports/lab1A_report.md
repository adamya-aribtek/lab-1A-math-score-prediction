
# Lab 1A Report

## 1. Objective
The objective of this lab was to build a reproducible machine learning pipeline to predict students’ **math exam scores** using demographic and academic preparation features. The problem is relevant to educational equity and aligns with SDG goals related to **quality education** and **reduced inequalities** by highlighting performance disparities and predictive limitations.

---

## 2. Dataset
- **Source:** Students Performance in Exams dataset (public educational dataset)
- **Target:** `math score` (continuous, 0–100)
- **Key Fields:** gender, race/ethnicity, parental level of education, lunch type, test preparation course
- **PII Notes:** No personally identifiable information is present. All features are high-level categorical descriptors.

---

## 3. Method

### Split Strategy
- Train: 70%
- Validation: 15%
- Test: 15%
Random splitting was used since no temporal ordering was present.

### Baselines
- Dummy Regressor (mean prediction)
- Linear Regression

### Improved Models
- Ridge Regression (L2 regularization)
- Lasso Regression (L1 regularization)
- Random Forest Regressor
- Gradient Boosting Regressor

### Hyperparameters Summary
- Ridge/Lasso: regularization strength (`alpha`)
- Random Forest: number of trees, depth, minimum samples
- Gradient Boosting: estimators, learning rate, depth

Hyperparameters were tuned using GridSearchCV with 5-fold cross-validation.

### Reproducibility Notes
- Fixed random seed
- Pipeline-based preprocessing
- Environment versions logged
- Saved model artifacts

---

## 4. Results

### Metrics
Models were evaluated using:
- MAE
- RMSE (primary metric)
- R²
- SMAPE

Linear Regression achieved the lowest validation RMSE and was selected as the final model.

### Plots
- RMSE comparison bar chart
- SMAPE comparison bar chart

### Segment Performance
Segment analysis was conducted across:
- Lunch type (standard vs free/reduced)
- Test preparation course (completed vs none)

Differences in error magnitude were observed, indicating performance variability across socioeconomic and preparation-based segments.

---

## 5. Error Analysis

### Failure Taxonomy
1. Socioeconomic proxy bias
2. Limited feature expressiveness
3. High intrinsic variance in student performance
4. Underestimation of extreme scores

### Representative Failure Cases
- High-performing students without test preparation
- Low-performing students with favorable demographic indicators
- Misestimated scores near distribution tails
- Inconsistent predictions across similar categorical profiles

---

## 6. Risks and Ethics

### Potential Risks
- Reinforcement of demographic bias
- Misuse for high-stakes academic decisions
- Oversimplification of student ability

### Mitigation Ideas
- Use predictions only as supplementary signals
- Conduct fairness audits
- Incorporate richer contextual data
- Maintain transparency and interpretability

---

## 7. Next Steps
1. Feature enrichment (academic history, attendance)
2. Fairness-aware modeling
3. Cross-validated stability analysis
4. Model explainability (coefficients, SHAP)
5. Deployment-oriented validation
