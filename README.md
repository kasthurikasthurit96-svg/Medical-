### Medical Insurance Cost Analysis and Prediction System

## Abstract

Health insurance companies manage large amounts of customer information, including age, gender, BMI, number of children, smoking habits, region, and insurance charges. Estimating insurance premiums manually is difficult and may lead to inaccurate premium calculations, poor risk assessment, and inefficient decision-making. This project aims to analyze medical insurance data using Exploratory Data Analysis (EDA) and Machine Learning techniques. Linear Regression, Multiple Linear Regression, and Logistic Regression models are used to predict insurance costs and classify customers based on risk levels. Interactive visualizations and dashboards help insurance providers understand customer behavior and make data-driven decisions.

## Introduction

Medical insurance plays a vital role in protecting individuals from healthcare expenses. Insurance companies must accurately estimate premiums to maintain profitability while ensuring fairness to customers. Various factors such as age, BMI, smoking status, and family size significantly influence medical costs.

This project uses the Medical Cost Personal Dataset from Kaggle to analyze customer information and predict insurance charges. The system automates insurance cost estimation and risk classification using machine learning techniques.

## Problem Statement

Health insurance companies collect large volumes of customer data, including age, gender, body mass index (BMI), number of children, smoking habits, region, and insurance charges. Analyzing this information manually to estimate insurance costs and identify high-risk customers is difficult, time-consuming, and prone to errors.

Incorrect premium estimation can result in:

* Financial losses for insurance companies
* Unfair premium charges for customers
* Poor risk assessment and policy planning
* Inefficient decision-making in the insurance sector

Therefore, an automated system is required to analyze customer information, identify factors affecting insurance costs, and predict future insurance charges.

## Objectives

1. Perform Exploratory Data Analysis (EDA)
2. Analyze factors affecting insurance charges
3. Build Linear Regression models for prediction
4. Build Multiple Linear Regression models using multiple features
5. Classify customers using Logistic Regression
6. Identify high-risk customers
7. Create interactive dashboards for business insights
8. Support data-driven premium estimation

Features:

* age : Age of customer
* sex : Gender
* bmi : Body Mass Index
* children : Number of dependents
* smoker : Smoking status
* region : Residential region
* charges : Medical insurance charges

Number of Records: 1338

Number of Features: 7

## Methodology

### Phase 1: Data Collection

The insurance dataset is loaded from Kaggle. Dataset structure and features are examined to understand customer demographics and insurance information.

### Phase 2: Data Cleaning and Preprocessing

The following preprocessing operations are performed:

* Missing value detection
* Duplicate removal
* Data type verification
* Label Encoding of categorical variables
* Feature preparation for machine learning

### Phase 3: Exploratory Data Analysis

EDA helps understand customer characteristics and insurance charge patterns.

Analysis includes:

* Average age
* Average BMI
* Average insurance charges
* Average number of children

Group-based comparisons:

* Smokers vs Non-Smokers
* Male vs Female
* Different Regions
* Different BMI Categories

### Phase 4: Visualization

Several visualizations are created:
* Histograms
  
  <img width="695" height="470" alt="image" src="https://github.com/user-attachments/assets/a08a38ec-bae4-42f4-9186-2db660bf22e4" />
  <img width="695" height="470" alt="image" src="https://github.com/user-attachments/assets/0ed50bb8-4f7b-4877-b24a-53fa8be55890" />
  <img width="695" height="470" alt="image" src="https://github.com/user-attachments/assets/54be8703-0e8b-4a34-a7ff-46c0d153527d" />

* Scatter Plots
  
 <img width="713" height="470" alt="image" src="https://github.com/user-attachments/assets/8f1277c9-3103-4f4b-9f89-6b8856cf2b98" />
 <img width="713" height="470" alt="image" src="https://github.com/user-attachments/assets/7254d253-4282-488a-8761-ca0eadfd9dc9" />

* Box Plots
  
  <img width="713" height="470" alt="image" src="https://github.com/user-attachments/assets/e85df7e5-2c01-4006-8817-ea6a0d56628f" />
  <img width="713" height="470" alt="image" src="https://github.com/user-attachments/assets/90c98bc6-7397-4f72-8ddf-39a39e551437" />

* Pie Charts
  
  <img width="1582" height="535" alt="image" src="https://github.com/user-attachments/assets/abec77f0-38b4-44d7-8c7d-d29cf63da030" />
  <img width="1600" height="531" alt="image" src="https://github.com/user-attachments/assets/ccd145fb-a8d7-4c07-b3fc-1d380ed8441a" />

* Correlation Heatmaps
  
  <img width="625" height="528" alt="image" src="https://github.com/user-attachments/assets/35792ba5-7df8-43d3-b867-40aaa837880f" />

* Bar Charts
  
  <img width="1632" height="562" alt="image" src="https://github.com/user-attachments/assets/fdc3fb86-1e5f-4877-b880-d5647d7f159b" />

These visualizations reveal relationships between variables and insurance costs.

## Machine Learning Models

### Linear Regression

Objective:

Predict insurance charges using age as the independent variable.

Independent Variable:

* age

Dependent Variable:

* charges

Evaluation Metrics:

R2 Score : 0.09513000782072023
MAE : 9657.78934976123
MSE : 166275348.23176482
RMSE : 12894.779883028823

### Multiple Linear Regression

Objective:

Predict insurance charges using multiple customer attributes.

Independent Variables:

* age
* bmi
* children
* smoker

Dependent Variable:

* charges

Evaluation Metrics:

* R² Score
* MAE
* MSE
* RMSE

### Logistic Regression

Objective:

Classify customers as High Cost or Low Cost.

Target Variable:

insurance_category

* 0 = Low Cost Customer
* 1 = High Cost Customer

Evaluation Metrics:

* Accuracy
* Confusion Matrix
* Precision
* Recall
* F1-Score

## Risk Analysis

Customers are categorized into:

### Low Cost Customers

Customers with lower medical expenses and insurance claims.

### Medium Cost Customers

Customers with moderate insurance expenses.

### High Cost Customers

Customers likely to generate high medical expenses and insurance claims.

Risk analysis helps insurance companies identify potential high-cost policyholders.

## Dashboard Development

Interactive dashboards are created using Plotly.

Dashboard Components:

* Insurance Charges Distribution
* Age vs Charges
* BMI vs Charges
* Smoker vs Non-Smoker Comparison
* Region-wise Analysis
* Gender-wise Analysis
* Correlation Heatmap
* Risk Category Distribution

Interactive Filters:

* Age
* Gender
* Region
* Smoker Status
* Number of Children

## Results and Findings

The analysis reveals that:

1. Smoking has the strongest impact on insurance charges.
2. Older individuals generally incur higher insurance costs.
3. Higher BMI values are associated with increased medical expenses.
4. Multiple Linear Regression performs better than Simple Linear Regression.
5. Logistic Regression effectively classifies high-risk customers.
6. Dashboard visualizations provide valuable business insights.

## Advantages

* Automated premium estimation
* Better risk assessment
* Reduced manual effort
* Improved decision-making
* Data-driven insurance planning
  
## Conclusion

The Medical Insurance Cost Analysis and Prediction System successfully analyzes customer insurance data and predicts insurance charges using machine 
learning techniques. Exploratory Data Analysis helps identify major factors influencing medical costs, while regression models provide accurate charge 
predictions. Logistic Regression effectively classifies customers into risk categories. The interactive dashboard enhances visualization and decision-making.
This project can support insurance companies in premium estimation, customer risk assessment, and strategic policy planning.
