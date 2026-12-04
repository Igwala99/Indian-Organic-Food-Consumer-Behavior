# Indian Organic Food Consumer Behavior

<img width="608" height="328" alt="Organic Foods" src="https://github.com/user-attachments/assets/a36caee4-a287-4aae-9fc7-d7235b84b824" />

## 1. Project Overview
This project analyses consumer behaviour towards organic food in India using a dataset of 500 observations. It examines demographic, economic and behavioural characteristics associated with organic food purchase intention and weekly spending.

## 2. Objectives
- Identify characteristics associated with organic food purchase intention.
- Examine the relationship between monthly income and weekly organic food spending.
- Investigate health and environmental awareness.
- Assess price sensitivity and purchase intention.
- Examine distance to stores and consumer spending.
- Identify potential customer segments for targeted marketing.

## 3. Dataset Description
| Item | Description |
|---|---|
| Dataset | Indian Organic Food Consumer Dataset |
| Sample size | 500 observations |
| Dependent variables | Purchase_Intent; Weekly_Organic_Spend |
| Independent variables | Monthly_Income; Health_Score; Env_Awareness; Price_Sensitivity; Distance to Store |
| Tools | Excel and Power BI |

## 4. Correlation Matrix
The following matrix presents the available correlation results.

| Variable | Weekly Spend | Monthly Income | Health Score | Environmental Awareness |
|---|---:|---:|---:|---:|
| Weekly Spend | 1.0000 | 0.0263 | -0.0039 | -0.0532 |
| Monthly Income | 0.0263 | 1.0000 | -0.0292 | 0.0077 |
| Health Score | -0.0039 | -0.0292 | 1.0000 | 0.0265 |
| Environmental Awareness | -0.0532 | 0.0077 | 0.0265 | 1.0000 |

### Correlation Interpretation
- Monthly income has a very weak positive correlation with weekly organic food spending (r = 0.0263).
- Health awareness has a negligible negative correlation with spending (r = -0.0039).
- Environmental awareness has a very weak negative correlation with spending (r = -0.0532).
- The results indicate that these variables have almost no linear relationship with weekly organic food spending in this sample.

### Additional Correlation: Price Sensitivity and Purchase Intention

| Variable | Price Sensitivity | Purchase Intent |
|---|---:|---:|
| Price Sensitivity | 1.0000 | -0.1260 |
| Purchase Intent | -0.1260 | 1.0000 |

Interpretation: Price sensitivity has a weak negative relationship with purchase intention. Higher price sensitivity is associated with slightly lower purchase intention, although the relationship is weak.

## 5. Multiple Linear Regression Analysis

### Research Question
Which consumer characteristics help explain weekly organic food spending?

### Regression Model
Dependent variable (Y): Weekly_Organic_Spend

Independent variables (X): The selected consumer characteristics included in the multiple regression model, to be confirmed from the original Excel output.

General regression equation:

Weekly_Organic_Spend = β0 + β1(Monthly_Income) + β2(Health_Score) + β3(Env_Awareness) + ... + ε

### Regression Statistics

| Statistic | Result |
|---|---:|
| Multiple R | 0.053211261 |
| R Square | 0.002831438 |
| Adjusted R Square | -0.001181312 |
| Standard Error | 221.5809535 |
| Observations | 500 |

### Regression Interpretation
1. Multiple R of 0.0532 indicates a very weak relationship between the observed and predicted spending values.
2. R Square of 0.002831 indicates that the model explains approximately 0.28% of the variation in weekly organic food spending.
3. Adjusted R Square of -0.00118 indicates that the model has very limited explanatory power after adjusting for the number of predictors.
4. Standard Error of 221.58 represents the residual prediction error in the units of weekly spending.
5. The sample contains 500 observations.

Overall, the regression model has very low explanatory power. The selected predictors do not explain much of the variation in weekly organic food expenditure.

Note: Individual predictor significance and overall model significance require the regression coefficient table, p-values and ANOVA F-test.

## 6. Regression Performance Chart

The model explains approximately 0.28% of the variation in weekly spending.

| Measure | Percentage |
|---|---:|
| R Square | 0.2831% |
| Unexplained variation | 99.7169% |

## 7. Major Findings

| Research area | Finding |
|---|---|
| Income and spending | Very weak positive relationship |
| Health awareness | Negligible relationship |
| Environmental awareness | Very weak negative relationship |
| Price sensitivity | Weak negative relationship with purchase intention |
| Distance to store | Negligible negative relationship with spending |
| Multiple regression | Very low explanatory power |

## 8. Business Recommendations
- Consider affordable pricing strategies to address price sensitivity.
- Improve consumer education on the benefits of organic food.
- Investigate additional factors influencing purchase intention and spending.
- Improve access to organic food through physical and online distribution.
- Use customer segmentation to develop targeted marketing campaigns.
- Collect additional consumer data to improve future predictive models.

## 9. Project Limitations
- The study uses 500 observations.
- Correlation does not establish causation.
- The multiple regression model has low explanatory power.
- The statistical significance of individual predictors must be assessed using p-values.
- Additional variables may be needed to explain organic food purchasing behaviour.

## 10. Tools and Technologies
- Microsoft Excel
- Microsoft Power BI
- Pivot Tables
- Correlation Analysis
- Multiple Linear Regression
- Data Visualisation

## 11. Conclusion
The project demonstrates the application of statistical analysis and data visualisation in understanding organic food consumer behaviour in India. The correlation and regression results indicate that the selected variables have weak relationships with weekly organic food spending. Price sensitivity also shows a weak negative relationship with purchase intention.

The findings provide a foundation for further research, consumer segmentation and evidence-based marketing decisions.

## 12. Author and Project Information
Project: Indian Organic Food Consumer Analytics
Dataset Size: 500 observations
Tools: Microsoft Excel and Power BI
Focus: Consumer Behaviour, Purchase Intention and Organic Food Spending
If you want to collaborate with me on furthering the data analysis objectives, you can reach me via [igwaladaniel@yahoo.com] or [igwaladaniel@gmail.com] or [https://web.facebook.com/igwala.daniel1]
