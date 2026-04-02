# Data Model Schema — Power BI Analytics Project

## Star Schema Design

```
┌─────────────────────────────────────────────────────────────────┐
│                        DIMENSION TABLES                         │
└─────────────────────────────────────────────────────────────────┘

┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│   CUSTOMERS      │     │    PRODUCTS       │     │    REGIONS       │
├──────────────────┤     ├──────────────────┤     ├──────────────────┤
│ 🔑 Customer_ID   │     │ 🔑 Product_ID    │     │ 🔑 Region_ID     │
│    Customer_Name │     │    Product_Name   │     │    Region_Name   │
│    Gender        │     │    Category       │     │    Zone          │
│    Age           │     │    Sub_Category   │     │    State         │
│    City          │     │    Unit_Price     │     │    Manager       │
│    State         │     │    Cost_Price     │     │    Target_Sales  │
│    Segment       │     │    Brand          │     └────────┬─────────┘
│    Age_Group*    │     │    Price_Tier*    │              │
└────────┬─────────┘     └────────┬──────────┘              │
         │                        │                          │
         │ Many-to-One            │ Many-to-One              │ Many-to-One
         │                        │                          │
         ▼                        ▼                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                         FACT TABLE                              │
├─────────────────────────────────────────────────────────────────┤
│                         SALES_DATA                              │
├─────────────────────────────────────────────────────────────────┤
│ 🔑 Order_ID                                                     │
│    Order_Date  ──────────────────────────────► DATE_TABLE       │
│ 🔗 Customer_ID                                                   │
│ 🔗 Product_ID                                                    │
│ 🔗 Region_ID                                                     │
│    Quantity                                                      │
│    Unit_Price                                                    │
│    Discount                                                      │
│    Sales_Amount  (= Quantity × Unit_Price × (1 - Discount))     │
│    Profit        (= Sales_Amount × 0.25)                        │
│    Year*                                                         │
│    Month_Name*                                                   │
│    Quarter*                                                      │
│    Discount_Band*                                                │
└─────────────────────────────────────────────────────────────────┘
         │
         │ Many-to-One
         ▼
┌──────────────────┐
│   DATE_TABLE     │
├──────────────────┤
│ 🔑 Date          │
│    Year          │
│    Month_Number  │
│    Month_Name    │
│    Quarter       │
│    Week_Number   │
│    Day_Name      │
│    Is_Weekend    │
└──────────────────┘

* = Calculated columns added via Power Query or DAX
🔑 = Primary Key    🔗 = Foreign Key
```

---

## Relationship Summary

| From Table | From Column | To Table | To Column | Cardinality | Direction |
|-----------|------------|---------|----------|-------------|-----------|
| Sales_Data | Customer_ID | Customers | Customer_ID | Many-to-One | Single |
| Sales_Data | Product_ID | Products | Product_ID | Many-to-One | Single |
| Sales_Data | Region_ID | Regions | Region_ID | Many-to-One | Single |
| Sales_Data | Order_Date | Date_Table | Date | Many-to-One | Single |

---

## Calculated Columns (Power Query)

| Table | Column | Logic |
|-------|--------|-------|
| Sales_Data | Year | Date.Year([Order_Date]) |
| Sales_Data | Month_Name | Date.ToText([Order_Date], "MMM") |
| Sales_Data | Quarter | "Q" & QuarterOfYear |
| Sales_Data | Discount_Band | 0% / 5% / 10% / 15-20% bands |
| Products | Product_Margin % | (Price - Cost) / Price × 100 |
| Products | Price_Tier | Budget / Mid-Range / Premium / Enterprise |
| Customers | Age_Group | 18-29 / 30-39 / 40-49 / 50+ |

---

## Visual-to-Measure Mapping

| Visual | Axis / Legend | Value | Filter |
|--------|--------------|-------|--------|
| Line Chart (Trend) | Month_Name | Total Revenue | Year slicer |
| Bar Chart (Products) | Product_Name | Total Revenue | Top N = 5 |
| Donut (Region) | Region_Name | Total Revenue | — |
| Matrix | Product vs Region | Total Revenue | — |
| KPI Card | — | Total Revenue, YoY Growth % | — |
| Gauge | — | Target Achievement % | Region slicer |
| Map | City | Total Revenue | State slicer |
| Scatter | Discount (X) | Profit Margin % (Y) | Segment legend |
