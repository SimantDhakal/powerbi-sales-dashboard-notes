# Power BI Sales Dashboard — Design Notes

Portfolio project by Simant Dhakal (December 2026) while upskilling in Power BI. Design documentation for a sales dashboard using synthetic data.

## Dashboard pages
1. Overview: revenue, orders, average order value KPIs
2. Products: top products by revenue and quantity
3. Regions: revenue by city with map and bar chart

## Data model
Star schema: fact_orders joined to dim_product, dim_date, dim_city.
