# Customer Shopping Behavior Analysis

## Project Overview
This is an end-to-end Data Analytics project focused on analyzing customer shopping behavior using Python, MySQL, and Power BI.

The project analyzes 3,900 customer purchase records to identify purchasing patterns, customer segments, product preferences, discount usage, and subscription behavior.

## Tools & Technologies
- Python
- Pandas
- MySQL
- SQLAlchemy
- Power BI
- Jupyter Notebook

## Project Workflow

### 1. Python – Data Cleaning & EDA
- Loaded and explored customer shopping data.
- Handled 37 missing values in Review Rating.
- Standardized column names.
- Created customer age groups using `pd.qcut()`.
- Transformed purchase frequency.
- Exported cleaned data to CSV.
- Loaded cleaned data into MySQL using SQLAlchemy.

### 2. MySQL – Business Analysis
Performed 10 business analyses:
- Revenue by Gender
- Discount Users Spending Above Average
- Top 5 Products by Average Review Rating
- Average Purchase by Shipping Type
- Subscribers vs Non-subscribers
- Discount Purchase Percentage by Product
- Customer Segmentation
- Top 3 Products within Each Category
- Subscription Status among Repeat Buyers
- Revenue Contribution by Age Group

### 3. Power BI – Dashboard
Created an interactive dashboard with:
- Customer Count
- Average Purchase Amount
- Average Review Rating
- Subscription Status
- Revenue by Category
- Sales by Category
- Revenue by Age Group
- Sales by Age Group
- Interactive Slicers

## Key Business Insights
- Total Customer Records: 3,900
- Loyal Customers: 3,116
- Returning Customers: 701
- New Customers: 83
- Highest Revenue Category: Clothing ($104,264)
- Highest Discount Purchase Rate: Hat (50%)

## Repository Files
- `customers_trendts.ipynb` – Python analysis
- `Customer_Trends_Analysis.sql` – SQL queries
- `Customer trends reports.pbix` – Power BI dashboard
- `cleaned_customer_data.csv` – Cleaned dataset
- `customer_shopping_behavior.csv` – Original dataset
- Project Report PDF – Complete project documentation

## Conclusion
This project demonstrates an end-to-end data analytics workflow, from data cleaning and exploration to SQL-based business analysis and interactive dashboard development.

**Tools:** Python | Pandas | MySQL | Power BI


