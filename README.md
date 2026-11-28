# E-Commerce Shipping Performance Dashboard

A three-page Power BI dashboard analyzing 10,999 e-commerce shipments.
It compares delivery performance by shipment mode, warehouse block,
product characteristics, and customer activity.

## Key findings

- **Overall delivery performance:** 6,563 shipments arrived late (59.7%),
  and 40.3% arrived on time.
- **Shipment mode:** Late delivery rates were similar across flight, ship,
  and road, ranging from 58.8% to 60.2%.
- **Customer ratings:** Late delivery rates ranged from 58.7% to 60.7%
  across the five rating groups, with no clear upward or downward pattern.
- **Warehouse and shipment mode:** Warehouse C’s flight shipments had the
  highest late delivery rate (62.4%, or 184 of 295 shipments).
  Warehouse F’s ship segment had 1,486 late deliveries at a rate of 59.7%,
  showing why shipment volume also matters when prioritizing follow-up.

## Dashboard previews

### Shipping Factors

![Shipping Factors dashboard](Screenshot%202026-11-27%20213023.webp)

### Customer Behaviour and Delivery Outcomes

![Customer Behaviour and Delivery Outcomes dashboard](Screenshot%202026-11-27%20213039.webp)

### High-Risk Shipping Segments

![High-Risk Shipping Segments dashboard](Screenshot%202026-11-27%20213055.webp)

## How I built it

I used Power Query to prepare the data and standardize delivery status,
and DAX to calculate shipment counts and delivery rates. The report uses
interactive slicers, a colour-coded matrix, a ranked table, and a scatter
chart to compare shipment volume and late delivery rates by segment.

## Data source

[E-Commerce Shipping Data on Kaggle](https://www.kaggle.com/datasets/prachi13/customer-analytics)
