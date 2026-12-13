# Kijiji Commerce | Source Data Profile

**Course:** DSA 3050A — Business Intelligence & Data Visualization  
**Scenario:** Kijiji Commerce (fictional Kenyan omnichannel retailer)  
**Profile status:** Initial source-data profile · before Power Query cleaning  
**Currency:** Kenyan shillings (KES)

> **Source snapshot** — This profile describes the untouched examination CSVs, before Power Query cleaning.

| Source files | Source rows* | Stores | Target months |
|---:|---:|---:|---:|
| **7 CSVs** | **53,046** | **12** | **24** |

<small>*Total of the row counts across the seven files; it is not a distinct-entity count after combining tables.</small>

---

## 1. Source and scope

The supplied dataset contains seven CSV files and `DATA_DICTIONARY_AND_RULES.txt`. The source data is synthetic teaching data, not genuine customer or business records. The data dictionary states that order dates cover 1 January 2024 to 31 December 2025.

The original CSV files have been copied without modification into `data/raw/`. All cleaning and type conversion will be carried out in Power Query so that the raw source remains unchanged.

## 2. File inventory, grain and key

| Source file | Rows | Columns | Grain | Primary key |
|---|---:|---:|---|---|
| `stores.csv` | 12 | 4 | One row per store | `StoreID` |
| `products.csv` | 120 | 7 | One row per product | `ProductID` |
| `customers.csv` | 2,200 | 5 | One row per customer | `CustomerID` |
| `orders.csv` | 12,000 | 7 | One row per order | `OrderID` |
| `order_lines.csv` | 36,073 | 7 | One row per order line | `LineID` |
| `returns.csv` | 2,353 | 5 | One row per return record | `ReturnID` |
| `monthly_targets.csv` | 288 | 4 | One row per store per calendar month | `TargetID` |

The target table has 12 stores and 24 months (January 2024–December 2025), giving 288 distinct store-month combinations.

## 3. Column inventory

Column names below are recorded as supplied in the CSV files.

### `stores.csv` — 12 rows

`StoreID`, `StoreName`, `Region`, `StoreType`

### `products.csv` — 120 rows

`ProductID`, `ProductName`, `Category`, `Subcategory`, `UnitCostKES`, `ListPriceKES`, `Brand`

### `customers.csv` — 2,200 rows

`CustomerID`, `CustomerSegment`, `County`, `JoinDate`, `AcquisitionChannel`

### `orders.csv` — 12,000 rows

`OrderID`, `OrderDate`, `CustomerID`, `StoreID`, `SalesChannel`, `PaymentMethod`, `OrderStatus`

### `order_lines.csv` — 36,073 rows

`LineID`, `OrderID`, `ProductID`, `Quantity`, `UnitPriceKES`, `DiscountPct`, `ShippingKES`

### `returns.csv` — 2,353 rows

`ReturnID`, `LineID`, `ReturnDate`, `ReturnQty`, `ReturnReason`

### `monthly_targets.csv` — 288 rows

`TargetID`, `StoreID`, `MonthStart`, `RevenueTargetKES`

## 4. Key and relationship checks

The following checks were run against the untouched CSVs:

| Check | Result |
|---|---:|
| Duplicate values in `stores.StoreID` | 0 |
| Duplicate values in `products.ProductID` | 0 |
| Duplicate values in `customers.CustomerID` | 0 |
| Duplicate values in `orders.OrderID` | 0 |
| Duplicate values in `order_lines.LineID` | 0 |
| Duplicate values in `returns.ReturnID` | 0 |
| Duplicate values in `monthly_targets.TargetID` | 0 |
| Orphan `orders.CustomerID` values | 0 |
| Orphan `orders.StoreID` values | 0 |
| Orphan `order_lines.OrderID` values | 0 |
| Orphan `order_lines.ProductID` values | 0 |
| Orphan `returns.LineID` values | 0 |
| Orphan `monthly_targets.StoreID` values | 0 |
| Duplicate complete rows across the seven CSVs | 0 in each file |

The checks indicate that the supplied primary keys are unique and the tested foreign-key references resolve to their parent tables. These results should be rechecked after Power Query transformations.

## 5. Missing values and data-quality observations

| Table / field | Initial observation | Initial interpretation / planned handling |
|---|---|---|
| `order_lines.DiscountPct` | 539 blank values | The supplied business rules define a blank discount as 0%. The Power Query cleaning evidence shows the blank-discount handling step; see [order_lines_discount_cleaned.png](../screenshots/order_lines_discount_cleaned.png). |
| `orders.SalesChannel` | 226 values contain leading and/or trailing spaces | A cleaned SalesChannel query is documented in [orders_saleschannel_cleaned.png](../screenshots/orders_saleschannel_cleaned.png). |
| `products.Category` | 3 values contain leading and/or trailing spaces | The category Trim operation is documented in [products_category_trimmed.png](../screenshots/products_category_trimmed.png). |
| `orders.OrderDate` | 292 dates use `dd/mm/yyyy`; 11,708 use `yyyy-mm-dd` | The mixed-format date conversion and final date validation are documented in [orders_date_cleaned_final.png](../screenshots/orders_date_cleaned_final.png). |
| `orders.OrderStatus` | 11,564 `Completed`; 436 `Cancelled` | Both statuses are valid business values. Measures for sales, profit and revenue must include only completed orders. |
| `returns.ReturnDate` | 66 return dates occur after 31 December 2025; maximum observed date is 29 January 2026 | Do not delete automatically. A return can occur after its order; check date relationships and the reporting date policy. |

No missing values were found in the other columns of the seven CSV files during the initial scan.

## 6. Numeric range checks

| Table / field | Minimum | Maximum | Initial observation |
|---|---:|---:|---|
| `order_lines.Quantity` | 1 | 4 | No zero or negative quantities found. |
| `order_lines.UnitPriceKES` | 418.79 | 23,675.14 | No zero or negative prices found. |
| `order_lines.DiscountPct` (nonblank) | 0 | 20 | Nonblank discounts fall between 0% and 20%. |
| `order_lines.ShippingKES` | 0 | 400 | No negative shipping values found; shipping is excluded from revenue by the business rules. |
| `products.UnitCostKES` | 353 | 13,805 | No zero or negative costs found. |
| `products.ListPriceKES` | 418.79 | 23,675.14 | No zero or negative list prices found. |
| `returns.ReturnQty` | 1 | 4 | No zero or negative return quantities found. |
| `monthly_targets.RevenueTargetKES` | 2,524,876 | 8,488,715 | No zero or negative targets found. |

Return quantities were also aggregated by `LineID` and compared with the ordered quantity. No order line was returned for more units than its recorded quantity. Each returned line had one return record in this source file. All 2,353 return records were linked to completed orders.

## 7. Date coverage

| Date field | Observed range |
|---|---|
| `orders.OrderDate` | 1 January 2024 – 31 December 2025 |
| `customers.JoinDate` | 1 January 2022 – 14 November 2024 |
| `returns.ReturnDate` | 5 January 2024 – 29 January 2026 |
| `monthly_targets.MonthStart` | 1 January 2024 – 1 December 2025 |

The source contains two date formats, so locale-aware parsing was important to avoid day/month interpretation errors. The repository includes screenshots of the conversion process and the final date check: [orders_date_conversion.png](../screenshots/orders_date_conversion.png), [orders_date_cleaned_final.png](../screenshots/orders_date_cleaned_final.png) and [orders_date_range.png](../screenshots/orders_date_range.png). The order-date reporting range remains 1 January 2024 to 31 December 2025.

## 8. Business-rule implications for modelling and analysis

1. Only orders where `OrderStatus = Completed` qualify for sales, revenue, COGS and profit measures.
2. A blank `DiscountPct` means zero discount.
3. Gross sales are based on `Quantity × UnitPriceKES` for qualifying order lines.
4. Net sales before returns are based on the discounted line value.
5. Returns value is calculated using returned quantity and the discounted selling price, and must be subtracted once from net sales before returns.
6. Shipping is recorded per order line but excluded from net revenue.
7. Monthly targets are at store-month grain. They must not be summed after being repeated across order lines.
8. Original data is synthetic and must not be described as actual Kijiji Commerce customer or company data.

## 9. Power Query profiling and cleaning evidence

The initial profiling screenshots for the Stores and Products tables are saved in the repository. The supplied practical documentation records these checks:

### Stores table

All four fields — `StoreID`, `StoreName`, `Region` and `StoreType` — were set to Text. Column Quality showed 100% valid values, 0% errors and 0% empty values. `StoreID` and `StoreName` each had 12 distinct and 12 unique values. `Region` had 4 distinct values and `StoreType` had 2.

Evidence: [stores_initial_import.png](../screenshots/stores_initial_import.png) and [stores_column_quality.png](../screenshots/stores_column_quality.png).

### Products table

The final data types recorded in the practical documentation are Text for `ProductID`, `ProductName`, `Category`, `Subcategory` and `Brand`; Whole Number for `UnitCostKES`; and Decimal Number for `ListPriceKES`. The price field was changed from Whole Number to Decimal Number because it contains decimal prices.

Column Quality showed 100% valid values, 0% errors and 0% empty values across all seven fields. The profile recorded 120 distinct and unique ProductIDs, 7 distinct Category values, 11 distinct Subcategory values and 4 distinct Brand values.

Evidence: [products_column_quality.png](../screenshots/products_column_quality.png) and [products_category_trimmed.png](../screenshots/products_category_trimmed.png).

### Other recorded Power Query work

The repository also contains screenshots documenting the imported tables and cleaning/evidence checks for the following:

- Discount blanks in `order_lines[DiscountPct]`: [order_lines_discount_cleaned.png](../screenshots/order_lines_discount_cleaned.png).
- Sales channel whitespace: [orders_saleschannel_cleaned.png](../screenshots/orders_saleschannel_cleaned.png).
- Mixed order-date conversion and final range: [orders_date_cleaned_final.png](../screenshots/orders_date_cleaned_final.png).
- Monthly target table profiling: [monthly_targets_final_quality.png](../screenshots/monthly_targets_final_quality.png).
- Returns profile and dates: [returns_column_quality.png](../screenshots/returns_column_quality.png) and [returns_date_profile.png](../screenshots/returns_date_profile.png).

The screenshots provide evidence of these steps. The original CSVs remain the source snapshot; transformations are performed in Power Query rather than by editing the raw files.

## 10. Model and calculation checks

The final report uses six active relationships: Customers to Orders, Stores to Orders, Stores to Monthly Targets, Orders to Order Lines, Products to Order Lines, and Order Lines to Returns. The relationship directions and cardinalities are listed in the project README and practical documentation.

Selected manual validation evidence is available for a completed order, a cancelled order and a returned line. A store-month test for Store S01 in January 2024 also checked the Revenue Target, Actual Net Revenue and Target Attainment measures. See the validation screenshots in `screenshots/`.

## 11. Remaining checks

- Review all final visuals and slicer interactions in the PBIX before submission.
- Confirm that the final WPS practical document and the PBIX file open correctly on the submission computer.
- Export the practical documentation to PDF if the lecturer requires PDF format.
- Keep the findings and recommendations in the final write-up tied to figures visible in the dashboard.

---

**Profiling note:** The inventory, source counts, and initial quality observations describe the supplied CSV snapshot. The later sections record Power Query steps and screenshot evidence present in the repository. Always distinguish an initial source observation from a transformation performed in Power Query.
