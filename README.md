# E-commerce Fashion Dataset Cleaning Project

## 🌟 Overview

This project focuses on the essential steps of data cleaning and preprocessing applied to a raw e-commerce fashion dataset. The goal was to transform the inconsistent and noisy raw data into a clean, structured format, making it suitable for subsequent exploratory data analysis (EDA) and machine learning tasks.

## 💾 Dataset Source

The raw dataset used for this project, `FashionDataset.csv`, was sourced from **Kaggle**.

## 🛠️ Technologies Used

* **Python:** The core programming language for data manipulation.
* **Pandas:** Used extensively for all data loading, cleaning, and transformation operations.
* **NumPy:** Used for numerical operations (imported but not explicitly shown in core cleaning logic).
* **Matplotlib:** Used for visualizing the count of duplicate rows (bar and pie charts).

## 🧹 Key Cleaning Steps

The data cleaning process addressed several common issues found in raw datasets:

### 1. Column Management
* **Dropped** the redundant `Unnamed: 0` index column.
* **Renamed** the misspelled column `Deatils` to the correct `Details`.

### 2. Duplicate Removal
* Identified and quantified **2,827** fully duplicated rows.
* **Removed** all duplicate entries, reducing the dataset size from 30,758 to 27,931 unique records.

### 3. Text Standardization
* Applied the `.capitalize()` function to the `BrandName` and `Details` columns to ensure consistent casing (e.g., converting "life" to "Life").

### 4. Handling Missing/Inconsistent Values
* **Size Filtering:** Removed rows where the `Sizes` column contained the string "Nan", ensuring that all remaining products have valid size information.
* **Discount Cleaning:** Replaced the string "Nan" in the `Discount` column with a placeholder value of **"0%"** to represent no discount.
* **Null Check:** Confirmed that no true `NaN` values were present in the dataset after filtering/replacement.

## 📊 Results

The cleaning process successfully resulted in a significantly smaller and more reliable dataset, with all unnecessary columns removed, text data standardized, and duplicate records eliminated.

## 📁 Output Files

The cleaned dataset is available in two formats:

* `Cleaned_dataset.csv` (Comma Separated Values)
* `Cleaned_data.xlsx` (Microsoft Excel format)
