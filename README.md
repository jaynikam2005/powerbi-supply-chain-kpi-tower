# Supply Chain & Delivery KPI Control Tower (Power BI)

An interactive two-page **Power BI** control tower built on the **DataCo Smart Supply Chain** dataset to monitor revenue, profitability, quarterly demand trajectory, and late-delivery risk drivers across shipping modes, markets, regions, and product categories.

## Key Highlights & Findings
- **Scale & Headline KPIs:** Tracks **$36.78M** in Total Sales, **$3.97M** in Total Profit (**10.78%** Profit Margin), **65,752** orders, and a **54.83%** Late Delivery Risk rate.
- **Quarterly Baseline & Forecast:** Sales held steady around **$3.0M–$3.3M** per quarter through Q3 2017. Q1 2018 reflects a partial/incomplete window (**$331.65K** recorded actuals vs. a **$3.21M** forecasted run rate), with a 4-quarter seasonal forecast and 95% confidence band from Q3 2017.
- **Category Concentration:** **Fishing** is the largest revenue contributor at **18.84%** (**$6.93M**) of Total Sales.
- **Late Delivery Risk Drivers (AI Visuals):** Key Influencers and Decomposition Tree analysis highlight elevated late-delivery risk in **First Class** (+41.53% average increase) and **Second Class** (+17.64% average increase) shipping modes, with granular drill-downs across **Market → Order Region → Category Name**.
- **Category Risk Watchlist:** Surfaces high-risk categories such as **Golf Bags & Carts** (68.85% late delivery risk, 17.46% margin), **Lacrosse** (60.06%), and **Pet Supplies** (58.94%).

## Dashboard Walkthrough

### Page 1: Executive Revenue, Margin & Trend Overview
![Page 1 Executive Overview](assets/page1-executive-overview.png)
- **Top KPI Cards:** Total Sales, Total Profit, Total Orders, Late Delivery Risk %, and Profit Margin %.
- **Interactive Slicers:** Filter dynamically by `Market` (Africa, Europe, LATAM, Pacific Asia, USCA) and `Shipping Mode` (First Class, Same Day, Second Class, Standard Class).
- **Sales & Profit by Category:** Horizontal comparison of top-to-bottom product categories.
- **Quarterly Trend & Forecast:** `Total Sales` by Year and Quarter with forecast line and confidence shading.

### Page 2: Late Delivery Root-Cause & Category Performance
![Page 2 Risk Root Cause](assets/page2-risk-root-cause.png)
- **Key Influencers & Top Segments:** Identifies conditions driving higher `Late Delivery Risk %`.
- **Decomposition Tree:** Interactive drill-down (`Shipping Mode → Market → Order Region → Category Name`).
- **Category Performance Table:** Compares `Total Orders`, `Total Sales`, `Total Profit`, `Profit Margin %`, and `Late Delivery Risk %` (sorted descending by risk).

## Data Modeling & DAX Architecture
- **Modeling:** Star schema separating dimensional context from transactional order/sales metrics, with a dedicated calendar/date structure for time intelligence and period-over-period comparisons.
- **Core Metrics:** Explicit DAX measures for revenue, profit, margin ratio, prior-period/YoY comparisons, and late-delivery risk rate using safe division (`DIVIDE`).

## Repository Contents
- `DataCo_Control_Tower.pbix` — Power BI source report
- `DataCo_Supply_Chain_Control_Tower.pdf` — Two-page PDF snapshot
- `assets/` — Dashboard screenshots used in documentation
- `docs/` — Supporting notes on DAX measures and data preparation

## License
Released under the **MIT License**. See `LICENSE` for details.
