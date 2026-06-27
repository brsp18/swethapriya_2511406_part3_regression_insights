

# Task 3: Create Dummy Variables

In the given dataset only two categorical variables were identified: region and store_type.

Region:
1. The variable Region has four distinct categories.
2. So three dummy variables were created: North, South, and East.
3. West was used as the reference category so it was not converted into a dummy variable.
4. In general, for a categorical variable with k categories, k − 1 dummy variables are created to avoid the dummy variable trap (multicollinearity).

Store Type:
1. The variable Store Type has four distinct categories.
2. So three dummy variables were created: Airport, High Street, and Mall.
3. The remaining category (e.g., Residential, if that is the fourth category in your dataset) will be used as the reference category so it was not converted into a dummy variable.
4. Again, k − 1 dummy variables are created for a categorical variable with k categories.


# Task 8: Write Model Equations

** 1. Simple Regression Equation: (monthly_sales vs marketing_spend) **
   Monthly Sales = 560,777.35 + 2.13 × Marketing Spend

 1. Intercept (560,777.35): This represents the estimated monthly sales when marketing spend is zero. Although a store is unlikely to have no marketing spend, the intercept serves as the starting point for the regression model.
 2. Marketing Spend Coefficient (2.13): For every one-unit increase in marketing spend, monthly sales are expected to increase by approximately 2.13 units, assuming all other factors remain unchanged. This indicates a positive relationship between marketing investment and sales.

** 2. Multiple Regression Equation: (monthly_sales vs marketing_spend,footfall,avg_disc_per)
Monthly Sales = 408,207.40 + 1.128 × Marketing Spend + 33.501 × Footfall − 88,619.53 × Average Discount %

 1. Intercept (408,207.40): Represents the estimated monthly sales when marketing spend, footfall, and average discount percentage are zero. It acts as the baseline value of the model.
 2. Marketing Spend (1.128): For every one-unit increase in marketing spend is associated with an average increase of 1.128 units in monthly sales holding the other variables constant. This suggests that investing in marketing contributes positively to sales growth.
 . Footfall (33.501): Each additional customer visiting the store is associated with an increase of approximately 33.5 units in monthly sales holding the other variables constant. This was the strongest predictor in the model, indicating that increasing customer traffic has a substantial impact on sales.
 4. Average Discount % (−88,619.53): Higher average discount percentages are associated with lower monthly sales holding the other variables constant. This suggests that increasing discounts alone does not necessarily lead to higher sales , so discount strategy should be reviewed carefully.

4. Final Model Selected
# The Multiple Regression Model was selected as the final model #


5. Reason for Selecting the Final Model
The multiple regression model was selected because it gives a better understanding of the factors that affect monthly sales. Unlike the simple regression model, it considers marketing spend, footfall, and average discount percentage together, making the results more realistic. It also explains 78.5% of the variation in monthly sales, compared to only 16.7% in the simple regression model. Therefore, this model provides more reliable insights and is more useful for making business decisions.