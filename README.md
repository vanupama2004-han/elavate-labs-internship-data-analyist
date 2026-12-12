# Task 1: Data Cleaning and Preprocessing (Excel)

**Objective:** Clean a raw dataset by handling nulls, duplicates and inconsistent formats, and summarize the changes.

**Dataset:** Mall Customer Segmentation Data (Kaggle), 200 rows x 5 columns (`customer_id`, `gender`, `age`, `annual_income`, `spending_score`)

**Tool:** Microsoft Excel

## Steps Performed
1. **Renamed headers** to lowercase with underscores (fixed stray spaces in `Annual_ Income ` and `Spending_ Score`).
2. **Missing values:** checked all columns, found 0, so nothing to fill.
3. **Duplicates:** checked rows and customer IDs, found 0, so none removed.
4. **Standardized text:** trimmed spaces and set Proper case in `gender` (Male: 88, Female: 112).
5. **Dates:** no date column in this dataset.
6. **Data types:** set ID, age, income and score as integers; gender as text.
7. **Range check:** age 18-70, income 15-137, score 1-99, all realistic.
8. **Tidy-up:** removed empty extra columns and rows, added filters and a frozen header.

**Result:** 200 rows x 5 columns (same size, as the raw data had no nulls or duplicates).

## Files
- `task_1.xlsx`: original dataset
- `cleaned_data.xlsx`: cleaned data plus a Summary sheet with checks and change log

**Author:** Your Name
