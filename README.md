# Kijiji Commerce | Business Intelligence Report

**DSA 3050A · Business Intelligence & Data Visualization**  
**Project status:** Power BI report built; final evidence and submission packaging in progress · **Currency:** KES · **Dataset:** Synthetic teaching data

> A practical Power BI project exploring sales, customers, returns, profitability and store-month targets for Kijiji Commerce, a fictional Kenyan omnichannel retailer.

## Live Power BI report

[Open the Kijiji Commerce Power BI report](https://app.powerbi.com/groups/me/reports/88f40bd5-e1a1-44c3-9466-40fc1180e6eb/2597442dbc15473ed5b9?experience=power-bi)

**Access note:** This is a Power BI Service report link. Viewers may need to sign in and have permission to access the report. It is not a public Publish to web link.

## Project at a glance

|  |  |
|---|---|
| **Student registration number** | 672535 |
| **Business questions** | Which stores, products and channels perform well? Where do returns affect profitability? Which stores meet their monthly targets? |
| **Tools** | Power BI Desktop · Power Query · DAX · Git/GitHub |
| **Reporting period** | Order dates from 1 January 2024 to 31 December 2025 |
| **Final report** | Four interactive report pages, supported by data documentation and validation checks |

## Project contents

| Folder / file | What it contains |
|---|---|
| `data/raw/` | Seven source CSV files used in the analysis. The original files are retained as source data. |
| `powerbi/Kijiji_Commerce_BI.pbix` | The Power BI report file. |
| `powerbi/Kijiji_Commerce_Theme.json` | The report theme. |
| `docs/` | Source data profile, report design guide, and the editable practical documentation (`DOCUMENTATION FINAL EXAM.wps`). |
| `screenshots/` | Dashboard-page screenshots, Power Query profiling/cleaning evidence, DAX measure captures and validation screenshots. |

**Useful project notes:** [Data profile](docs/data_profile.md) · [Report design guide](docs/report_design.md)

## Dataset overview

The project uses seven CSV tables:

| Source file | Rows | Columns |
|---|---:|---:|
| `stores.csv` | 12 | 4 |
| `products.csv` | 120 | 7 |
| `customers.csv` | 2,200 | 5 |
| `orders.csv` | 12,000 | 7 |
| `order_lines.csv` | 36,073 | 7 |
| `returns.csv` | 2,353 | 5 |
| `monthly_targets.csv` | 288 | 4 |
| **Total** | **53,046** | — |

The monthly target table contains targets for 12 stores across 24 months. The data is synthetic and is used only for this academic practical.

## Power BI data model

The report uses six active relationships:

| One side | Many / related side | Cardinality | Filter direction |
|---|---|---|---|
| `customers[CustomerID]` | `orders[CustomerID]` | One-to-many | Single |
| `stores[StoreID]` | `orders[StoreID]` | One-to-many | Single |
| `stores[StoreID]` | `monthly_targets[StoreID]` | One-to-many | Single |
| `orders[OrderID]` | `order_lines[OrderID]` | One-to-many | Single |
| `products[ProductID]` | `order_lines[ProductID]` | One-to-many | Single |
| `order_lines[LineID]` | `returns[LineID]` | One-to-one | Both |

Revenue targets are stored at store-month grain. They should be analysed at that grain and not summed after being expanded across order-line records, which could inflate target values.

## Business rules

- Only orders with `OrderStatus = Completed` count toward sales, revenue, COGS and profit.
- A blank `DiscountPct` is treated as a 0% discount in the calculation logic.
- Shipping is excluded from net revenue.
- Returns value is displayed as a positive amount and deducted once from net sales before returns.
- Revenue targets are recorded at store-month grain. Avoid duplicating targets when analysing order-line data.
- The dataset is synthetic; it does not describe real customers or a real retailer.

## DAX measures

The report includes measures for the main financial and performance calculations:

- Gross Sales
- Discount Amount
- Net Sales Before Returns
- Returns Value
- Net Revenue
- Cost of Goods Sold (COGS)
- Gross Profit
- Gross Margin %
- Completed Orders
- Average Order Value
- Return Rate %
- Revenue Target
- Target Attainment %

Additional helper measures support target-period actual revenue and revenue variance.

## Report pages

| Page | Main purpose |
|---|---|
| **01 · Executive Overview** | Net revenue, gross profit, gross margin, completed orders, target attainment and monthly revenue trend. Includes date, store and channel slicers. |
| **02 · Sales & Customers** | Category, brand, store, customer segment, acquisition channel and top-product performance. |
| **03 · Returns & Profitability** | Return value and rate, return reasons, category performance and profitability. |
| **04 · Target Monitoring** | Store-month actual revenue compared with target, target attainment and revenue variance. |

The report design and visual style are described in [the report design guide](docs/report_design.md).

### Screenshot evidence

The repository includes screenshots for all four dashboard pages and supporting development checks:

| Evidence | Repository file |
|---|---|
| Executive Overview | [page_01_executive.png](screenshots/page_01_executive.png) |
| Sales & Customers | [page_02_sales_customers.png](screenshots/page_02_sales_customers.png) |
| Returns & Profitability | [page_03_returns_profit.png](screenshots/page_03_returns_profit.png) |
| Target Monitoring | [page_04_targets.png..png](screenshots/page_04_targets.png..png) |

Additional screenshots record table imports, column quality, selected cleaning steps, DAX measures, model view and manual validation.

## Validation checks

The following manual checks were used to test key calculations against individual records and a store-month target:

| Test | Checked result |
|---|---|
| Completed order `O000001` | Gross Sales: KES 127,706.74; Discount Amount: KES 10,050.52; Net Sales Before Returns and Net Revenue: KES 117,656.22; COGS: KES 84,868.00; Gross Profit: KES 32,788.22; Completed Orders: 1. |
| Cancelled order `O000030` | Financial measures and Completed Orders return zero. |
| Return `R00001` / line `O000011-L2` | Returned quantity: 1 of 4; unit price: KES 18,064.06; discount: 15%; Returns Value: KES 15,354.45. |
| Store `S01`, January 2024 | Revenue Target: KES 8,145,028.00; Actual Net Revenue: KES 3,673,254.08; Target Attainment: 45.10%. |

These checks support the tested calculations. They do not replace testing every possible filter combination or every row in the dataset.

## Remaining submission evidence

The core Power BI report and its principal calculations have been built and checked. The repository is still being prepared for final academic submission.

- [x] Seven source CSV files included
- [x] Initial source-data profile documented
- [x] Power BI report saved in `powerbi/Kijiji_Commerce_BI.pbix`
- [x] Six active model relationships configured
- [x] Main DAX measures created
- [x] Four report pages created
- [x] Manual calculation checks completed for selected records and one store-month
- [x] Four dashboard-page screenshots and supporting Power Query/DAX/validation evidence uploaded to `screenshots/`
- [x] Editable practical documentation uploaded to `docs/DOCUMENTATION FINAL EXAM.wps`
- [ ] Update the executive findings with quantified insights from the final report
- [ ] Review the final repository and Moodle submission requirements

## Limitations and interpretation

The source data is synthetic teaching data. The results demonstrate how business intelligence methods can be used to explore performance, but they should not be interpreted as actual business results. Descriptive patterns and differences do not, by themselves, establish the causes of performance changes. Findings and recommendations in the final practical write-up should be supported by figures visible in the report.


*Project repository documentation · Last updated: 14 December 2026*
