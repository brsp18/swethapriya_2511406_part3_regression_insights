
# Task 7: Residual Analysis #

In business terms, residuals represent the difference between the actual monthly sales and the sales predicted by the regression model.

Positive residual = Actual Sales > Predicted Sales
Negative residual = Actual Sales < Predicted Sales

# TOP 5 RESIDUALS: LARGEST POSITIVE RESIDUALS
The five stores with the largest positive residuals achieved higher monthly sales than the regression model predicted based on marketing spend, footfall, and average discount percentage.

store_id|marketing_spend|footfall|avg_discou|monthly_sales|MONTHLY_SALES|RESIDUALS
STR-1028	52758.01	  4063	     0.057	  713611.16	    598784.1711	114826.9889
STR-1026	32266.64	  2414	     0.08	  625514.04	    518387.5219	107126.5181
STR-1075	55477.61	  5903	     0.102	  763162.45	    659506.4015	103656.0485
STR-1032	61541.21	  10396	     0.123	  914544.17	    815006.4781	99537.69186
STR-1064	63582.11	  6856	     0.074	  799046.94	    703056.5468	95990.39318

NOTES:
1. These stores performed better than expected after considering marketing spend, footfall, and discounts.
2. Their strong performance suggests that other factors not included in the regression model may have contributed to higher sales.


# LEAST 5 RESIDUALS: LARGEST NEGATIVE RESIDUALS
The five stores with the largest negative residuals generated lower monthly sales than the model predicted.
store_id|marketing_spend|footfall|avg_discou|monthly_sales|MONTHLY_SALES|RESIDUALS
STR-1001	56856.63	  9431	   0.142	  658920.3	   775709.6547	   -116789.3547
STR-1023	141540.29  	  5400	   0.013	  627171.9	   747623.4107	   -120451.5107
STR-1017	79346.1	      9628	   0.102	  685379.08    811222.9094     -125843.8294
STR-1009	54597.83	  9429	   0.188	  641865.03	   769018.167	    -127153.137
STR-1012	138855.51	  5145	   0.06	      595467.6	   731886.9665	    -136419.3665

NOTES:
1. These stores performed worse than expected, even after accounting for marketing spend, footfall, and discount levels.
2. Their negative residuals suggest that additional challenges not captured by the model may have reduced sales.

Conclusion:
The multiple regression model explains most of the variation in monthly sales, but it cannot predict sales perfectly for every store. Stores with large positive residuals performed better than expected, while stores with large negative residuals performed worse than expected. This suggests that other factors, such as inventory availability, customer service, store management, or local market conditions, may also affect sales and should be considered in future analysis.
