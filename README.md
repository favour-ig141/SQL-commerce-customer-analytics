# E-commerce Customer Revenue & Behaviour Analysis

## Project Overview

This project uses Microsoft SQL Server and T-SQL to analyse customer purchasing behaviour, revenue contribution and customer inactivity within an e-commerce dataset.

The objective is to demonstrate how relational data can be queried, validated and transformed into useful business information for customer analysis, revenue reporting and commercial decision-making.

The project focuses on customer revenue ranking, customer segmentation, regional performance, product-category performance and rule-based inactivity identification.

## Business Problem

E-commerce businesses need to understand where revenue comes from, which customers contribute most to sales and how purchasing behaviour differs across customer groups.

This analysis addresses questions such as:

- Who are the highest-revenue-generating customers?
- What percentage of revenue comes from the top 10 customers?
- How does revenue vary across regions?
- Which product categories generate the most revenue?
- How does revenue change over time?
- Which customers have not placed an order within the last 90 days?

## Dataset

The repository contains four CSV files:

| File | Description |
|---|---|
| `customers project sql.csv` | Customer information, region and signup date |
| `orders project sql.csv` | Order IDs, customer IDs, order dates and recorded order amounts |
| `order_details project sql.csv` | Product IDs, quantities and unit prices for order items |
| `products project sql.csv` | Product names and product categories |

The data represents a sample e-commerce transaction environment.

## Tools and Technologies

- Microsoft SQL Server
- SQL Server Management Studio (SSMS)
- T-SQL
- Common Table Expressions (CTEs)
- Window functions
- Aggregate functions
- JOIN operations
- Date calculations
- Data-quality checks

## Data Quality and Validation

The SQL script includes checks for:

- Duplicate customer IDs.
- Missing customer IDs, names and regions.
- Differences between recorded order totals and revenue recalculated from order-detail quantities and unit prices.

The revenue validation query compares each order's recorded total with the sum of its order-detail line values.

## Analysis Performed

### 1. Total Company Revenue

Calculated total revenue from order-detail records using quantity multiplied by unit price.

### 2. Top 10 Customers by Revenue

Joined customers, orders and order details to calculate customer-level revenue and identify the ten highest-revenue customers.

### 3. Revenue Contribution of Top 10 Customers

Calculated the percentage contribution of each of the top ten customers to overall customer revenue.

### 4. Regional Performance Analysis

Evaluated revenue, distinct customer counts and average recorded order value across regions.

### 5. Product Category Performance

Analysed revenue and recorded order-detail line counts across product categories.

**Metric note:** The query uses `COUNT(od.quantity)`, which counts order-detail rows rather than summing units sold. It should therefore not be described as a true total-unit count.

### 6. Monthly Sales Trend

Grouped revenue by order year and month to examine sales patterns over time.

### 7. Customer Revenue Ranking

Used `DENSE_RANK()` to rank customers based on total revenue.

### 8. Customer Segmentation

Used `NTILE(3)` to divide customers with recorded revenue into three ranked groups based on spending.

The resulting values are numbered 1, 2 and 3. The SQL script does not define fixed monetary thresholds for these groups.

### 9. Customer Inactivity Analysis

Used the most recent order date for each customer and `DATEDIFF()` to identify customers whose last recorded purchase was at least 90 days before the date the query is executed.

This is a rule-based inactivity indicator, not a machine-learning churn prediction model.

## Screenshots and Query Results

### Customer Revenue Ranking

![Customer Revenue Ranking](<CUSTOMER REVENUE RANKING .png>)

### Customer Segmentation

![Customer Segmentation](<CUSTOMER SEGMENTATION RANKING.png>)

### Customer Inactivity Analysis

![Customer Churn Risk](<CUSTOMER CHURN RISK SHOT.png>)

### Top Customer Revenue Contribution

![Top Customer Revenue Contribution](<contribution of top check shot.png>)

## How to Run the Project

1. Install Microsoft SQL Server.
2. Install SQL Server Management Studio.
3. Download or clone this repository.
4. Create a database for the project.
5. Import the four CSV files into SQL Server.
6. Ensure the imported table names match the names referenced in `SQLQuery PROJECT.sql`.
7. Open `SQLQuery PROJECT.sql` in SSMS.
8. Execute the queries and review the outputs.

The script references the following tables:

- `CUSTOMERS`
- `ORDERS`
- `ORDER_DETAILS`
- `PRODUCTS`

## Business Insights and Potential Applications

The analysis provides a foundation for:

- Identifying customers with high revenue contribution.
- Understanding revenue concentration.
- Comparing regional performance.
- Reviewing product-category revenue.
- Monitoring customer inactivity.
- Improving the reliability of transaction reporting.

The business can use these findings to investigate customer engagement, retention opportunities and revenue performance.

## Limitations

- The dataset is a sample e-commerce dataset, not evidence of a live company's financial performance.
- The 90-day inactivity rule is a simple operational definition and does not establish permanent customer churn.
- The customer segmentation uses relative ranking through `NTILE(3)`, rather than predefined spending thresholds.
- The current SQL script does not create reusable SQL views.
- Customers without recorded orders are not included in the last-order inactivity query.
- The product-category query counts order-detail records rather than summing quantities sold.

## Project Outcome

This project demonstrates practical SQL skills in data validation, relational joins, revenue calculations, customer ranking, segmentation, regional analysis and date-based customer inactivity reporting.
