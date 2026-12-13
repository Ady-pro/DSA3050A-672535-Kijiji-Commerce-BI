# Report Design Guide | Kijiji Commerce

A restrained visual system for the four-page Power BI report. The aim is to make the report easy to scan, consistent and professional—not decorative or crowded.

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

Keep the same page title position, margins, typography and navigation on all four pages. A practical layout is a slim header, a main visual area and a narrow footer for page navigation or a short note. Align visuals to a grid and leave visible space between them.

### Page 01 — Executive Overview

**Purpose:** give management a quick view of overall performance.

- Top row: five KPI cards — Net Revenue, Gross Profit, Gross Margin %, Completed Orders and Target Attainment %.
- Main area: monthly net revenue trend as a line chart.
- Supporting area: performance by Sales Channel or Region as a sorted bar/column chart.
- Add a clear date slicer. Keep KPI labels short and show KES and percentage formats correctly.

### Page 02 — Sales & Customers

**Purpose:** show where sales come from and which products/customer groups contribute.

- Category and brand performance using sorted bar charts.
- Store comparison using a clustered bar or column chart.
- Customer segment composition using a simple 100% stacked bar or donut chart.
- Acquisition channel or geography in a bar chart.
- Top and bottom products in a compact ranked bar chart or table.

Avoid using several pie/donut charts. Use bar charts when readers need to compare categories precisely.

### Page 03 — Returns & Profitability

**Purpose:** show how returns affect revenue and margin.

- KPI cards for Returns Value and Return Rate %.
- Returns by reason using a sorted bar chart.
- Return value by category or product using a bar chart.
- Gross margin by category using a bar chart with a zero reference where appropriate.
- Add a short, evidence-based callout identifying an area that deserves investigation after results are available.

### Page 04 — Target Monitoring & Decisions

**Purpose:** compare each store's monthly actual revenue with its target.

- Store-month target versus actual using a clustered column chart or matrix.
- Target attainment % by store using a sorted bar chart.
- Revenue variance by store using a diverging bar chart or conditional formatting.
- A concise management-actions panel based on validated results.

The target table is at store-month grain. Keep the target calculation separate from order-line duplication, and test how each slicer affects actual revenue and targets.

## 3. Interaction and navigation

- Provide at least three useful slicers, including **Year/Date**, **Store** and **Sales Channel**.
- Sync slicers across pages where this helps users compare the same selection.
- Use cross-filtering only where the relationship makes business sense; test each visual after changing a slicer.
- A Sales Channel filter should filter channel-based actual sales, but should not arbitrarily split or change a store-month target that has no channel grain.
- Add either a report-page tooltip or a drill-through page.
- Add simple page navigation with consistent labels such as **Overview**, **Sales**, **Returns** and **Targets**.
- Include a reset-filters option only if it is tested and works.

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

Before taking screenshots, check that:

- all four pages use the same grid, font sizes, colours and navigation;
- no title, axis label, legend or data label is clipped;
- each visual answers a business question and has a clear title;
- slicers affect the intended visuals and do not distort target values;
- KES and percentage formatting is consistent;
- page screenshots are readable at normal viewing size.

> **Design principle:** prioritise clear comparisons and readable labels. A small number of well-chosen visuals is better than a crowded page.
