# CODSOFT – Data Analytics Internship

This repository contains my Data Analytics Internship projects at CodSoft, demonstrating practical skills in data cleaning, preprocessing, exploratory data analysis, and data visualization using Python.

## Task 1: Data Cleaning and Preprocessing

### Project Overview

This project focuses on cleaning and preprocessing the Superstore dataset to improve data quality, consistency, and reliability for further analysis.

### Objectives

- Identify missing values and duplicate records.
- Correct and standardize data types.
- Identify inconsistent and invalid values.
- Detect potential outliers using statistical methods.
- Prepare a clean dataset for exploratory data analysis.

### Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- GitHub

### Dataset Source

- Dataset: Superstore Dataset
- Source: [Kaggle – Superstore Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
- Original records: 9,994
- Total columns: 21

### Data Cleaning and Preprocessing Steps

1. Imported libraries and loaded the dataset.
2. Examined dataset structure and data types.
3. Checked for missing values.
4. Identified and removed one potential duplicate record.
5. Converted order and shipping dates to datetime format.
6. Standardized postal codes to five-character strings.
7. Validated numerical and categorical values.
8. Checked for invalid shipping dates.
9. Generated descriptive statistics.
10. Visualized numerical distributions using boxplots.
11. Detected outliers using the Interquartile Range (IQR) method.
12. Removed unnecessary spaces from product names.
13. Performed final data validation.
14. Exported the cleaned dataset.

### Outlier Analysis

| Column | Potential Outliers |
|---|---:|
| Sales | 1,167 |
| Quantity | 170 |
| Discount | 856 |
| Profit | 1,881 |

Outliers were retained because they may represent genuine business transactions, bulk purchases, promotional discounts, and business profits or losses.

### Final Results

| Parameter | Result |
|---|---:|
| Original records | 9,994 |
| Cleaned records | 9,993 |
| Total columns | 21 |
| Potential duplicates removed | 1 |
| Missing values | 0 |
| Remaining duplicates under selected criteria | 0 |
| Product names standardized | 16 |

### Project File

- [Task 1 – Data Cleaning and Preprocessing Notebook](codsoft_task1.ipynb)

### How to Run

1. Download the original dataset from Kaggle.
2. Open the notebook in Google Colab.
3. Upload the dataset as `Sample - Superstore.csv`.
4. Run the notebook cells.

The original and cleaned CSV files are not included in this repository because redistribution permissions have not been confirmed.

### Conclusion

The Superstore dataset was cleaned, standardized, and validated to improve its quality and consistency. The resulting dataset is ready for exploratory data analysis and further business analysis.

### Skills Demonstrated

- Data Cleaning
- Data Preprocessing
- Data Validation
- Statistical Analysis
- Outlier Detection
- Data Visualization
- Python Programming

## Author

**Kandanur Sania**

Aspiring Data Analyst

[GitHub Profile](https://github.com/kandanursania)
