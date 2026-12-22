# Machine Learning Practice Projects

Six notebooks using scikit-learn on tabular data.

| Notebook | Model | Result |
|---|---|---|
| `Breast_Cancer_LogisticRegression` | Logistic regression | 98.2% test accuracy |
| `Loan_Prediction_Problem_DecisionTree` | Decision tree | 85.1% test accuracy |
| `Placement_Prediction_LogisticRegression` | Logistic regression | 79.4% test accuracy |
| `Student_Exam_Performance_LinearRegression` | Linear regression | 0.74 test R² |
| `house_price_prediction_LinearRegression` | Linear regression | 0.65 training R² (test score not recorded) |
| `Customer_Churn_RandomForest` | Random forest | 99.9% training accuracy (test score not recorded, likely much lower) |

## Run

The notebooks were written in Google Colab. Datasets are not included: upload the CSV each notebook reads to `/content/`, or change the path.

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```
