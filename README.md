# 💊 Speedup Pharmaceuticals Sales Analytics (Power BI)

An end-to-end Power BI sales analytics project for **Speedup Pharmaceuticals**, focusing on distributor-shared retail sales data across the **German and Poland** markets[cite: 2]. The solution converts a flat CSV dataset into a **Star Schema** data model and delivers **3 interactive Power BI report pages** with year and month slicing[cite: 2, 4, 7].

---

## 📌 Project Overview

Speedup Pharmaceuticals sells indirectly through regional distributors and receives sales data in CSV format to gain visibility down to the retail level[cite: 2]. This dashboard addresses three core stakeholder requirements:

- **Executive Summary (`DM-DA01-REQ-1` / `SOL-1`):** High-level sales overview by year, month, customer, city, channel, and sub-channel—highlighting top drug classes, top drugs, and top customer cities, with year filtering[cite: 2, 3].
- **Distributor & Customer Analysis (`DM-DA01-REQ-2` / `SOL-2`):** Granular breakdown of sales by distributor and product, top 5 products/customers/cities, and channel/sub-channel splits[cite: 2, 3].
- **Sales Team Performance (`DM-DA01-REQ-3` / `SOL-3`):** Sales-team reporting split by product and product class, top sales managers, top sales reps, and top product contributions, with year and month slicers[cite: 2, 4, 7].

---

## 🖼️ Dashboard Screenshots

### 1. Data Model (Star Schema)
<img src="Screenshots/01_star_schema_model.png" alt="Power BI Star Schema Data Model" width="100%" />

### 2. Executive Summary — Overview
<img src="Screenshots/02_executive_summary.png" alt="Executive Summary Dashboard" width="100%" />

### 3. Distributor & Customer Analysis — Top Performers & Map
<img src="Screenshots/03_distributor_customer_top.png" alt="Top Distributors, Customers, and Cities Map" width="100%" />

### 4. Sales Team Performance — Top Performers from Managers and Representatives
<img src="Screenshots/04_sales_team_performance.png" alt="Top Distributors, Customers, and Cities Map" width="100%" />

---

## 🔄 End-to-End Architecture & Workflow

1. **Exploratory Data Analysis (EDA):** Checked missing values, outliers, negative/incorrect values in `Sales`, and column types/cardinalities (noting `pandas` alongside Excel/Power Query for large files)[cite: 4].
2. **Data Cleaning & Transformation (Power Query Editor):** Corrected column headings and assigned appropriate data types to the source dataset[cite: 4].
3. **Data Modelling (Star Schema in Power BI Desktop):** Split the single-table CSV into `FACT-sales` and dimension tables linked by relationships[cite: 4, 5].
4. **Report Creation (Power BI Desktop):** Built the three target report pages with KPIs, drill-downs, maps, matrices, and year/month slicers[cite: 3, 4, 7].

---

## 🗄️ Data Model (Star Schema)

| Table | Type | Key Fields |
| :--- | :--- | :--- |
| `FACT-sales` | Fact | `City_ID`, `Customer_ID`, `Distributor_ID`, `Month_ID`, `Product_ID`, `Sales_rep_ID`, `Subchannel_ID`, `Year`, `Price`, `Quantity`, `Sales` |
| `DIM-distributor` | Dimension | `Distributor_ID`, `Distributor` |
| `DIM-customer` | Dimension | `Customer_ID`, `Customer Name`, `City_ID` |
| `DIM-city` | Dimension | `City_ID`, `City`, `Country_ID`, `Latitude`, `Longitude` |
| `DIM-country` | Dimension | `Country_ID`, `Country` |
| `DIM-channel` | Dimension | `Channel_ID`, `Channel` |
| `DIM-subchannel` | Dimension | `Subchannel_ID`, `Sub-channel`, `Channel_ID` |
| `DIM-product` | Dimension | `Product_ID`, `Product Name`, `Product Class` |
| `DIM-month` | Dimension | `Month_ID`, `Month` |
| `DIM-sales-rep` | Dimension | `Sales_rep_ID`, `Sales Rep`, `Sales_team_ID` |
| `DIM-sales-team` | Dimension | `Sales_team_ID`, `Sales Team`, `Manager`[cite: 3, 5] |

---

## 📐 Key Metrics & Fields

- **Measures / Numeric Fields:** `Sales`, `Quantity`, `Price` (supports aggregations such as total sales, average price, total units, and top-N rankings by distributor, customer, city, drug class, manager, and rep)[cite: 2, 3, 5].
- **Interactive Slicers:** `Year` (e.g., 2017–2020) and `Month` (January–December) across report views[cite: 2, 4, 6].

---

## 💡 Sample Takeaways from the Reference Report

- **Market Concentration:** In the reference distributor matrix, Germany accounted for the majority of total sales compared to Poland[cite: 5, 6].
- **Channel & Sub-Channel Mix:** Buyers span `Pharmacy` and `Hospital` channels across `Retail`, `Government`, and `Institution` sub-channels[cite: 3, 5, 6].
- **Team & Product Focus:** Sales teams (`Alfa`, `Bravo`, `Charlie`, `Delta`) vary across classes such as `Analgesics`, `Antiseptics`, `Mood Stabilizers`, `Antipiretics`, `Antibiotics`, and `Antimalarial`[cite: 6].
