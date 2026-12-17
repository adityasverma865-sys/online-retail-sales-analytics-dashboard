# 🛒 Online Retail Sales & Customer Analytics Dashboard

**An end-to-end Business Intelligence project** — from a raw transactional dataset to a fully interactive, multi-page Power BI dashboard.

![Power BI](https://img.shields.io/badge/Tool-Power%20BI-F2C811?logo=powerbi&logoColor=black)
![R](https://img.shields.io/badge/Language-R-276DC3?logo=r&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 📌 Project Overview

This project analyzes transactional data from a UK-based, non-store online retailer that sells all-occasion gift-ware, with most customers being wholesalers. The data covers invoices between **December 2010 and December 2011** and includes product, quantity, price, customer, and country details for every transaction.

The project follows a complete analytics pipeline, built independently end-to-end:

> **Raw Data (Kaggle) → Data Cleaning (R) → Data Modeling (Power BI) → Interactive Dashboard (Power BI)**

The final deliverable is a **10-page Power BI dashboard** covering sales performance, growth drivers, product and customer analysis, country/returns analysis, automated alerts, and a what-if revenue simulator.

## 🎯 Objectives

The dashboard was built to answer the following business questions:

- What is the overall sales, returns, and order performance?
- How is revenue trending over time (YTD / QTD / MTD), and against prior periods?
- What's driving sales growth or decline — volume, price, or product mix?
- Which products generate most of the revenue (ABC / Pareto analysis), and which underperform?
- How concentrated is revenue risk, and how much comes from new vs. existing customers?
- Who are the most valuable customers, and how do they segment by spend and frequency?
- Which countries perform best, and where are returns/cancellations highest?
- Are there any anomalies that need immediate attention?
- What would happen to revenue under different price or volume change scenarios?

## 🗂️ Workflow

| Step | Description |
|---|---|
| 1️⃣ Data Collection | Raw dataset downloaded from **Kaggle** |
| 2️⃣ Data Cleaning | Cleaned and transformed using **R** |
| 3️⃣ Data Modeling | Cleaned data loaded into **Power BI** and modeled with DAX measures |
| 4️⃣ Dashboard Design | Multi-page interactive dashboard built in **Power BI** |

## 📊 Dataset

**Source:** Kaggle — "Online Retail Dataset" / "E-Commerce Data" (both are mirrors of the original dataset donated to the UCI Machine Learning Repository by Dr. Daqing Chen, London South Bank University).

> Chen, D. (2015). *Online Retail* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33

**Description:** Transactional data for a UK-based, non-store online retailer selling all-occasion gifts; many customers are wholesalers. Covers invoices between 01-12-2010 and 09-12-2011.

| | Raw Dataset | Cleaned Dataset |
|---|---|---|
| File | `OnlineRetail.csv` | `Online_Retail_Clean.csv` |
| Rows | 541,909 | 536,641 |
| Columns | 8 | 14 |
| Duplicate rows | 5,268 | 0 |
| Missing `CustomerID` | 135,080 | Handled |
| Missing `Description` | 1,454 | Flagged (`Is_Desc_Missing`), not deleted |
| Negative/zero `Quantity` or `Price` | Not flagged | Flagged (`IsOutlier_Quantity`, `IsOutlier_Price`) |
| Countries | 38 | 38 |

**Original columns:** `InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, `Country`

**Columns added during cleaning:** `IS_Not_Flag_Description`, `Invoice_Type`, `IS_Product`, `Is_Desc_Missing`, `IsOutlier_Quantity`, `IsOutlier_Price`

## 🧹 Data Cleaning (R)

The raw dataset was cleaned in R using a **non-destructive, flag-based approach** — ambiguous or incomplete records were tagged rather than deleted outright, so they can still be included or excluded during analysis. Key steps:

1. **Removed exact duplicate rows** (5,268 rows)
2. **Fixed data types** — converted `CustomerID` from decimal to integer, standardized the invoice date/time format
3. **Handled missing descriptions** — flagged missing `Description` values (`Is_Desc_Missing`) instead of dropping those rows
4. **Flagged outliers instead of removing them** — negative/zero quantities and prices marked via `IsOutlier_Quantity` and `IsOutlier_Price`, so returns and data-entry anomalies can be analyzed separately
5. **Classified invoice types** — derived `Invoice_Type` (Normal / Cancelled / Adjustment) from the invoice number prefix
6. **Separated products from non-product line items** — `IS_Product` flag distinguishes real SKUs from charges like postage, bank fees, and manual adjustments
7. **Flagged low-quality descriptions** — `IS_Not_Flag_Description` marks placeholder or junk description text

## 🧮 Data Modeling (Power BI)

The cleaned dataset was loaded into Power BI and prepared for analysis:

- A dedicated **Date table**, marked as the official date table, enabling native time-intelligence functions (YTD, QTD, MTD, prior year/month/quarter comparisons, rolling averages, running totals)
- **DAX measures** built across sales, growth, product, customer, and geography dimensions (see below)
- Cleaning flags (`Invoice_Type`, `IS_Product`, `IsOutlier_Quantity`, `IsOutlier_Price`, `Is_Desc_Missing`) used directly as report-level slicers and filters

### Key DAX Measure Categories

| Category | Example Measures |
|---|---|
| Core Sales | Total Sales, Net Sales, Return Value, Return Rate %, Average Selling Price, Average Order Value |
| Time Intelligence | YTD / QTD / MTD Sales, PY / PM / PQ Sales, 3-Month & 6-Month Rolling Averages, Running Total Sales |
| Growth & Drivers | YoY / MoM / QoQ Sales %, Volume Effect, Price Effect, Mix Effect, Trend Momentum Score |
| Product | ABC Classification, Pareto Cumulative %, Product Sales Rank, Top 10 Revenue Share |
| Customer | Customer Value Tier, Customer Segmentation (order size), New vs. Existing Customer Revenue |
| Country & Returns | Returns Rate % by Country, Cancellation-to-Sales Ratio |
| Alerts | Consecutive Decline Months, MoM Threshold Breach, Alert Severity |
| What-If Simulation | Best / Expected / Worst Case Sales, Simulated Sales (Price & Volume Change) |

## 📈 Dashboard

The dashboard has **10 report pages**, each focused on a different angle of the business:

| Page | Focus |
|---|---|
| Executive Summary | High-level KPIs — total sales, returns, orders, customers, net sales |
| Sales Trend & Time Intelligence | YTD/QTD/MTD, rolling averages, MoM change, day-of-week patterns |
| Growth, Benchmark & Drivers (1 & 2) | YoY/MoM growth, volume/price/mix decomposition, trend momentum |
| Product Analysis (ABC / Pareto) | Product classification, Pareto cumulative %, top/bottom products |
| Product Drill-Down & Variance | Revenue concentration risk, new vs. existing customers, drill-down tree |
| Customer Analysis | Customer segmentation, value tiers, frequency vs. spend |
| Country & Returns Analysis | Geographic sales map, returns rate and cancellations by country |
| Alerts & Monitoring | Automated anomaly alerts and decline tracking |
| What-If Simulator | Scenario modeling for price and volume changes |

### Screenshots

**Executive Summary**
![Executive Summary](images/01-executive-summary.png)

**Sales Trend & Time Intelligence**
![Sales Trend and Time Intelligence](images/02-sales-trend-time-intelligence.png)

**Growth, Benchmark & Drivers**
![Growth Benchmark and Drivers 1](images/03-growth-benchmark-drivers-1.png)
![Growth Benchmark and Drivers 2](images/04-growth-benchmark-drivers-2.png)

**Product Analysis (ABC / Pareto)**
![Product Analysis Table View](images/05-product-analysis-pareto-table.png)
![Product Analysis Chart View](images/06-product-analysis-pareto-chart.png)

**Product Drill-Down & Variance**
![Product Drill-Down and Variance 1](images/07-product-drilldown-variance-1.png)
![Product Drill-Down and Variance 2](images/08-product-drilldown-variance-2.png)

**Customer Analysis**
![Customer Analysis 1](images/09-customer-analysis-1.png)
![Customer Analysis 2](images/10-customer-analysis-2.png)

**Country & Returns Analysis**
![Country and Returns Analysis 1](images/11-country-returns-analysis-1.png)
![Country and Returns Analysis 2](images/12-country-returns-analysis-2.png)

**Alerts & Monitoring**
![Alerts and Monitoring](images/13-alerts-monitoring.png)

**What-If Simulator**
![What-If Simulator 1](images/14-whatif-simulator-1.png)
![What-If Simulator 2](images/15-whatif-simulator-2.png)

## 🔑 Key Insights

- Total sales of **£9.73M** across **~26,000 orders** from **~4,000 customers** (Dec 2010 – Dec 2011)
- Net sales (excluding cancellations): **£10.63M**; returns/cancellations: **-£893.98K** (~8% return rate)
- **United Kingdom** dominates revenue (~£8.2M of £9.73M); all other countries contribute marginally by comparison
- **"DOTCOM POSTAGE"** is the top revenue-generating line item; a long tail of SKUs fall into the bottom Pareto ("C-class") tier
- Average order value: **£375.52**; cancellation-to-sales ratio: **~9%**
- The customer base skews toward a high-value ("Platinum") tier overall, with further segmentation by order size (Micro/Small/Medium/Large)

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Kaggle | Dataset source |
| R | Data cleaning & transformation |
| Power BI Desktop | Data modeling, DAX measures, dashboard design |
| DAX / Power Query | Calculations and data shaping |
| Git & GitHub | Version control & project hosting |

## 📂 Repository Structure

```
online-retail-analytics-dashboard/
│
├── data/
│   ├── raw/
│   │   └── OnlineRetail.csv
│   └── cleaned/
│       └── Online_Retail_Clean.csv
│
├── scripts/
│   └── data_cleaning.R
│
├── dashboard/
│   └── Online_Retail_Dashboard.pbix
│
├── images/
│   └── (dashboard screenshots — see dashboard-screenshots.zip)
│
└── README.md
```

*(Rename the R script and `.pbix` file above to match your actual file names before uploading.)*

## 🚧 Known Limitations / Future Improvements

- A few DAX measures return unrounded floating-point noise (e.g., Mix Effect shows `-6.98E-10` instead of `0`) — wrap with `ROUND()`
- Minor label typos on a couple of cards ("Wrost" → "Worst", "Concerntration" → "Concentration", "Narative" → "Narrative")
- The "Is Product" slicer on the Alerts page appears bound to a numeric field rather than the boolean flag — worth re-checking the field mapping
- A couple of KPI cards (e.g., "Consecutive Decline Months") appear to display a sales value instead of a count — worth re-checking the underlying measure
- Some screenshots were captured with specific slicers pre-selected (e.g., Country, Is Weekend) — resetting all filters to "All" before final screenshots keeps numbers consistent across pages
- "Top 10 Revenue Share" (11%) and the "Concentration Risk" card ("1 item = 100% of revenue") appear inconsistent — worth reviewing that measure's logic

## 👤 Author

**Aditya S Verma**
Built independently — data cleaning, data modeling, and dashboard design all done end-to-end.

- GitHub: [www.linkedin.com/in/aditya-s-verma-748645241]
- LinkedIn: [(https://github.com/adityasverma865-sys)]

## 📜 License / Attribution

Dataset sourced from Kaggle, originally published on the UCI Machine Learning Repository (Chen, 2015), used here for educational and portfolio purposes.
