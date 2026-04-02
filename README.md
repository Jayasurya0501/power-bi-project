# 📊 Power BI Sales Analytics Dashboard

> **An end-to-end Power BI analytics project** built on Indian electronics sales data — covering revenue, profit, regional performance, and customer segmentation.

---

## 📁 Project Structure

```
PowerBI_Analytics_Project/
│
├── PowerBI_Analytics_Dataset.xlsx   ← Source data (5 sheets)
├── DAX_Measures.txt                 ← All DAX formulas
├── PowerQuery_M_Scripts.txt         ← Data transformation scripts
├── Data_Model.md                    ← Relationship schema
└── README.md                        ← This file
```

---

## 📂 Dataset Overview

| Sheet | Type | Records | Description |
|-------|------|---------|-------------|
| `Sales_Data` | Fact Table | 200 rows | Orders with date, qty, price, discount |
| `Products` | Dimension | 10 rows | Product details, category, brand |
| `Customers` | Dimension | 30 rows | Demographics, city, segment |
| `Regions` | Dimension | 5 rows | Zone, state, targets |
| `KPI_Summary` | Reference | 10 KPIs | Pre-calculated summary metrics |

---

## 🔗 Data Model (Star Schema)

```
          Products (P)
              │
              │ Product_ID
              │
Customers ────┤              ┌── Regions
(C)    Customer_ID    Sales_Data    Region_ID
              │    (Fact Table)    │
              └────────────────────┘
```

**Relationships:**
- `Sales_Data[Customer_ID]` → `Customers[Customer_ID]` *(Many-to-One)*
- `Sales_Data[Product_ID]` → `Products[Product_ID]` *(Many-to-One)*
- `Sales_Data[Region_ID]` → `Regions[Region_ID]` *(Many-to-One)*

---

## 📐 DAX Measures Used

See `DAX_Measures.txt` for full formulas. Key measures:

| Measure | Description |
|---------|-------------|
| `Total Revenue` | Sum of all sales amounts |
| `Total Profit` | Sum of all profits |
| `Profit Margin %` | Profit ÷ Revenue × 100 |
| `Avg Order Value` | Average revenue per order |
| `YoY Growth %` | Year-over-year revenue change |
| `Top Product` | Highest revenue product |
| `Sales vs Target` | Actual vs regional target |

---

## 📊 Dashboard Pages

### Page 1 — Executive Summary
- KPI Cards: Total Revenue, Total Profit, Total Orders, Avg Order Value
- Line Chart: Monthly Revenue Trend (2023–2024)
- Donut Chart: Sales by Region
- Bar Chart: Top 5 Products by Revenue

### Page 2 — Sales Analysis
- Matrix: Product × Region Revenue
- Clustered Bar: Quantity Sold by Category
- Scatter Plot: Discount vs Profit Margin
- Slicer: Year, Region, Segment

### Page 3 — Customer Insights
- Map Visual: Sales by City (Tamil Nadu focus)
- Bar Chart: Revenue by Customer Segment
- Table: Top 10 Customers
- Pie Chart: Gender Distribution

### Page 4 — Regional Performance
- Bar Chart: Revenue vs Target by Region
- Gauge: Overall Target Achievement %
- Treemap: Sales by Zone
- Table: Region Manager Performance

---

## 🛠️ How to Build in Power BI Desktop

### Step 1 — Import Data
1. Open **Power BI Desktop**
2. Home → **Get Data** → Excel Workbook
3. Select `PowerBI_Analytics_Dataset.xlsx`
4. Load all 5 sheets: `Sales_Data`, `Products`, `Customers`, `Regions`, `KPI_Summary`

### Step 2 — Set Up Relationships
1. Go to **Model View** (diagram icon on left)
2. Create relationships:
   - `Sales_Data[Customer_ID]` → `Customers[Customer_ID]`
   - `Sales_Data[Product_ID]` → `Products[Product_ID]`
   - `Sales_Data[Region_ID]` → `Regions[Region_ID]`
3. Set all as **Many-to-One**, **Single** cross-filter direction

### Step 3 — Create Date Table
Paste this DAX in **Modeling → New Table**:
```dax
Date_Table = CALENDAR(DATE(2023,1,1), DATE(2024,12,31))
```
Then add columns:
```dax
Year = YEAR(Date_Table[Date])
Month = FORMAT(Date_Table[Date], "MMM")
Month_Number = MONTH(Date_Table[Date])
Quarter = "Q" & QUARTER(Date_Table[Date])
```
Link: `Sales_Data[Order_Date]` → `Date_Table[Date]`

### Step 4 — Add DAX Measures
Copy measures from `DAX_Measures.txt` into Power BI via **Modeling → New Measure**

### Step 5 — Build Visuals
Follow the Dashboard Pages section above to build each page.

---

## 🎨 Recommended Theme Colors

| Element | Color |
|---------|-------|
| Primary | `#1F3864` (Dark Navy) |
| Accent | `#F4B942` (Gold) |
| Positive | `#1E5631` (Dark Green) |
| Negative | `#C00000` (Red) |
| Background | `#F5F5F5` (Light Gray) |

---

## 👤 Author

**Gobinath** | MCA Student, Kongu Engineering College  
Reg. No: 24MCR026 | Erode, Tamil Nadu

---

## 🏷️ Tags

`PowerBI` `DataAnalytics` `SalesAnalysis` `DAX` `Excel` `StarSchema` `MCA Project`
