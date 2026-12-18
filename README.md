Amrita_Singh.ipynb - Colab
_1.mht
1.3 MB
Amrita_Singh
79.5 kB

Give me a project description on the given file and make key points as well. Keep it around 2 paragraph. Don't make it too big. And

I'll open both files to see what the project covers.

I've finished reading both files (the real-estate listings spreadsheet and your Colab notebook), so here's the write-up.

Project Description

This project is a data cleaning and exploratory analysis of a real-estate listings dataset with 2,000 records and 8 columns: Listing ID, Listing Month, Furnishing, Facing, Property Type, Days on Market, Age (Years) and Floor Number. Using Python (pandas, NumPy, Matplotlib, Seaborn) in Google Colab, the dataset was first checked for quality problems. It had 1,003 missing values and 100 duplicate rows. After the duplicates were removed, the remaining gaps were filled with the median for numeric columns and the mode for categorical ones, leaving a clean dataset of 1,900 listings with no nulls or duplicates.

The cleaned data was then explored through four visualisations that look at how property characteristics relate to one another: days on market by facing direction (box plot), median floor number by property type (bar chart), property age by property type (strip plot), and average property age by listing month (line chart). Across all four, the groups looked quite similar, with no strong differences between facing directions, property types or listing months.

Key Points

Dataset: 2,000 listings, 8 features, with a mix of categorical and numerical variables.
Data quality issues: 1,003 null values and 100 duplicate rows, reducing the data to 1,900 records.
Cleaning method: Duplicates dropped. Missing values filled with the median (Days on Market = 133, Age = 15, Floor = 15) and the mode (Furnishing = Furnished, Facing = South).
Days on market: The average was about 131–134 days for every facing direction, so facing doesn't noticeably affect how fast a property sells.
Property age: The average was about 15.4–15.8 years across all property types, and about 15–16 years across all listing months.
Floor number: The median was 15 for every property type, which is partly a side effect of filling gaps with the median.
Tools used: Python, pandas, NumPy, Matplotlib, Seaborn, Google Colab.
