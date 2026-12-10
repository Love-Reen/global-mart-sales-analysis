# Global Mart Sales Performance Analysis (Power BI)

A **5-page interactive Power BI report** on a fictional global retailer's sales, profitability, product mix, regions and customer ordering. It has a companion **Python data-quality audit** that checks the data behind the report.

> **Data-quality finding:** three placeholder sale values ($500,000, $99,999 and $9,999) account for **56% of recorded revenue**. They drive the report's December peak and the West's sales lead. See [the audit](#data-quality-audit) for what changes once they're removed.

## Business question

*How is Global Mart performing, and where should leadership focus to grow revenue, protect margins and fix weak spots?*

## Report pages

| Page | Answers | Main visuals |
|---|---|---|
| **1. Sales Overview** | Are we growing, profitable, and is discounting working? | KPI strip (sales, profit, margin, average discount, sales per order), daily sales, profit by quarter, discount vs profit by sub-category |
| **2. Product Analysis** | What sells, what makes money, what's sitting on shelves? | Orders by sub-category, sales by category, top products by sales and profit, discount treemap, slow-mover and late-shipment cards |
| **3. Regional Analysis** | Which regions drive growth, and which depend on discounts? | Sales and profit by region, average discount by region, US state map, discount share |
| **4. Customer Analysis** | How do customers buy, and do discounts win business or destroy margin? | Sales trend, category contribution %, best sellers, discount vs profit scatter, order table |
| **5. Executive Analysis** | What's the one-page story, and what next quarter? | Decomposition tree (region → category → sub-category → state), same period last year, KPI strips, insights and recommendations panel |

Slicers for Year, Quarter, Month and Region appear on every page, with page-specific slicers for Sub-Category, State, Product, Order ID and Category. Every visual cross-filters the others.

## Data model

- **`GlobalMart_Sales_Data`** (fact table): 1,010 order lines with Order ID, order and ship dates, region, state, category, sub-category, product, sales, quantity, discount and profit, from December 2022 to December 2024
- **`Date`**: calendar dimension joined on order date, for time intelligence
- **`Parameter`**: field parameter for switching the analysis dimension on page 5

**DAX measures (24):** Total Sales, Total Profit, Profit Margin %, Average Discount, Average Sales per Order, Profit per Order, Order Count, Sales LY and YoY Sales Growth %, Profit Growth YoY, Sales Growth MoM, Cumulative Sales, Sales Forecast (three-month moving average), Sales Contribution by Category %, Slow Moving Product Sales (bottom five products), Late Shipments (shipped more than two days after the order), Average Order Processing Time and Best Year by Profit.

**Custom visuals:** calendar month slicer, Change Chart, Icon Array, Flow Map, tMap and MapBySquillion (US state map).

## Data quality audit

[`notebooks/data_quality_audit.ipynb`](notebooks/data_quality_audit.ipynb) reads the table straight from the `.pbix` with `pbixray` and checks it:

| Check | Rows |
|---|---|
| Placeholder-like sales (≥ $9,999): $500,000, $99,999 and $9,999 | 3 |
| Region = "Unknown", all with Sales = 0 | 60 |
| Ship date before order date | 35 |
| Duplicate Order IDs | 10 |

The `Total orders` measure uses `DISTINCTCOUNT(Order Date)`, so it counts days with orders (546), not orders (1,000). The model's `Order Count` measure is correct.

![Monthly sales with and without the placeholder rows](images/monthly_sales_with_and_without_outliers.png)

### Which insights hold

| Report insight | Without the 3 placeholder rows |
|---|---|
| Sales peak in December | ❌ Monthly sales are flat; December is average |
| West has the highest sales | ❌ West ranks 3rd of 4 (South $129K, Central $124K, West $116K, East $107K) |
| Office Supplies dominate | ⚠️ Only slightly: the categories are within about 10% of each other on sales and profit |
| Discounts average ~24% and reduce profit | ✅ The average discount is 24.1%, and discount vs profit correlates at −0.24 |

![Clean data by region, category and discount](images/clean_region_category_discount.png)

### Recommendations that still apply
1. **Tighten discounting**, especially in the East (26% average). Profit falls as discount rises.
2. **Fix data capture**: block placeholder amounts, require a region and validate that ship date is on or after order date.
3. **Re-check seasonality** once the data is clean. The current data doesn't support a Q4 or December push.

**To fix the report itself in Power BI Desktop:** in Power Query, filter out `Sales >= 9999`, `Sales <= 0` and `Region = "Unknown"`. Change `Total orders` to `DISTINCTCOUNT('GlobalMart_Sales_Data'[Order ID])`. Then update the page 5 insights panel.

## Repository structure

```
├── report/
│   └── global_mart_sales_performance_report.pbix   # Power BI report (data embedded)
├── notebooks/
│   └── data_quality_audit.ipynb                    # reads the .pbix and audits the data
├── data/
│   └── global_mart_sales.csv                       # CSV export of the embedded table
├── images/                                         # charts used in this README
└── LICENSE
```

## How to open

- **Report:** open `report/global_mart_sales_performance_report.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/), which is free. The data is embedded.
- **Audit:** `pip install pandas matplotlib pbixray jupyter`, then open the notebook from the `notebooks/` folder.

## Author

**Doreen Wathimu Gitari**, Data Analyst · [GitHub](https://github.com/Love-Reen)
