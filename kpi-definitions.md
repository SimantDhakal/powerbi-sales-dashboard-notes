# KPI Definitions

Portfolio project by Simant Dhakal (December 2026). Definitions for a Power BI sales dashboard using synthetic data.

| KPI | Definition | Source columns | Notes |
|---|---|---|---|
| Total Revenue | Sum of quantity * unit_price across all order lines in the selected filters | fact_orders[quantity], fact_orders[unit_price] | Currency format; responds to date, city and category slicers |
| Order Count | Number of distinct orders | fact_orders[order_id] | DISTINCTCOUNT so multi-line orders count once |
| Average Order Value | Total Revenue divided by Order Count | Derived from the two measures above | DIVIDE avoids divide-by-zero errors when filters select no orders |
| Revenue YoY % | Change in revenue versus the same period last year, as a percentage | fact_orders revenue with dim_date[date] | Needs a marked date table; blank when there is no previous-year data |
| Units Sold | Total quantity sold, used on the Products page | fact_orders[quantity] | Grouped by dim_product[product_name] for top products by quantity |
| Revenue by City | Total Revenue grouped by city, used on the Regions page | fact_orders revenue with dim_city[city] | City names must be cleaned (trimmed, proper case) so variants group together |

## Refresh and cleaning rules
- Refresh: reload fact_orders and the dimension tables together so new orders always have matching product, date and city rows; check row counts after each refresh.
- Dates: order_date must be a real date in yyyy-mm-dd format and must exist in dim_date; text dates break time-intelligence measures such as Revenue YoY %.
- Duplicates: check duplicate order_id values before loading; look-alike rows with unique Order IDs are separate orders and must be kept.
- Text: trim spaces and use proper case for city and product names so grouping and slicers do not split one value into several.
- Missing or invalid values: flag orders with missing product_id, quantity <= 0, or unit_price < 0 instead of silently including them in KPIs.
- Synthetic data only in this portfolio project — no real customer data.
