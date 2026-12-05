# Excel Sales Dashboard & Data Analysis Project

## Project Overview

This project focuses on analyzing sales data and transforming it into meaningful business insights using **Microsoft Excel**. It involves data organization, calculated metrics, Pivot Tables, and an interactive dashboard to evaluate sales performance across different products, regions, countries, customer segments, and sales channels.

The dashboard provides a consolidated view of key business performance indicators, helping users identify revenue trends, understand profitability, and compare sales performance across different business dimensions.

## Project Objectives

- Analyze sales performance across different time periods.
- Evaluate revenue, cost of goods sold (COGS), and gross profitability.
- Identify high-performing products, categories, and geographical regions.
- Compare sales performance across different sales channels.
- Understand customer distribution and purchasing patterns.
- Build an interactive dashboard for business performance monitoring.

## Dataset Overview

The dataset contains **2,707 sales records** covering the period from January 1, 2026, to December 30, 2026.

It includes 23 columns covering sales transactions, customer information, product details, geographical information, and financial metrics.

### Key Data Attributes

| Category | Attributes |
|---|---|
| Transaction Details | ID, Order Date |
| Time Analysis | Year, Quarter, Month |
| Geography | Region, Country |
| Sales Information | Sales Channel, Customer Type |
| Product Information | Product Category, Product |
| Sales Metrics | Units Sold, Unit Price, Discount %, Unit Cost |
| Financial Metrics | Revenue, COGS, Gross Profit, Gross Margin % |

## Excel Techniques & Implementation

### 1. Data Organization and Preparation
- Organized sales records into a structured Excel Table.
- Used calculated columns to derive time-based attributes.
- Prepared financial metrics for further analysis.
- Structured data to support Pivot Table analysis.

### 2. Calculated Columns and Formulas

Several calculated fields were created to derive important business metrics.

| Metric | Calculation |
|---|---|
| Revenue | Units Sold × Unit Price × (1 − Discount %) |
| COGS | Units Sold × Unit Cost |
| Gross Profit | Revenue − COGS |
| Gross Margin % | (Gross Profit / Revenue) × 100 |
| Year | Extracted from Order Date |
| Quarter | Derived from Order Date |
| Month | Extracted from Order Date |

Excel functions used include:
- `YEAR()`
- `MONTH()`
- `TEXT()`
- `ROUNDUP()`
- `IFERROR()`

### 3. Pivot Table Analysis

Pivot Tables were created to summarize and analyze sales performance across multiple dimensions.

Analysis includes:
- Monthly Revenue and Gross Profit.
- Country-wise Revenue.
- Region-wise Revenue.
- Sales Channel-wise Revenue.
- Product Category-wise performance.
- Key financial performance indicators.

### 4. Interactive Dashboard

The Excel dashboard presents key business metrics and visualizations in a consolidated view.

**Key Performance Indicators (KPIs):**
- Total Revenue
- Total Gross Profit
- Gross Profit Margin
- Total Units Sold
- Total Orders
- Total Cost of Goods Sold (COGS)

**Dashboard Visualizations:**
- Monthly Revenue and Gross Profit Trend
- Country-wise Revenue Comparison
- Sales Channel Revenue Distribution
- Region-wise Revenue Distribution

**Interactive Slicers:**
- Product Category
- Country
- Quarter

These provide interactive filtering capabilities for exploring different segments of the sales data.

## Key Business Insights

Based on the dataset analysis:

| Performance Metric | Result |
|---|---:|
| Total Revenue | $645,223.18 |
| Total Gross Profit | $296,384.25 |
| Total COGS | $348,838.93 |
| Gross Profit Margin | 45.94% |
| Total Units Sold | 6,698 |
| Total Orders | 2,707 |

### Notable Findings

- **Top-performing region:** Western Europe generated approximately $198,040.42 in revenue.
- **Top-performing country:** United Kingdom generated approximately $74,427.37 in revenue.
- **Leading sales channel:** Online Store contributed approximately $260,307.06 in revenue.
- **Highest-revenue product category:** Camping generated approximately $198,505.13 in revenue.
- **Best-performing month:** June recorded the highest monthly revenue of approximately $69,504.34.
- **Top-performing product:** Summit Backpack 45L generated approximately $64,909.42 in revenue.

These findings demonstrate how sales data can be converted into actionable business information through structured analysis and visualization.

## Workbook Structure

The Excel workbook contains three worksheets:

| Worksheet | Description |
|---|---|
| Data | Structured sales dataset with calculated columns |
| Pivot Tables | Summarized sales metrics and analytical breakdowns |
| Dashboard | KPI cards, charts, and interactive slicers |

## Tools & Technologies

- Microsoft Excel
- Excel Tables
- Excel Formulas and Functions
- Pivot Tables
- Pivot Charts
- Interactive Slicers
- Data Analysis and Visualization

## How to Use

1. Clone or download this repository.
2. Open the Excel workbook in Microsoft Excel.
3. Navigate to the **Dashboard** worksheet to explore the visualizations.
4. Use the available slicers to filter the analysis by product category, country, and quarter.
5. Navigate to the **Pivot Tables** worksheet to explore summarized data.
6. Visit the **Data** worksheet to examine the underlying sales records and calculated metrics.

**Note:** Microsoft Excel desktop is recommended for viewing the dashboard and using its interactive slicers.

## Conclusion

This project demonstrates the use of Microsoft Excel for transforming structured sales data into meaningful business insights. By combining calculated metrics, Pivot Tables, and interactive visualizations, it provides a comprehensive approach to understanding sales trends, profitability, and business performance.
