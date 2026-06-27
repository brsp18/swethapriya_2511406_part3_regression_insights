# swethapriya_2511406_part3_regression_insights8 missing

# 1. Business Problem Summary:
The retail chain wants to identify the key factors that influence monthly sales across its stores. Management is considering actions such as increasing marketing spend, improving inventory availability, adjusting discount strategies, reallocating staff, and prioritizing specific store types or regions. Regression analysis is used to determine which factors have the greatest impact on sales and to support data-driven business decisions.

# 2. Dataset Description:
The dataset contains 320 store-level observations with monthly_sales as the dependent variable. It includes numerical variables such as marketing spend, footfall, staff count, inventory availability, average discount percentage, customer rating, competitor distance, and monthly profit, along with categorical variables such as region and store_type. These variables are used to analyze the factors affecting monthly sales performance across stores.


# 3. Dependent variables & Independent variables 

1. Dependent variable: monthly_sales
The company is trying to understand the key factors to improve monthly-sales performance across the stores. So monthly_sales is the dependant variable in the given data that needs to be predicted.

2. Potential independent variables
  1. month : Captures seasonal and monthly trends in sales.
  2. region (categorical): Geographic differences may influence purchasing behavior.
  3. store_type (categorical): Different store formats generates different sales levels.
  4. marketing_spend :	High marketing can attract more customers and increase sales.
  5. footfall	: More visitors generally lead to more purchases.
  6. avg_discount_pct:	Discounts can increase demand but may reduce margins.
  7. staff_count: More staff may improve customer service and conversion rates.
  8. inventory_availability_pct :Better product availability reduces lost sales from stockouts.
  9. competitor_distance_km	:Stores farther from competitors may capture more customers.
  10. holiday_flag:	Holiday periods often increase retail demand.
  11. customer_rating: Higher customer satisfaction can drive repeat purchases and higher sales.
   

3. Numerical variables List:
  1. marketing_spent
  2. foot_fall
  3. average_discount_pct
  4. staff_count
  5. inventory_avialability_pct
  6. competitor_distance_km
  7. customer_rating
  8. monthly_sales
  9. monthly_profit

4. Categorical variables List:
  1. store_type
  2. region
  3. holiday (binary categorical: 0/1)

5. Variables that may need cleaning or transformation:
  1. There were 8 missing values in column customer_rating replaced them with '0'. Customer ratings are expected.
  2. There were 6 missing values in column competitor_distance replaced them with '0'.


6. Variables that may not be useful for regression
  1. store_id
  2. monthly_profit


Note:
For a regression model explaining monthly_sales, the recommended predictors are:
 1. Numerical: marketing_spend, footfall, avg_discount_pct, staff_count,inventory_availability_pct, competitor_distance_km, customer_rating
 2. Categorical: region, store_type, month, holiday_flag

------
# Task 4: Create Dummy Variables

In the given dataset only two categorical variables were identified: region and store_type.

Region:
1. The variable Region has four distinct categories.
2. Therefore, three dummy variables were created: North, South, and East.
3. West was used as the reference (baseline) category and was not converted into a dummy variable.
4. In general, for a categorical variable with k categories, k − 1 dummy variables are created to avoid the dummy variable trap (multicollinearity).

Store Type:
1. The variable Store Type has four distinct categories.
2. Therefore, three dummy variables were created: Airport, High Street, and Mall.
3. The remaining category (e.g., Residential, if that is the fourth category in your dataset) was used as the reference category and was not converted into a dummy variable.
4. Again, k − 1 dummy variables are created for a categorical variable with k categories.


# Task 4: Run Simple Regression Models

Two simple linear regression models were created.
1. marketing_spend vs monthly_sales
2. customer rating vs monthly_sales

1. monthly_sales vs marketing_spend:

   Regression Equation: Monthly Sales=560,777.35+2.13 × Marketing Spend
   R² = 0.167 (about 16% variation is expected in monthly sales)
   P-value = 2.48 × 10⁻¹⁴ (Since is P-value greater than 0.05,this filed is statistically significant.)

  - A simple linear regression was performed to examine the relationship between marketing spend and monthly sales. 
  - The results indicate that marketing spend is a statistically significant predictor of monthly sales (p < 0.001). 
  - The regression model was significant (F(1,318) = 63.86, p < 0.001) and explained approximately 16.7% of the variation in monthly sales (R² = 0.167).
  - This suggests that stores with higher marketing expenditure tend to achieve higher monthly sales. 
  - Final Note: For every one-unit increase in marketing spend is associated with an average increase of approximately 2.13 units in monthly sales.



2. monthly_sales vs customer rating:

  Monthly Sales=648,445.21+8,410.55 × Customer Rating
  P-value = 0.245 (Since 0.245 > 0.05, customer_rating is not statistically significant.)
  R² = 0.0042 (This explains only 0.42% of the variation in monthly sales which is very low)

- A simple linear regression was conducted to examine the relationship between customer rating and monthly sales. 
- The results showed that customer rating was not a statistically significant predictor of monthly sales (p = 0.245). 
- The overall regression model was not significant (F(1,318) = 1.355, p = 0.245), and the model explained only 0.42% of the variation in monthly sales (R² = 0.004).
- Therefore, there is insufficient evidence to conclude that customer ratings have a meaningful impact on monthly sales.

# Model comparison summary
1. The multiple regression model provides a substantially better explanation of monthly sales than the simple regression model. 
2. Marketing spend, footfall, and average discount percentage were all statistically significant predictors, making the multiple regression model the preferred approach for supporting business decision-making. 
3. The multiple regression model explains approximately 78.5% of the variation in monthly sales, compared with 16.7% for the simple regression model.

# Final model selected
The multiple regression model is recommended because it explains 78.5% of the variation in monthly sales and shows that footfall, marketing spend, and average discount percentage are the key factors associated with sales performance. Leadership should focus on increasing customer footfall, investing in effective marketing, and reviewing discount strategies, while keeping in mind that regression shows relationships between variables but does not prove that one factor directly causes changes in sales.

# Business Recommendations
Focus on increasing customer footfall through targeted marketing campaigns, promotions, and loyalty programs, as footfall showed the strongest positive association with monthly sales.
Review and optimize the discount strategy to ensure discounts are offered strategically rather than routinely, while continuing to invest in effective marketing activities.

# Assumptions and Limitations
The regression model identifies associations between variables and monthly sales, but it does not prove that these factors directly cause changes in sales.
The model explains 78.5% of the variation in monthly sales, meaning other factors such as inventory availability, store management, local competition, and seasonal effects may also influence sales but were not included in the analysis.