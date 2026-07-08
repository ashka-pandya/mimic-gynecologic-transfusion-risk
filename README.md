# Predicting Blood Transfusion Risk in Gynecologic Cancer Admissions Using MIMIC-IV

This repository contains a self-learning tutorial for building a machine learning pipeline on MIMIC-IV structured hospital data.

## Project question

Can early hospital data help predict which gynecologic cancer admissions are likely to require a blood transfusion?

## Tutorial steps

1. Define a focused MIMIC-IV cohort
2. Create a structured clinical outcome label
3. Extract first-day hospital features
4. Train baseline and stronger ML models
5. Evaluate an imbalanced healthcare task
6. Interpret model behavior and errors

## Methods summary

- Dataset: MIMIC-IV v3.1 hospital and ICU tables through BigQuery
- Cohort: adult admissions with active or secondary gynecologic malignancy diagnosis codes
- Outcome: blood transfusion or blood product administration during the admission
- Features: demographics, admission information, cancer group, prior admissions, and first-day labs
- Models: Logistic Regression, Random Forest, and Gradient Boosting
- Evaluation: AUROC, AUPRC, precision, recall, F1, threshold tuning, confusion matrix, and feature importance

## Important note about MIMIC-IV

Raw MIMIC-IV data is not included in this repository. To run the notebook, you must have approved MIMIC-IV access through PhysioNet and BigQuery.

This project is for educational purposes only and is not a deployable clinical decision tool.
