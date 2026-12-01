# Telco Customer Churn Prediction

Predicting which telecom customers will leave, on 7,043 customers (26.5% churned).

## Results

Scores for the churn class on a held-out test set of 1,409 customers:

| Model | Recall | Precision | F1 | Accuracy |
|---|---|---|---|---|
| **Random forest (tuned)** | **0.77** | **0.58** | **0.66** | **0.79** |
| XGBoost (tuned) | 0.76 | 0.55 | 0.64 | 0.77 |
| Logistic regression (balanced) | 0.82 | 0.52 | 0.64 | 0.75 |
| Logistic regression | 0.58 | 0.69 | 0.63 | 0.82 |

I picked the random forest. Balanced logistic regression catches a few more churners, but with more false alarms.

## What drives churn

- Short tenure is the strongest signal.
- Higher monthly charges and month-to-month contracts come next.
- Fiber optic and electronic check customers churn more.

## Run it

```bash
git clone https://github.com/hxxisq/telco-churn-prediction.git
cd telco-churn-prediction
pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
jupyter notebook "Telco Churn EDA.ipynb"
```

The notebook was written in Colab, so change the CSV path in the first cells to `Telco-Customer-Churn.csv`.
