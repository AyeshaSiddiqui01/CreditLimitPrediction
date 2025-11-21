# Credit Limit Prediction using Machine Learning
# Overview
This project focuses on predicting credit limits for bank customers using historical transaction and demographic data. Multiple machine learning models were tested, including Gradient Boosting, Random Forest, and XGBoost, to evaluate prediction performance and identify important features affecting credit limits.

# Dataset

The dataset contains 10,127 customers with features such as:

# Feature	Description
age	> Customer's age
gender >	Customer's gender (M/F)
dependent_count >	Number of dependents
education_level	> Highest education level
marital_status	> Marital status
estimated_income	> Estimated annual income
months_on_book	> Number of months the account has been active
total_relationship_count >	Number of products the customer has with the bank
months_inactive_12_mon	> Months inactive in last 12 months
total_trans_amount	> Total transaction amount in last 12 months
total_trans_count	> Total transaction count in last 12 months
avg_utilization_ratio	> Credit utilization ratio
credit_limit > Target variable: Credit limit

# Feature Engineering

Additional features were created to improve model performance:

Spending ratio: total_trans_amount / estimated_income

Average transaction amount: total_trans_amount / total_trans_count

Activity score: total_trans_count / months_on_book

Dormancy ratio: months_inactive_12_mon / months_on_book

Utilization × credit limit: avg_utilization_ratio * credit_limit

# Models Tested

Linear Regression

Ridge & Lasso Regression

K-Nearest Neighbors (KNN)

Decision Tree

Random Forest

Gradient Boosting Regressor

XGBoost Regressor

# Model Evaluation Metrics: 

RMSE: Root Mean Squared Error

MAE: Mean Absolute Error

R²: Coefficient of Determination

# Key Insights

Gradient Boosting performed best with R² ≈ 0.839 on test data.

Surprisingly, XGBoost performed slightly worse than Gradient Boosting for this dataset, indicating that model performance depends not only on the algorithm but also on the data characteristics.

<img width="409" height="311" alt="image" src="https://github.com/user-attachments/assets/53cfe76f-2dec-40be-8abb-56d8b02eb518" />


 # Top Features influencing credit limit:

avg_utilization_ratio

util_credit

age

dependent_count

gender_M

Outliers in credit limit were identified, but removing them did not significantly improve model performance.

# Conclusion

This project demonstrates:

Effective feature engineering can significantly improve predictions.

Gradient Boosting can outperform XGBoost on certain datasets.

Understanding the data and its distribution is key to model selection.
