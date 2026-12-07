Customer Transaction Prediction

Project Overview

This project focuses on predicting whether a customer will make a future transaction using Machine Learning classification algorithms.

The project uses an anonymized banking dataset containing 200 numerical feature columns, an ID column, and a target variable.

Domain

Banking

Problem Statement

The objective is to build a Machine Learning model that predicts whether a customer will make a future transaction.

- 0 – Customer will not make a transaction.
- 1 – Customer will make a transaction.

Dataset Description

- Dataset: Customer Transaction Prediction
- Dataset contains 200 anonymous feature columns.
- "ID_code": Unique customer identifier.
- "target": Transaction indicator (0 or 1).

Dataset source: "Download Customer Transaction Dataset" (https://d3ilbtxij3aepc.cloudfront.net/projects/CDS-Capstone-Projects/PRCP-1003-CustTransPred.zip)

Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

Machine Learning Models

The following classification algorithms were implemented:

1. Logistic Regression
2. Random Forest Classifier
3. Decision Tree Classifier

Model Performance Comparison

Model| Accuracy| Precision| Recall| F1 Score
Logistic Regression| 78.10%| 28.35%| 77.19%| 41.47%
Random Forest| 83.48%| 28.85%| 43.88%| 34.81%
Decision Tree| 70.81%| 16.61%| 47.36%| 24.59%

Best Model

Logistic Regression was selected as the best-performing model based on its F1 Score and Recall among the three evaluated models.

The model achieved:

- Accuracy: 78.10%
- Precision: 28.35%
- Recall: 77.19%
- F1 Score: 41.47%

Further validation and optimization are required before production deployment.

Project Files

- "Customer_Transaction_Prediction.ipynb" – Complete project notebook.
- "best_customer_transaction_model.pkl" – Saved Logistic Regression model.
- "Customer_Transaction_Predictions.csv" – Actual and predicted test results.
- "README.md" – Project documentation.

Challenges Faced

- Handling a large dataset with anonymous feature columns.
- Managing class imbalance in the target variable.
- Reducing model training time.
- Comparing multiple classification algorithms.
- Evaluating models using suitable performance metrics.

Conclusion

This project demonstrates the application of Machine Learning classification algorithms to predict customer transactions.

Three models were evaluated, and Logistic Regression achieved the best F1 Score and Recall among the tested models.

Author

Data Science Intern
