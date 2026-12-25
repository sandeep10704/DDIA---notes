# 03 — Column-Oriented Storage

> **Source Range:** Book pp. 95–104 | PDF pp. 117–126  
> **Key Figures Referenced in Book:** Example 3-1 (SQL fruit vs. candy query, p. 96), Figure 3-10 (row vs. column storage layout, p. 97), Figure 3-11 (bitmap & RLE compression, p. 98), Figure 3-12 (2D OLAP data cube, p. 102).

---

## 1. Why Row-Oriented Storage Struggles with Analytics

Although fact tables often have **100+ columns** (and trillions of rows / petabytes of data), a typical analytical query only touches **4 or 5 columns** — `SELECT *` is rare in analytics (Book p. 95 | PDF p. 117).

Consider Kleppmann's **Example 3-1** (Book p. 96 | PDF p. 118): determining whether shoppers prefer buying *Fresh fruit* or *Candy* by day of week during 2013.

```sql
SELECT
    dim_date.weekday, dim_product.category,
    SUM(fact_sales.quantity) AS quantity_sold
FROM fact_sales
JOIN dim_date ON fact_sales.date_key = dim_date.date_key
JOIN dim_product ON fact_sales.product_sk = dim_product.product_sk
WHERE
    dim_date.year = 2013 AND
    dim_product.category IN ('Fresh fruit', 'Candy')
GROUP BY
    dim_date.weekday, dim_product.category;
```

Out of 100+ columns in `fact_sales`, this query uses only **three**: `date_key`, `product_sk`, and `quantity`.

- **Row-oriented storage (and document DBs):** Store all attributes of a single row (or an entire document) contiguously in one sequence of bytes. Even with secondary indexes on `date_key` or `product_sk`, the engine must still load **all 100+ attributes** of every matching row from disk into memory, parse them, and discard the unused 97+ columns (Book p. 96 | PDF p. 118).
- **Column-oriented storage:** Flip the layout 90 degrees — store **all values of each column together** (conceptually, one separate file per column, Figure 3-10). A query reads and parses *only* the columns referenced in the query, slashing disk I/O and CPU parsing drastically (Book pp. 96–97 | PDF pp. 118–119).

### Maintaining Row Correspondence
Every column file stores its entries in the **exact same row order**. Thus, reconstructing row #23 simply means reading the 23rd entry from each needed column file (Book p. 97 | PDF p. 119).

> **Nonrelational Columnar Formats (Book p. 96 | PDF p. 118):**  
> Columnar layout isn't limited to relational tables. **Apache Parquet** is a column-oriented storage format supporting nested **document data models**, based on ideas from Google's **Dremel**.

```mermaid
flowchart LR
    subgraph RowLayout["Row-Oriented Storage (All Columns Together)"]
        R1["Row 1: date_key, product_sk, store_sk, qty, price, ... (100+ cols)"]
        R2["Row 2: date_key, product_sk, store_sk, qty, price, ... (100+ cols)"]
        R3["Row 3: date_key, product_sk, store_sk, qty, price, ... (100+ cols)"]
    end

    subgraph ColLayout["Column-Oriented Storage (Separate File per Column)"]
        C1["date_key file: d1, d2, d3, ..."]
        C2["product_sk file: p1, p2, p3, ..."]
        C3["quantity file: q1, q2, q3, ..."]
        C4["unused 97+ cols: never read from disk"]
    end
```

*Diagram explanation:* Row-oriented engines store rows side by side, forcing analytics queries to fetch unused columns from disk. Column-oriented engines isolate each column in its own contiguous sequence while keeping identical row order, so a query touching 3 of 100 columns ignores the other 97 completely.

---

## 2. Important Clarification: "Column Families" Are NOT Column-Oriented

> **Common Misconception (Book p. 99 sidebar | PDF p. 121):**  
> Databases like **Apache Cassandra** and **Apache HBase** inherit the concept of *"column families"* from Google's **Bigtable**, which causes people to call them "column-oriented" or "columnar." That is **misleading**.  
> Within each column family, Cassandra and HBase store **all columns of a row together** along with the row key, and they do **not** use column compression. Thus, Bigtable-style stores remain predominantly **row-oriented**.

---

## 3. Column Compression: Bitmap Encoding & Run-Length Encoding

Simply separating columns cuts the bytes read, but column stores go much further with **compression** (Book pp. 97–98 | PDF pp. 119–120). Because values inside a single column often repeat heavily (e.g., millions of rows sharing the same store ID, product category, or country), columns compress dramatically better than mixed-type rows.

### Bitmap Encoding (Book p. 98 | PDF p. 120, Figure 3-11)
When a column has `n` distinct values and `n` is small compared to the total number of rows (for example, billions of sales rows across 100,000 products or ~200 countries):
1. Replace the column with **`n` separate bitmaps** — one bitmap per distinct value.
2. Each bitmap has **one bit per row**: `1` if that row contains that value, `0` otherwise.

### Run-Length Encoding (RLE)
- If `n` is very small (e.g., `country`), each bitmap is already tiny at 1 bit per row.
- If `n` is larger (e.g., 100,000 products), almost every bit in each bitmap is `0` (**sparse bitmaps**). Applying **run-length encoding (RLE)** — recording consecutive counts of zeros and ones instead of every individual bit — compresses those bitmaps remarkably compactly (Book p. 98 | PDF p. 120).

*(Additional implementation example — not in book)*:
Suppose `product_sk = 69` appears only in rows 0, 1, 2, 10, 11, and 12 (out of 15 rows):
- Raw bitmap: `1, 1, 1, 0, 0, 0, 0, 0, 0, 0, 1, 1, 1, 0, 0` (15 bits)
- RLE representation (starting with run of `1`s, or explicit `(value, count)` pairs): `3×(1), 7×(0), 3×(1), 2×(0)` — shrinking dramatically across millions of contiguous matching/non-matching rows!

### Answering Queries via Bitwise AND / OR (Book pp. 98–99 | PDF pp. 120–121)
Because rows appear in the exact same order across every column's bitmaps, filtering predicates become ultra-fast **bitwise CPU operations**:

- **OR filter:** `WHERE product_sk IN (30, 68, 69)` → load the three bitmaps for `30`, `68`, `69` and compute their **bitwise OR**.
- **AND filter across columns:** `WHERE product_sk = 31 AND store_sk = 3` → load the `product_sk = 31` bitmap and the `store_sk = 3` bitmap and compute their **bitwise AND**.

---

## 4. Memory Bandwidth and Vectorized Processing

In high-performance analytical databases, **disk-to-RAM** isn't the only bottleneck — **RAM-to-CPU-cache bandwidth** and CPU pipeline efficiency matter just as much (Book p. 99 | PDF p. 121).

Columnar engines optimize directly for modern CPU hardware:
1. **Cache-friendly chunks:** Load a chunk of compressed column data small enough to fit inside the CPU's **L1 cache**.
2. **Tight loops:** Iterate over values in a tight loop with minimal branches, avoiding function calls and conditional checks per record (which cause branch mispredictions and CPU pipeline bubbles).
3. **SIMD instructions:** Apply **Single Instruction, Multiple Data** instructions to process multiple values per CPU cycle.
4. **Operate directly on compressed data (vectorized processing):** Operators like bitwise `AND` and `OR` execute *directly* on compressed bitmap chunks without decompressing rows one by one — popularized by systems like **MonetDB/X100** and modern SQL Server columnstores (Book p. 99 | PDF p. 121).

---

## 5. Sort Order in Column Storage

Row order in column files does not strictly matter — you can simply append rows in insertion order. However, administrators can **impose a sort order** (just like SSTables) to act as a built-in indexing mechanism (Book pp. 99–100 | PDF pp. 121–122).

### Critical Rule: Sort Entire Rows, Never Columns Independently!
If you sorted each column separately, you would destroy row alignment — you would no longer know which `quantity` belonged to which `product_sk` or `date_key`. Instead, **sort entire rows together by a chosen sort key**, even though each column is still stored separately (Book p. 100 | PDF p. 122).

### Choosing Sort Keys & The Compression Bonus
Sort keys are selected based on common query patterns:
- **First sort key (`date_key`):** Enables fast range scans of recent dates (e.g., last month's sales) without scanning history.
- **Second sort key (`product_sk`):** Within each single day, all sales for the same product sit together, accelerating grouping/filtering by product.

**Massive compression payoff:** Sorting concentrates identical values into **long consecutive runs**. Run-length encoding compresses the **primary sort column** down to **a few kilobytes even for billions of rows** (Book p. 100 | PDF p. 122).
- Strongest compression: **1st sort key** (longest runs).
- Moderate compression: **2nd and 3rd sort keys** (shorter runs, grouped within parent key).
- Weakest compression from sorting: later columns (values appear essentially random).

### Several Different Sort Orders (C-Store & Vertica Projections)
Because databases already replicate data across multiple machines for fault tolerance, why store identical byte layouts on every replica? Introduced by **C-Store** and adopted in **Vertica**, a column store can store **redundant copies sorted in different orders** (called *projections* in C-Store/Vertica terminology — *note: term added for clarity*), matching different query patterns (Book p. 100 | PDF p. 122).

**Contrast with row-oriented secondary indexes:** A row store keeps each row in one place (heap or clustered index) and builds secondary indexes containing *pointers* to that location. A column store typically has **no pointers** to elsewhere — each sorted projection simply holds column values directly in the desired order (Book p. 100 | PDF p. 122).

---

## 6. Writing to Column-Oriented Storage

All the optimizations that make analytical reads blazing fast — columnar files, bitmap/RLE compression, and global sort order — make **in-place writes very hard** (Book p. 101 | PDF p. 123). You cannot update a compressed sorted column B-tree-style, because inserting a row in the middle would force rewriting **every column file** atomically to preserve row alignment.

### The Solution: LSM-Trees for Column Stores (Book p. 101 | PDF p. 123)
Analytical engines such as **Vertica** solve this using the **LSM-tree** pattern:
1. Incoming writes go to an **in-memory sorted store** (whether row-oriented or column-oriented doesn't matter at small RAM scale).
2. When enough writes accumulate in memory, the engine **merges** them with the sorted column files on disk and writes brand-new compressed column files in **bulk**.
3. **Query execution:** Queries transparently read *both* the on-disk compressed column files and the recent in-memory writes, merging the results before returning them to the analyst.

```mermaid
flowchart TD
    W["Bulk Import / Event Stream Writes"] --> MEM["In-Memory Store (Sorted, Uncompressed)"]
    MEM -->|"Flush threshold reached"| MERGE["Bulk Merge with Existing Disk Columns"]
    MERGE --> DISK["Immutable Sorted Compressed Column Files (Disk)"]

    Q["Analytical SQL Query"] --> OPT["Query Optimizer"]
    OPT --> MEM
    OPT --> DISK
    MEM --> RES["Combined Query Result"]
    DISK --> RES
```

*Diagram explanation:* Writes bypass expensive in-place columnar edits by landing in a small in-memory sorted store first. Periodically, accumulated writes merge in bulk into new immutable, sorted, compressed column files on disk. The query optimizer transparently combines disk columns with recent in-memory updates.

---

## 7. Aggregation: Data Cubes and Materialized Views

While column-oriented storage is far faster for ad hoc analytics, **not every data warehouse is columnar** (Book p. 101 | PDF p. 123). Another classic acceleration technique targets the fact that analytical queries repeat the same aggregate functions (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`).

### Materialized Views vs. Virtual Views (Book p. 101 | PDF p. 123)
- **Virtual view (standard SQL view):** A saved query alias. Every time you read from it, the database expands it into the underlying query on the fly. Zero write overhead, zero extra storage.
- **Materialized view:** An **actual physical copy of the query results written to disk**. Reading it is instantaneous, *but* whenever underlying raw data changes, the materialized view must be updated — making writes more expensive. Therefore, materialized views are **rarely used in write-heavy OLTP**, but often pay off in **read-heavy data warehouses**.

### Data Cubes (OLAP Cubes) (Book pp. 102–103 | PDF pp. 124–125, Figure 3-12)
A **data cube** (also called an **OLAP cube**, Jim Gray et al.) is a special case of a materialized view: a **precomputed grid of aggregates** grouped along multiple dimensions.

- **2D example (Figure 3-12, Book p. 102 | PDF p. 124):** A table summing `net_price` with `date` on one axis and `product` on the other. Each cell holds the summed sales for that `(date, product)` pair, and marginal rows/columns store totals across each axis (`SUM` across all products per date, `SUM` across all dates per product).
- **Multi-dimensional hypercubes:** Real fact tables often have 5+ dimensions (e.g., `date`, `product`, `store`, `promotion`, `customer` in Figure 3-9 → a **5D hypercube**).

```mermaid
flowchart TD
    Raw["Raw Fact Table (Millions/Billions of Event Rows)"] -->|"Pre-aggregate"| Cube["OLAP Data Cube (Grid by Dimensions)"]
    Cube --> D1["Date Marginal Totals"]
    Cube --> D2["Product Marginal Totals"]
    Cube --> Cell["Cell: SUM(net_price) for (Date X, Product Y)"]
    Q1["Fast: Total sales per store yesterday?"] -->|"Instant lookup"| Cube
    Q2["Impossible without raw data: Share of items costing > $100?"] -.->|"Missing dimension"| Raw
```

*Diagram explanation:* Precomputing aggregates in an OLAP cube makes queries along included dimensions instantaneous (reading marginal totals instead of scanning millions of rows). However, ad hoc questions outside the cube's predefined dimensions must fall back to the raw fact table.

#### Advantages and Disadvantages of Data Cubes
- **Advantage:** Queries matching the cube's dimensions are **blazing fast** — answering "total sales per store yesterday" reads a single precomputed marginal total instead of scanning millions of rows (Book p. 102 | PDF p. 124).
- **Disadvantage:** **Loss of flexibility.** You cannot answer questions that weren't anticipated when defining the cube's dimensions — e.g., *"what proportion of sales came from items priced over $100?"* if `price` isn't a dimension (Book p. 103 | PDF p. 125).
- **Industry best practice:** Most data warehouses retain **as much raw event data as possible** and treat data cubes / materialized views strictly as targeted performance caches for known, recurring queries (Book p. 103 | PDF p. 125).

---

*Next: [04-Tradeoffs-and-Comparisons.md](04-Tradeoffs-and-Comparisons.md) — Side-by-side decision matrices covering every storage engine, schema, compaction, and aggregation choice in Chapter 3.*
