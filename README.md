<img src="...">
.png
<p align="center">
  <b>Page 1: Executive Summary Dashboard</b><br><br>
  <img src="./dashboard_page1.png" width="85%" alt="Dashboard Page 1">
</p>

<br>

<p align="center">
  <b>Page 2: Detailed Order-Level Table</b><br><br>
  <img src="./dashboard_page2.png" width="85%" alt="Dashboard Page 2">
</p>
<p align="center">

</p>



# 📊 Superstore Sales & Profitability Analysis — Power BI Dashboard (PR-1)

![Power BI](https://shields.io)
![Data Cleaning](https://shields.io)
![Status](https://shields.io)

**Red & White Skill Education — Power BI Practical Report 1**

</div>

---

## 📌 Project Overview
This interactive Power BI dashboard analyzes retail sales, profit margins, quantity sold, and discount trends across different regions and product categories using the **Sample Superstore Dataset**. The goal is to transform raw transactional data into actionable business insights.

---

## 🎯 Business Objectives
- Monitor key financial KPIs (**Total Sales, Total Profit, Total Quantity, Average Discount**) in real time.
- Identify top-performing and underperforming **Regions** to optimize profitability.
- Compare revenue generation across **Product Categories** (*Technology, Furniture, Office Supplies*).
- Enable dynamic filtering by **Region**, **Category**, and **Ship Mode** for deeper drill-down analysis.

---

## 🛠️ Data Cleaning & ETL Process (Power Query)
Before creating visuals, raw data was cleaned and transformed in **Power Query Editor** through 10+ structured steps:
1. **Column Renaming:** Standardized column names (`Sub-Category` ➔ `Sub Category`, `Product Name` ➔ `Product_Name`).
2. **Data Type Formatting:** Converted `Order Date` and `Ship Date` to valid `Date` format using US Locale (`0% Error`); formatted `Sales`, `Profit`, and `Discount` as `Decimal Number` and `Quantity` as `Whole Number`.
3. **Handling Null Values:** Removed empty/null rows from `Sales` and `Profit` columns.
4. **Row Filtering:** Excluded the `Home Office` segment to focus on `Consumer` and `Corporate` segments.
5. **Column Splitting:** Split `Order ID` by delimiter (`-`) to extract region and year codes.
6. **Column Removal:** Dropped unnecessary columns (`Row ID`, `Country`, `Postal Code`) for a cleaner data model.

---

## 📈 Key Performance Indicators (KPIs)

| Metric | Value | Business Meaning |
| :--- | :---: | :--- |
| **Total Sales** | **\$2.30M** | Gross revenue generated across selected segments |
| **Total Profit** | **\$286.40K** | Net profit earned after discounts |
| **Total Quantity** | **38K** | Total units sold |
| **Average Discount** | **0.16 (16%)** | Mean discount offered per order |

---

## 💡 Key Business Insights
- **Regional Profitability:** The **West** region leads in overall profit, followed by **East**, while **Central** lags due to higher discounting.
- **Category Revenue Leader:** **Technology** contributes the highest share of total revenue compared to **Furniture** and **Office Supplies**.
- **Shipping Mode Focus:** Filtering by **Standard Class** and **Second Class** maintains steady order volume with controlled logistics costs.

---

## 🖼️ Dashboard Preview

<div align="center">

### Page 1: Executive Summary & KPI Dashboard
<img src="dashboard_page1.png" alt="Dashboard Page 1" width="85%" style="border-radius: 8px; border: 1px solid #ddd;"/>

<br><br>

### Page 2: Detailed Order-Level Data View
<img src="dashboard_page2.png" alt="Dashboard Page 2" width="85%" style="border-radius: 8px; border: 1px solid #ddd;"/>

</div>

---

## 🎥 Video Walkthrough
- **Project Explanation Video:** [Click Here to Watch Video](Tamaru-Google-Drive-Ke-YouTube-Link-Ahi-Mukvo)

---

## 📂 Repository Structure
```text
├── Superstore_Project.pbix    # Main Power BI Desktop file
├── superstore.csv             # Dataset file
├── dashboard_page1.png        # Page 1 Dashboard screenshot
├── dashboard_page2.png        # Page 2 Table screenshot
└── README.md                  # Project documentation
```

---

<div align="center">

### 👤 Author
**[Tamaru Naam]** | **GRID:** [Tamaro GRID]  
*Red & White Skill Education*

</div>
