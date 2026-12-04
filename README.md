# E-Commerce Sales and Customer Analytics using MySQL

## Project Overview

This project focuses on analyzing an e-commerce business database using MySQL. It explores sales performance, customer purchasing behavior, product performance, revenue trends, payment methods, and operational efficiency.

The project uses a relational database consisting of seven interconnected tables and SQL queries to extract meaningful business insights.

## Technologies Used
- MySQL 8.0+
- SQL
- MySQL Workbench

## Database Schema

The database contains the following seven tables:

1. **Customers** – Customer information, contact details, and registration dates.
2. **Categories** – Product categories and descriptions.
3. **Products** – Product details, prices, SKUs, and category references.
4. **Orders** – Customer orders, order dates, statuses, and delivery dates.
5. **Order Items** – Products purchased, quantities, and purchase-time prices.
6. **Payments** – Payment methods, amounts, and payment statuses.
7. **Reviews** – Product ratings and customer reviews.

### Entity Relationship Diagram

![E-Commerce Database ER Diagram](images/er_diagram.png)

## Dataset

The project uses SQL-generated sample data:

| Entity | Records |
|---|---:|
| Customers | 200 |
| Categories | 6 |
| Products | 30 |
| Orders | 1,500 |
| Order Items | Approximately 3,750 |
| Payments | 1,500 |
| Reviews | Approximately 900 |

The data is generated using SQL scripts and is deterministic.

## SQL Concepts Implemented

### 1. Basic SQL Operations
- SELECT, WHERE, DISTINCT
- ORDER BY and LIMIT
- BETWEEN and LIKE

### 2. Aggregate Functions
- COUNT()
- SUM()
- AVG()
- MIN() and MAX()
- GROUP BY and HAVING

### 3. Joins
- INNER JOIN
- LEFT JOIN
- SELF JOIN
- Multi-table joins

### 4. Business Analytics
- Total revenue analysis
- Monthly sales analysis
- Average Order Value (AOV)
- Best-selling products
- Category-wise revenue
- Order status distribution

### 5. Advanced SQL
- Common Table Expressions (CTEs)
- Window Functions
- ROW_NUMBER()
- RANK() and DENSE_RANK()
- LAG()
- NTILE()
- Running totals
- Month-over-month revenue growth

### 6. Customer Analytics
- Customer segmentation
- Repeat purchase rate
- Customer Lifetime Value (CLV)
- Churn analysis
- Cohort retention analysis

### 7. Operational Analytics
- Order cancellation analysis
- Average delivery time
- Payment method analysis
- Product ratings and revenue comparison
- Frequently purchased product combinations

### 8. Database Optimization
- Views
- Stored Procedures
- Indexing
- EXPLAIN query analysis

## Business Problems Addressed

This project explores several practical business questions:

1. Which products generate the highest revenue?
2. Which product categories contribute most to sales?
3. Who are the highest-spending customers?
4. What percentage of customers make repeat purchases?
5. How does monthly revenue change over time?
6. Which customers may be at risk of churn?
7. Which payment methods generate the highest transaction value?
8. Which products are frequently purchased together?
9. Which categories have higher order cancellation rates?
10. How long does delivery take across different cities?

**Revenue Definition:** Revenue calculations in the core sales analytics section consider delivered orders only. Payment analytics separately consider payments with Paid status.

## Project Execution

Run the SQL files in the following order:

1. `01_schema.sql` – Create the database and tables.
2. `02_data.sql` – Populate the database with sample records.
3. `03_queries.sql` – Execute analytical queries and create views, stored procedures, and indexes.


## Key Learning Outcomes

- Designed and implemented a relational database.
- Practiced complex SQL queries using multiple tables.
- Applied advanced SQL concepts for business analysis.
- Analyzed customer purchasing patterns and sales performance.
- Explored database indexing and query optimization.

---

**Project Domain:** E-Commerce Analytics  
**Database:** MySQL  
**Project Type:** SQL / Business Analytics
