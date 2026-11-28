# E-Commerce Shipping Performance and Delivery Risk Analysis

A three-page Power BI dashboard analyzing **10,999 e-commerce shipments**. The report examines delivery performance by shipment mode, warehouse block, product characteristics, and customer activity. Its goal is to help an operations team decide which shipment segments to investigate first.

## Business Questions

1. Which shipping and product-related factors are most associated with late deliveries?
2. How do customer-related factors such as customer care calls, prior purchases, and ratings relate to delivery outcomes?
3. Which shipment segments are at the highest risk of delay?
4. What actions can the business take to improve delivery performance and reduce delays?

## Delivery Performance at a Glance

| Total shipments | Late deliveries | Late delivery rate | On-time delivery rate |
| ---: | ---: | ---: | ---: |
| 10,999 | 6,563 | 59.7% | 40.3% |

## Key Findings

- **Shipping and product characteristics.** Late delivery rates were similar across shipment modes, ranging from **58.8% to 60.2%**. Low- and medium-importance products together accounted for **90.6% of all late deliveries**. That percentage describes the distribution of late deliveries across product categories.
- **Customer activity.** Late delivery rates varied across customer care call and prior purchase groups. Across the five customer rating groups, rates ranged from **58.7% to 60.7%**, with no clear upward or downward pattern. These comparisons describe observed associations.
- **Highest-rate segment.** Warehouse C’s flight shipments had the highest late delivery rate among the warehouse-and-mode combinations analyzed. **184 of 295 shipments arrived late (62.4%)**.
- **High-volume segment.** Warehouse F’s ship segment recorded **1,486 late deliveries across 2,488 shipments**, a late delivery rate of **59.7%**.

## Recommended Actions

| Priority | Action | Evidence |
| --- | --- | --- |
| Address late delivery volume | Review dispatch timing and carrier handoffs for Warehouse F’s ship segment. | The segment recorded **1,486 late deliveries**. |
| Investigate the highest-rate segment | Check whether Warehouse C’s flight shipments are missing dispatch cutoffs or experiencing delays before carrier pickup. | **62.4%** of shipments in this segment arrived late. |
| Evaluate process changes | Compare late delivery counts and rates by warehouse block and shipment mode before and after each change. | Counts show how many shipments were affected. Rates show how often shipments arrived late within each segment. |

## Dashboard Previews

### 1. Shipping Factors

Delivery KPIs and breakdowns by shipment mode, warehouse block, weight band, and product importance.

![Shipping Factors dashboard](Screenshot%202026-11-27%20213023.png)

### 2. Customer Behaviour and Delivery Outcomes

Delivery outcomes across customer care call, customer rating, and prior purchase groups.

![Customer Behaviour and Delivery Outcomes dashboard](Screenshot%202026-11-27%20213039.png)

### 3. High-Risk Shipping Segments

A colour-coded matrix, ranked table, and scatter chart show late delivery rates alongside shipment volumes and counts. A donut chart shows each warehouse block’s share of late deliveries.

![High-Risk Shipping Segments dashboard](Screenshot%202026-11-27%20213055.png)

## Tools and Approach

- **Power Query** standardized column names and data types and created the Delivery Status and Weight Band fields.
- **DAX** calculated shipment counts, delivery rates, average customer ratings, and average customer care calls.
- **Power BI Desktop** brought the analysis together with interactive slicers, conditional formatting, and tooltips.

The late delivery rate is the number of late deliveries divided by total shipments in the current selection.

## Data Source and Project Credit

Dataset cited in the project brief: [Ecommerce Shipping Analysis SQL + Power BI by Safae Ahb](https://www.kaggle.com/datasets/safaeahb/ecommerce-shipping-sql-power-bi).

Originally completed as a team project for **DATA 460 — Business Intelligence Reporting** at SAIT. This portfolio entry showcases my Power BI dashboard and analysis skills.
