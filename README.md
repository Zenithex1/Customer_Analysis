# Customer Shopping Behavior Analysis

I cleaned a customer shopping dataset with Python, loaded it into MySQL, answered 10 business questions with SQL, and built a Power BI dashboard.

## Dataset

3,900 customer purchases and 18 columns (age, gender, item, category, purchase amount, season, review rating, subscription, shipping, discount and more).


## What I did

1. Cleaned the data in Python (pandas): filled 37 missing review ratings, renamed columns, made an age group column, and dropped a duplicate column.
2. Loaded it into MySQL with SQLAlchemy.
3. Wrote 10 SQL queries (GROUP BY, subquery, CASE WHEN, CTE, window function).
4. Built a Power BI dashboard.

## Some findings

- Subscribers do not spend more than other customers ($59.49 vs $59.87 on average).
- Men bring more revenue because there are more male customers, the average purchase is almost the same.
- Clothing is about 45% of total revenue.

## Files

- `Customer_shopping.ipynb` - data cleaning and loading into MySQL
- `sql_analysis.sql` - SQL questions
- `shopping.pbix` - Power BI dashboard

## Tools

Python, pandas, SQLAlchemy, MySQL, SQL, Power BI
