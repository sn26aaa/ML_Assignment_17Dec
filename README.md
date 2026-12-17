# Diabetes Risk Classification with Random Forest and XGBoost

This repository holds the two Jupyter notebooks used for the 7PAM2002 Machine Learning and Neural Networks Individual Assignment, which trains and compares a Random Forest classifier and an XGBoost classifier on a diabetes screening dataset of 776 patient records with eight input features and a binary diagnosis outcome.

## What's in the repo

| File | Description |
|---|---|
| 25051001_chatgpt.ipynb | ChatGPT-built classifier pipeline |
| 25051001_claude.ipynb | Claude-built classifier pipeline |
| MLNN_assignment_data_2026A.xlsx | The dataset |
| requirements.txt | Python dependencies |

## What the code does

1. **Loads** the Excel file and renames the columns.
2. **Cleans** the data by parsing unit tags (mg/dL, kg/m2), comma decimals, quoted numerics, sentinel codes (-999, "zero"), and normalises twelve outcome-label variants into a binary target. All 776 rows are retained.
3. **Explores** the data with three plots: class balance, feature distributions, correlation matrix.
4. **Trains** Random Forest and XGBoost inside a sklearn.Pipeline (scaler, imputer, model) so imputation is fitted on training folds only, which prevents data leakage.
5. **Tunes** both models with RandomizedSearchCV and 5-fold stratified cross-validation across two train/test split fractions.
6. **Evaluates** with confusion matrices, ROC curves, Precision and Recall curves, split sensitivity, permutation importance, bootstrap 95% CI, and an imputation sensitivity check.

## How to run

### Google Colab

Open either notebook in Google Colab, upload MLNN_assignment_data_2026A.xlsx to the session, then choose Runtime > Run all. Takes 2 to 4 minutes end to end.

### Local

```
pip install -r requirements.txt
jupyter notebook
```

Place MLNN_assignment_data_2026A.xlsx next to the notebooks and run top to bottom.

## Reproducibility

Random seeds are fixed in both notebooks, train/test splits are stratified on the outcome label, and running either notebook top to bottom produces the same numbers reported in the accompanying write up.
