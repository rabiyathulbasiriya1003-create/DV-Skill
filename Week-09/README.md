Project Overview
This project focuses on analyzing and cleaning the King County House Sales dataset using Python. It includes data exploration, data preprocessing, handling missing values, duplicate removal, feature engineering, and outlier detection.

 Dataset
**Dataset Name:** King County House Sales Sample

The dataset contains house sale information, including:
- Date
- Price
- Bedrooms
- Bathrooms
- Living Area (sqft)
- Lot Area (sqft)
- Grade
- Condition
- Year Built
- Year Renovated
- Waterfront
- Latitude and Longitude

Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

 Tasks Performed

1. Imported required Python libraries.
2. Loaded the CSV dataset.
3. Explored the dataset using:
   - head()
   - tail()
   - info()
   - describe()
   - shape
   - columns
4. Checked missing values and duplicate records.
5. Converted date column into datetime format.
6. Extracted sale year, month, and day.
7. Removed duplicate records.
8. Converted numeric columns into appropriate data types.
9. Handled missing values.
10. Created new features:
    - Property Age
    - Is Renovated
    - Years Since Renovation
    - Price Per Sqft Living
    - Price Per Sqft Lot
11. Detected price outliers using the IQR method.
12. Exported the cleaned dataset into a CSV file.

Project Files

- `Week_09_DV.ipynb` – Jupyter Notebook
- `week_09_dv.py` – Python source code
- `king_county_house_sales_sample.csv` – Input dataset
- `House_Sales_Data_Cleaned_Week_09.csv` – Cleaned output dataset

 Output
The cleaned dataset is exported as:

`House_Sales_Data_Cleaned_Week_09.csv`
