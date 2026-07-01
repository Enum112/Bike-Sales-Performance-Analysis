# 🚴 Bike Sales Performance Dashboard (Power BI Capstone Project)

## 📌 Project Overview
This is a capstone project built to demonstrate end-to-end data analytics skills using **Power BI**, covering data modeling, DAX measures, and executive-level dashboard storytelling. The report, **"Bike Sales Performance Dashboard,"** analyzes bike sales performance across five countries and five product models, tracking revenue, profit, and customer demographics over a 13-month period.

The goal of the project was to turn raw transactional sales data into a single-page interactive dashboard that a business stakeholder could use to answer questions like:
- Which products and markets are driving the most revenue and profit?
- Who are our customers (age, gender, size preference)?
- How has performance trended over time?

**Tool used:** Microsoft Power BI Desktop (`bikesales.pbix`)

---

## 🗂️ Dataset Summary
The dataset (`Table2`) contains **13 monthly sales records** spanning **January 2021 – January 2022**, with 23 fields covering order, product, customer, and financial details.

| Category | Fields |
|---|---|
| Date/Time | Date, Day, Month, Year |
| Customer | Customer_Age, Age_Group, Customer_Gender |
| Location | Country, State |
| Product | Product_Category, Sub_Category, Model, color, size, Size status |
| Order & Financials | Order_Quantity, Unit_Cost, Unit_Price, Profit, Cost, Revenue, average |

**Coverage:**
- **Countries (5):** United States, Australia, United Kingdom, France, Canada
- **Product models (5):** Road-150, Road-250, Road-550-W, Road-750, Mountain-200
- **Product category:** Bikes (Road Bikes, Mountain Bikes sub-categories)
- **Size tiers:** Small, Medium, Large (derived from frame size)

> ⚠️ **Note:** The dataset is a compact, monthly-aggregated sample (13 rows) rather than full row-level transaction data — well suited for practicing DAX, visualization, and storytelling techniques, but not for statistically robust trend forecasting.

---

## 📊 Key Metrics (from dashboard cards)

| Metric | Value |
|---|---|
| Total Revenue | **$568,936** |
| Total Profit | **$224,705** |
| Overall Profit Margin | **~39.5%** |
| Total Unit Price (sum) | **$22,732** |
| Total Order Quantity | **298 units** |
| Model Count | **5** |
| Countries Covered | **5** |

**Dashboard visuals include:**
- Profit by Model (bar chart)
- Revenue by Country (line & stacked column combo chart)
- Revenue trend over time (line chart)
- Unit Price by Age Group & Gender (100% stacked column chart)
- Revenue by Model (clustered bar chart)
- Size distribution by Gender (line & clustered column combo chart)
- KPI cards: Model Count, Total Unit Price, Total Profit, Total Revenue, Total Countries
- Slicers: Country, Model, Size status

---

## Dashboard
<img width="509" height="269" alt="bikesales dashboard" src="https://github.com/user-attachments/assets/4bba10ea-4829-4722-a0a9-9c66cf17e601" />

---

## 💡 Key Insights

1. **Road-150 is the star performer.** It leads all models in both revenue ($239,726, ~42% of total) and profit ($94,269), roughly 2x its nearest competitor (Mountain-200).
2. **The US is the primary market**, generating $221,146 in revenue (~39% of total), followed by Australia ($127,040) and the UK ($107,480). Canada is the smallest market at $41,710.
3. **November 2021 was a standout month**, with revenue spiking to $168,166 (over 2x any other month) — driven largely by a single large-volume Road-150 order in the "Large" size tier. This suggests bulk or seasonal orders can heavily swing monthly performance.
4. **"Large" size-tier orders punch above their weight**, contributing $341,576 in revenue — 60% of total revenue — despite Small and Medium tiers existing too. Larger-frame bikes appear to be tied to higher-value orders.
5. **Adults (35–64) are the core customer base**, driving $342,516 in revenue (60% of the total), while the Youth (<25) segment contributes the least ($47,380).
6. **Female customers slightly out-revenue male customers** ($341,576 vs $227,360) despite similar average unit prices, pointing to differences in order volume or size preference rather than pricing.

---

## ✅ Recommendations

1. **Double down on Road-150.** Given its outsized contribution to revenue and profit, prioritize inventory, marketing spend, and cross-sell bundles around this model.
2. **Investigate the November 2021 spike** to understand what drove it (bulk order, promotion, seasonality) and test whether it can be replicated through targeted campaigns or wholesale deals.
3. **Grow underperforming markets** (Canada, France) with localized promotions, since they trail the US, Australia, and UK by a wide margin.
4. **Target the Adults (35–64) and "Large" size-tier segments** in marketing, as they are consistently the highest-value customer profile.
5. **Explore the Youth (<25) segment's underperformance** — consider whether pricing, model selection, or marketing channels need adjustment to grow this group.
6. **Expand the dataset to full transaction-level granularity.** Moving from 13 monthly aggregates to individual order records would enable more reliable trend analysis, seasonality detection, and forecasting.

---

## 🛠️ Tools & Skills Demonstrated
- Power BI Desktop (data modeling, visualization, report layout)
- DAX for KPI cards and aggregated measures
- Data storytelling and executive dashboard design
- Descriptive statistics and segmentation analysis
