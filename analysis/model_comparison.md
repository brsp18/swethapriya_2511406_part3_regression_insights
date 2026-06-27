
## Regression Model Comparison

Two regression models were developed:

1. Simple Linear Regression : monthly_sales vs. marketing-spend
2. Multiple Linear Regression :  monthly_sales vs. marketing-spend, footfall, and average_ discount-per

| Model Name | Simple Regression Model | Multiple Regression Model |
|------------|-------------------------|---------------------------|
| **Dependent Variable** | monthly_sales | marketing-spend |
| **Independent Variable(s)** | monthly_sales | marketing-spend, footfall, and average_ discount-per|
| **R²** | 0.167 | **0.785** |
| **Adjusted R²** | 0.165 | **0.783** |
| **Significant Variables** | Marketing Spend (p < 0.001) | Marketing Spend (p < 0.001), Footfall (p < 0.001), Average Discount % (p = 0.027) |
| **Business Usefulness** | Helps understand the impact of marketing spend on monthly sales. Suitable when analyzing a single predictor. | Provides a comprehensive understanding of the combined effects of marketing spend, footfall, and average discount percentage on monthly sales. |
| **Limitations** | Explains only 16.7% of the variation in monthly sales and ignores other influencing factors. | Although it explains 78.5% of the variation in monthly sales, it does not include variables such as inventory availability, staff count, store type, region, and holidays. |
| **Recommended Model** | No | **Yes** |


NOTES:
1. The multiple regression model provides a substantially better explanation of monthly sales than the simple regression model. 
2. Marketing spend, footfall, and average discount percentage were all statistically significant predictors, making the multiple regression model the preferred approach for supporting business decision-making. 
3. The multiple regression model explains approximately 78.5% of the variation in monthly sales, compared with 16.7% for the simple regression model.