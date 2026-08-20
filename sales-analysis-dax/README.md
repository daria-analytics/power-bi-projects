# Sales Analysis with DAX

## Project Overview

This Power BI project consists of two related sales analysis tasks.

The first part focuses on grouping products into price categories and analyzing the number and share of sales within each category.

The second part focuses on sales performance by channel and includes several DAX measures for revenue, average price, sales volume, unique products, unique customers, and high-value sales.

## Part 1 — Price Category Analysis

Products were divided into four price categories:

- under 1,000
- 1,000–5,000
- 5,000–10,000
- over 10,000

The analysis includes:

- number of sales by price category;
- share of each category in total sales;
- a dedicated category dimension used for correct logical sorting;
- a one-to-many relationship between the category table and the sales table.

![Price category analysis](screenshots/price-category-analysis.png)

## Part 2 — Sales Channel Analysis

The second report analyzes sales performance across marketing channels.

The dashboard includes:

- total revenue by channel;
- average sale value by channel;
- number of sales by channel;
- number of unique product SKUs;
- number of unique customers;
- number of sales above 10,000;
- share of high-value sales.

![Sales channel analysis](screenshots/sales-channel-analysis.png)

## DAX Used

The project includes measures and calculated columns using:

- `SWITCH`
- `COUNTROWS`
- `SUM`
- `AVERAGE`
- `DISTINCTCOUNT`
- `ALL`
- `FILTER`
- `DIVIDE`
- `VAR`

Example of the high-value sales share measure:

```DAX
Доля продаж дорогих товаров =
VAR AllGoods =
    COUNTROWS(ALL('db sales'))

VAR ExpGoods =
    [Количество продаж товаров, цена которых была выше 10 000]

RETURN
    DIVIDE(ExpGoods, AllGoods)
```

## Key Results

- Total sales: **10,999**
- Sales above 10,000: **10,146**
- Share of high-value sales: **92.24%**
- Unique product SKUs: **441**
- Unique customers: **1,994**
- Products priced above 10,000 account for the vast majority of total sales.

## Tools & Skills

- Power BI
- DAX
- Data modeling
- Calculated columns
- Measures
- Filter context
- One-to-many relationships
- Sales analysis
- Data visualization

## Files

- `price-category-analysis.pbix` — price category analysis
- `sales-channel-analysis.pbix` — sales channel analysis
- `screenshots/price-category-analysis.png` — final dashboard for Part 1
- `screenshots/sales-channel-analysis.png` — final dashboard for Part 2

## Author

**Daria Sinitsina**  
Junior Data Analyst
