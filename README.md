# Ensemble Learning on Telco Customer Churn Dataset

This project demonstrates various machine learning techniques, with a focus on ensemble learning methods, applied to the Telco Customer Churn dataset.

## Overview

Ensemble learning combines multiple models to improve overall performance, accuracy, and robustness. This notebook explores different ensemble techniques and compares them with individual models.

## Dataset

The dataset used is the **WA_Fn-UseC_-Telco-Customer-Churn.csv** from IBM Watson Analytics. It contains customer information for a telecommunications company, including:

- Demographic data (gender, age, dependents, etc.)
- Service information (phone, internet, streaming services)
- Account details (tenure, contract type, payment method)
- Churn status (target variable)

## Models Covered

### Individual Models
- K-Nearest Neighbors (KNN)
- Decision Tree
- Naive Bayes (Gaussian and Bernoulli)
- Support Vector Machine (SVM)
- Logistic Regression

### Ensemble Models
- **Bagging**: Random Forest
- **Boosting**: AdaBoost, Gradient Boosting, XGBoost

## Key Concepts

- **Bias-Variance Tradeoff**: Understanding how ensemble methods balance bias and variance
- **Bagging**: Reduces variance through bootstrapping
- **Boosting**: Reduces bias by sequential learning and error correction

## Requirements

- Python 3.x
- Jupyter Notebook
- Libraries: pandas, numpy, scikit-learn, xgboost, matplotlib, seaborn

## Installation

```bash
pip install pandas numpy scikit-learn xgboost matplotlib seaborn
```

## Usage

1. Open the `ensemble.ipynb` notebook in Jupyter
2. Run the cells sequentially to:
   - Load and preprocess the data
   - Train individual models
   - Train ensemble models
   - Compare performance metrics

## Results

The notebook provides a comprehensive comparison of all models using metrics like:
- Accuracy
- Precision
- Recall
- F1-Score
- ROC AUC Score

Ensemble methods generally outperform individual models, with boosting techniques often achieving the best results.

## References

- [Bagging Implementation](https://github.com/RiyazAryan/bagging)
- [Scikit-learn Documentation](https://scikit-learn.org/)
- [XGBoost Documentation](https://xgboost.readthedocs.io/)

## License

This project is for educational purposes.