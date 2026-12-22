# Power BI Sales Dashboard

An interactive Power BI sales intelligence report built on a relational `Customers` and `Sales` dataset, featuring Power Query data cleaning, a One-to-Many data model, DAX measures, and dynamic slicers.

## Dashboard Preview

![Dashboard Overview](screenshots/dashboard-overview.png)

## Key Metrics (Sample Dataset)
- **Total Sales:** $18,690.00
- **Total Quantity:** 77 units
- **Customers:** 12 records
- **Sales Orders:** 24 records (including 2 null quantities cleaned to `0`)

## What Was Built
- **Power Query Cleaning:** Trimmed whitespace, applied Proper Case to `Customer Name`, replaced `null` values in `Quantity` with `0`, verified data types, and checked for errors.
- **Calculated Column:** Added `Total Sales = [Quantity] * [Unit Price]` in `Sales`.
- **Data Model:** Created a **One-to-Many (1:*)** relationship from `Customers[Customer ID]` to `Sales[Customer ID]`.
- **DAX Measure:** Created an explicit measure (`Total = SUM(Sales[Total Sales])`) used across visuals.
- **Visuals & Interactivity:**
  - KPI Card (`Total`)
  - Clustered Bar Chart (`Total` by `Product`)
  - Clustered Column Chart (`Total` by `Region`)
  - Detail Table (`Customer Name`, `Product`, `Quantity`, `Total`)
  - Slicers for `Region`, `Product`, and `Month`

## Repository Structure
- `sales-dashboard.pbix` — Power BI report and data model
- `data/sales-data.xlsx` — Source Excel workbook (`Customers` and `Sales` sheets)
- `screenshots/dashboard-overview.png` — Report view screenshot
