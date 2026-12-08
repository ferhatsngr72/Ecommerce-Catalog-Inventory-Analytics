# E-Commerce Catalog Cleansing & Inventory Risk Analytics

## Project Overview
This project focuses on auditing, standardizing, and analyzing an e-commerce product catalog across 6 categories (`Electronics`, `Apparel`, `Home & Kitchen`, `Sports & Outdoors`, `Beauty & Personal Care`, and `Office Supplies`). The objective is to clean raw catalog inconsistencies and surface revenue drivers, high-return outliers, and stockout risks for commercial and operations teams.

## Key Insights & Executive Summary
* **Portfolio Totals:** **$175,063.10** total gross revenue across **4,510** units sold, with a **6.34%** portfolio average return rate and **407** total remaining units in stock.
* **Top Revenue Drivers:** **Electronics** leads all categories at **$84,471.25** (48.2% of total revenue), driven by *Mechanical Gaming Keyboard* ($32,725.00), *Noise Cancelling Earbuds* ($17,098.10), and *Wireless Ergonomic Mouse* ($16,194.60).
* **High Return Rate Alerts:** **Apparel** (14.96% avg) and **Home & Kitchen** (10.98% avg) exceed the 6.34% portfolio average, flagged by *Slim Fit Denim Jeans* (35.00% return rate) and *Ceramic Pour-Over Kettle* (32.94%, Review Needed).
* **Out-of-Stock & Backorder Risks:** Five SKUs sit at 0 stock—*Noise Cancelling Earbuds* and *Waterproof Running Jacket* (Backordered), plus *Insulated Water Bottle 32oz*, *Organic Argan Hair Oil*, and *Mesh Lumbar Support Cushion* (Out of Stock)—representing **$43,960.60** in at-risk revenue.
* **Urgent Low-Stock Warnings:** Three high-velocity items are critically low: *Cotton Crewneck T-Shirt* (2 units left, 420 sold), *Wireless Ergonomic Mouse* (3 units left, 540 sold), and *Mechanical Gaming Keyboard* (4 units left, 275 sold)[cite: 16].

## Dashboard & Summary Preview
![E-Commerce Category & Risk Summary](executive_summary.png)

## Tools & Methodology
* **Tools:** Google Sheets / Microsoft Excel
* **Data Cleaning & Auditing:** Standardized product titles, categories, and stock statuses across SKUs with documented audit notes.
* **KPI & Risk Formulas:** Built category-level revenue aggregations, return rate percentages, and stock alert thresholds to prioritize restocking and product quality reviews.
