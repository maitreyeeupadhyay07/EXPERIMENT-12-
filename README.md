**AIM**

To perform categorical data analysis using Python, including frequency distribution, percentage analysis, cross-tabulation, grouping, filtering, and sorting of categorical variables.

---

**THEORY**

Categorical Data Analysis focuses on data that can be grouped into distinct categories such as Grade, Gender, Department, Category, or Payment Method. These variables are usually non-numeric and are analyzed to understand distribution patterns and relationships. The **Pandas** library provides powerful tools to efficiently handle and analyze such data.

Key concepts used in this experiment include:

* **Data Loading**:
  `pd.read_csv()` is used to load data from a CSV file into a DataFrame.

* **Frequency Count**:
  `value_counts()` counts the occurrences of each category, helping identify the most and least frequent values.

* **Percentage Distribution**:
  `value_counts(normalize=True)` provides proportions, making it easier to compare category distributions.

* **Cross Tabulation**:
  `pd.crosstab()` creates a contingency table to analyze relationships between two categorical variables.

* **Grouping Data**:
  `groupby()` is used to group data based on one or more columns and perform aggregate operations.

* **Creating DataFrame**:
  `pd.DataFrame()` helps in constructing structured datasets from dictionaries or lists.

* **Unique Values Analysis**:
  `unique()` returns all unique entries in a column, while `nunique()` gives the count of distinct values.

* **Data Filtering**:
  Conditional selection is used to extract specific subsets of data based on criteria.

* **Sorting Data**:
  `sort_values()` arranges data in ascending or descending order based on selected columns.

* **Display Function**:
  `display()` is commonly used in notebook environments for better visualization of DataFrames.

* **Advanced Grouping**:
  Combining `groupby()` with functions like `count()`, `size()`, or `agg()` allows deeper insights into categorical relationships.

Additionally, categorical data can be converted into a **category data type** in Pandas, which improves memory efficiency and performance when working with large datasets.

---

**CONCLUSION**

In this experiment, categorical data analysis was successfully performed using Python. Various operations such as frequency counting, percentage distribution, cross-tabulation, grouping, filtering, and sorting were implemented using Pandas functions. These techniques help in identifying patterns, understanding relationships, and analyzing distributions within categorical datasets.

The experiment also highlights the importance of organizing categorical data properly and using efficient methods for analysis. Overall, it demonstrates how Python and Pandas can be effectively used for data-driven insights and decision-making based on categorical variables.
