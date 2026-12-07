#
<img width="140" height="57" alt="image" src="https://github.com/user-attachments/assets/a5c75b67-2fbb-4f8c-a969-d28cf933c289" />
Chilli-Production-vs-Rainfall-Analysis-India-2020-2024-
Live Dashboard: Chilli Cultivation in India: Production, Yield & Rainfall Patterns(Tableau Link:-  https://public.tableau.com/app/profile/saichand.kadiyala/viz/ChilliRainfall_Vs_Yield/ChilliCultivationinIndiaProductionYieldRainfallPatterns20202024)
This project tests that assumption with data: how strongly are rainfall, cultivated area, production and yield related, and does the relationship differ by state?
Key Findings:
	Nationally, rainfall and yield are essentially unrelated (correlation = 0.03).
	The relationship is regional. Within states, correlation ranges from +0.86 (Bihar) to -0.89 (Uttar Pradesh).
  Area drives production (Area vs Production correlation = 0.88), but area is only weakly linked to yield (0.21).
Tools & Skills Demonstrated:-
        Data collection & cleaning: Excel, official government portals (agri-statistics, IMD)
        Analysis: Python (pandas, NumPy), correlation analysis, EDA, outlier investigation
        Visualization: matplotlib, seaborn, Tableau Public
        Modeling: scikit-learn (Linear Regression, Random Forest), train/test split, R², RMSE, feature importance
Workflow:-
          Collected chilli area/production/yield (official agricultural statistics) and annual rainfall (IMD), and cleaned them in Excel
          Loaded into Python: checked types, missing values, duplicates, zero values
          Imputed missing rainfall (state mean, then national mean as fallback)
          EDA: rankings by area, production and yield; outlier checks
          Correlation analysis: overall and state-wise
          Visualizations, then Linear Regression and Random Forest models
          Interactive Tableau dashboard with map-based filtering
AUTHOR: Saichand Kadiyala 
MAIL_ID:- saichandkadiyala.ds@gmail.com
