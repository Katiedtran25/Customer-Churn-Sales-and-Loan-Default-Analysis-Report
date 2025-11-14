Customer Churn, Sales, and Loan Default Analysis Report
Using Python, Power BI, Linear Regression, and Random Forest Models
________________________________________
1.	Introduction
 
This report presents an end-to-end analysis of customer churn, sales behavior, and loan default risk using a combination of Python for data cleaning, Power BI for visualization, and Machine Learning models for prediction.
The project explores key financial and behavioral factors such as seasonality, gender, income, loan amounts, marketing spend, credit scores, and default history. The goal is to understand customer behavior, identify churn drivers, evaluate sales predictors, and assess loan default risks using interpretable, data-driven insights.

________________________________________
2. Data Preparation
 
Tools Used
•	Python (Pandas, NumPy, Scikit-learn): Data cleaning, preprocessing, modeling
•	Power BI: Dashboards and visual analytics
•	Machine Learning Models: Linear Regression, Random Forest Classifier
Data Cleaning in Python
•	Handled missing values and incorrect data types
•	Normalized key numeric fields
•	Encoded categorical variables (gender, seasonality)
•	Prepared datasets for both regression and classification tasks
________________________________________
3. Customer Churn Analysis (Power BI)
 
Overview
This section analyzes how demographic, financial, and behavioral factors influence customer churn. Power BI visualizations were used to explore seasonality, gender, income groups, loan behavior, and default history.
________________________________________
3.1 Seasonality Impact
•	Medium seasonality shows the highest sales and income, indicating stronger customer activity.
•	Despite high marketing spend during peak seasons, churn does not decrease—suggesting that marketing alone is not an effective retention strategy.
•	High-season periods show higher churn, revealing potential dissatisfaction or unmet expectations during promotional campaigns.
________________________________________
3.2 Gender Analysis
•	Male customers show slightly higher churn and sales compared to females.
•	Default and previous default rates are similar between genders.
•	This indicates that gender is not a meaningful predictor of churn or credit risk.
________________________________________
3.3 Income and Loan Behavior

•	Higher-income customers tend to take larger loan amounts, but churn remains unexpectedly high among them.
•	A moderate correlation exists between income and credit score—indicating financial stability reduces default risk.
•	However, higher financial literacy may also increase churn, as these customers may switch providers for better offers.
________________________________________
3.4 Default and Credit Score Correlation
•	Customers with higher default rates also have higher churn, confirming financial distress as a major churn driver.
•	Previous defaults show no major difference across genders, again proving gender is not a predictive factor.
________________________________________
4. Sales and Loan Default Machine Learning Analysis
 
4.1 Linear Regression – Sales Prediction
Model Features:
•	Marketing Spend
•	Seasonality
Performance Metrics:
•	MSE: 838,490,792.35
•	RMSE: 28,956.71
•	R² Score: -0.018
Interpretation:
•	A negative R² score indicates the model performs worse than simply predicting the average sales—showing the features explain almost no variance.
•	Marketing spend has a very small positive effect, while seasonality shows slightly stronger influence.
•	Scatter plots show no meaningful relationship between marketing spend and sales.
Conclusion:
Sales cannot be predicted using only Marketing Spend and Seasonality. Additional variables are required.
________________________________________
4.2 Random Forest Classifier – Sales Forecast / Loan Default
 
Sales Classification Results
•	Accuracy: 82%
•	Model predicted all samples as class ‘0’ (majority class).
•	Precision/Recall for class ‘1’: 0.00 → model fails to detect positive outcomes.
Issue:
The model suffers from class imbalance, causing it to ignore minority classes completely.
________________________________________
Loan Default Prediction Results
Features Used:
•	Income
•	Loan Amount
•	Credit Score
Model: RandomForestClassifier (n=100)
Findings:
•	Model delivered stable predictions for loan default classification.
•	Feature importance ranking:
1.	Credit Score
2.	Income
3.	Loan Amount
These indicators strongly influence whether a customer is likely to default.
________________________________________
5. Key Insights
Churn Drivers
•	Strongly influenced by:
o	Seasonality
o	Income Level
o	Default / Previous Default history
•	Marketing spend does not effectively reduce churn.
Sales Predictors
•	Marketing Spend and Seasonality are not sufficient explanatory variables.
•	The regression model performs poorly → additional predictors needed.
Loan Default Risk
•	Credit Score and Income are the strongest indicators.
•	Customers with strong financial profiles are low risk for loan approval.
________________________________________
6. Recommendations
For Reducing Customer Churn
•	Target financially at-risk customers with personalized support programs.
•	Shift focus from seasonal marketing to retention-focused engagement.
•	Incorporate behavioral metrics (usage frequency, customer complaints) for better churn prediction.
For Improving Sales Prediction
•	Add more relevant features:
o	Customer demographics
o	Product categories
o	Transaction history
o	Discounts/promotions
•	Use more advanced models such as Gradient Boosting or XGBoost.
For Better Loan Default Models
•	Apply SMOTE or undersampling to balance classes.
•	Consider credit history length, employment status, and debt-to-income ratio for improved accuracy.
________________________________________
7. Conclusion
This project demonstrates how combining Python data preprocessing, Power BI visualization, and machine learning modeling provides a multi-dimensional understanding of customer churn, sales trends, and loan default risk.
Key outcomes:
•	Seasonality, income, and default history drive churn.
•	Marketing alone does not reduce customer attrition.
•	Linear Regression is not suitable for sales prediction with the given features.
•	Random Forest models effectively highlight key factors for loan default risk.
The analysis provides actionable insights for improving customer retention, enhancing risk assessment, and guiding more data-driven business decisions.

