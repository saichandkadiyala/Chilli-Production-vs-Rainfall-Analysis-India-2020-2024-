chilli_rainfall_cleaned.csv    	Cleaned master dataset used for all analysis and the dashboard (150 rows x 7 columns)
state_correlations.csv	        Per-state correlation between annual rainfall and yield, computed in Python and used in the Tableau bar chart
Sources:-
Chilli area, production, yield: Official agricultural statistics, Ministry of Agriculture & Farmers Welfare, Government of India
Annual rainfall (mm): India Meteorological Department (IMD) )
Coverage: 30 states/UTs x 5 seasons (2020-21 to 2024-25)
Cleaning Steps:-
Collected and consolidated data in Excel; saved as CSV
Checked shape, data types, missing values and duplicates (no duplicate rows)
Missing rainfall (5 values): filled with each state's own average; any state with no rainfall at all (Andaman & Nicobar) was filled with the national average rainfall
Created Year_num from the Year text column
Zero values: Goa, Haryana, Jharkhand, Kerala, Manipur (reported in one year only), Meghalaya and Sikkim have no chilli figures in the government database. They were recorded as 0 and excluded from yield/rainfall analysis (rows with Production > 0 only)
Known Data Notes:-
Manipur shows an outlier yield of about 12.7 t/ha from a very small area; kept and flagged, not deleted
Andaman & Nicobar has no source rainfall, so its imputed rainfall is not real measurement
A few states show identical values in 2023-24 and 2024-25, possibly carried forward in the source
