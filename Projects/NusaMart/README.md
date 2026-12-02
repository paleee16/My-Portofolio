# NusaMart | E-Commerce Sales & Operations Analysis

An end-to-end Data Analyst portfolio simulation focused on evaluating e-commerce sales performance and operational efficiency using Microsoft Excel and Power BI.

## Project Overview

NusaMart is a fictional e-commerce business used as a case study to explore sales performance, order fulfillment, cancellations, returns, and delivery efficiency.

This project analyzes 1,500 transaction records from January to June 2026 to identify business patterns, operational challenges, and opportunities for improvement.

## Project Objectives

- Analyze monthly sales performance and transaction trends.
- Identify top-performing cities and product categories.
- Evaluate order cancellation and return rates.
- Measure on-time delivery performance.
- Develop actionable business recommendations based on data.

## Tools & Technologies

- **Microsoft Excel:** Data auditing, data preparation, calculated columns, formulas, PivotTables, and exploratory data analysis.
- **Microsoft Power BI:** Data modeling, DAX measures, KPI development, and interactive dashboards.
- **DAX:** Business performance calculations and operational metrics.

## Dataset

- Total records: 1,500 transactions.
- Original dataset columns: 17.
- Analysis period: January–June 2026.
- Key dimensions: Order Date, City, Sales Channel, Product Category, Order Status, and Delivery Performance.

## Analytical Process

1. **Data Auditing:** Checked data completeness, duplicate order IDs, data types, and value consistency.
2. **Data Preparation:** Prepared the transaction table and created calculated fields for sales and operational analysis.
3. **Exploratory Data Analysis:** Used Excel PivotTables to investigate monthly sales, city performance, product categories, channels, and order status.
4. **Data Modeling:** Imported the prepared transaction table into Power BI.
5. **DAX Development:** Created measures for Net Sales, Average Order Value, Cancellation Rate, Return Rate, and Delivery Performance.
6. **Dashboard Development:** Built two interactive report pages: Sales Overview and Operations Overview.
7. **Business Analysis:** Interpreted key findings and developed recommendations.

## Dashboard Pages

### 1. Sales Overview

Focuses on revenue performance and sales trends.

**Key Performance Indicators**
- Total Orders
- Net Sales
- Average Order Value
- Cancellation Rate
- Return Rate
- On-Time Delivery Rate

**Visualizations**
- Monthly Sales Trend
- Sales by City
- Sales by Product Category
- Order Status Distribution

### 2. Operations Overview

Focuses on operational efficiency and order fulfillment.

**Key Performance Indicators**
- Delivered Orders
- Late Orders
- Late Delivery Rate
- On-Time Orders
- On-Time Delivery Rate
- Average Delivery Days
- Returned Orders

**Visualizations**
- Delivery Performance by City
- Cancellation Rate by Sales Channel
- Return Reasons
- Actual vs. Promised Delivery

Both dashboard pages include interactive filters for date, city, and sales channel.

## Key Findings

### Sales Performance

- April recorded the highest Net Sales at **IDR 65,142,000**.
- Jakarta generated the highest city-level Net Sales at **IDR 81,331,250**.
- Electronics was the highest-performing product category, generating **IDR 108,852,750**.
- March recorded the highest transaction volume with **265 orders**, compared with 264 orders in April.
- Electronics contributed IDR 27,316,750, or approximately 41.93%, of April Net Sales.

### Operational Performance

- Overall Cancellation Rate: **8.27%**.
- Overall Return Rate: **8.50%**.
- On-Time Delivery Rate: **66.56%**.
- Late Delivery Rate: **33.44%**, representing 421 of 1,259 delivered orders.
- Marketplace recorded the highest Cancellation Rate at **10.49%**.
- Semarang recorded the highest Late Delivery Rate at **51.52%**.
- Product mismatch was the most frequently reported return reason, accounting for **45 returned orders**.
- Electronics had the highest category-level Return Rate at **12.40%**.

## Business Recommendations

1. **Improve Delivery Performance:** Investigate distribution processes and delivery performance in cities with high late delivery rates, particularly Semarang and Surabaya. Review order processing time, delivery capacity, and logistics partner performance before deciding on operational changes.

2. **Reduce Product Returns:** Improve product information accuracy, product quality inspection, and order picking and packing controls. Give particular attention to Electronics because it has the highest category-level Return Rate.

3. **Reduce Marketplace Cancellations:** Investigate cancellation patterns on Marketplace and evaluate inventory accuracy, payment confirmation, and order fulfillment processes.

## Project Deliverables

The project deliverables are intended to include:
- Excel workbook containing the prepared data, KPI calculations, and PivotTables.
- Power BI report (.pbix) containing Sales Overview and Operations Overview.
- Dashboard screenshots.
- Project methodology, executive summary, and business insights documentation.

## Project Limitations

This project uses synthetic transaction data for learning and portfolio purposes.

Detailed logistics provider information, inventory records, product-level profit margins, and operational cost data are unavailable. Therefore, some recommendations require additional evidence before implementation. The analysis identifies patterns and areas for investigation; it does not establish causal relationships.

## Conclusion

The analysis shows differences in sales performance across periods, cities, and product categories. On the operational side, late deliveries, product returns, and order cancellations are key areas that require attention.

By combining Excel-based data preparation and exploratory analysis with Power BI dashboard development, this project demonstrates how transaction data can be transformed into business insights that support operational evaluation and decision-making.

---

**Project Type:** Independent Portfolio Simulation  
**Dataset:** Synthetic E-Commerce Transactions  
**Period:** January–June 2026  
**Tools:** Microsoft Excel | Power BI | DAX
