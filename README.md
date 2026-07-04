# Simple Linear Regression – Marketing ROI Analysis

## Project Overview
This project analyses a marketing dataset using Python and statsmodels 
to build a Simple Linear Regression model. The analysis covers data 
preparation, variable selection, OLS regression, assumption validation, 
and statistical interpretation to drive business decisions.

The goal is to identify which advertising channel — TV, Radio, or 
Social Media — has the strongest impact on Sales, and translate that 
finding into a clear, actionable ROI recommendation.

---

## Project Tasks Completed
- Loaded and explored the marketing dataset; handled missing values
- Performed Exploratory Data Analysis (EDA) with visualizations
- Identified TV as the independent variable most correlated with Sales
- Built an OLS regression model using statsmodels
- Created diagnostic plots to test Linearity, Normality, and Homoscedasticity
- Interpreted R-squared, coefficients, and p-values in business context
- Formulated a clear ROI-based recommendation for marketing budget allocation

---

## Key Findings
- TV has a near-perfect correlation of 1.00 with Sales
- OLS model R-squared: 0.999 (TV explains 99.9% of Sales variation)
- TV coefficient: 3.56 (every 1 unit increase in TV spend generates 
  approximately $3.56 in Sales)
- All three regression assumptions passed:
  - Linearity confirmed via Residuals vs Fitted plot
  - Normality confirmed via Q-Q plot
  - Homoscedasticity confirmed via Breusch-Pagan test (p = 0.9939)

---

## ROI Recommendation
TV is the strongest predictor of Sales by a significant margin and should 
be prioritised in marketing budget allocation. With a coefficient of 3.56 
and a statistically significant p-value of 0.000, every unit of TV spend 
generates approximately $3.56 in Sales — a clear and reliable return on 
investment.

---

## Dataset
- **File:** Marketing_and_Sales_Data.csv
- **Observations:** 4,572 rows (4,546 after cleaning)
- **Columns:** TV, Radio, Social_Media, Sales

---

## Environment Setup
Install all required libraries with:
pip install pandas seaborn statsmodels matplotlib scipy


---

## How to Run
1. Clone this repository
2. Ensure Marketing_and_Sales_Data.csv is in the same folder 
   as the notebook
3. Open regression_analysis.ipynb in VS Code or Jupyter
4. Run all cells in order from top to bottom

---

## Repository Structure

marketing-roi-regression/
├── regression_analysis.ipynb  # Main analysis notebook
├── Marketing_and_Sales_Data.csv # Raw dataset
└── README.md  # Project documentation


---

## Tools & Libraries
- **Python** — core programming language
- **pandas** — data loading and cleaning
- **seaborn / matplotlib** — data visualizations
- **statsmodels** — OLS regression model and diagnostics
- **scipy** — Q-Q plot for normality testing
