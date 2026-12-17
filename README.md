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
