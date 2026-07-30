# Wine-quality-Exploratory-data-analysis
This project analyzes the Wine Quality dataset using Python and Pandas. It includes data cleaning, descriptive statistics, correlation analysis, outlier detection, filtering, sorting, and data visualization to identify the factors affecting wine quality through Exploratory Data Analysis (EDA).
# EDA Report – Wine Quality Exploratory Data Analysis

## Project Title

**Wine Quality Exploratory Data Analysis**

## Objective

The objective of this project is to analyze the Wine Quality dataset and identify the factors affecting wine quality using Exploratory Data Analysis (EDA).

## Dataset Overview

The Wine Quality dataset contains information about the chemical properties of wine, such as fixed acidity, volatile acidity, citric acid, residual sugar, chlorides, sulphates, alcohol content, and wine quality.

## Data Exploration

The dataset was explored using the following functions:

* `head()`
* `tail()`
* `info()`
* `shape`
* `describe()`

These functions helped understand the dataset structure, data types, and summary statistics.

## Data Cleaning

* Checked for missing values using `isnull().sum()`.
* Removed missing values using `dropna()`.
* Removed duplicate records using `drop_duplicates()`.
* Verified that the dataset was clean before analysis.

## Statistical Measures

The following statistical measures were calculated:

* Mean
* Median
* Mode
* Variance
* Standard Deviation

These measures summarized the numerical features and described the distribution of the data.

## Correlation Analysis

A correlation matrix was generated using `corr()` to analyze the relationship between numerical variables. Highly correlated features were identified to determine which variables have the strongest influence on wine quality.

## Outlier Detection

Outliers in the **Alcohol** column were identified using a box plot and treated using filtering to improve data quality.

## Filtering and Sorting

The dataset was filtered based on alcohol content and wine quality. The data was sorted by the **Quality** column to analyze wines with different quality ratings.

## Data Visualization

The following visualizations were created:

* Bar Chart
* Histogram
* Scatter Plot
* Box Plot

These visualizations helped understand the distribution of wine quality and the relationship between alcohol content and quality.

## Key Findings

* Missing values and duplicate records were removed successfully.
* Statistical measures summarized the numerical features.
* Correlation analysis identified relationships between variables.
* Outliers were detected and treated using filtering.
* Visualizations provided useful insights into wine quality and alcohol content.

## Conclusion

The Wine Quality dataset was successfully analyzed using Exploratory Data Analysis (EDA). Data cleaning, statistical analysis, correlation analysis, outlier detection, filtering, sorting, and visualizations provided valuable insights into the factors affecting wine quality. The cleaned dataset is ready for further analysis and machine learning applications.

## Author

**Name:** Venkatesh Penki
