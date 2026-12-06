# Customer Spending Prediction — Classification

Predict whether October 2026 net spending reaches SAR 250 from ten historical June–September features.

## Methodology
Stratified 80/20 customer split and repeated stratified five-fold cross-validation (five repeats). Median imputation and scaling where needed are fitted inside pipelines. October supplies labels only. Compare Logistic Regression, KNN, Decision Tree, Random Forest, Gradient Boosting, SVC, Gaussian Naive Bayes and a dummy baseline. Evaluation uses ROC-AUC, accuracy, precision, recall, F1, and confusion matrices.

## Run
Install with `python -m pip install -r requirements.txt`, then run `jupyter notebook`. Place authorized customer_profiles_challenge and customer_transactions_challenge CSVs in this folder or data/. Run all cells. Raw data and saved outputs are excluded from public publication.

## Limitations
Single target month, small sample, ambiguous duplicate shipping fees and unverified point-in-time availability.

Author: Shujan Almutairi | Tuwaiq Academy
