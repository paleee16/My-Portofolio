# NusaMart | Methodology & KPI Definitions

## 1. Data Overview

- Business case: Fictional e-commerce business.
- Records: 1,500 transactions.
- Original fields: 17 columns.
- Analysis period: January–June 2026.
- Tools: Microsoft Excel, Power BI, and DAX.

The dataset contains order identifiers, dates, customer and location attributes, sales channels, product categories, quantities, prices, discounts, payment methods, order statuses, delivery durations, ratings, and return reasons.

## 2. Analysis Workflow

### Step 1: Data Audit

The initial audit reviewed:
- Missing values.
- Duplicate order IDs.
- Data types.
- Invalid and inconsistent values.
- Order status consistency.

Missing values in fields such as delivery duration, rating, and return reason must be interpreted in the context of order status. A blank field is not automatically a data quality error.

### Step 2: Data Preparation

The transaction data was prepared in Excel. Calculated fields were used to support sales and operational analysis.

### Step 3: Exploratory Analysis

PivotTables were used to compare:
- Net Sales by month.
- Net Sales by city.
- Net Sales by product category.
- Order distribution by status.
- Operational measures by sales channel and category.

### Step 4: Power BI Development

The prepared transaction table was imported into Power BI. DAX measures were created for key sales and operational KPIs. Two report pages were developed:
- Sales Overview.
- Operations Overview.

## 3. KPI Definitions

### Total Orders

Distinct count of order IDs across all order statuses.

### Delivered Orders

Distinct count of orders where order status is Delivered.

### Net Sales

Sum of the prepared net_sales field. The field is based on quantity, unit price, and discount:

`quantity × unit_price × (1 − discount_pct)`

Shipping fee is not included in this Net Sales definition.

### Average Order Value (AOV)

`Net Sales ÷ Delivered Orders`

AOV is calculated using delivered orders as the denominator.

### Cancellation Rate

`Cancelled Orders ÷ Total Orders`

The denominator includes all orders.

### Return Rate

`Returned Orders ÷ (Delivered Orders + Returned Orders)`

Cancelled orders are excluded from the denominator.

### On-Time Orders

Distinct count of Delivered orders with an on_time_delivery helper value of 1.

The helper condition is:
- Order status is Delivered.
- Actual delivery days are less than or equal to promised delivery days.

### On-Time Delivery Rate

`On-Time Orders ÷ Delivered Orders`

### Late Orders

Distinct count of Delivered orders with an on_time_delivery helper value of 0.

### Late Delivery Rate

`Late Orders ÷ Delivered Orders`

### Average Delivery Days

Average delivery duration for Delivered orders.

### Average Promised Delivery Days

Average promised delivery duration for Delivered orders.

## 4. Important Interpretation Notes

- Cancellation Rate and Return Rate use different denominators.
- On-Time Delivery Rate is calculated only from Delivered orders.
- Late Delivery Rate is the complement of On-Time Delivery Rate when every Delivered order has a valid on-time classification.
- AOV represents average Net Sales per Delivered order, not average basket value including cancelled orders.
- Sales performance and operational performance should be interpreted separately.

## 5. Limitations

The dataset is synthetic and intended for portfolio simulation. Detailed inventory, shipping-provider, profit-margin, and operational cost data are not available. The analysis can identify patterns and areas for investigation but cannot confirm all operational root causes.
