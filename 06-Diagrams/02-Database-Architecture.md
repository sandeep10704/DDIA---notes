# 02 — Database Architecture

> Visual reference for data models (relational, document, graph), storage engine internals (LSM-Tree, B-Tree with WAL), row vs. column storage layout, and OLTP-to-OLAP star schema pipelines.
> Source convention: **`Book p. X | PDF p. Y`** (`PDF page = Book page + 22`).

---

## 1. Relational vs. Document vs. Graph Data Models

**Reference:** `Book pp. 30–34, 49–53 | PDF pp. 52–56, 71–75` (Ch. 2, Fig. 2-1, Fig. 2-2, Fig. 2-5)

```mermaid
flowchart TB
    subgraph REL["Relational Model (Normalized Tables — Fig. 2-1)"]
        direction LR
        U["users\n(user_id PK, name, region_id FK)"]
        POS["positions\n(pos_id PK, user_id FK, title)"]
        EDU["education\n(edu_id PK, user_id FK, school)"]
        U -->|"1 : N"| POS
        U -->|"1 : N"| EDU
    end

    subgraph DOC["Document Model (Nested Tree — Fig. 2-2)"]
        direction LR
        JSON["user_profile JSON\nuser_id: 251\npositions: [ ... ]\neducation: [ ... ]\n(Single Read Locality)"]
    end

    subgraph GR["Graph Model (Many-to-Many — Fig. 2-5)"]
        direction LR
        Lucy["Lucy"] -->|"born_in"| ID["Idaho"]
        ID -->|"within"| US["United States"]
        Lucy -->|"lives_in"| Lon["London"]
        Lon -->|"within"| UK["United Kingdom"]
        UK -->|"within"| EU["Europe"]
        Lucy -->|"married_to"| Alain["Alain"]
    end
```

### Step-by-Step Explanation
1. **Relational model:** Normalizes one-to-many records (`positions`, `education`) into separate tables joined via foreign keys (`user_id`). Great for many-to-many relationships and avoiding duplicated data, at the cost of joins.
2. **Document model:** Stores a self-contained nested JSON tree, giving excellent *storage locality* when loading a whole profile in one read. Becomes awkward for many-to-many joins and deeply interconnected updates.
3. **Graph model:** Models everything as vertices and edges. Excels when relationships are arbitrary, heterogeneous (e.g., variable geographic hierarchies), and require recursive traversal such as *"born in US, lives in Europe."*

**Key Takeaway:** Pick the model matching your relationship shape: *relational* for balanced tabular joins, *document* for self-contained one-to-many trees, and *graph* for rich many-to-many traversals.
- Chapter links: [Chapter 2 — Relational vs. Document Model](../01-Part-I-Foundations/Chapter-02/01-Relational-vs-Document-Model.md) · [Chapter 2 — Graph-Like Data Models](../01-Part-I-Foundations/Chapter-02/03-Graph-Like-Data-Models.md)

---

## 2. LSM-Tree Write, Read, and Compaction Path

**Reference:** `Book pp. 72–79 | PDF pp. 94–101` (Ch. 3, Fig. 3-2, Fig. 3-3, Fig. 3-4, Fig. 3-5)

```mermaid
flowchart TB
    W["Incoming Write\n(key, value)"] --> WAL["1. Append to WAL\n(Crash Recovery)"]
    W --> MT["2. Insert into Memtable\n(Sorted In-Memory Tree)"]
    MT -->|"Size > Threshold"| SST0["3. Flush Immutable SSTable\n(Sorted String Table, Disk)"]
    SST0 --> COMP["4. Background Compaction\n(Mergesort + Discard Old Keys\n+ Apply Tombstones)"]
    COMP --> SSTN["Larger Merged SSTables\n(Disk)"]

    R["Read Query\n(key)"] --> BF["Check Bloom Filter\n(Skip Missing Keys)"]
    BF --> MT
    MT -.->|"Miss"| SST0
    SST0 -.->|"Miss (Sparse Index)"| SSTN
```

### Step-by-Step Explanation
1. **Write path:** Every write appends sequentially to a Write-Ahead Log (WAL) for crash durability, then inserts into an in-memory sorted tree (**memtable**). No random disk I/O occurs on the write path.
2. **Flush to SSTable:** Once the memtable exceeds a threshold (a few MB), it is frozen and flushed sequentially to disk as an immutable **Sorted String Table (SSTable)** while a new memtable accepts writes.
3. **Compaction:** Background threads periodically mergesort overlapping SSTables, keeping only the latest value per key and dropping keys shadowed by **tombstones** (deletion markers).
4. **Read path:** Reads check the memtable first, then newest-to-oldest SSTables using a **sparse in-memory index** (one offset every few KB). **Bloom filters** short-circuit lookups for nonexistent keys to avoid unnecessary disk scans.

**Key Takeaway:** LSM-trees convert random writes into sequential disk appends—maximizing write throughput and compression—at the expense of checking multiple segments on reads and background compaction overhead.
- Chapter link: [Chapter 3 — Data Structures That Power Your Database](../01-Part-I-Foundations/Chapter-03/01-Data-Structures-That-Power-Your-Database.md)

---

## 3. B-Tree Page Lookup, Split, and WAL

**Reference:** `Book pp. 79–83 | PDF pp. 101–105` (Ch. 3, Fig. 3-6 & Fig. 3-7)

```mermaid
flowchart TB
    W["Insert / Update Key\n(e.g., 334)"] --> WAL["1. Append Redo Entry to WAL\n(Crash Safety Before In-Place Edit)"]
    WAL --> ROOT["Root Page\n[ ... | 200 | 300 | 400 | ... ]"]
    ROOT -->|"300 <= k < 400"| P1["Child Page\n[ 301 | 320 | 334 | 350 ]"]
    P1 -->|"Page Full!"| SPLIT["2. Split Leaf into Two\nHalf-Full Pages"]
    SPLIT --> L1["Left Page\n[ 301 | 320 ]"]
    SPLIT --> L2["Right Page\n[ 334 | 350 ]"]
    SPLIT -->|"3. Update Boundary Key (334)"| ROOT
```

### Step-by-Step Explanation
1. **Fixed-size page structure:** B-trees divide the database into fixed-size pages (typically 4 KB), arranged as a balanced tree with high branching factor (hundreds of pointers per page). A 4-level tree with branching factor 500 stores up to 256 TB.
2. **Write-Ahead Log (WAL):** Because B-trees *overwrite pages in place*, a crash mid-split could orphan pages. Every modification is first written to an append-only WAL so the tree can be repaired on recovery.
3. **Page split:** Inserting into a full leaf page splits it into two half-full pages and updates the parent page's boundary keys. If the parent is also full, splits propagate upward (occasionally growing tree height by 1).

**Key Takeaway:** B-trees offer predictable read latency (every key lives in *one* place, ideal for locking and transaction isolation) and great read performance, while LSM-trees typically win on heavy write throughput and disk space efficiency.
- Chapter link: [Chapter 3 — Data Structures That Power Your Database](../01-Part-I-Foundations/Chapter-03/01-Data-Structures-That-Power-Your-Database.md)

---

## 4. Row-Oriented vs. Column-Oriented Storage

**Reference:** `Book pp. 95–99 | PDF pp. 117–121` (Ch. 3, Fig. 3-10 & Fig. 3-11)

```mermaid
flowchart TB
    subgraph ROW["Row-Oriented Storage (OLTP)"]
        direction LR
        R1["Row 1: date, product, store, qty, price"]
        R2["Row 2: date, product, store, qty, price"]
        R3["Row 3: date, product, store, qty, price"]
        R1 --- R2 --- R3
    end

    subgraph COL["Column-Oriented Storage (OLAP — Fig. 3-10)"]
        direction LR
        C1["date file: d1, d2, d3, ..."]
        C2["product file: p1, p2, p3, ..."]
        C3["qty file: q1, q2, q3, ..."]
        C1 --- C2 --- C3
    end

    subgraph CMP["Bitmap + RLE Compression (Fig. 3-11)"]
        direction LR
        BM["product=candy:\n0,0,1,1,1,0,0 -> RLE: 2x0, 3x1, 2x0"]
    end

    COL --> CMP
```

### Step-by-Step Explanation
1. **Row-oriented storage:** Stores all columns of a single record contiguously. Ideal for OLTP queries that fetch or update an entire row by primary key (`SELECT * FROM users WHERE id = 42`).
2. **Column-oriented storage:** Stores all values of each *column* together (conceptually one file per column). An analytic query summing `qty` filtered by `date` and `product` reads only those 3 columns instead of deserializing 100+ unused columns.
3. **Compression synergy:** Because adjacent values in one column share the same type and often repeat (low cardinality), column stores apply **bitmap encoding** and **run-length encoding (RLE)**, shrinking storage and allowing vectorized bitwise CPU execution.

**Key Takeaway:** Row storage minimizes I/O for *fetching/updating individual records*; column storage minimizes I/O and maximizes compression for *scanning few columns across millions of rows*.
- Chapter link: [Chapter 3 — Column-Oriented Storage](../01-Part-I-Foundations/Chapter-03/03-Column-Oriented-Storage.md)

---

## 5. OLTP to ETL to OLAP Star Schema

**Reference:** `Book pp. 91–95 | PDF pp. 113–117` (Ch. 3, Table 3-1, Fig. 3-8, Fig. 3-9)

```mermaid
flowchart LR
    subgraph OLTP["Operational OLTP Databases"]
        DB1["Orders DB"]
        DB2["Inventory DB"]
        DB3["Users DB"]
    end

    ETL["ETL Pipeline\n(Extract, Transform,\nClean, Load)"]

    subgraph DW["OLAP Data Warehouse (Star Schema — Fig. 3-9)"]
        direction TB
        FACT["fact_sales\n(date_key, product_key, store_key,\ncustomer_key, qty, net_price)"]
        D1["dim_date"]
        D2["dim_product"]
        D3["dim_store"]
        D4["dim_customer"]
        D1 --- FACT
        D2 --- FACT
        D3 --- FACT
        D4 --- FACT
    end

    DB1 --> ETL
    DB2 --> ETL
    DB3 --> ETL
    ETL --> FACT
```

### Step-by-Step Explanation
1. **Separate OLTP and OLAP:** Running giant full-table analytical scans directly on operational databases degrades latency for live user transactions.
2. **ETL pipeline:** Data is periodically extracted from operational databases, transformed into an analytics-friendly schema, cleaned, and loaded into a dedicated **data warehouse**.
3. **Star schema:** One central **fact table** (`fact_sales`) stores individual events, surrounded by flat **dimension tables** (`dim_date`, `dim_product`, `dim_store`, `dim_customer`) answering who, what, where, and when—keeping analytical joins shallow (one hop).

**Key Takeaway:** Decouple live transaction processing (OLTP) from business analytics (OLAP) via ETL so each system uses optimal storage engines and schemas without interfering with the other.
- Chapter link: [Chapter 3 — Transaction Processing or Analytics](../01-Part-I-Foundations/Chapter-03/02-Transaction-Processing-or-Analytics.md)
