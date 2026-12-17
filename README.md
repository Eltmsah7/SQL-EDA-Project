# 📊 SQL Sales & Profitability Analytics — Data Warehouse Project

![SQL Server](https://img.shields.io/badge/SQL%20Server-T--SQL-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Data Modeling](https://img.shields.io/badge/Architecture-Star%20Schema-1F4E79?style=for-the-badge)
![Analysis](https://img.shields.io/badge/Focus-Sales%20%26%20Profitability-2E7D32?style=for-the-badge)
![Status](https://img.shields.io/badge/Deliverable-SQL%20Scripts%20%2B%20BI%20Report-0A66C2?style=for-the-badge)

> **End-to-end Exploratory Data Analysis (EDA), Advanced SQL Analytics, Profitability Auditing, and Executive BI Reporting built on a Gold-layer Star Schema in SQL Server.**

---

## 📌 Project Overview

This project transforms raw transactional sales data inside the **`DataWarehouseAnalytics`** database into actionable business intelligence using **T-SQL**. Moving beyond basic aggregation, the analysis uncovers revenue concentration risks, subcategory profit margins, high-value customer behavior, geographic performance disparities, and underlying ETL data quality gaps.

📄 **Want the visual executive breakdown?** Check out the full report in [`sql_sales_analytics_report.pdf`](./sql_sales_analytics_report.pdf) containing formatted queries, output tables, business insights, and strategic recommendations.

---

## ⚡ Executive KPI Snapshot

| Metric | Value |
| :--- | :--- |
| **Total Sales Revenue** | **$29,356,250** |
| **Total Quantity Sold** | **60,423 units** |
| **Total Orders** | **27,659** |
| **Average Selling Price** | **$486.04** |
| **Total Products** | **295 SKUs** |
| **Total / Active Customers** | **18,484** |
| **Data Coverage** | **2010-12-29 to 2014-01-28** |

---

## 🏗️ Data Architecture (Gold Layer Star Schema)

The analysis queries a clean **Star Schema** in SQL Server (`gold` schema) and extends it with two reusable analytical reporting views:

```text
                      ┌─────────────────────────┐
                      │   gold.dim_customers    │
                      │  (Demographics, Geo)    │
                      └────────────┬────────────┘
                                   │ customer_key
                                   ▼
┌─────────────────────────┐   ┌─────────────────────────┐
│    gold.dim_products    │◄──┤     gold.fact_sales     │
│ (Category, Subcat, Cost)│   │ (Orders, Qty, Revenue)  │
└─────────────────────────┘   └─────────────────────────┘
        product_key

        ──► Analytical Views Created:
            • gold.report_customers (RFM-style KPIs, Age Groups, VIP/Regular/New)
            • gold.products_report  (Product Segments, Recency, AOR, Monthly Revenue)
```

---

## 🔍 Analytical Scope & SQL Techniques Used

* **Database & Dimension Exploration:** `INFORMATION_SCHEMA` auditing, date span calculation, demographic profiling.
* **Time-Series & Cumulative Analysis:** Year-over-Year (YoY) growth tracking with `LAG()`, running totals, and moving averages using Window Functions (`SUM() OVER`, `AVG() OVER`, `DATETRUNC`).
* **Part-to-Whole & Ranking Analysis:** Revenue share percentages, top/bottom product rankings (`TOP`, `ROW_NUMBER()`).
* **Profitability & Margin Analysis:** Net profit (`sales_amount - cost * quantity`), profit margin percentages across categories, subcategories, and SKUs, plus negative-margin / below-cost anomaly detection.
* **Customer & Product Segmentation:** Multi-CTE pipelines classifying customers into `VIP`, `Regular`, and `New` segments and products into cost/revenue tiers.
* **Reusable BI Views:** Production-ready SQL views (`gold.report_customers` and `gold.products_report`) for seamless Power BI / Tableau integration.

---

## 💡 Key Business Insights

### 1. Year-over-Year Growth & Reporting Caveats
* Revenue surged **+179.77%** in **2013** (reaching **$16.34M** across **17,427** active customers), bouncing back sharply after a **-17.43%** revenue dip in **2012** ($5.84M vs. $7.08M in 2011) despite higher unit volume.
* **2010** (Dec 29–31) and **2014** (Jan 1–28) are partial years and must be excluded from full-year trend comparisons.

### 2. Severe Revenue Concentration vs. High-Margin Volume
* **Bikes** dominate **96.46%** of total revenue (**$28.31M**) from just **15,203** units.
* **Accessories** represent only **2.38%** of revenue (**$699.9K**) yet account for **36,096 units (~60% of total volume)** with massive profit margins of **61.80%–63.64%**.

### 3. Profitability Leaders & Margin Outliers
* **Road Bikes** generate the highest revenue (**$14.52M**) and profit (**$5.30M** at **36.51%** margin), while **Mountain Bikes** deliver stronger efficiency (**43.75%** margin, **$4.35M** profit).
* All **Top 5 most profitable products** belong to the **`Mountain-200`** line (Black-46, Black-42, Silver-38, Silver-46, Black-38), generating **$2.91M** in combined net profit at **~43.6%** margin.
* **Margin Anomaly:** Within Clothing, **Jerseys** generate over 2x the revenue of Shorts ($173.1K vs. $71.3K) but yield a drastically lower **23.11%** margin (vs. **62.86%** for Shorts).

### 4. Customer Segmentation (Pareto Effect)
| Segment | Rule | Customers | Customer Share | Total Revenue | Revenue Share |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **VIP** | Lifespan ≥ 12m & Spend > $5,000 | 1,653 | **8.94%** | $10,760,470 | **36.66%** |
| **Regular** | Lifespan ≥ 12m & Spend ≤ $5,000 | 2,200 | 11.90% | $7,503,991 | 25.57% |
| **New** | Lifespan < 12m | 14,629 | **79.15%** | $11,086,797 | 37.77% |

* Nearly **9%** of customers (`VIP`) drive over **one-third** of total company revenue, while **79.15%** remain one-time or short-lifespan buyers.

### 5. Geographic Performance & Data Quality Gap
* **Australia** generates nearly identical revenue to the **United States** (**$9.06M** vs. **$9.16M**) with **less than half the customer base** (**3,591** vs. **7,481** customers) — roughly **2x revenue per customer** (~$2,523 vs. ~$1,225).
* **Data Quality Finding:** **337 active customers** (**$226,820** in revenue, 0.77%) are tagged with **`n/a`** under `country`, indicating missing validation rules in the upstream ETL pipeline.

---

## 🎯 Strategic Recommendations

1. **Bundle High-Margin Accessories with Bikes:** Pair Road and Mountain Bikes at checkout with Helmets, Tires & Tubes, and Hydration Packs (61.8%–63.6% margins) to lift Average Order Value (AOV) and diversify revenue beyond the 96.46% Bikes concentration.
2. **Launch a VIP Retention & New-Customer Conversion Program:** Protect the **1,653 VIP customers** driving 36.66% of revenue through priority service and early access, while deploying targeted 6-to-12-month follow-up campaigns to convert the **14,629 New customers** into repeat buyers.
3. **Prioritize Mountain-200 Supply & Replicate Australia's High-Value Mix:** Maintain strict inventory availability for top-earning `Mountain-200` SKUs (~43.6% margin) and analyze Australia's product mix and repeat-order patterns to increase revenue per customer across the US and European markets.
4. **Audit Jerseys Pricing & Enforce ETL Country Validation:** Review supplier costs or pricing strategy for **Jerseys** (23.11% margin vs. 62.86% for Shorts) and implement country validation checks in the ETL pipeline to eliminate the 337 `n/a` customer records.

---

## 📂 Repository Structure

```text
├── sql_sales_analytics.sql          # Complete SQL script (EDA, KPIs, Window Functions, Views, Profitability)
├── sql_sales_analytics_report.pdf   # Executive BI Report with queries, result tables, insights & recommendations
└── README.md                        # Project documentation
```

---

## 🚀 How to Run This Project

1. Restore or load the **`DataWarehouseAnalytics`** database in **Microsoft SQL Server (SSMS)** containing the `gold.fact_sales`, `gold.dim_customers`, and `gold.dim_products` tables.
2. Open [`sql_sales_analytics.sql`](./sql_sales_analytics.sql) in SSMS.
3. Run the queries section-by-section for exploratory analysis, or execute the `CREATE VIEW` blocks to generate `gold.report_customers` and `gold.products_report` for downstream BI dashboards.

---


⭐ *If you found this analysis helpful, feel free to star the repository!*
