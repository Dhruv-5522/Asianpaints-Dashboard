# 📊 Sales Analysis Power BI Dashboard

This project is an interactive Power BI dashboard built to analyse sales performance, profit trends, regional discounts, and customer/dealer activity across multiple business dimensions. 🚀

## 🗄️ Data Model & Tables

The report is built on a relational star-schema model connecting core fact tables with descriptive dimension tables:

* **Fact Tables:** `FactSales`, `FactInventory`, `FactDealerVisits`, `FactTargets` 📈
* **Dimension Tables:** `DimProduct`, `DimDate`, `DimRegion`, `DimCustomer`, `DimDealer` 🧩

> 💡 **Note:** In `DimProduct`, default column headers (`Column1`, `Column2`, etc.) were retained from the source dataset and mapped directly to product/category fields across visuals.

## 📑 Dashboard Structure

### 📌 Page 1: Sales Analysis
* **Overview:** Displays high-level KPI cards, core sales charts, and a summary data table. 🎯
* **Purpose:** Provides a quick snapshot of overall revenue, profitability, and order volume. 💰

### 📈 Page 2: Category & Trend Analysis
* **Stacked Bar Chart:** Compares `NetSales` across product categories (`DimProduct`). 📊
* **Line Chart:** Tracks `NetSales` and `ProfitAmount` over time (`DimDate`). 📉
* **Clustered Column Chart:** Breaks down `DiscountAmount` by region (`DimRegion`). 🌍
* **Donut / Pie Chart:** Shows the share of `ProfitAmount` (or `Quantity`) across product categories. 🍩

### 👥 Page 3: Customer, Dealer & Detailed View
* **Clustered Bar Chart:** Ranks customers or dealers (`DimCustomer` / `DimDealer`) by `NetSales` or `Quantity`. 🤝
* **Line Chart:** Visualises time-based trends for `NetSales` and order volume. 📅
* **Clustered Column Chart:** Compares `DiscountAmount` and `ProfitAmount` across regions. 📍
* **Detailed Table:** Lists individual customers/dealers alongside exact figures for `NetSales`, `ProfitAmount`, and `Quantity`. 📋

## 📂 Project Files & Usage

* `*.pbix` — Main Power BI Desktop report file. 🖥️
* `README.md` — Project documentation and dashboard guide. 📝

### 🔍 How to Explore
1. Open the `.pbix` file in **Power BI Desktop**.
2. Use the page tabs at the bottom to switch between overview, trend, and detailed views.
3. Click any bar, segment, or table row to cross-filter the rest of the visuals on that page. ✨
4.
