# Customer Churn Prediction

## Project Overview

This project predicts whether a customer is likely to churn (leave a service) using machine learning techniques. The goal is to help businesses identify at-risk customers and take preventive actions.

---

## Objective

* Predict customer churn (Yes/No)
* Identify key factors influencing churn
* Provide actionable business insights

---

## Dataset

* [Telco Customer Churn Dataset (Kaggle)](https://www.kaggle.com/code/basmalaawad/telco-customer-churn-dataset/input)
* Contains customer demographics, account details, and service usage information

---

## Technologies Used

* Python
* Pandas, NumPy
* Scikit-learn
* Matplotlib, Seaborn

---

## Exploratory Data Analysis (EDA)

Key insights:

* Customers with **month-to-month contracts** have higher churn rates
* **Low tenure** customers are more likely to churn
* Higher **monthly charges** are associated with increased churn

---

## Data Preprocessing

* Handled missing values
* Converted categorical variables using one-hot encoding
* Removed irrelevant features (e.g., customerID)
* Balanced dataset using SMOTE

---

## Models Used

* Logistic Regression
* Random Forest Classifier

---

## Model Evaluation

Evaluation metrics used:

* Accuracy
* Precision & Recall
* F1-score
* ROC-AUC Score

Random Forest performed better in identifying churn patterns.

---

## Results

* Achieved strong performance using Random Forest
* Identified important features such as:

  * Tenure
  * Monthly Charges

---

## Business Insights

* Customers on short-term contracts are more likely to leave
* Early-stage customers (low tenure) need more engagement
* Pricing strategies may influence churn

---

## How to Run

1. Clone the repository
2. Install dependencies:

   ```
   pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn
   ```
3. Run the script:

   ```
   python churn.py
   ```

---

## Future Improvements

* Deploy using Streamlit or Flask
* Add real-time prediction system
* Improve model using hyperparameter tuning

---

## Conclusion

This project demonstrates how machine learning can be applied to solve real-world business problems by predicting customer behavior and improving retention strategies.
