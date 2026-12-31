# Marketplace-Delivery-Performance-Analysis
MARKETPLACE DELIVERY PERFORMANCE ANALYSIS

QUESTION
For orders delivered in May 2026, what is the on-time delivery rate by courier?

TOOLS
Python, pandas, matplotlib

CLEANING DECISIONS
1. Dates: parsed both formats (d/m/yyyy and dd-mm-yy) as day first.
2. Courier names: standardised spelling variants to ShipQuick, FastBee and BlueDart.
3. Order status: standardised capitalisation.
4. Duplicates: kept one row per order_id, using the latest updated_at.
5. Cancelled orders: excluded (O1005).
6. Test orders: excluded (O1007).
7. Delivery month: kept only orders delivered in May 2026 (O1004, delivered in June, excluded).
8. Promised days: kept only values above 0 (O1008 had -2).
9. City and payment status: not used in this metric, so left unchanged.
   Pending payments were not excluded, as the task gives no such rule.

METRIC
actual_transit_days = delivered_at - shipped_at
On time: actual_transit_days <= promised_days
on_time_rate = on_time_orders / eligible_orders

RESULTS
courier     eligible_orders  on_time_orders  on_time_rate
BlueDart    1                1               1.00
FastBee     1                1               1.00
ShipQuick   2                1               0.50
Overall     4                3               0.75

CHARTS
1. On-time delivery rate by courier.
2. Actual vs promised delivery days for each order.

INSIGHT
3 of 4 eligible orders were on time. The only late order was O1002 (ShipQuick),
which took 4 days against a promise of 3.

LIMITATION
Each courier has only 1 or 2 eligible orders, too few to rank them reliably.

HOW TO RUN
1. Open the notebook in Google Colab or Jupyter.
2. Place task1_marketplace_delivery_sla_raw_in_.csv in the working folder.
3. Run all cells from top to bottom.
