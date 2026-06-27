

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


