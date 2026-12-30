# DMart Sales Analysis Dashboard | Excel

An interactive Microsoft Excel sales analytics project built to explore DMart-style retail transaction data through Pivot Tables, KPI cards, charts, and dashboard filters.

![DMart Sales Analysis Dashboard](assets/dashboard-preview.webp)

## Project Overview

This project analyzes retail sales transactions recorded across multiple regions, product categories, customer types, payment modes, and cities. The Excel workbook is organized into three sheets:

| Worksheet | Purpose |
|---|---|
| `Data` | Source transaction-level dataset |
| `Pivot Table` | Pivot-based summaries used for analysis |
| `Dashboard` | Interactive dashboard presenting KPIs and visual summaries |

The dashboard includes region and order-year filters to support focused exploration of the available data.

## Project Objectives

- Summarize key sales and profitability measures.
- Compare sales across product categories and regions.
- Examine the distribution of sales by payment mode.
- Review the monthly sales pattern.
- Highlight the three cities displayed with the highest profit in the dashboard.
- Present the analysis in a clear, interactive Excel dashboard.

## Dataset Description

The source data is stored in the workbook's `Data` worksheet.

- **Records:** 15,345
- **Columns:** 14
- **Order-date coverage:** 1 January 2023 – 31 December 2024
- **Regions:** East, North, South, West
- **Product categories:** Clothing, Electronics, Grocery, Home Care, Personal Care
- **Customer types:** Member, New, Regular
- **Payment modes:** Card, Cash, UPI
- **Cities represented:** Bangalore, Chennai, Delhi, Hyderabad, Mumbai, Pune

### Column reference

| Column | Description |
|---|---|
| `order_id` | Order identifier |
| `region` | Sales region |
| `category` | Product category |
| `sales` | Sales amount |
| `discount` | Discount rate |
| `disc_amt` | Discount amount |
| `total_amt` | Amount after discount |
| `quantity` | Units in the order |
| `order_date` | Date the order was placed |
| `delivery_date` | Delivery date |
| `customer_type` | Customer segment |
| `payment_mode` | Payment method |
| `profit` | Profit amount |
| `city` | City associated with the order |

## Tools and Techniques

- **Microsoft Excel**
- Pivot Tables for aggregation and summarization
- Excel charts for visual analysis
- KPI cards for headline metrics
- Dashboard filters/slicers for region and order year
- Worksheet navigation between the source data, Pivot Tables, and dashboard

## Dashboard Highlights

The dashboard displays these headline KPIs:

| KPI | Displayed value |
|---|---:|
| Total Sales | ₹39.26M |
| Total Profit | ₹6.87M |
| Total Orders | 15.35K |
| Units Sold | 76.83K |
| Average Discount | 25.04% |

It also contains five visual summaries:

1. **Total Sales by Category** – compares the five product categories.
2. **Region Wise Total Sales** – shows the regional sales distribution.
3. **Total Sales by Payment Mode** – compares Card, Cash, and UPI.
4. **Monthly Sales Trend** – displays the monthly pattern from January to December.
5. **Top 3 Cities by Profit** – compares the three cities shown in the dashboard.

### Metric note

The workbook's headline **Total Sales** KPI is based on the `sales` field. The category, region, payment-mode, and monthly Pivot Table summaries use `total_amt`. These fields represent different amounts in the source data; the figures should therefore be interpreted according to the metric shown rather than treated as interchangeable.

## How to Use the Project

1. Download or clone this repository.
2. Open `Dmart_sales_dashboard.xlsx` in Microsoft Excel.
3. Enable editing/content if Excel prompts you and the file is trusted.
4. Go to the `Dashboard` worksheet.
5. Use the **region** and **Years (order_date)** filters to explore the dashboard.
6. Visit `Pivot Table` to inspect the summaries behind the visualizations.
7. Visit `Data` to review the underlying transaction records.

For the best experience, use the desktop version of Microsoft Excel. Compatibility and interactivity may vary in other spreadsheet applications or preview tools.

## Repository Structure

```text
dmart-sales-analysis/
├── Dmart_sales_dashboard.xlsx
├── README.md
└── assets/
    └── dashboard-preview.webp
```

## Skills Demonstrated

- Spreadsheet-based data analysis
- Pivot Table creation and interpretation
- KPI reporting
- Chart selection and data visualization
- Interactive dashboard design
- Organizing analysis from source data to summary and presentation

## Project Scope

This repository documents the Excel workbook and the analysis visible in its sheets and dashboard. No separate source dataset file was supplied with this project review; the transaction data is included in the workbook's `Data` sheet.

---

**Project:** DMart Sales Analysis Dashboard  
**Tool:** Microsoft Excel  
**Focus:** Retail Sales Analysis | Pivot Tables | Interactive Dashboard
