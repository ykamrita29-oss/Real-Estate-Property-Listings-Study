# Real Estate Listings: Data Cleaning & Exploratory Data Analysis

## 1. Project Overview
### 1.1 Objective
- Clean a raw real estate listings dataset and explore it through visual analysis.

### 1.2 Tools & Libraries
- Python (Google Colab)
- Pandas, NumPy
- Matplotlib, Seaborn

---

## 2. Dataset Description
### 2.1 Source & Size
- Excel file (`Amrita_Singh.xlsx`) with **2,000 rows** and **8 columns**

### 2.2 Columns
- **Listing_ID:** unique ID of each listing
- **Listing_Month:** month in which the property was listed
- **Furnishing:** furnishing status of the property
- **Facing:** direction the property faces
- **Property_Type:** category of the property
- **Days_On_Market:** number of days the listing stayed on the market
- **Age_Years:** age of the property in years
- **Floor_No:** floor on which the property is located

---

## 3. Data Cleaning
### 3.1 Initial Inspection
- Checked structure and data types using `df.info()`
- Found **1,003 missing values** across five columns (Furnishing, Facing, Days_On_Market, Age_Years, Floor_No)
- Found **100 duplicate rows**

### 3.2 Removing Duplicates
- Dropped duplicates, leaving **1,900 rows**

### 3.3 Handling Missing Values
- **Numerical columns** (Days_On_Market, Age_Years, Floor_No): filled with the **median**
- **Categorical columns** (Furnishing, Facing): filled with the **mode**

### 3.4 Validation
- Confirmed **0 null values** and **0 duplicates**
- Final dataset shape: **1,900 rows × 8 columns**

---

## 4. Exploratory Data Analysis
### 4.1 Days on Market by Facing Direction
- **Chart:** box plot
- **Purpose:** compare how long properties stay listed depending on the direction they face

### 4.2 Median Floor Number by Property Type
- **Chart:** bar chart
- **Purpose:** see which property types are typically on higher or lower floors

### 4.3 Property Age by Property Type
- **Chart:** strip plot
- **Purpose:** show the spread of property ages within each property type

### 4.4 Average Property Age by Listing Month
- **Chart:** line chart
- **Purpose:** check whether the average age of listed properties changes across months

---

## 5. Key Takeaways
- Cleaning raised the dataset from a messy 2,000 records to a reliable 1,900
- Median and mode imputation kept the data complete without dropping rows
- Four visualizations give a quick view of how listing time, floor, age and month relate to each other

## 6. Future Scope
- Add price data to study its relationship with property features
- Build a model to predict days on market
