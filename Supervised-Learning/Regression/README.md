# Customer Spending Prediction — Regression

Predict October 2026 net customer spending (SAR) using ten historical June–September features.

## Methodology
80/20 customer split; median imputation and applicable scaling inside pipelines; repeated five-fold cross-validation (five repeats); hyperparameter tuning on training data only. Models: Linear Regression, KNN, Decision Tree, Random Forest, Gradient Boosting, SVR and Dummy Regressor. Metrics: R², MAE and RMSE.

## Results
Linear Regression was selected by mean CV R² (0.2239). Test R²: 0.3876; MAE: SAR 193.18; RMSE: SAR 262.16. Compared with the mean baseline, MAE fell by SAR 86.33.

[View the notebook, aggregate results and charts](Customer_Spending_Regression.ipynb).

## Run locally
Install with `python -m pip install -r requirements.txt`, then run `jupyter notebook`. Place authorized customer_profiles_challenge and customer_transactions_challenge CSVs in this folder or data/. Run all cells. Raw data and individual-level scatter plots are excluded from public outputs.

## Limitations
Single target month, small sample, ambiguous duplicate shipping fees and unverified point-in-time availability.

Author: Shujan Almutairi | Tuwaiq Academy
