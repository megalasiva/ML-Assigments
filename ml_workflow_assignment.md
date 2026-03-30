Task 1: Identifying the Label and Data Leakage
1. Identify the Label (Target Variable)
Column: repeat_purchase_flag
Justification: This is the specific outcome we want to predict (whether a customer makes a repeat purchase or not).

2. Identify Data Leakage
Column: discount_used_on_repeat_order
Justification: This feature contains information about the future repeat order that wouldn't be known at the time of prediction, as it only exists if the repeat purchase has already occurred.


Task 2: Necessary Steps Before Training
Before jumping into a complex model like Gradient Boosting, these two steps are essential:

1. Exploratory Data Analysis (EDA)
Why it matters: EDA helps you understand the distribution of your data, find missing values, and identify outliers that could negatively impact model performance.

2. Baseline Modeling (Simple Model)
Why it matters: Starting with a simple model (like Logistic Regression) provides a performance benchmark to see if a complex model is actually necessary or significantly better.