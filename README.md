
# INDIAN ORGANIC FOOD CONSUMER ANALYSIS
### Excel Data Analytics Project

<img width="608" height="328" alt="Organic Foods" src="https://github.com/user-attachments/assets/a36caee4-a287-4aae-9fc7-d7235b84b824" />

**Author:** IGWALA CHUKWUNWEIKE DANIEL  
**Tool:** Microsoft Excel  
**Dataset:** Indian Organic Food Dataset  
**Sample Size:** 500 Respondents  
**Project Type:** Data Analysis and Business Intelligence

---

## 1. Project Overview

This project analyses consumer characteristics, purchasing behaviour and factors associated with organic food purchase intention and weekly organic food expenditure.

The analysis uses Excel data analytics techniques to identify consumer patterns, examine relationships between variables and generate business recommendations for organic food retailers and marketers.

The project focuses on understanding how demographic, socioeconomic, psychological and lifestyle characteristics relate to organic food consumption.

## 2. Project Objectives

The main objectives are to:

- Identify consumer characteristics associated with organic food purchase intention.
- Examine factors associated with higher weekly organic food spending.
- Determine whether monthly income influences organic food expenditure.
- Investigate the relationship between health awareness and environmental awareness and organic food behaviour.
- Examine the relationship between price sensitivity and purchase intention.
- Determine whether city tier influences organic food purchasing behaviour.
- Investigate whether online grocery shoppers are more likely to purchase organic products.
- Identify potential customer segments for targeted marketing.

## 3. Dataset Description

The dataset contains information from 500 respondents and covers demographic, economic, behavioural and lifestyle characteristics.

### Key variables

| Variable | Description |
|---|---|
| Respondents_ID | Unique respondent identifier |
| Age | Age of respondents |
| Gender | Gender category |
| Education | Educational qualification |
| Monthly_Income | Monthly income |
| Income_Category | Income classification |
| Weekly_Organic_Spend | Weekly organic food expenditure |
| Health_Score | Health awareness score |
| Env_Awareness | Environmental awareness score |
| Price_Sensitivity | Price sensitivity score |
| Purchase_Intent | Organic food purchase intention |
| Distance_to_Store | Distance to organic food store |
| Household_Size | Number of household members |
| City_Tier | Classification of city |
| Region | Geographical region |
| Buys_Online_Groceries | Online grocery shopping behaviour |
| Follows_Nutrition_Content2 | Nutrition content following behaviour |

Other variables include marital status, number of cars, daily screen time, annual vacations, electricity bill, favourite cuisine and morning-person preference.

## 4. Tools and Techniques Used

The following Excel analytical techniques were applied:

1. **Data Cleaning:** Organising the dataset, checking variables and preparing data for analysis.
2. **IF Functions:** Creating income and distance categories.
3. **Pivot Tables:** Summarising consumer characteristics and purchase intention.
4. **Pivot Charts:** Presenting purchasing patterns visually.
5. **Slicers:** Supporting interactive exploration of consumer segments.
6. **Correlation Analysis:** Measuring relationships between numerical variables.
7. **Multiple Linear Regression:** Examining the combined relationship between selected independent variables and weekly organic food spending.
8. **Data Visualisation:** Presenting findings through charts and an interactive dashboard.

## 5. Business Questions

The project addresses the following business questions:

1. Which consumer characteristics are associated with organic food purchase intention?
2. What factors are associated with higher weekly organic food spending?
3. Does monthly income influence organic food spending?
4. How do health awareness and environmental awareness relate to organic food behaviour?
5. Does price sensitivity affect organic food purchase intention?
6. Does city tier influence organic food purchasing behaviour?
7. Are online grocery shoppers more likely to purchase organic products?
8. Does following nutrition content relate to organic food purchasing?
9. How does distance to the store affect consumer behaviour?
10. Which customer segments could be relevant for targeted marketing?

## 6. Pivot Table Analysis

Pivot tables were used to examine purchasing behaviour across different consumer characteristics.

The analysis includes:

- Gender and purchase intention.
- Educational qualification.
- Income category.
- Health awareness.
- Marital status.
- Household size.
- Geographical region.
- Transportation preferences.
- Favourite cuisine.
- Morning-person preference.
- City tier and average weekly organic food expenditure.
- Online grocery shopping behaviour.

### Key Pivot Table Findings

- Out of 500 respondents, 429 indicated positive organic food purchase intention.
- Male respondents recorded 214 positive purchase intentions, while female respondents recorded 204.
- Married consumers represented the largest marital-status segment.
- Tier-2 cities recorded the highest average weekly organic food spending.
- Online grocery shoppers also demonstrated substantial positive purchase intention.

## 7. Correlation Analysis

A correlation matrix was developed to examine the relationships between weekly organic food expenditure and selected independent variables.

### Correlation Matrix

| Variables | Correlation with Weekly Organic Spend |
|---|---:|
| Monthly Income | 0.026279 |
| Health Score | -0.003868 |
| Environmental Awareness | -0.053154 |
| Price Sensitivity | -0.004860 |
| Age | 0.003640 |
| Distance to Store | -0.004381 |

### Interpretation

- Monthly income has a very weak positive relationship with weekly organic food spending.
- Health awareness has an almost negligible negative relationship with spending.
- Environmental awareness has a weak negative relationship with spending.
- Price sensitivity has an almost negligible negative relationship with spending.
- Age has an almost negligible positive relationship with spending.
- Distance to the store has an almost negligible negative relationship with spending.

Overall, the correlation results indicate that the selected variables have very weak linear relationships with weekly organic food expenditure.

## 8. Multiple Linear Regression Analysis

Multiple linear regression was used to examine the combined association between selected independent variables and weekly organic food spending.

### Dependent Variable

`Weekly_Organic_Spend`

### Independent Variables

- Monthly_Income
- Health_Score
- Env_Awareness
- Price_Sensitivity
- Age
- Distance_to_Store

### Regression Results

| Regression Statistic | Result |
|---|---:|
| Multiple R | 0.059921 |
| R Square | 0.003591 |
| Adjusted R Square | -0.008536 |
| Standard Error | 222.393344 |
| Observations | 500 |
| F-statistic | 0.296089 |
| Significance F | 0.938737 |

### Interpretation

The R-squared value of 0.003591 indicates that the regression model explains approximately 0.36% of the variation in weekly organic food spending.

The adjusted R-squared is negative, suggesting that the selected predictors do not improve the explanatory performance of the model sufficiently.

The overall model is not statistically significant at the 5% significance level (p = 0.938737).

Therefore, the selected independent variables do not provide sufficient statistical evidence of a meaningful combined linear relationship with weekly organic food expenditure in this sample.

## 9. Key Project Findings

1. Organic food purchase intention is generally positive, with 85.8% of respondents indicating an intention to purchase.
2. Consumer purchasing intention is positive across the gender categories represented in the dataset.
3. Tier-2 cities record the highest average weekly organic food spending.
4. Online and non-online grocery shoppers both represent substantial potential customer segments.
5. Monthly income has a very weak positive correlation with weekly organic food expenditure.
6. Environmental awareness has a weak negative correlation with weekly organic food expenditure.
7. The multiple regression model has very low explanatory power.

## 10. Business Recommendations

Based on the findings, the following recommendations are proposed:

- **Customer Segmentation:** Develop marketing strategies that address different consumer demographics and purchasing preferences.
- **Affordable Pricing:** Introduce different product sizes and price points to accommodate consumers across income categories.
- **Health and Environmental Education:** Communicate the nutritional, health and environmental benefits of organic products.
- **Geographical Marketing:** Consider Tier-2 cities as potential priority markets while maintaining coverage across other city tiers.
- **Digital Marketing:** Strengthen online visibility through e-commerce platforms and social media campaigns.
- **Retail Accessibility:** Improve product availability and distribution channels to reach different consumer groups.
- **Further Research:** Investigate additional explanatory variables because the current regression model explains only a very small proportion of spending variation.

## 11. Project Limitations

- The analysis is based on 500 respondents.
- Correlation does not establish causation.
- The regression model has low explanatory power.
- The findings describe the available sample and should not automatically be generalised to all organic food consumers.
- Additional variables and alternative statistical models may be needed to explain organic food expenditure more effectively.

## 12. Conclusion

This project demonstrates how Microsoft Excel can be used to analyse organic food consumer behaviour through data cleaning, pivot tables, correlation analysis, multiple linear regression and visualisation.

The results indicate generally positive organic food purchase intention among respondents. However, the selected numerical variables have weak relationships with weekly organic food expenditure, and the regression model has limited explanatory power.

The findings provide useful insights for consumer segmentation, marketing strategy, product pricing and business decision-making in the organic food market.

## 13. Repository Structure

```text
Indian-Organic-Food-Analysis/
│
├── README.md
│
├── IGWALA CHUKWUNWEIKE DANIEL.xlsx
│
├── Analysis/
│   ├── Data_Cleaning
│   ├── Pivot_Table_Analysis
│   ├── Correlation_Analysis
│   └── Multiple_Linear_Regression
│
└── Dashboard/
    └── Excel_Dashboard
```

## 14. Skills Demonstrated

- Microsoft Excel
- Data Cleaning and Preparation
- Data Analysis
- Pivot Tables and Pivot Charts
- Correlation Analysis
- Multiple Linear Regression
- Data Visualisation
- Interactive Dashboard Development
- Business Intelligence
- Statistical Interpretation
- Business Recommendations

---

**Project Author:** IGWALA CHUKWUNWEIKE DANIEL

**Project Focus:** Indian Organic Food Consumer Behaviour and Purchasing Analysis.




