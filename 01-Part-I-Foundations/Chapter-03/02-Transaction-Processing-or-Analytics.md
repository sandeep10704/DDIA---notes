# 02 — Transaction Processing or Analytics?

> **Source Range:** Book pp. 90–95 | PDF pp. 112–117  
> **Key Figures Referenced in Book:** Table 3-1 (OLTP vs. OLAP comparison, p. 91), Figure 3-8 (ETL pipeline into a data warehouse, p. 92), Figure 3-9 (grocery retailer star schema, p. 94).

---

## 1. What Does "Transaction" Mean Here?

In the early days of business computing, a "transaction" typically meant a commercial event (making a sale, placing a supplier order, paying a salary). As databases expanded beyond finance, the term broadened to describe **a group of reads and writes forming one logical unit** (Book p. 90 | PDF p. 112).

> **Important Clarification (Book p. 90 | PDF p. 112):**  
> In this chapter's OLTP vs. OLAP contrast, *"transaction"* does **not** necessarily imply ACID guarantees (those are covered in Chapter 7). It simply characterizes **low-latency, interactive reads and writes** — contrasted against periodic **batch processing** jobs (Chapter 10).

---

## 2. Two Distinct Workload Patterns: OLTP vs. OLAP

### OLTP (Online Transaction Processing)
- Typical access pattern: look up a **small number of records by key** using an index (e.g., load a user's profile, fetch recent orders), and insert/update records from **user input** (Book p. 90 | PDF p. 112).
- Driven directly by end users through web or mobile applications.
- Bottlenecked primarily by **disk seek time** and low-latency random access (Book p. 103 | PDF p. 125).

### OLAP (Online Analytic Processing)
Coined by Edgar F. Codd et al. (1993) to describe interactive, explorative queries run by analysts for business intelligence (Book p. 91 & n. iv | PDF p. 113).
- Typical access pattern: scan a **huge number of records**, read **only a few columns per record**, and compute **aggregate statistics** (`COUNT`, `SUM`, `AVG`) (Book p. 90 | PDF p. 112).
- Real retail examples from Kleppmann (Book p. 90 | PDF p. 112):
  - Total revenue of every store in January.
  - How many extra bananas were sold during the latest promotion compared to normal.
  - Which brand of baby food is most often purchased alongside brand X diapers.
- Bottlenecked primarily by **disk and memory bandwidth**, not seek time (Book p. 103 | PDF p. 125).

### Side-by-Side Comparison (Table 3-1, Book p. 91 | PDF p. 113)

| Property | Transaction Processing Systems (OLTP) | Analytic Systems (OLAP) |
|----------|---------------------------------------|-------------------------|
| **Main read pattern** | Small number of records per query, fetched by key | Aggregate over a large number of records |
| **Main write pattern** | Random-access, low-latency writes from user input | Bulk import (ETL) or event stream |
| **Primarily used by** | End user / customer, via web application | Internal analyst, for decision support |
| **What data represents** | Latest state of data (current point in time) | History of events that happened over time |
| **Dataset size** | Gigabytes to terabytes | Terabytes to petabytes |

---

## 3. Data Warehousing and ETL

In the late 1980s and early 1990s, companies stopped running heavy analytic queries directly against their live OLTP databases and instead built separate databases called **data warehouses** (Book p. 91 | PDF p. 113).

### Why Separate the Data Warehouse from OLTP? (Book p. 92 | PDF p. 114)
1. **Protect live traffic:** Large enterprises often run dozens of separate OLTP systems (website checkout, in-store point-of-sale, inventory tracking, delivery routing, supplier management, employee administration). Running expensive ad hoc scans directly on those databases harms interactive customer latency, so DBAs understandably guard them.
2. **Unified cross-system view:** Analysts need to join and compare data pulled from *all* those autonomous OLTP systems in one place.
3. **Workload-specific storage engines:** Indexing algorithms optimized for OLTP (e.g., row-oriented B-trees) perform poorly on wide analytical scans. A separate data warehouse can use storage engines tailored purely to analytics (Book p. 92 | PDF p. 114).

### The ETL Pipeline: Extract–Transform–Load (Book p. 92 | PDF p. 114, Figure 3-8)

A data warehouse holds a **read-only copy** of data gathered from the enterprise's OLTP databases, populated either by **periodic dumps** or via a **continuous stream of updates**. That ingestion pipeline is called **ETL**:

1. **Extract:** Pull raw operational data from multiple source OLTP databases (web DB, POS, inventory, HR, etc.).
2. **Transform:** Clean the data, resolve inconsistencies, and reshape it into an **analysis-friendly schema** (e.g., dimensional star/snowflake tables).
3. **Load:** Bulk-load the transformed data into the data warehouse.

```mermaid
flowchart LR
    subgraph Sources["Autonomous OLTP Databases"]
        S1["Web Checkout DB"]
        S2["In-Store POS DB"]
        S3["Inventory / Supply DB"]
        S4["HR / Operations DB"]
    end

    S1 --> E["Extract"]
    S2 --> E
    S3 --> E
    S4 --> E

    E --> T["Transform (Clean, Normalize, Model)"]
    T --> L["Load (Bulk Import or Stream)"]
    L --> DW["Data Warehouse (Read-Only Analytic Copy)"]
    DW --> BI["Analysts and BI Tools (SQL Queries)"]
```

*Diagram explanation:* Multiple operational OLTP databases feed into the Extract–Transform–Load (ETL) pipeline, isolating customer-facing workloads from heavy analytical scans. Once cleaned and reshaped, data lands in a read-only data warehouse optimized for business-intelligence SQL queries.

---

## 4. Divergence Between OLTP and Data Warehouse Engines (Book p. 93 | PDF p. 115)

On the surface, a relational data warehouse looks just like a relational OLTP database: **both speak SQL**, and graphical BI tools generate SQL queries for drill-down, slicing, and dicing. Underneath, however, their **storage and execution internals diverge sharply** (Book p. 93 | PDF p. 115).

- **Specialized vendors:** Most vendors focus on *either* OLTP *or* analytics. Commercial data warehouses include **Teradata**, **Vertica**, **SAP HANA**, and **ParAccel** (with **Amazon Redshift** being a hosted version of ParAccel).
- **Dual-engine products:** Systems supporting both workloads (e.g., **Microsoft SQL Server**, **SAP HANA**) increasingly run **two separate storage and query engines** behind a single common SQL interface (Book p. 93 | PDF p. 115).
- **Open-source SQL-on-Hadoop ecosystem:** Emerging systems competing with commercial warehouses include **Apache Hive**, **Spark SQL**, **Cloudera Impala**, **Facebook Presto**, **Apache Tajo**, and **Apache Drill** — several drawing inspiration from Google's **Dremel** (Book p. 93 | PDF p. 115).

---

## 5. Stars and Snowflakes: Schemas for Analytics

Whereas OLTP applications choose from diverse data models (relational, document, graph — Chapter 2), data warehouses converge around a remarkably formulaic relational layout called **dimensional modeling** (Ralph Kimball & Margy Ross) (Book p. 93 | PDF p. 115).

### The Star Schema (Book pp. 93–95 | PDF pp. 115–117, Figure 3-9)

At the center sits a **fact table**; radiating outward like the rays of a star are **dimension tables**.

#### Fact Table (`fact_sales`)
- Each row represents a **single individual event** at a particular time (e.g., a customer purchasing one product; for web analytics, a page view or click). If a customer buys five different items in one checkout basket, that produces five rows in `fact_sales` (Book pp. 93–95 | PDF pp. 115–117).
- **Why store individual events rather than pre-aggregated totals?** Maximum future analytical flexibility (Book p. 94 | PDF p. 116).
- **Scale:** Fact tables grow massive — large retailers/enterprises like Apple, Walmart, or eBay hold **tens of petabytes** of transaction history, mostly in fact tables (Book p. 94 | PDF p. 116).
- **Column types inside a fact table:**
  1. **Numeric measure attributes:** e.g., `net_price` (price sold), `cost_price` (supplier cost — enables profit margin calculations), `quantity`.
  2. **Foreign keys** referencing dimension tables.

#### Dimension Tables (`dim_product`, `dim_store`, `dim_date`, `dim_customer`, `dim_promotion`)
- Represent the **who, what, where, when, how, and why** of each event (Book p. 94 | PDF p. 116).
- Example — `dim_product`: SKU, description, brand name, category, fat content, package size (Book pp. 94–95 | PDF pp. 116–117).
- **Even dates and times get a dimension table (`dim_date`):** This lets analysts store rich calendar attributes such as `is_holiday`, fiscal quarter, or weekday name, making holiday-vs-non-holiday comparisons trivial in SQL (Book p. 95 | PDF p. 117).
- **Size:** Usually much smaller than fact tables (typically millions of rows rather than trillions) (Book p. 95 | PDF p. 117).

```mermaid
erDiagram
    fact_sales }o--|| dim_date : date_key
    fact_sales }o--|| dim_product : product_sk
    fact_sales }o--|| dim_store : store_sk
    fact_sales }o--|| dim_promotion : promotion_sk
    fact_sales }o--|| dim_customer : customer_sk

    fact_sales {
        int date_key FK
        int product_sk FK
        int store_sk FK
        int promotion_sk FK
        int customer_sk FK
        int quantity
        decimal net_price
        decimal discount_amount
    }
    dim_date {
        int date_key PK
        date calendar_date
        int year
        string weekday
        boolean is_holiday
    }
    dim_product {
        int product_sk PK
        string sku
        string brand
        string category
        string package_size
    }
    dim_store {
        int store_sk PK
        string city
        int square_footage
        boolean has_bakery
    }
    dim_promotion {
        int promotion_sk PK
        string name
        string type
    }
    dim_customer {
        int customer_sk PK
        string segment
        string region
    }
```

*Diagram explanation:* Star schema modeling a grocery retailer (adapted from Figure 3-9, Book p. 94 | PDF p. 116). One central `fact_sales` event table joins to five flat dimension tables via foreign keys. Every dimension directly surrounds the center, keeping analyst SQL joins simple (typically a single hop from fact to dimension).

### The Snowflake Schema (Book p. 95 | PDF p. 117)

A **snowflake schema** is a **more normalized** variation of the star schema in which dimension tables are broken further into **subdimensions**.
- *Book example (p. 95 | PDF p. 117):* Instead of repeating `brand` and `category` strings in every row of `dim_product`, extract separate `dim_brand` and `dim_category` tables and have `dim_product` hold foreign keys to them.
- **Star vs. Snowflake:** Snowflake schemas reduce string duplication and enforce tighter normalization, **but star schemas are often preferred** because they require fewer joins and are simpler for analysts to query (Book p. 95 | PDF p. 117).

```mermaid
flowchart LR
    Fact["fact_sales"] --> Prod["dim_product (product_sk, sku, brand_fk, category_fk)"]
    Prod --> Brand["dim_brand (brand_id, brand_name)"]
    Prod --> Cat["dim_category (category_id, category_name, dept_fk)"]
    Cat --> Dept["dim_department (dept_id, dept_name)"]
```

*Diagram explanation:* In a snowflake schema, `dim_product` is normalized outward into subdimensions (`dim_brand`, `dim_category`, `dim_department`). Queries filtering by department require multi-hop joins rather than a single join to a flat dimension table.

### Very Wide Tables (Book p. 95 | PDF p. 117)
A defining characteristic of data warehouses is table width:
- **Fact tables** frequently have **100+ columns**, sometimes several hundred.
- **Dimension tables** can also be very wide because analysts keep every attribute that *might* matter — e.g., `dim_store` recording services offered, whether there is an in-store bakery, square footage, opening date, last remodel date, distance to the nearest highway, etc.

This extreme width — combined with trillions of rows and queries touching only 4–5 columns at a time — is precisely why row-oriented OLTP storage breaks down and **column-oriented storage** takes over.

### Additional Implementation Example — Not in Book

> *Example illustrating a star schema holiday-vs-non-holiday profit query compared to a snowflake schema equivalent.*

```sql
-- Star schema query: 2 single-hop joins, flat dimensions
SELECT
    d.is_holiday,
    p.category,
    SUM(f.net_price - f.cost_price) AS gross_profit
FROM fact_sales AS f
JOIN dim_date AS d     ON f.date_key = d.date_key
JOIN dim_product AS p  ON f.product_sk = p.product_sk
WHERE d.year = 2025
GROUP BY d.is_holiday, p.category;

-- Snowflake schema equivalent: extra join to dim_category required
SELECT
    d.is_holiday,
    c.category_name,
    SUM(f.net_price - f.cost_price) AS gross_profit
FROM fact_sales AS f
JOIN dim_date AS d     ON f.date_key = d.date_key
JOIN dim_product AS p  ON f.product_sk = p.product_sk
JOIN dim_category AS c ON p.category_id = c.category_id
WHERE d.year = 2025
GROUP BY d.is_holiday, c.category_name;
```

---

*Next: [03-Column-Oriented-Storage.md](03-Column-Oriented-Storage.md) — Column layout, bitmap & RLE compression, vectorized processing, sort orders, LSM writes, and OLAP data cubes.*
