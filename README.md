# Data Cleaning and Preprocessing with Python

## Project Overview

This project demonstrates the process of cleaning and preprocessing a messy retail transaction dataset using Python and Pandas.

The aim is to transform raw, inconsistent data into a clean, structured, and reliable dataset suitable for further analysis and reporting.

## Project Objectives

- Identify and remove duplicate records.
- Detect and handle missing values.
- Standardize column names.
- Correct data types and date formats.
- Identify and remove invalid or negative values.
- Correct typographical errors in product names.
- Standardize payment method categories.
- Export the cleaned dataset into a CSV file.

## Tools and Technologies

- Python
- Pandas
- Jupyter Notebook
- CSV Dataset

## Data Cleaning Techniques Applied

### 1. Duplicate Removal
Identified and removed duplicate records to improve data consistency.

### 2. Missing Value Handling
Identified missing values and removed rows with missing information.

### 3. Data Standardization
Renamed inconsistent column headers to improve readability and consistency.

### 4. Date Formatting
Converted date values into a standardized date format.

### 5. Category Standardization
Corrected inconsistent payment method entries, including variations in capitalization and naming.

### 6. Invalid Data Filtering
Removed records containing invalid negative or zero values in relevant quantity and customer age fields.

### 7. Typographical Error Correction
Identified and corrected spelling mistakes in product names.

## Project Files

- `Clean.ipynb` – Jupyter Notebook containing the complete data cleaning process.
- `messy_data.csv` – Original dataset (if included).
- `clean_data.csv` – Exported cleaned dataset.

## How to Run the Project

1. Clone this repository.
2. Install Python and Jupyter Notebook.
3. Install Pandas:

   ```bash
   pip install pandas
   ```

4. Place the original `messy_data.csv` file in the project directory.
5. Open `Clean.ipynb` using Jupyter Notebook.
6. Run the notebook cells sequentially.
7. The cleaned dataset will be exported as `clean_data.csv`.

## Project Outcome

The project demonstrates practical data cleaning skills, including handling missing values, removing duplicates, standardizing datasets, correcting inconsistencies, and preparing raw data for further analysis.

## Skills Demonstrated

- Data Cleaning
- Data Preprocessing
- Data Manipulation
- Data Quality Improvement
- Python Programming
- Pandas
- Exploratory Data Analysis

## Author

Ukachukwu Emmanuel
