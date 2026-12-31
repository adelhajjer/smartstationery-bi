# SmartStationery – Dataset

Data used in the graduation project **SmartStationery: Business Intelligence and Predictive Analytics for Sales Performance and Demand Forecasting** (University of Petra, Department of Business Intelligence and Data Analytics, 2026/2027).

The dataset represents a Jordanian stationery and toys retailer, *Middle East Stationery & Toys*. Currency: **JOD**.

## Files

| File | Rows | Description |
|---|---|---|
| `Middle_East_Stationery_Dataset.xlsx` | 3 sheets | Master workbook: `Orders`, `Products`, `Suppliers` |
| `Orders.csv` | 98,000 | One row per sold product line, 1 Jan 2023 – 27 Oct 2026 |
| `Products.csv` | 4,899 | Product catalogue (35 categories, 198 brands) |
| `Suppliers.csv` | 22 | Supplier master data |

The CSV files are exports of the three workbook sheets (UTF-8, comma-separated, header row). Dates are written as `YYYY-MM-DD HH:MM:SS` (Orders) and `YYYY-MM-DD` (Products). Read `Phone_Number` as text to keep the leading zero.

## Relationships

```
Suppliers (Supplier_ID) 1 ──< Products (Supplier_ID, Product_ID) 1 ──< Orders (Product_ID)
```

All `Orders.Product_ID` values exist in `Products`; all `Products.Supplier_ID` values exist in `Suppliers`.

## Columns

### Orders.csv
| Column | Type | Description |
|---|---|---|
| Order_ID | text | `ORD-YYYY-NNNNN`, unique, numbered in date order |
| Order_Date | datetime | Date and time of sale |
| Product_ID | text | FK → Products |
| Quantity | integer | Units sold on the line (1–60) |
| Unit_Price | decimal (JOD) | Price charged per unit |
| Total_Amount | decimal (JOD) | `Quantity × Unit_Price × (1 − Discount_Percentage/100)`, rounded to 2 dp |
| Payment_Method | text | Cash, Visa, Mastercard, CliQ, Cash on Delivery |
| Discount_Percentage | integer | 0, 5, 10, 15, 20, 25, 30 |

### Products.csv
| Column | Type | Description |
|---|---|---|
| Product_ID | text | `PRD-0001` … `PRD-4899`, unique |
| Product_Name | text | Brand + item type + variant |
| Category | text | 35 categories (20 stationery, 15 toys) |
| Brand | text | 198 brands |
| Purchase_Price | decimal (JOD) | Catalogue purchase cost |
| Selling_Price | decimal (JOD) | Catalogue list price |
| Stock_Quantity | integer | Units on hand (single snapshot) |
| Supplier_ID | text | FK → Suppliers |
| Product_Rating | decimal | 1.0–5.0 |
| Warranty_Months | integer | 0, 3, 6, 12, 24 |
| Launch_Date | date | Date the item was listed |

### Suppliers.csv
| Column | Type | Description |
|---|---|---|
| Supplier_ID | text | `SUP-01` … `SUP-22`, unique |
| Supplier_Name | text | Supplier name |
| City | text | Jordanian city |
| Phone_Number | text | Landline, leading zero |
| Categories_Supplied | text | Broad category label (10 labels) |
| Payment_Terms | text | Net 30 / Net 45 / Net 60 / Cash on Delivery |
| Lead_Time_Days | integer | Typical restock lead time (3–30) |
| Supplier_Rating | decimal | 1–5 |

## Notebooks (run on Google Colab, read data directly from this repository)

| Notebook | Purpose | Open in Colab |
|---|---|---|
| `01_data_cleaning_and_transformation.ipynb` | Quality checks, type standardisation, derived fields, star schema, aggregates, export | https://colab.research.google.com/github/adelhajjer/smartstationery-bi/blob/main/01_data_cleaning_and_transformation.ipynb |
| `02_exploratory_data_analysis.ipynb` | Distributions, trend, seasonality, weekday/hour, categories, Pareto, discounts, payments, suppliers, inventory | https://colab.research.google.com/github/adelhajjer/smartstationery-bi/blob/main/02_exploratory_data_analysis.ipynb |
| `03_forecasting_models.ipynb` | Seasonal naive, Holt-Winters, SARIMA(X), XGBoost — rolling-origin backtest and final forecasts | https://colab.research.google.com/github/adelhajjer/smartstationery-bi/blob/main/03_forecasting_models.ipynb |
| `04_replenishment_scenario.ipynb` | Replenishment decision support: forecast × stock × lead time → Stock-out / Reorder / Adequate / Excess, purchase list, back-to-school backtest | https://colab.research.google.com/github/adelhajjer/smartstationery-bi/blob/main/04_replenishment_scenario.ipynb |


## Report and presentation

| File | Content |
|---|---|
| `report/SmartStationery_Report.docx` | Full project report (data, cleaning, EDA, dashboard, forecasting, replenishment, results, references) |
| `presentation/SmartStationery_Defense.pptx` | Defense presentation |

## Outputs

- `outputs/cleaning/` — star schema (`fact_sales`, `dim_product`, `dim_supplier`, `dim_date`) and aggregates (daily, weekly, monthly, category-month, category-week, product-month), plus the quality-check log. Load these into Power BI.
- `outputs/eda/` — summary tables from the exploratory analysis.
- `outputs/forecasting/` — model metrics (`forecast_metrics.csv`), rolling-origin forecasts, selected models and the final forecast `forecast_oct2026_jan2027.csv`.
- `outputs/replenishment/` — purchase list (Nov 2026 – Jan 2027), purchase list by supplier with order-by dates, excess-stock list, live and backtest runs.
- `figures/eda/`, `figures/forecasting/`, `figures/replenishment/` — all figures used in the report.
- `figures/dashboard/` — captures of the five Power BI dashboard pages.

## Power BI dashboard

`powerbi/SmartStationery_Dashboard_v2.zip` contains the Power BI project (PBIP): a TMDL semantic model (star schema, relationships, DAX measures) and a PBIR report with five pages — Executive Overview, Sales & Seasonality, Products & Profitability, Suppliers & Inventory, Demand Forecast & Replenishment. All tables are loaded by Power Query from the CSV files in `outputs/` of this repository, so the dashboard refreshes whenever the notebooks are re-run and committed.

Ready-to-open file: `powerbi/SmartStationery_Dashboard.pbix` (data embedded, no refresh needed).

Project source: download `powerbi/SmartStationery_Dashboard_v2.zip`, extract it, open `SmartStationery_Dashboard.pbip` in Power BI Desktop and click **Refresh** (connect anonymously to `raw.githubusercontent.com` when prompted).

## Loading

```python
import pandas as pd
orders    = pd.read_csv("Orders.csv", parse_dates=["Order_Date"])
products  = pd.read_csv("Products.csv", parse_dates=["Launch_Date"])
suppliers = pd.read_csv("Suppliers.csv", dtype={"Phone_Number": str})
df = orders.merge(products, on="Product_ID").merge(suppliers, on="Supplier_ID", suffixes=("", "_supplier"))
```

## Licence / use

Prepared for academic use in the SmartStationery graduation project.
