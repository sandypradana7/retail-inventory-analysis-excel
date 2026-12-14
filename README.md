# Retail Inventory Analysis with Microsoft Excel

## Dashboard Preview

![Retail Inventory Analysis Dashboard](images/retail-inventory-dashboard-full.png)

## 1. Project Overview

This project analyzes retail inventory data using Microsoft Excel. It
focuses on active inventory records, stock quantities, inventory values,
stock conditions, and the products and stores with the highest stock
quantities.

The workflow uses Power Query for data preparation, Excel formulas for
summary metrics, PivotTables and PivotCharts for analysis, and an Excel
dashboard to present the results.

## 2. Project Objectives

-   Measure the quantity and value of active inventory.
-   Identify positive, zero, and negative stock records.
-   Identify the 10 products with the highest stock quantities.
-   Identify the 10 stores with the highest stock quantities.
-   Present the results in an Excel dashboard.

## 3. Dataset

**Source:** Mendeley Data -- Retail Inventory Dataset\
**Dataset DOI:** https://data.mendeley.com/datasets/27x8mjm8k4/1

The original inventory dataset contains **284,755 records**. The
analysis filters the data using `End Date = 9999-12-31` to identify
active records, resulting in **22,701 active inventory records**.

## 4. Tools and Techniques

-   Microsoft Excel 2024
-   Power Query for data filtering and preparation
-   Excel formulas for inventory metrics
-   PivotTables for summarizing inventory by product and store
-   PivotCharts for visual analysis
-   Excel Dashboard for reporting

## 5. Data Preparation and Analysis

1.  Import the retail inventory dataset into Excel.
2.  Use Power Query to prepare and filter the inventory data.
3.  Filter records where `End Date = 9999-12-31`.
4.  Load the filtered records into the `Active_Inventory` worksheet.
5.  Calculate inventory summary metrics using Excel formulas.
6.  Use PivotTables to summarize stock quantities by product and store.
7.  Build charts and combine them into the inventory dashboard.

## 6. Key Results

  Metric                               Result
  -------------------------- ----------------
  Active Inventory Records             22,701
  Total Stock on Hand                  37,187
  Inventory Cost Value         18,041,691,000
  Inventory Retail Value       35,925,359,900
  Positive Stock Records               19,596
  Zero Stock Records                    2,784
  Negative Stock Records                  321

*Inventory values are reported as shown in the dataset. The currency
unit has not been independently confirmed.*

## 7. Key Findings

-   **86.32%** of active inventory records have positive stock.
-   **12.26%** of active inventory records have zero stock.
-   **1.41%** of active inventory records have negative stock.
-   The highest-stock product in the Top 10 analysis has **339 units**.
-   The highest-stock store in the Top 10 analysis is **STR-1308**, with
    **1,614 units**.

Percentages may not sum to exactly 100% because of rounding.

## 8. Dashboard Components

The Excel dashboard includes:

-   KPI cards for active inventory records, total stock on hand,
    inventory cost value, and inventory retail value.
-   A chart showing the distribution of positive, zero, and negative
    stock records.
-   A Top 10 Products by Stock Quantity chart.
-   A Top 10 Stores by Stock Quantity chart.
-   Dataset source and filtering notes.

## 9. Scope and Limitations

This analysis focuses on inventory records identified as active by the
`End Date = 9999-12-31` filter. It represents the filtered inventory
records used in this project and should not be interpreted as a complete
analysis of historical stock movements.

The results are descriptive. They identify inventory conditions and
stock concentrations but do not, by themselves, explain the causes of
zero or negative stock.

## 10. Conclusion

This project demonstrates the use of Microsoft Excel to prepare,
analyze, and visualize retail inventory data. The dashboard provides a
concise view of inventory quantities, inventory values, stock
conditions, and the products and stores with the highest stock
quantities.
