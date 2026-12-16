# Predicting Superconducting Critical Temperatures with Small Datasets

## Overview
This project investigates how accurately machine learning can predict superconducting critical temperature, \(T_c\), from limited training data. It compares **linear regression, random forest, and XGBoost**, examining both predictive performance and feature importance.

## Motivation
Superconductors exhibit zero electrical resistance below a critical temperature, often requiring cryogenic conditions. Machine learning can help guide materials discovery, but experimental data for emerging materials is often scarce. This study explores how regression models perform under these small-data constraints.

## Dataset
The study uses Kam Hamidieh’s superconductivity dataset, compiled from the NIMS Superconducting Material Database:

- **21,263 records** with **81 material descriptors**.
- **Target:** superconducting critical temperature in kelvin.
- **Reference analysis:** a curated subset of 11,833 measurements.
- **Small-data analysis:** 300 training measurements and 300 separate test measurements.

## Methodology
1. **Reference analysis:** Evaluate linear regression and XGBoost on the larger subset and identify the top 10 features.
2. **Small-data modelling:** Compare linear regression, random forest, and XGBoost using those features and 300 training measurements.
3. **Validation:** Use leave-one-out cross-validation (LOOCV), followed by evaluation on the independent test subset.
4. **Interpretation:** Examine feature rankings, predicted-versus-observed plots, and residuals.

Independent test data must remain excluded from feature selection and model tuning.

## Evaluation
Performance is assessed using **MSE**, **RMSE**, and **\(R^2\)**. LOOCV metrics are calculated from the combined out-of-fold predictions.

<img width="1274" height="754" alt="1-day prediction average temp" src="https://github.com/user-attachments/assets/1a26c71d-4cba-43aa-b7cf-0ed0f3ec7326" />

Feature importance highlights predictive associations—not necessarily causal physical relationships. Findings apply to the evaluated bulk-superconductor subsets and do not directly establish performance on new material families or two-dimensional materials.

## Acknowledgements
Thanks to Kam Hamidieh, NIMS, and the UCI Machine Learning Repository for making the data available.

---

*Completed as part of a Physics mini-project at University College London.*
