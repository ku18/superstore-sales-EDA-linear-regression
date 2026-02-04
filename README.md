# Superstore Sales Prediction using Linear Regression

## Overview
This project performs an end-to-end exploratory data analysis and linear regression modeling on the Superstore sales dataset to understand key drivers of order-level sales and evaluate the suitability of linear models for retail data.

## Key Objectives
- Analyze the distribution and structure of sales data
- Handle extreme skewness using log transformation
- Engineer meaningful features such as shipping delay
- Build an interpretable linear regression model
- Diagnose model assumptions using residual analysis

## Dataset
The dataset contains order-level sales information including:
- Product category and sub-category
- Geographic region and state
- Shipping mode and delivery timing
- Temporal features (year, month)

## Methodology
1. Data Cleaning and Preparation
2. Exploratory Data Analysis (EDA)
3. Feature Engineering (Shipping Delay)
4. One-Hot Encoding of Categorical Variables
5. Log-Transformation of Target Variable
6. Linear Regression Modeling
7. Model Diagnostics and Interpretation

## Results
- R² Score (log-sales): ~0.45
- Residuals approximately normally distributed
- Presence of heteroscedasticity at higher sales values
- Product sub-category identified as the strongest driver of sales

## Key Insights
- Linear regression captures overall sales trends but struggles with extreme high-value orders
- Product-related features explain more variance than geographic or shipping features
- The model serves as a strong interpretable baseline for further non-linear modeling

## Next Steps
- Apply tree-based models (Random Forest, Gradient Boosting)
- Compare performance against linear regression
- Incorporate additional features such as quantity and discount if available

## Author
Kushagra Goyal
