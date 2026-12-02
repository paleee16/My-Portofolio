# NusaMart | Business Insights & Recommendations

This document summarizes the key findings identified from the NusaMart transaction dataset and the corresponding areas for business investigation.

## 1. Sales Performance

### April recorded the highest Net Sales

- April Net Sales: **IDR 65,142,000**.
- April order count: 264.
- March order count: 265.
- Electronics contributed **IDR 27,316,750**, approximately 41.93% of April Net Sales.

**Interpretation:** The month with the highest Net Sales did not have the highest number of orders. Order volume and sales value are different measures. The April result was associated with both more delivered orders than March and a higher average Net Sales value per delivered order.

**Recommended analysis:** Investigate category mix, transaction value, discounts, and delivered order volume to understand the difference between March and April.

### Jakarta generated the highest city-level Net Sales

- Jakarta Net Sales: **IDR 81,331,250**.
- Jakarta total orders: 333.
- Jakarta Cancellation Rate: 9.01%.
- Jakarta Return Rate: 8.25%.
- Jakarta On-Time Delivery Rate: 79.14%.

**Interpretation:** Jakarta had the highest Net Sales and the highest On-Time Delivery Rate among the cities in the analysis. High sales performance does not automatically mean every operational metric is optimal.

**Recommended analysis:** Maintain delivery performance while separately investigating cancellation and return patterns.

### Electronics generated the highest category-level Net Sales

- Electronics Net Sales: **IDR 108,852,750**.
- Electronics Return Rate: **12.40%**, the highest among the product categories.

**Interpretation:** High sales contribution does not automatically justify increasing all Electronics inventory. The return rate indicates that the category requires additional investigation.

**Recommended analysis:** Review SKU-level demand, gross profit, return reasons, stock availability, and supplier performance before making inventory decisions.

## 2. Operational Performance

### Delivery delays

- Delivered Orders: 1,259.
- On-Time Orders: 838.
- Late Orders: 421.
- On-Time Delivery Rate: 66.56%.
- Late Delivery Rate: 33.44%.

Cities with notable late delivery rates include:

| City | Late Delivery Rate |
|---|---:|
| Semarang | 51.52% |
| Surabaya | 47.89% |
| Bandung | 40.48% |
| Jakarta | 20.86% |

**Interpretation:** Delivery performance differs across cities. Semarang has the highest late delivery rate in the observed dataset.

**Recommendation:** Prioritize investigation in Semarang and Surabaya. Review order processing duration, delivery routes, capacity, and logistics partner performance. The available dataset does not identify the root cause of delays.

### Product returns

- Returned Orders: 117.
- Return Rate: 8.50%.
- Product mismatch: 45 returns (38.46%).
- Wrong size/variant: 29 returns (24.79%).
- Damaged product: 28 returns (23.93%).
- Changed mind: 15 returns (12.82%).

**Interpretation:** Product mismatch is the most frequently recorded return reason. Electronics has the highest category-level Return Rate at 12.40%.

**Recommendation:** Review product descriptions and images, quality inspection, product handling, and picking and packing accuracy. Additional SKU- and supplier-level data would help identify the actual drivers.

### Order cancellations

- Overall Cancellation Rate: 8.27%.
- Marketplace Cancellation Rate: 10.49%, the highest among the sales channels.

**Interpretation:** Marketplace has the highest cancellation rate among the observed channels.

**Recommendation:** Investigate cancellation reasons and review inventory accuracy, payment confirmation, customer order changes, and fulfillment processes on Marketplace.

## 3. Prioritized Business Actions

| Priority | Business issue | Recommended action | Monitoring metric |
|---|---|---|---|
| 1 | Late deliveries | Investigate fulfillment and distribution in high-delay cities | Late Delivery Rate |
| 2 | Product returns | Improve catalog accuracy, quality checks, and picking/packing controls | Return Rate |
| 3 | Marketplace cancellations | Investigate cancellation reasons and order fulfillment | Cancellation Rate |

## 4. Analytical Cautions

- A high Net Sales value does not necessarily indicate the highest order volume or highest profitability.
- A high count of late orders should be interpreted alongside the late delivery rate.
- Return reasons indicate recorded reasons, not necessarily confirmed root causes.
- Correlation or co-occurrence between operational metrics does not prove causation.
- Recommendations require additional operational data before implementation.
