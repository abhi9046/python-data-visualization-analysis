# Real Estate Rent Analysis – Python EDA Project

## Business Objective
Analyze rental property data to identify pricing trends, tenant preferences, area-level rent distribution, and key factors influencing rental pricing across cities.

## Dataset Overview
- 4,746 rental listings
- Features include BHK, Rent, Size, Floor, Area Type, City, Furnishing Status, Tenant Preference, Bathrooms

## Tools Used
- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## Data Preparation
- Handled missing values using mode and mean imputation
- Converted data types for structured analysis
- Cleaned categorical variables
- Validated null values and dataset consistency

## Key Analysis Performed

### 1. BHK Distribution
Identified majority listings in 2 BHK and 3 BHK categories.

### 2. Rent Distribution
Observed right-skewed distribution indicating premium property outliers.

### 3. Area Type Analysis
Compared average rent across Built Area, Carpet Area, and Super Area properties.

### 4. Tenant Preference Insights
Family tenants show higher average rent compared to bachelors.

### 5. City-Level Analysis
Mumbai shows highest average rent contribution among major cities.

### 6. Feature Relationship
Analyzed correlation between property size and rental price.

## Key Insights
- 2 BHK properties dominate the rental market.
- Carpet Area properties contribute majority of listings.
- Family-preferred properties command higher average rents.
- Metro cities significantly influence pricing distribution.
- Larger property size correlates with increased rent.

## Project Structure
real-estate-rent-analysis-python/
│
├── notebooks/
│   └── rent_analysis.ipynb
├── images/
│   └── visualization_charts.png
└── README.md

## Business Value
This analysis demonstrates the ability to:
- Perform structured exploratory data analysis
- Identify market pricing patterns
- Translate raw data into business insights
- Support rental pricing and location-based strategy decisions
