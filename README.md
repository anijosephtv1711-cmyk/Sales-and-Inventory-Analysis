# 🍎 Sales and Inventory Analysis – Fruit Dataset

An interactive Power BI dashboard for analyzing fruit sales performance, customer behavior, discount rates, and product insights through dynamic, multi-page visuals.

---

## 📌 Project Overview

This project presents a comprehensive **Sales and Inventory Analysis** built in Microsoft Power BI using a fruit dataset. It enables business users and analysts to monitor key metrics, track sales performance, understand customer demographics, and analyze discount patterns — all through interactive, drill-through visuals.

---

## 📊 Dashboard Pages

| Page | Description |
|------|-------------|
| 📄 **Page 1** | Overview of overall sales performance and key KPIs |
| 👥 **Customer Analysis** | Customer demographics, gender distribution, and buying patterns |
| 🏷️ **Discount Rate** | Breakdown of discounts applied across products and categories |

---

## 📐 Data Model

### Tables

| Table | Key Columns |
|-------|------------|
| **Sales** | `Quantity`, `TotalAmount`, `UnitPrice`, `Discount` |
| **Product** | `ProductName`, `ProductCategory`, `ProductUnitPrice` |
| **Customer** | `CustomerFullName`, `Gender`, `Birthdate` |

### Relationships
- `Sales` → `Product` (via Product ID)
- `Sales` → `Customer` (via Customer ID)
- Date hierarchy via `Variation.Date` and `Hierarchy.Year`

---

## 📈 Key Measures & KPIs

The following aggregations and KPI cards are used in the report:

```dax
-- Total Sales Amount
Total Sales Amount = SUM(Sales[TotalAmount])

-- Total Quantity Sold
Total Quantity Sold = SUM(Sales[Quantity])

-- Total Customers
Total Customers = DISTINCTCOUNT(Customer[CustomerFullName])

-- Total Discount Given
Total Discount Given = SUM(Sales[Discount])

-- Discount Rate % = 
DIVIDE(SUM(Sales[Discount]),SUM(Sales[TotalAmount]),0) * 100
```

---

## 📊 Visuals Used

| Visual Type | Purpose |
|------------|---------|
| 🃏 **Card** | KPI display – Total Customers, Total Quantity Sold, Total Discount |
| 📊 **Clustered Bar Chart** | Sales by Product Category |
| 📉 **Area Chart** | Sales trend over time |
| 🍩 **Donut Chart** | Sales share by Product or Category |
| 📈 **Column Chart** | Quantity sold by Product Name |
| 🔵 **Scatter Chart** | Quantity vs TotalAmount by Product |
| 🔻 **Funnel Chart** | Sales funnel or discount distribution |
| 🔘 **Action Button** | Navigation between report pages |

---

## 🛠️ Tools & Technologies

- **Microsoft Power BI Desktop** – Report building and visualization
- **Power Query (M Language)** – Data cleaning and transformation
- **DAX (Data Analysis Expressions)** – KPI measures and aggregations

---

## 📷 Dashboard Preview

> *Open the `.pbix` file in Power BI Desktop to explore the full interactive dashboard.*
> `Screenshot_sales_Inventory.png` 



> ⭐ If you found this project helpful, please consider giving it a star on GitHub!
