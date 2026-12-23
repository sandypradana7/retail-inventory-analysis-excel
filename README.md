# Retail Inventory Analysis with Microsoft Excel

**An exploratory data analysis project focused on retail inventory performance using Microsoft Excel, Power Query, PivotTables, and data visualization.**

## Dashboard Preview

![Retail Inventory Analysis Dashboard](images/retail-inventory-dashboard-full.png)

## 1. Project Overview

This project analyzes retail inventory data to understand stock availability, inventory quantities, inventory values, and stock distribution across products and stores.

The analysis uses Microsoft Excel and Power Query to prepare the data, Excel formulas to calculate key metrics, and PivotTables and PivotCharts to summarize and visualize inventory performance.

## 2. Project Objectives

- Measure active inventory records and total stock on hand.
- Calculate inventory cost value and retail value.
- Identify positive, zero, and negative stock records.
- Identify the top 10 products based on stock quantity.
- Identify the top 10 stores based on stock quantity.
- Present the analysis results through an Excel dashboard.

## 3. Dataset

**Source:** [Mendeley Data – Retail Inventory Dataset](https://data.mendeley.com/datasets/27x8mjm8k4/1)

**DOI:** 10.17632/27x8mjm8k4.1

The original inventory dataset contains 284,755 records. This project focuses on active inventory records identified using the following filter:

`End Date = 9999-12-31`

After filtering, the analysis contains **22,701 active inventory records**.

## 4. Tools and Techniques

| Tool | Application |
|---|---|
| Microsoft Excel 2024 | Data analysis and dashboard development |
| Power Query | Data import, filtering, and preparation |
| Excel Formulas | Inventory calculations and summary metrics |
| PivotTables | Inventory summaries by product and store |
| PivotCharts | Data visualization |
| Excel Dashboard | Presentation of analysis results |

## 5. Data Preparation and Analysis

The project follows these steps:

1. Import the retail inventory dataset into Excel.
2. Use Power Query to prepare and filter the inventory data.
3. Filter records where `End Date = 9999-12-31`.
4. Load the filtered records into the `Active_Inventory` worksheet.
5. Calculate inventory summary metrics using Excel formulas.
6. Create PivotTables to summarize stock quantities by product and store.
7. Apply Top 10 filters to identify products and stores with the highest stock quantities.
8. Create PivotCharts and arrange the visualizations in an Excel dashboard.

## 6. Key Results

The analysis produced the following results:

| Metric | Result |
|---|---:|
| Active Inventory Records | 22,701 |
| Total Stock on Hand | 37,187 |
| Inventory Cost Value | 18,041,691,000 |
| Inventory Retail Value | 35,925,359,900 |
| Positive Stock Records | 19,596 |
| Zero Stock Records | 2,784 |
| Negative Stock Records | 321 |

*Note: Inventory values are reported as provided in the dataset. The currency unit has not been independently confirmed.*

## 7. Key Findings

### Stock Condition Distribution

- **86.32%** of active inventory records have positive stock.
- **12.26%** of active inventory records have zero stock.
- **1.41%** of active inventory records have negative stock.

### Product Stock Analysis

The product with the highest stock quantity in the Top 10 analysis has **339 units**.

### Store Stock Analysis

Store **STR-1308** has the highest stock quantity among the Top 10 stores, with **1,614 units**.

These findings describe the inventory distribution in the filtered dataset. They do not establish the causes of zero or negative stock.

### Product Line Concentration

Eight of the ten products with the highest stock quantity belong to one line, Flight Classic Zephyr.

### Recommendations

- Audit the 321 negative-stock records to check for recording errors.
- Review the 2,784 zero-stock records to identify items that need restocking.
- Compare stock with sales data before deciding whether the Flight Classic Zephyr line is overstocked.

## 8. Dashboard Components

The Excel dashboard presents:

- KPI cards for active inventory records, total stock on hand, inventory cost value, and inventory retail value.
- A pie chart showing positive, zero, and negative stock distribution.
- A horizontal bar chart of the Top 10 Products by Stock Quantity.
- A horizontal bar chart of the Top 10 Stores by Stock Quantity.
- Dataset source and filtering information.

## 9. Scope and Limitations

- The analysis focuses on active inventory records based on the `End Date = 9999-12-31` filter.
- The results represent the filtered inventory snapshot used in this project, not a complete analysis of historical stock movements.
- The analysis is descriptive and does not determine the causes of zero or negative stock.
- The currency unit of the inventory values has not been independently verified.
- The Top 10 results describe stock quantities, not sales performance or product profitability.

## 10. Project Files

**Excel Workbook:** [Download Retail Inventory Analysis Workbook](Retail_Inventory_Analysis_Portfolio.xlsx)

The workbook contains the prepared active inventory data, analysis summaries, PivotTables, and dashboard.

## 11. Skills Demonstrated

- Data Cleaning and Preparation
- Microsoft Excel
- Power Query
- PivotTables and PivotCharts
- Data Aggregation
- Exploratory Data Analysis
- Data Visualization
- Dashboard Development
- Analytical Thinking

## 12. Conclusion

This project demonstrates how Microsoft Excel can be used to prepare, analyze, and visualize retail inventory data.

Through Power Query, formulas, PivotTables, and dashboard development, the analysis provides an overview of active inventory, stock conditions, inventory values, and stock concentration across products and stores.
