# 📊 Super Store Sales Dashboard & Forecasting
### Power BI | Business Intelligence | Sales Analytics | YOY Analysis | Forecasting
 
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Data Analytics](https://img.shields.io/badge/Data%20Analytics-FF6B6B?style=for-the-badge)
![Business Intelligence](https://img.shields.io/badge/Business%20Intelligence-4CAF50?style=for-the-badge)
 
---
 
## 🔍 Project Overview
 
A **production-ready Power BI dashboard** built on the Super Store Sales dataset, delivering executive-level visibility into $1.57M in total sales across categories, regions, shipping modes, and payment methods — with a **built-in 15-day sales forecast** powered by Power BI's time-series analytics.
 
This project demonstrates end-to-end BI workflow: data ingestion → transformation → DAX measures → interactive visualization → predictive forecasting.
 
---
 
## 🖥️ Dashboard Preview
 
![Super Store Sales Dashboard](./dashboard_preview.png)
 
> *Interactive filters by Region (Central | East | South | West) with dynamic KPI refresh.*
 
---
 
## 📌 Key Business Insights
 
| Metric | Value |
|---|---|
| 💰 Total Sales | **$1.57M** |
| 📦 Total Quantity Sold | **22,000 units** |
| 📈 Total Profit | **$175.26K** |
| 🚚 Average Delivery Days | **10 days** |
 
### 🏆 Top Findings
 
- **Office Supplies** leads revenue at **$0.64M (41%)**, followed by Technology ($0.47M) and Furniture ($0.45M)
- **Standard Class** shipping dominates at **$0.91M**, indicating customer preference for cost-effective delivery
- **COD (Cash on Delivery)** is the most used payment method at **43%**, followed by Online (35%) and Cards (22%)
- **2020 outperformed 2019** in Q4, with December 2020 peaking at **$0.13M** — a strong YOY growth signal
- **April 2020** showed a profit dip to **-$6K**, likely COVID-19 supply chain impact — flagged for strategic review
- Sales forecast projects **continued growth into January 2021** based on last 2 years of trend data
 
---
 
## 📉 Sales Forecast — 15 Day Projection
 
Built using Power BI's native **forecasting feature** on the Order Date time axis:
 
- Forecast model trained on **2019–2020** historical data
- Projects sales trajectory into **January 2021**
- Confidence intervals visualized for data-driven planning
- Useful for **inventory planning, staffing decisions, and revenue projections**
 
---
 
## 🗂️ Dashboard Pages
 
### Page 1 — Sales Overview Dashboard
- **KPI Cards**: Profit, Quantity, Sales, Avg Delivery Days
- **Sum of Sales by Category**: Bar chart (Office Supplies, Technology, Furniture)
- **Sales by Sub-Category**: Phones, Chairs, Binders
- **Sales by Ship Mode**: Standard, Second, First Class, Same Day
- **Sales by Month & Year (YOY)**: 2019 vs 2020 trend line comparison
- **Profit Month & YOY**: Monthly profit with year-over-year overlay
- **Sales by Segment**: Donut chart by customer segment
- **Sales by Payment Mode**: Donut chart (COD, Online, Cards)
- **Region Filter**: Slicer for Central / East / South / West
 
### Page 2 — Sales Forecast
- Time-series line chart across Jan 2019 – Jan 2021
- Power BI forecast extension with shaded confidence bands
- Drill-down by month and year
 
---
 
## 🛠️ Technical Stack
 
| Tool | Usage |
|---|---|
| **Power BI Desktop** | Dashboard design, data modeling, publishing |
| **DAX (Data Analysis Expressions)** | KPI measures, YOY calculations, profit margins |
| **Power Query (M Language)** | Data cleaning, transformations, date table |
| **Power BI Forecasting** | Built-in time-series forecasting model |
 
---
 
## 📐 DAX Measures Used
 
```dax
-- Year-over-Year Sales Growth
YOY Sales Growth % = 
DIVIDE(
    [Total Sales] - CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date])),
    CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date]))
)
 
-- Average Delivery Days
Avg Delivery Days = 
AVERAGEX(Orders, DATEDIFF(Orders[Order Date], Orders[Ship Date], DAY))
 
-- Profit Margin %
Profit Margin % = DIVIDE([Total Profit], [Total Sales])
```
 
---
 
## 📂 Repository Structure
 
```
📁 superstore-sales-powerbi/
├── 📄 README.md
├── 📊 sales_prediction.pbix        # Power BI source file
├── 📄 sales_prediction.pdf         # Dashboard export (PDF)
├── 📁 dataset/
│   └── superstore_sales.csv        # Source dataset
└── 📁 screenshots/
    ├── dashboard_overview.png
    └── forecast_page.png
```
 
---
 
## 💡 Business Value Delivered
 
This dashboard enables stakeholders to:
 
1. **Monitor real-time KPIs** — Sales, Profit, Quantity at a glance
2. **Identify top-performing categories and regions** for resource allocation
3. **Detect seasonal trends** (Q4 spike, April dip) for proactive planning
4. **Compare YOY performance** to benchmark growth targets
5. **Forecast future sales** for inventory and budget planning
6. **Analyze payment behavior** to optimize checkout and finance strategy
 
---
 
## 🎯 Skills Demonstrated
 
`Power BI` · `DAX` · `Power Query` · `Data Visualization` · `KPI Design` · `Time-Series Forecasting` · `YOY Analysis` · `Business Intelligence` · `Dashboard Storytelling` · `Retail Analytics`
 
---
 
## 🚀 How to Use
 
1. Clone or download this repository
2. Open `sales_prediction.pbix` in **Power BI Desktop** (free download from Microsoft)
3. If prompted, refresh the data source pointing to `dataset/superstore_sales.csv`
4. Use the **Region slicer** at the top to filter by Central / East / South / West
5. Navigate to **Page 2** for the sales forecast view
 
---
 
## 👤 Author
 
**Sanjeeb Sapkota**  
Data Analyst | Business Intelligence | Python · Power BI · Tableau  
🔗 [github.com/sanjeebsapkota](https://github.com/sanjeebsapkota)
 
---
 
> *"Without data, you're just another person with an opinion." — W. Edwards Deming*
 
