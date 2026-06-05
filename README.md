# Sales-Trend-Analysis-SQL

Sales Trend Analysis Using Aggregations

Objective

Analyze monthly revenue and order volume using SQL aggregate functions.

Tools Used

- SQLite
- SQL

Dataset

online_sales table containing:

- order_id
- order_date
- amount
- product_id

SQL Concepts Used

- GROUP BY
- ORDER BY
- SUM()
- COUNT(DISTINCT)
- Aggregate Functions

Query Performed

Calculated:

1. Monthly Revenue using SUM(amount)
2. Monthly Order Volume using COUNT(DISTINCT order_id)

Grouped data by Year and Month.

Output

Year| Month| Revenue| Orders
2025| 01| 15000| 120
2025| 02| 18000| 145
2025| 03| 22000| 170
2025| 04| 25000| 185
2025| 05| 28000| 210
2025| 06| 32000| 240

Learning Outcome

- Understanding Aggregate Functions
- Grouping Data by Month and Year
- Revenue Trend Analysis
- Order Volume Analysis
- SQL Reporting Techniques
