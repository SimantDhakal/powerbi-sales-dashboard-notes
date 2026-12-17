# DAX Measures

Portfolio project by Simant Dhakal (December 2026). Design notes for a Power BI sales dashboard using synthetic data. The model is a star schema: fact_orders joined to dim_product, dim_date and dim_city. Revenue on each fact row is quantity * unit_price.

## Total Revenue
```dax
Total Revenue =
SUMX (
    fact_orders,
    fact_orders[quantity] * fact_orders[unit_price]
)
```
Explanation: SUMX goes row by row through fact_orders, multiplies quantity by unit price for each order line, and adds the results. This avoids needing a separate revenue column, although a calculated column would also work.

## Order Count
```dax
Order Count =
DISTINCTCOUNT ( fact_orders[order_id] )
```
Explanation: Counts each order_id once, so an order with several product lines is still one order.

## Average Order Value
```dax
Average Order Value =
DIVIDE ( [Total Revenue], [Order Count] )
```
Explanation: Total revenue divided by the number of orders. DIVIDE returns blank instead of an error when the order count is zero, for example when a filter selects a city with no orders.

## Revenue YoY %
```dax
Revenue Previous Year =
CALCULATE (
    [Total Revenue],
    SAMEPERIODLASTYEAR ( dim_date[date] )
)

Revenue YoY % =
DIVIDE (
    [Total Revenue] - [Revenue Previous Year],
    [Revenue Previous Year]
)
```
Explanation: SAMEPERIODLASTYEAR shifts the selected dates in dim_date back one year so CALCULATE can get last year's revenue for the same period. Revenue YoY % is the change divided by last year's revenue, formatted as a percentage. This needs a proper date table (dim_date) marked as the date table, with a relationship to fact_orders[order_date].

## Notes
- Measures respond to slicers and filters (city, product category, date), so the same measure works on the Overview, Products and Regions pages.
- Format Total Revenue and Average Order Value as currency, Order Count as a whole number, and Revenue YoY % as a percentage with one decimal place.
