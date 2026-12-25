# ProfitShield – E-commerce Return & Profit Leakage Analysis

## Project Overview
ProfitShield is an interactive Excel analytics dashboard designed to identify profitability issues, product returns, discount impact, and operational losses in an e-commerce business.

## Business Problem
High sales do not always result in high profits. Product returns, excessive discounts, shipping expenses, and operational inefficiencies can reduce profitability.

This project helps identify these issues and provides data-driven business recommendations.

## Project Objectives
- Analyze e-commerce sales and profitability.
- Identify major reasons for product returns.
- Evaluate product and category performance.
- Compare COD and prepaid payment methods.
- Analyze city-wise sales performance.
- Develop an interactive Excel dashboard.

## Tools & Technologies
- Microsoft Excel 2024
- Power Query
- Excel Functions and Formulas
- PivotTables
- PivotCharts
- GETPIVOTDATA
- Interactive Slicers
- Data Visualization

## Dataset Description

| Parameter | Details |
|---|---|
| Original Records | 10,050 |
| Cleaned Records | 10,000 |
| Original Columns | 17 |
| Duplicate Records Removed | 50 |
| Order Period | January–December 2025 |
| Dataset Type | Synthetic E-commerce Data |

## Data Cleaning Process
1. Imported the raw CSV dataset using Power Query.
2. Performed data profiling and quality checks.
3. Removed duplicate records.
4. Handled missing city values.
5. Standardized text and categories.
6. Verified data types.
7. Loaded cleaned data into Excel.
8. Created calculated columns for business analysis.

## Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Orders | 10,000 |
| Gross Sales | ₹1.93 Crore |
| Net Sales | ₹1.36 Crore |
| Estimated Profit | ₹28.47 Lakh |
| Total Returned Orders | 2,011 |
| Return Rate | 20.11% |
| Profit Margin | 20.98% |

## Interactive Dashboard

![ProfitShield Dashboard](![ProfitShield Dashboard](ProfitShield_Dashboard.png))

## Dashboard Features
- Six dynamic KPI cards
- Monthly Sales and Profit Trend
- Product-wise Sales and Profit Analysis
- Return Reason Analysis
- City-wise Net Sales Analysis
- Category-wise Sales Distribution
- Payment Mode Analysis
- Interactive City, Category and Payment Mode Slicers

## Key Business Insights
- Prepaid orders contribute 63.80% of total net sales.
- Chennai generates the highest city-wise net sales.
- Wrong item accounts for 26.45% of returned orders.
- COD orders have a higher return rate than prepaid orders.
- Electronics generates the highest category-wise net sales but has a relatively low profit margin.
- Overall estimated profit margin is 20.98%.

## Business Recommendations
- Improve order verification and packaging accuracy.
- Improve product descriptions and sizing guides.
- Evaluate prepaid payment incentives.
- Optimize discount strategies.
- Monitor shipping carrier performance.

## Project Files

| File | Description |
|---|---|
| [Excel Workbook](ProfitShield_Analysis.xlsx) | Complete interactive Excel dashboard |
| [Raw Dataset](ProfitShield_Raw.csv) | Original e-commerce dataset |
| [Cleaned Dataset](ProfitShield_Cleaned.csv) | Processed and cleaned dataset |
| [Dashboard](ProfitShield_Dashboard.png) | Final dashboard preview |
| [Project Report](Project_Report.pdf) | Complete project documentation |
| [Data Cleaning Report](Data_Cleaning_Report.pdf) | Data transformation process |
| [Business Insights](Business_Insights.pdf) | Findings and recommendations |
| [Before Cleaning](Before_Cleaning.png) | Raw data profiling screenshot |
| [After Duplicate Removal](After_Duplicates_Removal.png) | Data cleaning verification |

## How to Use
1. Download the Excel workbook.
2. Open it in Microsoft Excel.
3. Navigate to the Dashboard worksheet.
4. Use the slicers to explore different business segments.
5. Update the Power Query source path if data refresh is required.

## Assumptions and Limitations
This project uses synthetic data for educational and portfolio purposes.

Profit calculations assume full refunds and full product-cost recovery on returned orders. Taxes, overhead, payment processing fees and inventory write-downs are excluded.

## Author

Darshi Patel

B.E. Computer Engineering

Aspiring Data Analyst | Python | SQL | Excel
