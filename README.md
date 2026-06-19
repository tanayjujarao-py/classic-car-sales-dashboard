# 🚗 Classic Model Cars — Power BI Sales Dashboard

An end-to-end Power BI project built on the Classic Models (scale model cars) relational dataset — covering data cleaning in Power Query, data modeling, DAX measures, and an interactive sales performance dashboard.

![Dashboard Screenshot](images/dashboard-screenshot.png)

## 📊 Dashboard Highlights

| Metric | Value |
|---|---|
| Total Sales | **$9.60M** |
| Profit Margin % | **39.8%** |
| Profit Margin ($) | **$3.83M** |
| Top Selling Product | 1992 Ferrari 360 Spider Red |
| 2004 Sales (vs Goal) | $0.43M ✅ (+54.97% vs goal) |

**Key visuals:**
- Sum of Sales by Product Name
- Percent of Sales by Product Line (pie chart)
- Sum of Quantity Ordered by Order Year
- Count of Customers by Country (map)
- Sum of Quantity Ordered by Product Line (treemap)
- Slicers: Order Year, City, Employee Name, Product Line

## 🗂️ Dataset

The data is the classic "Classic Models" sample relational database, split across 8 CSV files:

| File | Description |
|---|---|
| `customers.csv` | Customer details & assigned sales rep |
| `employees.csv` | Employee hierarchy & job titles |
| `offices.csv` | Company office locations |
| `orders.csv` | Order header info (dates, status) |
| `order_details.csv` | Line-item level order quantities & prices |
| `payments.csv` | Customer payment transactions |
| `products.csv` | Product catalog with cost (buyPrice) & MSRP |
| `productlines.csv` | Product category descriptions |

## 🛠️ Project Workflow

This project followed a full Power BI pipeline:

1. **Data Connection & Power Query Transformations**
   - Imported all 8 CSVs, cleaned unwanted columns and null values
   - Applied text, numerical, and date/time transformations
   - Added conditional columns and merged/appended queries
   - Fixed column data types

2. **Data Modeling**
   - Built relationships across all 8 tables (star-schema style around `orders` & `order_details`)
   - Configured cardinality and cross-filter direction

3. **DAX**
   - Created calculated columns and measures (Total Sales, Profit, Profit Margin %, YoY growth, etc.)
   - Used date/time, text, and logical DAX functions

4. **Visualization**
   - Built KPI cards, bar/pie/treemap charts, a map visual, and slicers
   - Customized colors, tooltips, and added bookmarks/buttons for interactivity
   - Designed with both desktop and phone report layouts in mind

## 📁 Repo Structure

```
classic-car-sales-dashboard/
├── data/                  # Source CSV files
├── images/                # Dashboard screenshots
├── ClassicCarSales.pbix   # Power BI report file (add your .pbix here)
└── README.md
```

## 🚀 How to Use

1. Clone this repo
2. Open `ClassicCarSales.pbix` in Power BI Desktop
3. Refresh data sources to point to the `data/` folder if needed

## 📚 Learning Source

Built while following a comprehensive Power BI course covering Power Query, data modeling, DAX, and visualization best practices.

---
⭐ If you found this useful, feel free to star the repo!
