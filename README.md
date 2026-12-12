# Task 1 – ECommerce-Dataset-Cleaning

## Project Overview

This project focuses on cleaning and preparing an e-commerce retail transactions dataset using Python. The main purpose was to identify data quality issues, handle missing values, standardise inconsistent data, and prepare the dataset for further analysis.

## Objective

The objective of this task was to:

- Understand the structure of the raw dataset.
- Identify missing values and duplicate records.
- Handle inconsistent data.
- Correct data types.
- Prepare a clean dataset for analysis.

## Dataset Information

- **Dataset Name:** Ecommerce Retail Transactions
- **Original Records:** 12,180 rows
- **Original Columns:** 13
- **Cleaned Records:** 11,814 rows
- **Cleaned Columns:** 14

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas

## Data Cleaning Steps

1. **Data Loading:** Imported Pandas and loaded the raw CSV dataset into Jupyter Notebook.
2. **Data Exploration:** Checked the number of rows and columns, column names, data types, and statistical information.
3. **Missing Value Checking:** Identified missing values in the dataset.
4. **Duplicate Checking:** Checked duplicate records.
5. **Data Type Correction:** Corrected data types, especially date and numerical columns.
6. **Data Standardisation:** Standardised inconsistent country names, such as `India`, `india`, and `IN`.
7. **Column Removal:** Removed the `Customer_Rating` column because around 50% of its values were missing and it was not required for the main analysis.
8. **Feature Creation:** Extracted the month name from the order date to make future analysis easier.
9. **Final Dataset:** Saved the cleaned data separately as `ecommerce_cleaned.csv`.

## Final Dataset

After the cleaning process, the dataset contained:

- 11,814 records
- 14 columns
- No missing values in the cleaned dataset

## Project Files

- `Ecommerce_Project.ipynb` – Jupyter Notebook containing the data cleaning process.
- `ecommerce_retail_transactions_raw.csv` – Original raw dataset.
- `ecommerce_cleaned.csv` – Final cleaned dataset.

## Project Structure

```text
Ecommerce-Data-Cleaning/
│
├── Ecommerce_Project.ipynb
├── ecommerce_retail_transactions_raw.csv
├── ecommerce_cleaned.csv
└── README.md
```

## Conclusion

Through this task, I learned how to clean and prepare real-world e-commerce data using Python and Pandas. I understood how to inspect missing values, check duplicates, standardise inconsistent values, correct data types, and create a clean dataset ready for further analysis.

## Author

**Anushka Gaikwad**
