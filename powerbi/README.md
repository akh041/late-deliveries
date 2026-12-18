# Late deliveries dashboard (Power BI)

Interactive 4-page Power BI report built on the same *DataCo Smart Supply Chain* data as the Python analysis in this repository (172,765 delivered order lines, 2015-2018). The notebook explains and predicts late deliveries; the dashboard lets an operations manager follow them and test a fix.

## Pages
1. **Overview**: order lines, sales, late delivery rate (57.3%), monthly trend with month-over-month change, late rate by shipping mode, sales by market. Slicers on market, segment, shipping mode and year.
2. **Root causes**: promised vs actual lead time by shipping mode, late rate by order hour (60% after 12:00 vs 54% before), late rate by region, matrix shipping mode × delivery status.
3. **What-if**: late rate if the promised lead time of each mode were set at the 80th percentile of observed lead times (First Class 2 days, Same Day 1, Second Class 5, Standard 6): from **57.3% to 3.9%**.
4. **Business impact**: sales delivered late by market, late rate by department and customer segment, sales by category.

## Data model
Star schema:
- `orders` (fact table, one row per order line), loaded and typed in **Power Query**
- `Calendar` (date table, marked as date table) linked on `order_date`
- `Promise` (current vs realistic promised lead time per shipping mode) linked on `shipping_mode`

## DAX measures
`Late rate`, `Late order lines`, `Avg delay when late (days)`, `Sales delivered late` (`CALCULATE`), `% sales delivered late`, `Late rate with realistic promise`, `Late lines avoided`, `Late rate vs previous month` (`DATEADD`), with `DIVIDE` and variables. See `mesures_DAX.txt` or `late_deliveries_dashboard.SemanticModel/definition/tables/`.

## How to open
1. Unzip `orders_clean_pbi.zip` (cleaned order lines, 19 columns, no personal data).
2. Open `late_deliveries_dashboard.pbip` in Power BI Desktop (saved as a Power BI Project, so the model and report are readable text files: TMDL and JSON).
3. In *Transform data*, point the `orders` source to the folder where you unzipped the CSV, then *Refresh*.

---
Aksel Khelifa, engineering student at Mines Nancy (Industrial & Decision Engineering)
