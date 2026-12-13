# Kijiji Commerce | Business Intelligence Report

**DSA 3050A · Business Intelligence & Data Visualization**  
**Project status:** In progress &nbsp;·&nbsp; **Currency:** KES &nbsp;·&nbsp; **Dataset:** Synthetic teaching data

> A practical Power BI project exploring sales, customers, returns, profitability and store-month targets for Kijiji Commerce, a fictional Kenyan omnichannel retailer.

## Project at a glance

|  |  |
|---|---|
| **Business questions** | Which stores, products and channels perform well? Where do returns affect profitability? Which stores meet their monthly targets? |
| **Tools** | Power BI Desktop · Power Query · DAX · Git/GitHub |
| **Reporting period** | Order dates from 1 January 2024 to 31 December 2025 |
| **Final report** | Four interactive pages, supported by documentation and validation evidence |

## Project contents

| Folder / file | What it contains |
|---|---|
| `data/raw/` | Seven original CSV files and the supplied data dictionary. Keep these source files unchanged. |
| `powerbi/` | Power BI theme and, when complete, the final `.pbix` report. |
| `docs/` | Data profile, cleaning log, model design, DAX catalogue, validation and report-design notes. |
| `screenshots/` | Power Query, model view and final report-page evidence. |

**Useful project notes:** [Data profile](docs/data_profile.md) · [Report design guide](docs/report_design.md)

## Get started in Power BI Desktop

1. Open Power BI Desktop and select **Home → Get data → Text/CSV**.
2. Import the seven CSV files from `data/raw/`.
3. Select **Transform data**. Perform cleaning in Power Query; do not edit the raw CSVs.
4. Apply the documented data types and transformations, then build the relationships and measures.
5. Import the theme from `powerbi/Kijiji_Commerce_Theme.json` using **View → Themes → Browse for themes**.
6. Save the completed report as `powerbi/Kijiji_Commerce_Management_Report.pbix`.
7. When reopening the report, use **Home → Refresh** and check that each source points to the CSV files in `data/raw/`.

## Business rules to preserve

- Only orders with `OrderStatus = Completed` count toward sales, revenue, COGS and profit.
- A blank `DiscountPct` means **0% discount**.
- Shipping is excluded from net revenue.
- Returns value is shown as a positive amount and subtracted once from net sales before returns.
- Revenue targets are recorded at **store-month grain**. Do not duplicate or inflate targets by joining them to order lines.
- The dataset is synthetic; it does not describe real customers or a real retailer.

## Report pages

| Page | Main purpose |
|---|---|
| **01 · Executive Overview** | Net revenue, gross profit, margin, completed orders, target attainment and monthly trend. |
| **02 · Sales & Customers** | Category, brand, store, customer segment, channel and product performance. |
| **03 · Returns & Profitability** | Return value and rate, return reasons, product/category margins and financial effect of returns. |
| **04 · Target Monitoring** | Store-month actual versus target, attainment, variance and supported management actions. |

The visual layout and restrained colour system are described in [the report design guide](docs/report_design.md).

## Documentation and quality checks

The documentation is being completed alongside the Power BI work. Values, transformations, DAX outputs and business findings will be recorded only after they have been checked against the source data or the PBIX report.

- [x] Initial source-data profile
- [ ] Power Query cleaning and data-quality log
- [ ] Relational model and calendar table
- [ ] Required DAX measures and manual validation
- [ ] Four report pages, slicers, navigation and interaction tests
- [ ] Five quantified insights and four prioritized recommendations
- [ ] Final PBIX, screenshots and 2–4 page executive summary PDF
- [ ] At least four meaningful Git commits and repository-access check

## Limitations and authorship

The source data is synthetic teaching data. Dashboard patterns can describe associations or differences, but do not by themselves establish why performance changed. Final findings and recommendations will be added after the measures and report have been validated.

**AI assistance disclosure:** ChatGPT is being used for step-by-step guidance and documentation drafting. The student remains responsible for checking the Power Query steps, relationships, DAX, visuals and conclusions, and must be able to explain the submitted work.

---

*Project working document · Update this README as each milestone is completed.*
