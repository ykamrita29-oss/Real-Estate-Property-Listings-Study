  Real Estate Listings Data Cleaning & Exploratory Analysis

This project is a Python-based exploratory data analysis (EDA) of a real estate listings dataset with 2,000 records and 8 attributes: Listing ID, Listing Month, Furnishing, Facing, Property Type, Days on Market, Age (Years) and Floor Number. The notebook first inspects the data and finds 1,003 missing values and 100 duplicate rows. It then cleans the data by removing the duplicates, filling missing numeric values with the median and filling missing categorical values with the mode. This leaves a clean dataset of 1,900 rows with no nulls or duplicates.

The cleaned data is then explored with four visualizations built in Matplotlib and Seaborn. They examine how long properties stay on the market by facing direction, the median floor number by property type, the spread of property age across property types, and how average property age changes by listing month. Together they show how basic cleaning and visual analysis can turn a messy dataset into something ready for further analysis.

Key Points

Dataset: 2,000 property listings with 8 columns, loaded from an Excel file
Data cleaning: removed 100 duplicates and handled 1,003 missing values using median and mode imputation
Final dataset: 1,900 rows with no missing values or duplicates
Visualizations: box plot, bar chart, strip plot and line chart
Tools used: Python, Pandas, NumPy, Matplotlib, Seaborn, Google Colab

The notebook's plot outputs didn't come through in the file, so I haven't stated any specific findings. If you tell me what the charts showed, such as which facing direction sells fastest, I can add a short "Insights" line. I can also shorten this to one paragraph if you prefer.
