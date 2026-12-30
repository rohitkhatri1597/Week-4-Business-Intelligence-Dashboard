# Week 4 — Business Intelligence Dashboard

An interactive Business Intelligence (BI) dashboard built on a custom-created **2026 Indian Business Sales** dataset (`business_sales_dataset.csv`), featuring 3 core charts (**Monthly Sales Trend**, **Customers by Segment**, and **Sales by Region & Category**), an interactive **Region** filter, a Tableau Public workbook (`.twb`), an interactive browser dashboard (`dashboard.html`), and executive insights.

## Dashboard Preview

![Business Intelligence Dashboard Preview](dashboard_preview.png)

## Files Included

```text
Business_Intelligence_Dashboard.twb   # Tableau Public workbook (3 worksheets + Dashboard + Region filter)
business_sales_dataset.csv            # Custom 2026 business sales CSV dataset (600 orders, 120 customers)
dashboard.html                        # Interactive browser-based BI dashboard with Region & Category filters
dashboard_preview.png                 # High-resolution static preview of the 3-chart dashboard
dashboard_insights.md                 # 5-line executive summary of key insights
README.md                             # Project documentation
```

## Main Insights

1. Total net sales reached **₹65.79 Lakhs** (₹14.35 Lakhs profit) across **600 orders** and **118 active customers**.
2. **West** leads all regions with **₹22.82 Lakhs** (34.7% of total sales).
3. **Electronics** is the highest-grossing category at **₹30.33 Lakhs** (46.1% share).
4. **Corporate** customers (34 accounts) contribute **₹29.38 Lakhs** (44.7% of revenue).
5. **Q4** accounts for **35.0%** of annual sales, peaking in **Oct 2026** (**₹8.65 Lakhs**).

## How to Explore

- **In Tableau Public:** Open `Business_Intelligence_Dashboard.twb` with `business_sales_dataset.csv` in the same folder and use the **Region** dropdown filter on the dashboard.
- **In any Web Browser:** Double-click `dashboard.html` to explore the live interactive charts with **Region** and **Category** filters.
