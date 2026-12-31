# Data Dictionary & ETL Notes

## Dataset Overview
- **Source:** Public DataCo Smart Supply Chain dataset (`DataCoSupplyChainDataset.csv`, Latin-1 / Encoding `28591`, comma-delimited)
- **Raw Schema:** 53 columns (51 retained after ETL)
- **Analyzed Scope:** 65,752 orders spanning January 2015 – Q1 2018

## Key Fields Used
| Field | Data Type | Role | Description |
| :--- | :--- | :--- | :--- |
| `Market` | `text` | Slicer / Dimension | High-level region (`Africa`, `Europe`, `LATAM`, `Pacific Asia`, `USCA`) |
| `Order Region` | `text` | Drill-down / Dimension | Sub-region used inside the Decomposition Tree |
| `Shipping Mode` | `text` | Slicer / Key Influencer | Fulfillment tier (`First Class`, `Second Class`, `Same Day`, `Standard Class`) |
| `Category Name` | `text` | Axis / Table | Product category for revenue, profit, and late-risk tracking |
| `order date (DateOrders)` | `datetime` | Date / Trend | Order timestamp used for quarterly trend and forecasting |
| `shipping date (DateOrders)` | `datetime` | Date / Operations | Shipment timestamp |
| `Days for shipping (real)` | `Int64` | Operations | Actual days taken to ship |
| `Days for shipment (scheduled)` | `Int64` | Operations | Scheduled shipping days (SLA benchmark) |
| `Sales` | `number` | Fact Metric | Revenue aggregated into `Total Sales` |
| `Order Profit Per Order` | `number` | Fact Metric | Profit aggregated into `Total Profit` and `Profit Margin %` |
| `Late_delivery_risk` | `Int64` | Fact Metric | Binary flag aggregated into `Late Delivery Risk %` |

## Power Query (ETL) Cleaning Steps
1. **Ingest CSV:** Loaded `DataCoSupplyChainDataset.csv` with 53 columns, comma delimiter, and encoding `28591`.
2. **Promote Headers:** Converted the first row into column headers (`PromoteAllScalars = true`).
3. **Set Data Types (`en-US` locale):** Cast all 53 columns explicitly to `text`, `Int64.Type`, `number`, or `datetime` so numeric formatting and date parsing stay consistent across machines.
4. **Remove Unneeded Columns:** Dropped `Customer Password` and `Product Image` to eliminate sensitive/binary-like clutter.

### Power Query M Code
```powerquery
let
  Source = Csv.Document(
    File.Contents("C:\path\to\DataCoSupplyChainDataset.csv"),
    [Delimiter = ",", Columns = 53, Encoding = 28591]
  ),
  #"Promoted headers" = Table.PromoteHeaders(Source, [PromoteAllScalars = true]),
  #"Changed column type" = Table.TransformColumnTypes(
    #"Promoted headers",
    {
      {"Type", type text},
      {"Days for shipping (real)", Int64.Type},
      {"Days for shipment (scheduled)", Int64.Type},
      {"Benefit per order", type number},
      {"Sales per customer", type number},
      {"Delivery Status", type text},
      {"Late_delivery_risk", Int64.Type},
      {"Category Id", Int64.Type},
      {"Category Name", type text},
      {"Customer City", type text},
      {"Customer Country", type text},
      {"Customer Email", type text},
      {"Customer Fname", type text},
      {"Customer Id", Int64.Type},
      {"Customer Lname", type text},
      {"Customer Password", type text},
      {"Customer Segment", type text},
      {"Customer State", type text},
      {"Customer Street", type text},
      {"Customer Zipcode", Int64.Type},
      {"Department Id", Int64.Type},
      {"Department Name", type text},
      {"Latitude", type number},
      {"Longitude", type number},
      {"Market", type text},
      {"Order City", type text},
      {"Order Country", type text},
      {"Order Customer Id", Int64.Type},
      {"order date (DateOrders)", type datetime},
      {"Order Id", Int64.Type},
      {"Order Item Cardprod Id", Int64.Type},
      {"Order Item Discount", type number},
      {"Order Item Discount Rate", type number},
      {"Order Item Id", Int64.Type},
      {"Order Item Product Price", type number},
      {"Order Item Profit Ratio", type number},
      {"Order Item Quantity", Int64.Type},
      {"Sales", type number},
      {"Order Item Total", type number},
      {"Order Profit Per Order", type number},
      {"Order Region", type text},
      {"Order State", type text},
      {"Order Status", type text},
      {"Order Zipcode", Int64.Type},
      {"Product Card Id", Int64.Type},
      {"Product Category Id", Int64.Type},
      {"Product Description", type text},
      {"Product Image", type text},
      {"Product Name", type text},
      {"Product Price", type number},
      {"Product Status", Int64.Type},
      {"shipping date (DateOrders)", type datetime},
      {"Shipping Mode", type text}
    },
    "en-US"
  ),
  #"Removed columns" = Table.RemoveColumns(#"Changed column type", {"Customer Password", "Product Image"})
in
  #"Removed columns"
```

## Data Quality Caveat: Incomplete Q1 2018
- The dataset ends early in Q1 2018, leaving **$331.65K** in recorded quarterly sales compared to the steady **$3.0M–$3.3M** baseline from 2015–Q3 2017.
- To prevent that partial quarter from skewing projections, the Page 1 forecast ignores the last 2 points (`Ignore the last = 2`, `Seasonality = 4`, `95%` confidence interval) to estimate a **$3.21M** Q1 2018 run rate.
