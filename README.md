# Retail-Orders-Data-Analytics
A retail sales analytics project using Python and SQL to identify top products, regional trends, monthly sales patterns, and year-over-year growth to support data-driven business decisions.


📌 Project Overview

This project analyzes a real-world retail orders dataset using Python, Pandas, and SQL to generate meaningful business insights.
The analysis identifies top-performing products, regional sales patterns, year-over-year trends, and category-wise performance, helping businesses optimize inventory, pricing, and marketing strategies.

📁 Dataset Summary

Total Records: 9,994 orders

Columns Include: Order Date, Region, Category, Sub-Category, Product ID, Cost Price, List Price, Quantity, Discount, Revenue, Profit, etc.

Computed Fields:

sale_price = list_price * quantity * (1 - discount/100)

profit = sale_price - (cost_price * quantity)

🧪 Technologies Used

Python: Pandas, NumPy

SQL: Window Functions, CTEs, Aggregations

Jupyter Notebook for exploration & visualization

Excel/CSV for dataset storage

📊 Key Insights
✅ 1. Top Revenue Products

Identified the Top 10 revenue-generating products, with the highest product generating ₹245K+ in sales.

✅ 2. Regional Best-Selling Products

Ranked the Top 5 products in each region, helping tailor regional inventory & promotional strategies.

✅ 3. Year-Over-Year Sales Comparison

Compared monthly sales for 2022 vs 2023, highlighting seasonal trends and performance dips.

✅ 4. Category Peak Months

Determined the best sales month for each category, useful for forecasting & campaign planning.

✅ 5. Sub-Category Growth

Found that “Supplies” grew by 137.6% from 2022 to 2023 — the highest YoY growth among sub-categories.

🧾 SQL Queries Used

The project uses SQL to perform:

Top 10 revenue product extraction

Region-wise ranking with ROW_NUMBER()

Month-over-month comparison using CASE WHEN

Category peak month detection

YoY percentage growth calculation using window aggregations
