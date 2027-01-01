# Quick-Commerce Analytics
## Dark Store Fulfillment & Inventory Optimization

An end-to-end Quick-Commerce Operations Analytics project focused on evaluating picking efficiency, inventory accuracy, stockouts, shrinkage, and Delivery Executive (DE) handoff times across urban micro-fulfillment centers.

---

## 📌 Business Context

Quick-commerce platforms such as Blinkit, Zepto, and Swiggy Instamart promise deliveries within 10–15 minutes. Meeting these delivery SLAs requires highly efficient dark store operations.

Delays caused by inefficient picking, barcode scanning, inventory discrepancies, and shelf stockouts can directly affect fulfillment speed and customer satisfaction.

This project analyzes 30 days of operational data across three Mumbai dark stores (`DS_MUM_01`, `DS_MUM_02`, `DS_MUM_03`) to identify operational bottlenecks and opportunities for improvement.

---

## 🗂️ Dataset Overview

The project uses four interconnected datasets representing different stages of dark store operations.

### 1. `orders_messy.csv` – Order Information
- Contains one record per customer order.
- Tracks order arrival timestamps, assigned pickers, and DE handoff times.
- Used to analyze overall order fulfillment efficiency.

### 2. `order_items_messy.csv` – Order Item Details
- Contains individual products associated with each order.
- Tracks product categories, quantities, prices, and stockout status.
- Helps identify fast-moving products and product availability issues.

### 3. `hhd_scans_messy.csv` – Handheld Device Scan Logs
- Records individual barcode scanning activities performed by warehouse pickers.
- Tracks item picking time and ghost stock incidents.
- Helps evaluate picking efficiency and inventory accuracy.

### 4. `inventory_logs_messy.csv` – Daily Inventory Records
- Contains daily inventory information for each product.
- Tracks opening stock, wastage, shrinkage, and closing inventory.
- Helps identify inventory losses and stock discrepancies.

---

## 📊 Key Performance Indicators (KPIs)

The following KPIs are used to evaluate dark store operational performance.

| KPI | Formula |
|---|---|
| **Per-Item Picking Time** | Total Picking Time (sec) ÷ Total Items Picked |
| **Fast-Moving Item Velocity** | COGS of Fast-Moving SKUs ÷ Average Inventory Value |
| **Wastage / Shrinkage (%)** | (Lost Inventory Value ÷ Total Inventory Value) × 100 |
| **Stockout Rate (%)** | (Stockout Items ÷ Total Items Ordered) × 100 |
| **Ghost Stock Rate (%)** | (Ghost Stock Incidents ÷ System-Available SKUs) × 100 |
| **Order-to-DE Handoff Time** | DE Handoff Timestamp − Order Received Timestamp |

---

## 🎯 Project Objectives

- Evaluate picking efficiency across different dark stores.
- Identify fast-moving products and analyze inventory turnover.
- Measure stockout frequency and ghost stock incidents.
- Monitor inventory wastage and shrinkage.
- Analyze order-to-DE handoff time to identify fulfillment bottlenecks.
- Identify opportunities to improve inventory planning and operational efficiency.

---

## 💡 Expected Business Value

The analysis aims to help quick-commerce operations teams:
- Improve picking efficiency and reduce fulfillment delays.
- Optimize replenishment of fast-moving products.
- Reduce inventory losses and stock discrepancies.
- Improve product availability and minimize stockouts.
- Streamline DE handoffs and support faster order fulfillment.me
