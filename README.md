# 🛒 RetailMart Centralized Analytics Engine (Medallion Architecture)


```mermaid
flowchart LR
    subgraph raw[Raw Source]
        CSV[5 Raw CSV Files<br/>Customers, Orders, Products, Payments, Items]
    end

    subgraph bronze[Bronze Layer]
        B1[(bronze_customers)]
        B2[(bronze_orders)]
        B3[(bronze_products)]
        B4[(bronze_payments)]
        B5[(bronze_items)]
    end

    subgraph silver[Silver Layer]
        S1[(silver_customers)]
        S2[(silver_orders)]
        S3[(silver_products)]
        S3_SCD2[(silver_products_scd2)]
        S4[(silver_payments)]
        S5[(silver_items)]
    end

    subgraph gold[Gold Layer]
        G1[(gold_customer_360)]
        G2[(gold_product_ranks)]
        G3[(gold_monthly_revenue)]
        G4[(gold_churn_risk)]
    end

    CSV -->|Databricks Ingestion| B1 & B2 & B3 & B4 & B5
    
    B1 -->|Deduplicate & Clean| S1
    B2 -->|Timestamp Parsing & Delivery Days| S2
    B3 -->|Category Standardize| S3
    S3 -->|SCD Type 2 Merge| S3_SCD2
    B4 -->|Negative Value Filter| S4
    B5 -->|Primary Key De-dupe| S5

    S1 & S2 & S4 -->|Customer 360 Aggregation| G1
    S3 & S5 -->|Window DENSE_RANK| G2
    S2 & S4 -->|Monthly Revenue Aggregation| G3
    S1 & S2 -->|Recency Logic >90 Days| G4
```

### 🏗️ Data Pipeline Architecture

| Layer | Architecture Phase | Transformations & Business Logic | Primary Target Outputs |
| :--- | :--- | :--- | :--- |
| **Source** | **Raw CSV Data** | Ingestion of raw e-commerce exports (*Orders, Customers, Products, Payments, Items*). | `5 Raw Files` |
| **Bronze** | **Ingestion Layer** | • Raw append-only Delta Lake conversion<br>• Metadata enrichment (`ingestion_timestamp`, `source_file`) | `bronze_*` |
| **Silver** | **Cleansing & SCD2** | • Schema casting & timestamp parsing<br>• Deduplication & missing value imputation<br>• **SCD Type 2** historical product catalog tracking | `silver_*`<br>`silver_products_scd2` |
| **Gold** | **Analytics Marts** | • **Customer 360:** Unified behavior & segmentation logic<br>• **Product Ranks:** Window functions (`DENSE_RANK`) by category<br>• **Revenue Engine:** MoM trend aggregations<br>• **Churn Prediction:** Recency logic (>90 days inactivity) | `gold_customer_360`<br>`gold_product_ranks`<br>`gold_monthly_revenue`<br>`gold_churn_risk` |
| **BI** | **Visualizations** | Interactive Databricks charts & executive KPI dashboards. | `Databricks Visualizations` |


## 📌 Executive Summary
RetailMart faced data fragmentation challenges across raw e-commerce CSV files. This project constructs an enterprise-grade **Medallion Architecture** on **Databricks using PySpark & Delta Lake** to centralize ingestion, maintain historical dimension tracking (SCD Type 2), and power business insights around revenue, churn risk, and catalog ranking.

---

## 🏗️ Architecture Design
- **Bronze Layer (Raw Data Ingestion):** Ingests raw CSVs into Delta Lake format with appended metadata (`ingestion_timestamp`).
- **Silver Layer (Data Cleansing & SCD2):** Handles schema enforcement, missing values, timestamp parsing, deduplication, and implements **SCD Type 2** tracking for product catalog history.
- **Gold Layer (Business Analytics Marts):** Computes key business KPIs using CTEs, Window Functions (`DENSE_RANK`), and aggregation models:
  - `gold_customer_360`: Unified customer behavioral view & segmentation.
  - `gold_product_ranks`: Top performing products by category.
  - `gold_monthly_revenue`: Historical revenue tracking.
  - `gold_churn_risk`: Recency-based customer churn prediction engine (>90 days inactive).

---

## 🛠️ Tech Stack
- **Compute Engine:** Apache Spark / PySpark
- **Storage Format:** Delta Lake
- **Platform:** Databricks Community Edition
- **Language:** Python & Spark SQL

---

## 🚀 Key Business Insights
- **Churn Identification:** Segmented high-risk customers based on recency gaps relative to the dataset boundary.
- **Revenue Trends:** Mapped order throughput and month-over-month sales performance.
