# 04 — Trade-offs and Comparisons

> **Source Range:** Book pp. 69–104 | PDF pp. 91–126  
> **Purpose:** Consolidated side-by-side engineering comparisons and decision frameworks across every storage, indexing, compaction, schema, and aggregation technique in Chapter 3.

---

## 1. Choosing a Storage Engine: Decision Flowchart

```mermaid
flowchart TD
    Start["Workload Pattern?"] --> Q1{"Analytics (Scan Millions of Rows, Few Columns) or OLTP (Small Key Lookups)?"}

    Q1 -->|"OLAP / Analytics"| Col["Column-Oriented Data Warehouse (Parquet, Vertica, Redshift, Presto)"]
    Col --> QCube{"Fixed Recurring Aggregates Only?"}
    QCube -->|"Yes"| Cube["Add Materialized Views / OLAP Data Cube"]
    QCube -->|"No (Ad Hoc)"| RawCol["Keep Raw Events + Sort Keys + Bitmap/RLE"]

    Q1 -->|"OLTP / Transactional"| Q2{"Dataset Fits Comfortably in RAM and Needs Zero Encoding Overhead?"}
    Q2 -->|"Yes"| InMem["In-Memory DB (VoltDB, Redis, RAMCloud) or Anti-Caching"]
    Q2 -->|"No"| Q3{"Keys Fit in RAM and NO Range Queries Needed?"}
    Q3 -->|"Yes"| Hash["Log-Structured Hash Index (Bitcask / Riak)"]
    Q3 -->|"No"| Q4{"Write-Heavy vs Read-Heavy / Predictable Latency / Transactional Range Locks?"}
    Q4 -->|"Write-Heavy, Compression Priority"| LSM["LSM-Tree + SSTables (RocksDB, LevelDB, Cassandra, HBase)"]
    Q4 -->|"Read-Heavy, Predictable p99, Strong Tx Locks"| BTree["B-Tree (PostgreSQL, MySQL InnoDB, SQL Server, Oracle)"]
```

*Diagram explanation:* Storage engine selection starts with the workload split (OLTP vs. OLAP). For OLAP, keep raw events in columnar format and layer data cubes only for predictable recurring aggregates. For OLTP, match memory budget, range-query needs, write-vs-read balance, tail-latency sensitivity, and transactional locking semantics to In-Memory, Bitcask, LSM-tree, or B-tree engines.

---

## 2. OLTP Storage Engines: Hash Index vs. LSM-Tree vs. B-Tree vs. In-Memory

*(Compiled from Book pp. 72–90 | PDF pp. 94–112)*

| Dimension | Hash Index (Bitcask) | LSM-Tree (SSTables) | B-Tree | In-Memory DB |
|-----------|----------------------|---------------------|--------|--------------|
| **Physical layout** | Append-only log segments + full in-memory hash map | Sorted immutable SSTables + memtable + WAL | Fixed-size pages (e.g., 4 KB) overwritten in place + WAL | Native RAM data structures (+ optional disk log/snapshot/replication) |
| **Point read speed** | Very fast (`O(1)` RAM + ≤1 seek) | Moderate–fast (memtable → Bloom filter → sparse index → block read) | Very fast (`O(log_b N)`, usually 3–4 pages; upper levels cached) | Fastest (zero disk-format decoding overhead) |
| **Range queries** | **Poor** (must probe every key individually) | Good (merge-scan sorted memtable + SSTables) | **Excellent** (sorted keys; sibling leaf pointers) | Depends on chosen RAM structure (B-tree/skiplist good; hash poor) |
| **Write throughput** | **Very high** (sequential append) | **Very high** (sequential WAL + memtable flush) | Moderate (random page overwrite + WAL + double-write) | **Extremely high** (limited by RAM speed & durability log) |
| **Write amplification** | Low–moderate (compaction rewrites live keys) | Variable (compaction rewrites across tiers/levels; often lower than B-tree) | **High** (≥2x: WAL + tree page + splits + full-page writes) | Low (if async/no disk) to moderate (if append-only WAL) |
| **Space amplification / fragmentation** | Moderate–high until compaction runs | **Low** (no page alignment; dense block compression; LCS lowest) | Higher (half-full split pages, internal page fragmentation) | High cost per GB (RAM expensive) |
| **Tail latency (p99)** | Usually low (except heavy merge bursts) | **Can spike** during background compaction stalls | **Predictable** (no giant background merge storms) | Very low & predictable (watch snapshot/GC pauses) |
| **Dataset > RAM?** | Only *values* can exceed RAM; **all keys must fit in RAM** | **Yes** (only sparse index + Bloom filters + memtable in RAM) | **Yes** (OS/buffer pool caches hot pages) | Only with **anti-caching** (indexes still must fit in RAM) |
| **Crash recovery** | Fast if hash map **snapshots** saved on disk; checksums | Replay unsorted WAL into memtable | Replay WAL (or atomic pointer switch in Copy-on-Write LMDB) | Replay log / load snapshot / failover to replica |
| **Key uniqueness & Tx locks** | One offset per key in newest segment | Key may appear in multiple segments → trickier range locking | **Key exists in exactly one place** → ideal for range locks & serializability | Single in-memory copy (often single-threaded/partitioned, e.g., VoltDB) |
| **Representative systems** | Riak (Bitcask) | LevelDB, RocksDB, Cassandra, HBase, Lucene | PostgreSQL, MySQL InnoDB, Oracle, SQL Server, LMDB (CoW) | VoltDB, MemSQL, TimesTen, RAMCloud, Redis, Couchbase, Memcached (volatile) |

---

## 3. OLTP vs. OLAP Systems

*(Directly grounded in Table 3-1, Book p. 91 | PDF p. 113 & Summary, Book p. 103 | PDF p. 125)*

| Property | OLTP (Transaction Processing) | OLAP (Analytics / Data Warehouse) |
|----------|-------------------------------|-----------------------------------|
| **Primary users** | End users / customers via apps | Internal business analysts (BI) |
| **Read pattern** | Small number of records fetched by key/index | Large scans & aggregates over millions–billions of rows |
| **Columns touched per query** | Often whole row (`SELECT *` common) | Typically 4–5 columns out of 100+ (`SELECT *` rare) |
| **Write pattern** | Random-access, low-latency writes from user actions | Bulk imports (ETL) or event streams |
| **Data meaning** | Latest current state | Historical record of events over time |
| **Typical dataset size** | GBs to TBs | TBs to PBs |
| **Primary bottleneck** | **Disk seek time** | **Disk & memory bandwidth** |
| **Typical storage layout** | Row-oriented (or document-oriented) | Column-oriented |
| **Schema style** | Normalized relational, document, or graph (Ch 2) | Star or snowflake dimensional schema |
| **Materialized views** | Rare (slows frequent writes) | Common (speeds read-heavy aggregates) |
| **Example engines** | PostgreSQL, MySQL, MongoDB, Cassandra | Vertica, Redshift (ParAccel), Teradata, SAP HANA, Presto, Impala, Hive, Drill, Parquet |

---

## 4. Row-Oriented Storage vs. Column-Oriented Storage

*(Compiled from Book pp. 95–102 | PDF pp. 117–124)*

| Dimension | Row-Oriented Storage | Column-Oriented Storage |
|-----------|----------------------|-------------------------|
| **Physical grouping** | All columns of one row stored contiguously | All values of one column stored contiguously |
| **Reading 3 of 100 columns** | Must load & parse all 100 columns from disk | Reads & parses only those 3 column files |
| **Fetching 1 complete row** | Fast (single contiguous read) | Expensive (must read 100 separate column files) |
| **Compression effectiveness** | Moderate (mixed data types inside a row) | **Very high** (homogeneous, repetitive values; bitmap + RLE) |
| **CPU cache & SIMD fit** | Poor for column aggregates (cache polluted by unused fields) | **Excellent** (tight loops, SIMD, vectorized ops on compressed data) |
| **Single-row updates/inserts** | Natural (append or overwrite 1 slot/page) | Hard — solved by buffering writes in memory & bulk-merging (**LSM-tree**) |
| **Secondary indexing model** | Index stores pointers to rows in heap/clustered table | Sort order itself acts as index; replicas can keep **multiple sort orders** (C-Store/Vertica) |
| **Common trap** | Running heavy BI scans directly on prod OLTP | Calling Cassandra/HBase "columnar" — column families store rows together without column compression! |

---

## 5. Star Schema vs. Snowflake Schema

*(Compiled from Book pp. 93–95 | PDF pp. 115–117)*

| Dimension | Star Schema | Snowflake Schema |
|-----------|-------------|------------------|
| **Normalization level** | Denormalized dimensions (flat tables) | Normalized dimensions split into **subdimensions** |
| **Join depth** | Shallow (typically 1 hop from `fact_*` to `dim_*`) | Deeper (multi-hop: `fact_sales → dim_product → dim_category → dim_department`) |
| **Storage duplication** | Higher (e.g., repeated `brand` and `category` strings in `dim_product`) | Lower (brands/categories stored once in lookup tables) |
| **Query simplicity for analysts** | **Higher** (easier to read, write, and generate via BI tools) | Lower (more joins to track) |
| **Industry preference** | **Often preferred** in practice | Used when dimension tables are very large or strict normalization matters |

*(Additional note: Since dimension tables are usually tiny compared to petabyte-scale fact tables — millions vs. trillions of rows — saving string duplication inside dimensions rarely outweighs the analyst ergonomics of flat star schemas.)*

---

## 6. LSM-Tree Compaction: Size-Tiered (STCS) vs. Leveled (LCS)

*(Compiled from Book pp. 79, 84–85 | PDF pp. 101, 106–107)*

| Dimension | Size-Tiered Compaction (STCS) | Leveled Compaction (LCS) |
|-----------|-------------------------------|--------------------------|
| **Organization** | Groups SSTables by similar file size tiers | Splits key range into small fixed-size SSTables across capacity levels (`L0, L1, L2...`) |
| **Key-range overlap** | High (many SSTables may contain the same key) | Low (`L1+` files have **disjoint, non-overlapping** key ranges) |
| **Write amplification** | **Lower** (fewer rewrites of each byte) | **Higher** (data re-compacted more frequently as levels fill) |
| **Read performance** | Potentially slower (must inspect more overlapping SSTables; relies more on Bloom filters) | **Better** (bounded number of files to check per level) |
| **Space amplification (peak disk)** | **Higher** (needs large free space — up to ~50% headroom / ~2× during big merges) | **Lower** (incremental merges keep obsolete duplicates minimal) |
| **Compaction behavior** | Fewer, larger I/O bursts | Smaller, more frequent incremental merges |
| **Typical engines** | HBase, Cassandra (default historically / optional) | LevelDB, RocksDB, Cassandra (optional) |
| **Best fit** | Write-dominated, append/time-series workloads with plenty of disk headroom | Read-sensitive or space-constrained workloads with frequent updates/deletes |

---

## 7. Analytical Query Acceleration: Materialized Views vs. Data Cubes vs. Raw Queries

*(Compiled from Book pp. 101–103 | PDF pp. 123–125)*

| Approach | Query Latency | Ad Hoc Flexibility | Write / Maintenance Cost | Extra Disk Space | Best Fit |
|----------|---------------|--------------------|--------------------------|------------------|----------|
| **Raw Queries (Columnar Scan)** | Moderate (seconds to minutes depending on scan size) | **Maximum** (any filter, grouping, or predicate) | Lowest (just ingest raw events) | Baseline (raw facts compressed) | Exploratory BI, unpredictable analyst questions |
| **Materialized View** | **Very fast** (reads precomputed query output) | Low (serves only the specific defined query shape) | Moderate–high (must refresh/recompute when raw data changes) | Extra copy of result set | Repeated dashboard reports or heavy fixed joins |
| **Data Cube (OLAP Cube)** | **Ultra-fast** (instant lookup of cells & marginal totals) | Low–moderate (flexible *only* across pre-chosen dimensions) | High (grid grows exponentially with dimensions/cardinality) | Can grow very large in high dimensions | Known KPI slicing/dicing (e.g., daily sales by store & category) |

> **Golden Rule (Book p. 103 | PDF p. 125):** Keep raw event data as the source of truth; deploy materialized views and OLAP cubes selectively as derived performance caches rather than replacing raw data.

---

## 8. B-Tree Index Layouts: Heap File vs. Clustered Index vs. Covering Index

*(Compiled from Book pp. 86–87 | PDF pp. 108–109)*

| Layout | What Lives Inside Index Leaf | Extra Lookup Hop? | Disk Footprint | Write Cost |
|--------|------------------------------|-------------------|----------------|------------|
| **Secondary Index → Heap File** | Row pointer/offset in unordered heap | Yes (index → heap) | Lowest (row stored once) | Low (growing row needs update or forwarding pointer) |
| **Clustered Index** | **Full row** inline (e.g., MySQL InnoDB PK) | **No** | Moderate (one per table; secondary indexes store PK) | Moderate (page splits move full rows) |
| **Covering Index (Included Columns)** | Indexed keys + subset of extra columns | **No** (if query only needs included cols) | Higher (duplicates chosen columns) | Higher (updates touch covering index too) |

---

*Next: [05-Interview-Questions.md](05-Interview-Questions.md) — 35 rigorous beginner, intermediate, advanced, and system-design interview questions with detailed reasoning answers.*
