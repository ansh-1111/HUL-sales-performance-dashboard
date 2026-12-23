# HUL Sales Performance Dashboard | Tableau & SQL

**Tableau Desktop · Tableau Prep · SQL · Excel**

Which products are growing year over year but still missing their sales targets? This dashboard separates growth from target attainment so a sales manager can decide which products need a closer look.

[Tableau workbook](HUL%20POC.twbx) · [Full-size dashboard](Final%20Dashboard.png) · [SQL checks](#sql-checks)

[![Tableau dashboard with year-to-date KPIs, product rankings and category trends](Final%20Dashboard.png)](Final%20Dashboard.png)

## How to investigate a sales gap

1. Choose a reporting date and period. Compare year-to-date sales and quantity against the prior year.
2. Switch the product view between growth and target attainment. A product can improve on last year and still fall short of plan.
3. Compare the category trend with the overall trend before recommending a product-specific intervention.

## SQL checks

The [orders file](b2b_orders.csv) has **5,009 rows, 5,001 distinct rows and 5,000 order IDs**. One row is missing a product ID. These checks describe the source file before any workbook filters.

Import the CSV as `b2b_orders` with its original column names and run this query in SQLite.

```sql
WITH distinct_rows AS (
    SELECT DISTINCT * FROM b2b_orders
)
SELECT
    (SELECT COUNT(*) FROM b2b_orders) AS source_rows,
    COUNT(*) AS unique_rows,
    COUNT(DISTINCT Order_ID) AS order_ids,
    SUM(CASE WHEN NULLIF(TRIM(Product_ID), '') IS NULL
             THEN 1 ELSE 0 END) AS missing_product_ids
FROM distinct_rows;
```

**Why the distinction matters.** After removing eight exact repeats, order `B2B000013` still contains two different products. Deduplicating on order ID alone would discard a product line. Confirm the intended line-level key before adjusting reported sales.

## Data model

| File | What to check |
| --- | --- |
| [Products](products.csv) | Match product IDs to SKUs, brands and categories. Keep unmatched sales visible during reconciliation. |
| [Distributors](distributor_master_with_city_state.csv) | Use distributor IDs to add geographic context. |
| [Monthly targets](distributor_targets.csv) | Aggregate orders by distributor and month before comparing with monthly targets. Summing a repeated target on every order would inflate the denominator. |
