# Early-Stage Diabetes Risk: Logistic Regression Analysis

This project investigates the use of logistic regression for early-stage diabetes risk prediction using the UCI [Early Stage Diabetes Risk Prediction dataset](https://archive.ics.uci.edu/dataset/529/early+stage+diabetes+risk+prediction+dataset), consisting of 520 observations and 16 predictors.

The analysis focuses on model specification, variable selection, statistical inference, diagnostic procedures and model robustness.

## Contents

| File | Description |
|------|-------------|
| `Logistic_regression_report.pdf` | Report presenting the methodology, results, tables and figures. |
| `logistic_Regression.R` | R script containing the analyses and procedures used to produce the report. |

## Analysis overview

The analysis covers the following topics:

- **Exploratory analysis:** Variable distributions, class balance, correlations and associations between predictors.
- **Model selection:** Stepwise variable selection based on the Bayesian Information Criterion (BIC), interaction effects and alternative representations of age.
- **Model assessment:** Goodness-of-fit, overdispersion, robust standard errors and predictive performance.
- **Model diagnostics:** Influence analysis, leverage and potential separation issues.
- **Robustness analysis:** Bootstrap procedures, coefficient stability and classification threshold optimization.

## Model comparison

Two logistic regression specifications are considered:

- **Rich model:** Includes the covariates and interaction effects selected through the stepwise BIC procedure.
- **Poor model:** A more parsimonious specification obtained through a subsequent covariate selection process.

Although the rich model achieves better training-set predictive performance, particularly in terms of AUC and MCC, its bootstrap coefficient distributions reveal greater instability.

The poor model is obtained by excluding covariates whose statistical evidence becomes weaker when coefficient standard errors are estimated using a robust variance-covariance matrix. This results in a more parsimonious specification with improved coefficient stability.

## Notes

The analysis highlights the distinction between predictive performance and statistical robustness. All predictive performance results are currently based on the training dataset; cross-validation or evaluation on an independent test set would be required to assess generalization to unseen observations.
