Task 1: Label and Data Leakage
Label: The column repeat_purchase_flag is the label because it represents the specific target outcome the model is trying to predict.
Data Leakage: Including discount_used_on_repeat_order would cause leakage because this information is only generated after a repeat purchase has already occurred, giving the model "future" information it wouldn't have at the time of prediction.
Task 2: Critical Pre-Modeling Steps
Exploratory Data Analysis (EDA): This helps you understand the distribution of your data and identify outliers or missing values that could skew your results.
Feature Engineering & Scaling: Creating new indicators (like "is_weekend_shopper") or scaling numerical values ensures that the model treats different units of measurement (like INR vs. days) fairly and can find meaningful patterns.

