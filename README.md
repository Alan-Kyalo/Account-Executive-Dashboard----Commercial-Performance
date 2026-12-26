# Account Executive Dashboard – Commercial Performance

## Project Overview

This Power BI project analyses commercial performance using CRM sales opportunities data. The dashboard brings together opportunity outcomes, sales pipeline activity, product-level deal values, customer-sector revenue and sales-team performance.

The purpose is to give commercial managers and account executives a single view of sales activity, identify areas requiring attention and explore performance across sales agents, managers and regional offices.

## Business Problem

Sales teams need to understand how effectively opportunities are being converted into successful deals, how many deals remain in the pipeline and how commercial activity varies across products, customer sectors and sales teams.

This dashboard supports those decisions by consolidating key sales indicators and providing an interactive sales-agent filter.

## Dashboard Preview

<img width="620" height="347" alt="Screenshot 2026-12-26 183328" src="https://github.com/user-attachments/assets/064cc01c-30f9-4663-9c46-1f4e2b8ed230" />

## Key Performance Indicators

| KPI | Purpose |
|---|---|
| Win Rate | Monitor the rate at which opportunities are won. |
| Total Won | Track the overall value associated with won opportunities. |
| Pipeline Sales | Monitor the value represented in the sales pipeline. |
| Deals Won | Track the number of successfully closed deals. |
| Deals in Waiting | Monitor opportunities awaiting an outcome. |
| Lost Deals | Track unsuccessful opportunities. |

## Dashboard Analysis

The report contains one page: **Commercial Performance**.

### 1. Revenue by Sector

Compares the recorded revenue of customer accounts across different industry sectors. This helps identify which sectors have the largest combined account revenue.

### 2. Revenue by Product

Compares the sum of recorded deal values across products. This helps identify which products represent the largest share of opportunity value.

### 3. Sales by Regional Office

Shows the distribution of the recorded `Sales_Performance` field across regional offices, providing a regional comparison of sales-team performance.

### 4. Sales by Manager

Displays sales-team records by manager. This visual uses a count of nonblank `Sales_Performance` entries rather than a sum of revenue.

### 5. Sales Agent Filter

An interactive slicer allows users to select a sales agent and explore the associated dashboard information.

## Dataset

**Source:** CRM Sales Opportunities – Kaggle.

The report references three data tables:

- **sales_pipeline:** Sales opportunities, deal stages, products and closing values.
- **accounts:** Customer account information, sectors and recorded revenue.
- **sales_teams:** Sales agents, managers, regional offices and sales performance.

The dataset represents a fictional sales environment and is used for analytical and portfolio purposes.

## Tools Used

- Microsoft Power BI Desktop
- Power Query
- DAX
- Data modelling and table relationships
- Interactive dashboard visualisation

## Business Value

This dashboard can help commercial teams:

- Monitor opportunity outcomes and sales pipeline activity.
- Identify products associated with high recorded deal values.
- Compare customer-sector revenue.
- Explore regional and manager-level sales-team information.
- Filter the report by sales agent to support performance discussions.

## Limitations

The dashboard focuses on commercial performance and opportunity management. It does not provide a detailed customer purchase-history analysis or a strategic cross-selling plan.

The report also uses different underlying fields for revenue, deal values and sales-team performance. These should be interpreted according to their respective data definitions rather than treated as interchangeable measures.

## Project Files

- `Account Executive Dashboard.pbix` – Interactive Power BI report.
- `README.md` – Project documentation.
- `images/dashboard.png` – Dashboard screenshot, if added to the repository.

## Conclusion

This project demonstrates how Power BI can be used to consolidate CRM information into a commercial performance dashboard. It supports sales monitoring, opportunity analysis and account executive performance discussions while providing a foundation for further account-management analysis.
