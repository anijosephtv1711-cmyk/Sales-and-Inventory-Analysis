# 🍎 Sales and Inventory Analysis – Fruit Dataset

 An interactive Power BI dashboard for analyzing fruit sales performance and inventory levels across categories, time periods, and regions.

---

## 📌 Project Overview

This project presents a comprehensive **Sales and Inventory Analysis** built in Microsoft Power BI using a fruit dataset. It enables business users and analysts to monitor key metrics, track inventory health, and uncover sales trends — all through dynamic, interactive visuals.

---

## 📊 Dashboard Features

| Feature | Description |
|--------|-------------|
| 📈 Sales Performance | Monthly and yearly sales trends by fruit category |
| 📦 Inventory Tracking | Stock levels, reorder alerts, and availability overview |
| 🏆 Top Products | Best-selling fruits by revenue and quantity |
| 🗓️ Time Intelligence | Period comparisons (MoM, YoY) |
| 🔍 Drill-Through | Click into specific fruits or categories for deeper insights |
| 🎯 KPI Cards | Quick snapshot of total sales, revenue, stock remaining |

---

## 🛠️ Tools & Technologies

- **Microsoft Power BI Desktop** – Report building and visualization
- **Power Query (M Language)** – Data cleaning and transformation
- **DAX (Data Analysis Expressions)** – Custom measures and calculated columns
- **Excel / CSV** – Source data format (Fruit Dataset)

---

## 📐 Key DAX Measures Used

```dax
-- Total Sales
Total Sales = SUM(Sales[Revenue])

-- Total Quantity Sold
Total Quantity = SUM(Sales[Quantity])

-- Month-over-Month Growth
MoM Growth % = 
DIVIDE(
    [Total Sales] - CALCULATE([Total Sales], PREVIOUSMONTH(DateTable[Date])),
    CALCULATE([Total Sales], PREVIOUSMONTH(DateTable[Date]))
)

-- Inventory Remaining
Stock Remaining = SUM(Inventory[Opening Stock]) - SUM(Inventory[Units Sold])
```


## 📈 Insights & Findings

- 🍌 **Bananas** and **Apples** consistently ranked as top-selling fruits by volume
- 📉 Inventory levels for **Mangoes** dropped below reorder point during peak season
- 📅 Sales peaked during **summer months**, with a notable dip in Q1
- 💰 Revenue grew by approximately **18% YoY** based on available data

## 📷 Dashboard Preview

> *Open the `.pbix` file in Power BI Desktop to explore the full interactive dashboard.*


---


