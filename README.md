# Employee Attrition – EDA

Exploratory analysis of an HR dataset (14,999 records, 10 features)
to find what drives employees to serve notice/leave.

## What I did
- Cleaned data: no nulls, removed 3,008 duplicates, standardized column names
- Correlation heatmap across numeric features
- Countplots of notice period vs increment, salary, work accidents, experience

## Key findings
- Satisfaction_Rate has the strongest correlation with Serving_Notice_Period (-0.35)
- Low satisfaction, no increment, and low salary are the main attrition signals

## Tools
Python, pandas, seaborn, matplotlib
