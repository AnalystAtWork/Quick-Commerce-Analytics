# Quick-Commerce-Analytics
# Dark Store Fulfillment & Inventory Optimization

> **An end-to-end Quick-Commerce Operations Analytics project evaluating picking efficiency, inventory accuracy, shrinkage, and Delivery Executive (DE) handoff times across urban micro-fulfillment centers.**

---

## 📌 Business Context
Quick-commerce platforms (such as Blinkit, Zepto, and Swiggy Instamart) promise 10-to-15-minute deliveries. Achieving this SLA requires hyper-efficient **dark store operations**—where every second lost in warehouse routing, barcode scanning, or shelf stockouts directly impacts delivery times and customer retention.

This project models 30 days of operational telemetry across three Mumbai dark stores (`DS_MUM_01`, `DS_MUM_02`, `DS_MUM_03`) to diagnose bottlenecks across the entire internal fulfillment workflow:



The Simple Story of How the 4 Tables Connect

1. orders_messy.csv — The Main Order Ticket (The "Receipt")
	• What it is: One row per customer order.
	• What it tracks: When the order arrived, who picked it, and how many minutes it took to hand the packed bag to the delivery rider (DE).

2. order_items_messy.csv — What Was Inside the Bag
	• What it is: A breakdown of every product inside that order (e.g., 1 Milk, 2 Breads).
	• What it tracks: Which products are fast-moving (A-Fast), what they cost, and whether an item was out of stock (is_stockout).


3. hhd_scans_messy.csv — The Picker’s Handheld Scanner Logs
	• What it is: Every time a warehouse worker walks to a shelf and scans a barcode with their Handheld Device (HHD), it creates one row here.
	• What it tracks: How many seconds it took to find the item (pick_time_seconds) and whether the shelf was unexpectedly empty (Ghost Stock).


4. inventory_logs_messy.csv — The End-of-Day Store Stock Count
	• What it is: A daily report card for every product in the store at closing time.
	• What it tracks: How much stock started the day, how much expired or broke (Wastage/Shrinkage), and whether the computer's stock count matches what is actually sitting on the shelf.

The key KPI 

Here are the mathematical formulas for each KPI from your dark store diagram:

1. Per-Item Picking Time

Measures the average time taken by a picker to locate and scan a single item.
\(\text{Per-Item\ Picking\ Time\ (sec)}=\frac{\text{Total\ Time\ Spent\ Picking\ (in\ seconds)}}{\text{Total\ Number\ of\ Items\ Picked}}\)

2. Fast-Moving Item Velocity (Inventory Turnover)

Measures how quickly top-selling SKUs sell and get replaced over a specific period (e.g., daily or weekly).
\(\text{Fast-Moving\ Item\ Velocity}=\frac{\text{Cost\ of\ Goods\ Sold\ (COGS)\ of\ Fast-Moving\ SKUs}}{\text{Average\ Inventory\ Value\ of\ Fast-Moving\ SKUs}}\)
(Alternatively, in units: \(\frac{\text{Total\ Units\ Sold\ in\ Period}}{\text{Average\ Units\ on\ Hand}}\))

3. % Wastage / Shrinkage

Measures the percentage of inventory lost due to expiry, damage, spoilage, or theft.
\(\%\text{\ Wastage\ /\ Shrinkage}=\left(\frac{\text{Value\ of\ Damaged,\ Expired,\ or\ Lost\ Inventory}}{\text{Total\ Inventory\ Value}}\right)\times 100\)

4. Stockout Rate

Measures how often ordered items are unavailable when customers place an order.
\(\text{Stockout\ Rate\ (\%)}=\left(\frac{\text{Number\ of\ Items\ Out\ of\ Stock\ when\ Ordered}}{\text{Total\ Number\ of\ Items\ Ordered}}\right)\times 100\)

5. Ghost Stock Rate

Measures inventory discrepancies where the system records stock as available, but the physical shelf is empty during HHD scanning.
\(\text{Ghost\ Stock\ Rate\ (\%)}=\left(\frac{\text{Number\ of\ SKUs\ Flagged\ Missing\ During\ HHD\ Scans}}{\text{Total\ Number\ of\ SKUs\ Shown\ as\ Available\ in\ System}}\right)\times 100\)

6. Order-to-DE Handoff Time

Measures the complete internal dark store fulfillment cycle time from order receipt to rider handoff.
\(\text{Order-to-DE\ Handoff\ Time\ (min)}=\text{Timestamp}_{\text{DE\ Handoff}}-\text{Timestamp}_{\text{Order\ Received}}\)
(Or broken down by your workflow stages: \(\text{Batching Time} + \text{Picking \& HHD Guidance Time} + \text{Scanning \& Packing Time}\) list on the name of kpi and short formula

Here is the clean, compact list of KPI names and their short formulas:
1. Per-Item Picking Time
2. Fast-Moving Item Velocity
3. % Wastage / Shrinkage
4. Stockout Rate (%)
5. Ghost Stock Rate (%)
6. Order-to-DE Handoff Time
