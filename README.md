# Logistics Performance Dashboard (Power BI)

A 5-page Power BI dashboard that tracks courier delivery performance for an e-commerce business:
delivery %, RTO %, first-attempt SLA, delivery TAT and COD vs prepaid, across 7 courier partners
and 5 delivery zones.

**Data:** sample dataset of 10,000 shipments (Apr 2025 – Sep 2026).
**Tools:** Power BI, Power Query, DAX.
**Full report:** [project2.pdf](project2.pdf)

## Key insights
- **RTO is 16.5%** of closed shipments, about 1 in 6 shipments comes back.
- **42% of RTOs happened before 3 delivery attempts**, a sign of fake or rushed attempts.
- **COD RTO is 4.5× prepaid** (26.0% vs 5.8%), and 83% of all RTOs are COD orders.
- **Blue Dart is the only courier meeting its SLA target**; DTDC has the widest gap (−4.4 pts).
- **Special Zone (North-East, J&K)** has the highest RTO (26.5%) and the slowest delivery (6.8 days).

## Dashboard pages

### 1. Overview
![Overview](Overview.png)

### 2. Courier Performance
![Courier Performance](Courier_Performance.png)

### 3. RTO Deep Dive
![RTO Deep Dive](Rto%20Deep%20Dive.png)

### 4. Zone & Region
![Zone & Region](Zoen%20%26%20Region.png)

### 5. COD vs Prepaid
![COD vs Prepaid](COD%20vs%20Prepaid.png)

## Measures and definitions
- **RTO % and Delivered %** are calculated on closed shipments (delivered + RTO + lost), not on shipments still in transit.
- **First-attempt SLA %** = shipments where the first delivery attempt was made on time.
- Filters on every page: order date, courier partner, delivery zone and payment mode.
