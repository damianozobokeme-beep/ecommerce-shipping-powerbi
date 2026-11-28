# E-Commerce Shipping Performance and Delivery Risk Analysis

A three-page Power BI dashboard analyzing **10,999 e-commerce shipments**. The report examines delivery performance across shipment modes, warehouse blocks, product characteristics, and customer activity. It helps operations teams identify which shipment segments to investigate first.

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

- **Shipping and product characteristics.** Late delivery rates were similar across shipment modes, ranging from **58.8% to 60.2%**. Low- and medium-importance products together accounted for **90.6% of all late deliveries**.
- **Customer activity.** Late delivery rates varied across customer care call and prior purchase groups. Across the five customer rating groups, rates ranged from **58.7% to 60.7%**, with no clear upward or downward pattern.
- **Highest-rate segment.** Warehouse C’s flight shipments had the highest late delivery rate among the warehouse-and-mode combinations analyzed. **184 of 295 shipments arrived late (62.4%)**.
- **High-volume segment.** Warehouse F’s ship segment recorded **1,486 late deliveries across 2,488 shipments**, a late delivery rate of **59.7%**.

## Recommended Actions

| Priority | Action | Dashboard evidence |
| --- | --- | --- |
| Address late delivery volume | Review dispatch timing and carrier handoffs for Warehouse F’s ship segment. | The segment recorded **1,486 late deliveries**. |
| Investigate the highest-rate segment | Check for missed dispatch cutoffs or delays before carrier pickup for Warehouse C’s flight shipments. | **62.4%** of the segment’s shipments arrived late. |
| Evaluate process changes | Track late delivery counts and rates by warehouse block and shipment mode before and after each change. | Counts show how many shipments were affected. Rates show how often shipments arrived late within each segment. |

## Dashboard Previews

### 1. Shipping Factors

![Shipping Factors dashboard](Screenshot%202026-11-27%20213023.png)

| Visual | What it shows |
| --- | --- |
| KPI cards | Total shipments and the percentages delivered late and on time. |
| Late Delivery Rate by Shipment Mode | Compares late delivery rates across Flight, Ship, and Road. |
| Late Deliveries by Product Importance | Shows the share of all late deliveries attributed to each product importance category. |
| Late Delivery Rate by Weight Band | Compares late delivery rates across Light, Medium, and Heavy shipments. |
| Late Delivery Rate by Warehouse Block | Compares the percentage of shipments that arrived late across warehouse blocks. |
| Shipment Mode slicer | Filters the page by the selected shipment modes. |

### 2. Customer Behaviour and Delivery Outcomes

![Customer Behaviour and Delivery Outcomes dashboard](Screenshot%202026-11-27%20213039.png)

| Visual | What it shows |
| --- | --- |
| KPI cards | Average customer rating, late delivery rate, and average customer care calls. |
| Late Delivery Rate by Customer Care Calls | Compares late delivery rates by the number of customer care calls recorded. |
| Late Delivery Rate by Customer Rating | Shows the percentage of shipments that arrived late within each rating group from 1 to 5. |
| Late Delivery Rate by Prior Purchases | Compares late delivery rates by the number of prior purchases recorded. |
| Delivery Outcomes | Shows the split between late and on-time shipments. |
| Customer Rating slicer | Filters the page by the selected rating range. |

### 3. High-Risk Shipping Segments

![High-Risk Shipping Segments dashboard](Screenshot%202026-11-27%20213055.png)

| Visual | What it shows |
| --- | --- |
| KPI cards | Total shipments, late delivery rate, and average customer rating for the selected warehouse blocks. |
| Late Delivery Rate by Warehouse Block and Shipment Mode | Uses a colour-coded matrix to compare late delivery rates for each warehouse-and-mode combination. |
| Shipment Segments Ranked by Late Delivery Rate | Ranks segments by late delivery rate and shows the total and late shipment counts behind each percentage. |
| Share of Late Deliveries by Warehouse Block | Shows each warehouse block’s contribution to all late deliveries in the current selection. |
| Shipment Volume and Late Delivery Rate by Segment | Plots one point per warehouse-and-mode combination. The horizontal axis shows shipment volume, the vertical axis shows late delivery rate, and the tooltip shows the late delivery count. |
| Warehouse Block slicer | Filters the page by the selected warehouse blocks. |

## Tools and Approach

- **Power Query** standardized column names and data types and created the Delivery Status and Weight Band fields.
- **DAX** calculated shipment counts, delivery rates, average customer rating, and average customer care calls.
- **Power BI Desktop** combined the analysis with interactive slicers, conditional formatting, and tooltips.

The late delivery rate is the number of late deliveries divided by the total number of shipments in the current selection.


## Download and Open the Power BI Template

[Download the Power BI template](./Ecommerce_Shipping_Dashboard.pbit?raw=true)

The template includes the report pages, DAX measures, and Power Query transformations. The source data is required to populate the visuals.

1. Download the source CSV from the Kaggle dataset linked below and extract it if it comes in a ZIP file.
2. Open `Ecommerce_Shipping_Dashboard.pbit` in Power BI Desktop.
3. At the `ShippingCsvPath` prompt, replace any prefilled value with the full path to your local CSV file, without quotation marks.
4. Click **Load**. With all filters cleared, the dashboard should show **10,999 shipments** when loaded with the same dataset version.

## Data Source and Project Credit

The project brief cites [Ecommerce Shipping Analysis SQL + Power BI by Safae Ahb](https://www.kaggle.com/datasets/safaeahb/ecommerce-shipping-sql-power-bi).

Originally completed as a project for **DATA 460 — Business Intelligence Reporting** at SAIT. This portfolio entry showcases my revised Power BI dashboard and analysis.
