# Duka Electronics: Looker Studio Dashboard

**Public link (anyone with the link can view):** https://datastudio.google.com/reporting/ffb6621f-7e9b-4ff8-ab9e-16aeaec35fbd

## Screenshots

![Dashboard overview: scorecards, trend and breakdowns](figures/dashboard_overview.png)

![Dashboard with filter controls applied](figures/dashboard_filtered.png)

## What the dashboard shows

- **Scorecards:** total revenue, number of orders (Count Distinct of `order_id`) and average order value.
- **Trend:** revenue by `order_date`, with date granularity set to Month.
- **Breakdowns:** sorted bar charts of revenue by branch and revenue by product.
- **Filter controls:** a date-range control and a drop-down control for channel. Every chart responds to both.
- **Design:** #8E0000 highlight, #0BA184 accent, an insight title on each chart and a source text box.

## How it was built

1. `board_report.ipynb` exports `duka_dashboard_data.csv` (columns: `order_id`, `order_date`, `branch`, `region`, `product`, `channel`, `quantity`, `unit_price`, `revenue`).
2. The CSV was imported into Google Sheets (File, Import) and added to Looker Studio as the data source. `order_date` is typed as Date and `revenue` as Number.
3. Average order value is a calculated field: `SUM(revenue) / COUNT_DISTINCT(order_id)`.
4. Sharing is set to "Anyone with the link can view" under Share, Manage access.
