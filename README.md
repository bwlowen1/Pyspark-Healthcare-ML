# Pyspark-Healthcare-ML
Classification and regression models on healthcare datasets using PySpark/Databricks — Random Forest, SHAP, K-Means
Healthcare Predictive Analytics — PySpark/Databricks
Classification and regression modeling across four healthcare datasets using PySpark on Databricks, built for MSBA 693 (PySpark & Machine Learning).
Overview
This project applies supervised and unsupervised machine learning techniques to healthcare data, including patient readmission prediction, disease classification, and cost estimation. Datasets ranged up to 101,000 records.
Models & Techniques

Supervised: Linear Regression, Logistic Regression (L1/L2/Elastic Net), Decision Tree, Random Forest, Gradient Boosting, Multilayer Perceptron (ANN)
Unsupervised: K-Means Clustering with silhouette analysis, FPGrowth Association Rule Mining
Explainability: SHAP values for feature importance and model interpretability
Feature Engineering: One-hot encoding, Pipeline/VectorAssembler, hyperparameter tuning via CrossValidator and ParamGridBuilder

Tools

PySpark (MLlib)
Databricks
Python

Key Results

Compared model performance across accuracy, AUC-ROC, and AUC-PR metrics
Demonstrated that ensemble methods (Random Forest, Gradient Boosting) consistently outperformed single estimators on healthcare classification tasks

Education
M.S. Business Analytics, University of Louisville (2026) | 4.0 GPA
