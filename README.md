# Marketing ROI Analysis – Simple Linear Regression

## Project Overview
This project analyses a marketing dataset to determine which advertising 
channel (TV, Radio, or Social Media) best predicts Sales using 
Simple Linear Regression with statsmodels OLS.

## Key Findings
- TV has a near-perfect correlation of 1.00 with Sales
- OLS model R-squared: 0.999
- TV coefficient: 3.56 (every $1 of TV spend generates $3.56 in Sales)
- All regression assumptions (linearity, normality, homoscedasticity) confirmed

## Environment Setup
Install required libraries:
pip install pandas seaborn statsmodels matplotlib scipy

## How to Run
1. Clone this repository
2. Open regression_analysis.ipynb in VS Code or Jupyter
3. Run all cells in order

## Dataset
Marketing_and_Sales_Data.csv — 4,572 observations across TV, Radio, 
Social Media spend and Sales revenue.