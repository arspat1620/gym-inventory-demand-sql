# Gym Inventory & Demand Analysis (SQL)

## Overview
This project analyses inventory and demand for a chain of gyms and yoga studios using SQL. It identifies slow-moving and top-earning products, how often products run out of stock, and how demand changes over time by category. As real data was unavailable, a year of sales and stock data (2026) was simulated in Python and loaded into a SQLite database. The whole analysis can be re-run on new data in one step.

## Database Schema
| Table | Purpose | Key columns |
|:--|:--|:--|
| `products` | Product catalogue (40 products, 4 categories) | product_id, name, category, unit_price |
| `sales` | One row per purchase | sale_id, sale_date, customer |
| `sale_items` | One row per product in a purchase | sale_id, product_id, quantity, total_price |
| `stock_snapshot` | Daily stock level per product | snapshot_date, product_id, quantity_on_hand |

`sale_items` links to `sales` and `products` through foreign keys. Revenue is stored at the time of sale, so later price changes do not alter past records.

## Analyses
**1. ABC classification**
Ranks products by revenue and labels them A (first 80% of cumulative revenue), B (next 15%) and C (last 5%). Uses a join, CTEs and a window function.

**2. Stock-out frequency**
Counts stock-out events (a day with zero stock following a day with stock) separately from the total days out of stock, using the `LAG()` window function. This distinguishes products that run out often from products that stay empty for long periods.

**3. Demand trend by category**
Reports monthly units and revenue for each category, with the month-over-month change in units.

## Key Findings
- Revenue is concentrated in a small group of products, mostly Equipment, which should receive the closest stock monitoring.
- Stock-outs are spread across many products (the most affected had 20 to 23 events in the year), which points to reorder timing and supplier lead times instead of individual items.
- Category demand is stable through the year, with no sustained growth or seasonal peak.

## Automation
The notebook includes a pipeline script that rebuilds the database from CSV files and re-runs every saved query, writing each result to a results folder. To analyse a new month, replace the source CSV files with the updated data and run the pipeline cells again.

## Repository Contents
- `gym_inventory_demand.ipynb`: the full workflow (schema creation, data generation, database load, the three SQL queries, pipeline script and results)

## Tools
Python, pandas, NumPy, SQLite, SQL (CTEs, window functions), Google Colab

## Limitations
The data is simulated, so the patterns reflect the rules used to generate it. In particular, demand has no built-in seasonality or growth, and stock-outs follow the simulated reorder rules. The same queries should be run on real records before operational decisions are made.
