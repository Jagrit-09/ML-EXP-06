# Churn Prediction — Random Forest Lab

**Aim:** Build an end-to-end preprocessing and Random Forest classification pipeline for churn prediction.  
**Files produced:** baseline_metrics.csv, grid_cv_results.csv, rand_cv_results.csv, best_rf_model.pkl, plots/*, summary.json, reflection.txt

**How to run:** open `churn_rf_notebook.ipynb` or paste the script into Colab. Place your churn CSV in the same folder named `churn.csv` (or `Telco-Customer-Churn.csv`). The script falls back to a synthetic dataset if none is found.

**Key outputs:**
- Confusion matrix and ROC curve for baseline and best model.
- CV comparison: stratified vs non-stratified.
- Hyperparameter tuning: GridSearch and RandomizedSearch results + heatmap.
- Saved best model: `outputs/best_rf_model.pkl`.

https://github.com/Jagrit-09/ML-EXP-06