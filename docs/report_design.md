# Report Design Guide | Kijiji Commerce

This guide describes the visual direction and the four report pages in the Kijiji Commerce Power BI project. The aim is to make the report easy to scan, consistent and professional—not decorative or crowded.

## 1. Visual direction

**Style:** clean, calm and business-focused. Use a light canvas, dark navy headings, teal for the main data series and a small amount of warm gold for target-related emphasis.

### Colour palette

| Role | Colour | Hex | Suggested use |
|---|---|---|---|
| Primary | Deep navy | `#18324B` | Page titles, key labels and headings |
| Main accent | Teal | `#2A8C82` | Revenue and primary data series |
| Secondary | Muted blue | `#65839A` | Comparisons and supporting series |
| Highlight | Warm gold | `#D8A441` | Targets, key callouts and selected emphasis |
| Positive | Forest green | `#3D8066` | Favourable variance / positive status |
| Caution | Soft terracotta | `#C66B5B` | Returns or negative variance where relevant |
| Canvas | Soft grey | `#F4F6F8` | Page background |
| Surface | White | `#FFFFFF` | Visual backgrounds and KPI cards |
| Text | Charcoal | `#253746` | Body text and labels |
| Muted text | Slate grey | `#667784` | Secondary labels and notes |

Use the supplied theme file: `powerbi/Kijiji_Commerce_Theme.json`.

## 2. Page layout

The completed report is organised into four pages with consistent page naming and a clear business purpose for each page. The final page screenshots are stored in the repository and linked below.

### Page 01 — Executive Overview

**Purpose:** give management a quick view of overall performance.

- KPI cards show Net Revenue, Gross Profit, Gross Margin %, Completed Orders and Target Attainment %.
- A monthly revenue trend supports the overall performance view.
- Sales channel performance provides a supporting comparison.
- Date, Store and Sales Channel slicers support filtering.
- Screenshot: [page_01_executive.png](../screenshots/page_01_executive.png).

### Page 02 — Sales & Customers

**Purpose:** show where sales come from and which products/customer groups contribute.

- Category, brand and store performance comparisons.
- Customer segment and acquisition-channel analysis.
- Top-product performance for product-level comparison.
- Screenshot: [page_02_sales_customers.png](../screenshots/page_02_sales_customers.png).

Avoid using several pie/donut charts. Use bar charts when readers need to compare categories precisely.

### Page 03 — Returns & Profitability

**Purpose:** show how returns affect revenue and margin.

- Return Value and Return Rate % are used to assess the effect of returns.
- Return reasons and category-level profitability provide supporting analysis.
- Gross margin by category helps compare profitability across categories.
- Screenshot: [page_03_returns_profit.png](../screenshots/page_03_returns_profit.png).

### Page 04 — Target Monitoring & Decisions

**Purpose:** compare each store's monthly actual revenue with its target.

- Store-month actual revenue is compared with the revenue target.
- Target attainment and revenue variance are used to assess store performance.
- Screenshot: [page_04_targets.png..png](../screenshots/page_04_targets.png..png).

The target table is at store-month grain. Keep the target calculation separate from order-line duplication, and test how each slicer affects actual revenue and targets.

## 3. Interaction and navigation

- The Executive Overview includes Date, Store and Sales Channel slicers.
- Check that filters affect the intended visuals and do not distort target values.
- A Sales Channel filter should affect channel-based actual sales, but should not split a store-month target that has no channel grain.
- Validation pages are retained in the PBIX but hidden from the main dashboard navigation, keeping the four user-facing report pages focused.
- Do not claim that slicers are synced across pages unless this has been tested in the PBIX.

## 4. Formatting rules

- Format financial measures as **KES** with a consistent decimal policy; use thousands separators.
- Format rates and margins as percentages, normally to one decimal place.
- Use descriptive titles that state the measure and comparison (for example, “Net Revenue by Month”).
- Sort ranking visuals by the value being compared, not alphabetically.
- Keep legends short; remove legends when the chart title or direct labels already explain the series.
- Use data labels selectively. Do not label every point on a dense time series.
- Avoid 3D charts, heavy shadows, gradients, decorative icons and unnecessary borders.
- Use the same meaning for colours on every page. For example, keep teal for actual performance and gold for targets.

## 5. Final visual QA

The repository contains screenshots of all four report pages. Before final submission, check that:

- all four pages use the same grid, font sizes, colours and navigation;
- no title, axis label, legend or data label is clipped;
- each visual answers a business question and has a clear title;
- slicers affect the intended visuals and do not distort target values;
- KES and percentage formatting is consistent;
- page screenshots are readable at normal viewing size.

> **Design principle:** prioritise clear comparisons and readable labels. A small number of well-chosen visuals is better than a crowded page.


## 6. Screenshot evidence

The four user-facing report page screenshots are stored in `screenshots/`:

1. [Executive Overview](../screenshots/page_01_executive.png)
2. [Sales & Customers](../screenshots/page_02_sales_customers.png)
3. [Returns & Profitability](../screenshots/page_03_returns_profit.png)
4. [Target Monitoring](../screenshots/page_04_targets.png..png)

The fourth image currently has an extra `.png` in its repository filename. The link above uses the exact committed filename.
