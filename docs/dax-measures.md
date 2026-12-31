# DAX Measures & Data Model Notes

## Star Schema Architecture
- **Fact Table:** DataCo order/sales transactions (`DataCoSupplyChainDataset`).
- **Dimension Tables:** Dedicated `Calendar`/Date table for time intelligence, paired with descriptive attributes covering `Market`, `Order Region`, `Shipping Mode`, and `Category Name`.
- **Relationships:** One-to-many (`1:*`) single-direction filtering from dimension tables into the fact table.

## Core Measures
```dax
-- Total Sales
Total Sales = [Paste your formula here]

-- Total Profit
Total Profit = [Paste your formula here]

-- Total Orders
Total Orders = [Paste your formula here]

-- Profit Margin %
Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)

-- Late Delivery Risk %
Late Delivery Risk % = [Paste your formula here]

-- Prior Year Sales (if used)
Sales PY = [Paste your formula here]

-- YoY Sales Growth % (if used)
Sales YoY % = DIVIDE([Total Sales] - [Sales PY], [Sales PY], 0)
```

## Design Notes
- Explicit DAX measures power all headline KPIs rather than implicit column aggregations: **$36.78M** Total Sales, **$3.97M** Total Profit, **65,752** Total Orders, **10.78%** Profit Margin %, and **54.83%** Late Delivery Risk %.
- Safe division via `DIVIDE(..., ..., 0)` prevents divide-by-zero errors when slicers return empty periods.
