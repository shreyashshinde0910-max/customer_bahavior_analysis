# customer_bahavior_analysis
Data analytics project showcasing customer behavior analysis using Python, SQL and Power BI.

Overview

This project analyzes customer shopping behavior using Python, PostgreSQL, and Power BI. The objective is to uncover valuable business insights from customer purchase data through data cleaning, exploratory data analysis (EDA), SQL analysis, and interactive dashboard visualization.

The project demonstrates an end-to-end data analytics workflow, from raw data processing to actionable business recommendations. The analysis is based on approximately 3,900 customer purchase records covering demographics, shopping habits, product categories, and subscription behavior.

Dataset

The dataset contains customer shopping transactions with the following information:

Customer demographics (Age, Gender, Location)
Product information (Item Purchased, Category)
Purchase Amount (USD)
Subscription Status
Discount Applied
Previous Purchases
Shipping Type
Review Rating
Season and Shopping Frequency

Dataset Summary:

Rows: 3,900
Columns: 18
Missing Values: Review Rating column contained missing values that were cleaned during preprocessing.

Tools & Technologies

Python
Pandas
NumPy
Matplotlib
PostgreSQL
SQL
Power BI
Microsoft Excel
Jupyter Notebook

Project Workflow

1. Data Loading
Imported the dataset into Python using Pandas.
Performed initial data exploration using info(), describe(), and null value analysis.

2. Data Cleaning
Handled missing values in the Review Rating column.
Standardized column names.
Removed duplicate and redundant information.
Created new features such as Age Group.
Prepared clean data for SQL analysis.

3. Exploratory Data Analysis (EDA)
Analyzed customer demographics.
Explored sales distribution.
Examined product categories.
Studied customer purchasing behavior.
Visualized key trends using Python charts.

4. SQL Analysis (PostgreSQL)
Business questions answered include:

Revenue by Gender
High-Spending Discount Customers
Top Rated Products
Shipping Type Comparison
Subscribers vs Non-Subscribers
Discount Dependency by Product
Customer Segmentation
Top Products by Category
Repeat Buyer Analysis
Revenue by Age Group

5. Power BI Dashboard
Built an interactive dashboard featuring:

Total Sales
Total Customers
Average Purchase Amount
Average Rating
Sales by Category
Revenue by Age Group
Subscription Analysis
Outlet/Product Performance
Interactive Filters and Slicers

Dashboard Features

The Power BI dashboard provides:
Executive KPI cards
Interactive charts
Category-wise sales analysis
Customer segmentation
Revenue trends
Product performance
Dynamic filtering for deeper analysis

Key Results

Identified high-performing product categories.
Compared spending patterns across customer segments.
Analyzed subscription impact on revenue.
Evaluated discount effectiveness.
Identified top-rated and best-selling products.
Generated business recommendations for improving customer retention and sales performance.

How to Run

Clone or download this repository.
Install the required Python libraries.
Open the Jupyter Notebook.
Load the dataset.
Run the Python scripts for data cleaning and EDA.
Load the cleaned dataset into PostgreSQL.
Execute the SQL queries for business analysis.
Open the Power BI file to explore the interactive dashboard.

Project Outcome

This project demonstrates practical skills in data cleaning, exploratory data analysis, SQL querying, dashboard development, and business intelligence reporting. It showcases the complete data analytics lifecycle and is suitable for a professional data analyst portfolio.
