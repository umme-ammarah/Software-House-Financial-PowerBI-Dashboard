# Software House Financial Analytics Dashboard (Power BI)

An interactive executive financial dashboard built in **Microsoft Power BI** for **Application Solutions** to track departmental budgets, actual expenses, service-line revenue performance, and monthly profitability trends.

## Key Performance Indicators (KPIs)
* **Total Budgeted Amount:** $1,369,055.00
* **Total Actual Amount:** $1,496,404.00
* **Budget Variance:** -$127K (-9% unfavorable variance)
* **Actual Expenses vs. Budget:** $1.50M actual spend tracked against a $1.37M budget threshold

## Dashboard Features & Visual Breakdown
* **Interactive Department Slicers:** Filter the entire report dynamically across **Admin**, **Business Development**, **IT**, and **Marketing**.
* **Actual Expenses vs. Budget Gauge:** Compares cumulative actual spending ($1.50M) against budgeted targets ($1.37M) with a $2.99M upper scale indicator.
* **Budgeted vs. Actual Revenue by Service:** Clustered column comparison across five core service lines:
  * Website Development ($1.58M actual vs. $1.60M budgeted)
  * Video Editing ($1.45M actual vs. $1.42M budgeted)
  * Software Development ($1.45M actual vs. $1.42M budgeted)
  * Graphic Designing ($1.44M actual vs. $1.45M budgeted)
  * UI/UX ($1.42M actual vs. $1.45M budgeted)
* **Actual Spending by Expense Category:** Horizontal bar breakdown of major cost drivers (**Software Licenses**, **Cloud Services**, **Salaries**, and **Hardware Purchase**).
* **Monthly Revenue, Expenses & Profit Trend:** Multi-series line chart tracking monthly **Profit**, **Total Actual Revenue**, and **Total Actual Amount** from January through December.

## Data Model & Tools
* **Tool:** Microsoft Power BI Desktop
* **Data Tables:** `Actual`, `Budget`, `Months`, `Services`, and a dedicated `DAX Measures` table for variance and financial calculations.

## How to Use
1. Download the `.pbix` file from this repository.
2. Open it in **Power BI Desktop**.
3. Use the **Departments** buttons on the left panel to slice KPIs, expense categories, and monthly trends by department.
