# Superstore Sales Analysis — SQL & Power BI

## Project Overview
An advanced end-to-end sales analysis project using PostgreSQL and Power BI. 
Raw sales data is loaded into a real PostgreSQL database, analysed using 
advanced SQL queries, and presented through an interactive Power BI dashboard.

## Dataset
- **Source:** Kaggle — Superstore Sales Dataset
- **Size:** 9,800 transactions across 4 years (2015-2018)
- **Coverage:** US sales data across 4 regions, 49 states, 17 sub-categories

## Tools & Technologies
- **PostgreSQL 18** — Database storage and querying
- **Python** — Data loading, SQL execution, Excel export (Pandas, SQLAlchemy)
- **Power BI** — Interactive dashboard with DAX measures
- **Jupyter Notebook** — Analysis and documentation
- **GitHub** — Version control and portfolio hosting

## Project Architecture
Raw CSV → Python/Pandas → PostgreSQL Database → SQL Analysis → Excel Export → Power BI Dashboard

## SQL Concepts Demonstrated
- **Aggregations** — SUM, COUNT, AVG, GROUP BY
- **Window Functions** — SUM() OVER, AVG() OVER, RANK() OVER, LAG()
- **CTEs** — Multiple Common Table Expressions for complex analysis
- **Date Functions** — DATE_TRUNC, TO_DATE for time series analysis
- **PARTITION BY** — Ranking customers within segments
- **Month over Month Growth** — LAG() for period comparisons
- **Percentage Contributions** — Cross joins with aggregates

## Key Analysis Performed

### 1. Regional Performance
- West region leads with $710K total sales
- South has highest average order value at $243.52
- Central region has the most room for growth

### 2. Monthly Sales Trend
- Clear seasonal pattern — September, November, December spike every year
- January and February consistently drop post-holiday
- November 2018 was the best single month at $117,938
- Overall revenue grew from $479K (2015) to $782K (2018)

### 3. Sub-Category Performance
- Phones (#1) and Chairs (#2) lead revenue
- Copiers have highest average sale at $2,215 per order
- Fasteners generate lowest value — only $14 average sale
- Technology drives 30%+ of total revenue despite fewer orders

### 4. Customer Segmentation
- Home Office customers have highest individual spend (Sean Miller: $25K)
- Consumer segment has most customers but lower individual spend
- Corporate segment is most consistent in spending patterns

### 5. Shipping Analysis
- Standard Class dominates at 59.79% of all orders
- All shipping modes have similar average order values (~$230)

### 6. Geographic Performance
- California is #1 state with $446K total sales
- Virginia has highest average order value at $315 despite fewer orders
- New York and Texas round out the top 3

## Dashboard Features
- 4 KPI cards — Total Sales, Orders, Avg Order Value, Top State
- Monthly sales trend line with 3-month rolling average
- Sub-category performance bar chart
- Interactive US map with sales bubbles by state
- Shipping mode donut chart
- Region slicer filtering all visuals simultaneously

## Dashboard Preview
![Dashboard](dashboard_preview.png)

## How to Run This Project
1. Install PostgreSQL and create a database called `sales_analysis`
2. Download dataset from Kaggle: search "Superstore Sales Dataset"
3. Install dependencies:
pip install pandas sqlalchemy psycopg2-binary openpyxl
4. Run `analysis.ipynb` cells in order
5. Open `Superstore_Sales_Dashboard.pbix` in Power BI Desktop

## SQL Skills Demonstrated
This project covers the most commonly tested SQL concepts in Data Analyst interviews:
- Window functions (RANK, LAG, SUM OVER, AVG OVER)
- CTEs for readable, reusable query logic
- Date truncation and time series analysis
- Percentage calculations across groups
- Multi-table aggregations

## Author
**Abhishek More** 
