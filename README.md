# SQL Exploratory Data Analysis & Data Warehouse Analytics

End-to-end **T-SQL** exploratory data analysis (EDA), business KPI reporting, and customer/product segmentation built on a star-schema Data Warehouse (`gold.fact_sales`, `gold.dim_customers`, `gold.dim_products`), alongside foundational SQL practice labs.

---

## Repository Structure

```text
sql-exploratory-data-analysis/
├── README.md
├── dwh-analytics/                         # Main Data Warehouse Analytics Project
│   ├── 01_exploration.sql                 # Schema, dimensions, date ranges & demographics
│   ├── 02_magnitude_and_ranking.sql       # Core KPIs, country/category totals & Top/Bottom 5 products
│   ├── 03_trends_and_part_to_whole.sql    # MoM/YoY trends, running totals & category % share
│   ├── 04_segmentation.sql                # Product cost tiers & customer VIP/Regular/New segments
│   ├── 05_report_customers.sql            # Reusable gold.report_customers SQL view
│   └── 06_report_products.sql             # Reusable gold.report_product SQL view
├── practice-labs/                         # Foundational SQL Exercises (SalesDB & Company DB)
│   ├── salesdb_window_functions.sql       # LAG, FIRST_VALUE, LAST_VALUE, RANK
│   ├── salesdb_subqueries.sql
│   ├── salesdb_joins_and_set_operators.sql
│   └── company_db_queries.sql
└── data/                                  # Source CSVs & SQL Server backup
    ├── DataWarehouseAnalytics.bak
    ├── Customers.csv
    ├── Employees.csv
    ├── Orders.csv
    ├── OrdersArchive.csv
    └── Products.csv
```

---

## Main Project: Data Warehouse Analytics (`dwh-analytics/`)

### Data Model
Star schema in the `gold` layer:
- **Fact Table:** `gold.fact_sales` (`order_number`, `product_key`, `customer_key`, `order_date`, `sales_amount`, `quantity`, `price`)
- **Dimension Tables:** `gold.dim_customers`, `gold.dim_products`

### Analysis & Reporting Modules

| Step | Script | Focus & SQL Techniques |
| :--- | :--- | :--- |
| **01** | `01_exploration.sql` | Metadata inspection (`INFORMATION_SCHEMA`), distinct countries/categories, customer age & order date spans (`DATEDIFF`, `MIN`/`MAX`) |
| **02** | `02_magnitude_and_ranking.sql` | Executive KPI summary (`UNION ALL`), revenue & quantity by country/category, Top 5 best & worst performing products (`TOP`, `GROUP BY`) |
| **03** | `03_trends_and_part_to_whole.sql` | Month-over-month & year-over-year product performance (`LAG`, `AVG() OVER`), cumulative monthly revenue (`DATETRUNC`, `SUM() OVER`), category contribution % |
| **04** | `04_segmentation.sql` | Product segmentation by cost (`Below 100`, `100-500`, `500-1000`, `Above 1000`) and customer segmentation by spend & lifespan (`VIP`, `Regular`, `New`) |
| **05** | `05_report_customers.sql` | Production view `gold.report_customers` with age groups, customer segments, recency, lifespan, average order value (AOV), and average monthly spend |
| **06** | `06_report_products.sql` | Production view `gold.report_product` with `High-Performer` / `Mid-Range` / `Low-Performer` tiers, recency, lifespan, average order revenue (AOR), and average monthly revenue |

---

## How to Run

1. Open **SQL Server Management Studio (SSMS)** or **Azure Data Studio**.
2. Restore `data/DataWarehouseAnalytics.bak` to create the `DataWarehouseAnalytics` database.
3. Run the scripts in `dwh-analytics/` sequentially (`01` through `06`).
4. Query the generated reporting views directly:
   ```sql
   SELECT * FROM gold.report_customers;
   SELECT * FROM gold.report_product;
   ```

---

## Skills Demonstrated
- **T-SQL:** CTEs, Window Functions (`LAG`, `FIRST_VALUE`, `LAST_VALUE`, `SUM() OVER`, `AVG() OVER`, `RANK`), `CASE` segmentation, `DATETRUNC`, `DATEDIFF`
- **Data Modeling & BI Prep:** Star-schema querying and reusable `gold` reporting views
