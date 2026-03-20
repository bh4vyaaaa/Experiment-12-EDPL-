# Experiment-12-EDPL
## Bhavya Pandya
## 25070123139
### E&TC A1 

Title

### Data Wrangling in Python

### Aim

To perform data wrangling using Python and understand techniques for cleaning, transforming, and preparing raw data for analysis.

### Objectives

• To understand the concept of data wrangling and its importance.
• To learn how to clean and preprocess raw datasets.
• To handle missing, inconsistent, and incorrect data.
• To perform data transformation and formatting.
• To prepare structured data suitable for analysis.

### Theory on Data Wrangling

Data wrangling, also known as data cleaning or data preprocessing, is the process of transforming raw data into a clean and usable format. Real-world data is often incomplete, inconsistent, or unstructured, making it unsuitable for direct analysis.

Python provides powerful libraries such as Pandas and NumPy to efficiently clean, organize, and manipulate data. Data wrangling ensures accuracy, consistency, and reliability of data before performing any analysis.

1. Data Cleaning

Data cleaning is the process of detecting and correcting errors in the dataset.

Common issues include:
• Missing values
• Duplicate records
• Incorrect data types
• Inconsistent formatting

Techniques used:
• Removing or filling missing values
• Dropping duplicates
• Correcting data formats

2. Handling Missing Data

Missing data can affect the accuracy of analysis.

Methods to handle missing values:

• Drop method: Remove rows or columns containing missing values
• Fill method: Replace missing values using mean, median, mode, or constant values

Pandas functions used:
• dropna()
• fillna()

3. Data Transformation

Data transformation involves converting data into a suitable format for analysis.

Examples:
• Changing data types (string to integer)
• Converting date formats
• Normalizing or scaling values

Functions used:
• astype()
• to_datetime()

4. Handling Inconsistent Data

Data may contain inconsistencies such as different naming conventions.

Example:
• "CSE", "cse", "Cse" → Standardized to "CSE"

Techniques:
• String operations (lower(), upper())
• Replacing values (replace())

5. Data Filtering and Sorting

Filtering helps extract specific data, while sorting arranges data in order.

Functions used:
• loc[], iloc[]
• sort_values()

### Data Handling and Processing
1. Loading the Dataset

Datasets are loaded using Pandas from sources like:

• CSV files
• Excel files
• Databases

2. Inspecting Data

Initial inspection helps understand dataset structure.

Functions used:
• head() – View first few rows
• info() – Check data types and null values
• describe() – Summary statistics

3. Cleaning and Preparing Data

Steps include:
• Removing null values
• Standardizing formats
• Converting data types
• Removing duplicates

4. Saving Cleaned Data

After wrangling, the cleaned dataset is saved for further use.

Example:
• Saving as CSV using to_csv()

### Applications in Engineering

• Data Preprocessing: Preparing data for machine learning models
• Database Management: Cleaning large datasets for storage
• Analytics: Ensuring accurate analysis results
• Automation Systems: Processing real-time data inputs

### Conclusion

In this experiment, data wrangling techniques were implemented using Python. Various methods such as handling missing values, correcting inconsistencies, and transforming data were applied to prepare a clean dataset. This process is essential for ensuring reliable and accurate data analysis in real-world applications.
