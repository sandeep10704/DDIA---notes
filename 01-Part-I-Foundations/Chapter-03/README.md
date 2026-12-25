# Chapter 3: Storage and Retrieval

> **Source:** *Designing Data-Intensive Applications* by Martin Kleppmann (O'Reilly Media, First Edition, 2017)  
> **Page Range:** Book pp. 69–110 | PDF pp. 91–132 *(Note: References end on Book p. 108 | PDF p. 130; PDF pp. 131–132 / Book pp. 109–110 returned no extractable text — likely blank chapter-end pages.)*  
> **Page Numbering Convention:** `Book p. X | PDF p. Y` (`PDF page = Book page + 22`)

---

## Chapter Overview

Chapter 2 examined data systems from the **application developer's perspective**: how data is modeled and queried. Chapter 3 switches to the **database engine's perspective**: how a database physically lays out bytes on disk and in memory so it can reliably store data and retrieve it efficiently later (Book p. 69 | PDF p. 91).

Even if you never build a storage engine from scratch, understanding these internals lets you pick the right storage engine for your workload and tune it effectively — because a storage engine optimized for low-latency point lookups performs very differently from one built for scanning billions of rows (Book p. 69 | PDF p. 91).

### The Big Picture

Chapter 3 divides database workloads and storage engines into two broad worlds:

1. **Transactional Workloads (OLTP):** User-facing applications issuing high volumes of small, interactive reads and writes by key or index. Two dominant storage engine families dominate here:
   - **Log-structured engines** (append-only, immutable segments merged in the background): Hash Indexes (Bitcask), SSTables, and LSM-Trees (LevelDB, RocksDB, Cassandra, HBase, Lucene).
   - **Page-oriented / update-in-place engines** (fixed-size blocks overwritten on disk): B-Trees (PostgreSQL, MySQL InnoDB, Oracle, SQL Server, and many nonrelational stores).
2. **Analytical Workloads (OLAP / Data Warehousing):** Business-intelligence queries issued at lower volume by analysts, scanning millions to billions of rows while touching only a handful of columns per query. Here, **column-oriented storage**, compression (bitmap + run-length encoding), vectorized execution, sort orders, and materialized aggregates / data cubes replace row-oriented B-trees.

```mermaid
flowchart TD
    Root["Chapter 3: Storage and Retrieval"] --> OLTP["OLTP Storage Engines (Small Lookups and Writes)"]
    Root --> OLAP["OLAP and Data Warehousing (Large Scans and Aggregates)"]

    OLTP --> LogStruct["Log-Structured (Append-Only)"]
    OLTP --> PageOri["Page-Oriented (Update-in-Place)"]
    OLTP --> OtherIdx["Other Indexes and In-Memory DBs"]

    LogStruct --> HashIdx["Hash Indexes (Bitcask)"]
    LogStruct --> LSM["SSTables and LSM-Trees"]
    PageOri --> BTree["B-Trees (Pages, WAL, Latches)"]
    OtherIdx --> SecIdx["Secondary, Clustered, Covering, Multi-Column, R-Trees, Fuzzy"]
    OtherIdx --> InMem["In-Memory DBs and Anti-Caching"]

    OLAP --> DW["ETL and Data Warehouse"]
    OLAP --> Schemas["Star and Snowflake Schemas"]
    OLAP --> ColStore["Column-Oriented Storage"]
    ColStore --> Comp["Bitmap and RLE Compression, Vectorized Processing"]
    ColStore --> SortW["Sort Orders, Projections, LSM Writes"]
    ColStore --> Cubes["Materialized Views and OLAP Data Cubes"]
```

*Diagram explanation:* This taxonomy maps Chapter 3's two workload pillars (OLTP and OLAP) to their underlying physical storage techniques. Log-structured engines and B-trees serve OLTP point operations differently, while specialized indexes and in-memory layouts extend OLTP flexibility. OLAP replaces row-oriented access with dimensional schemas (star/snowflake) and columnar storage engineered for high-bandwidth scans and aggregation.

---

## Files in This Chapter

| File | Topics Covered | Source Pages |
|------|----------------|--------------|
| [01-Data-Structures-That-Power-Your-Database.md](01-Data-Structures-That-Power-Your-Database.md) | Append-only log, hash indexes (Bitcask), compaction & tombstones, SSTables, memtable, LSM-trees, Bloom filters, STCS vs. LCS, B-trees, depth math, WAL, latches, copy-on-write, B-tree vs. LSM-tree, write/read/space amplification, secondary/clustered/covering/concatenated/spatial/full-text indexes, in-memory DBs & anti-caching | Book pp. 69–90 \| PDF pp. 91–112 |
| [02-Transaction-Processing-or-Analytics.md](02-Transaction-Processing-or-Analytics.md) | Meaning of "transaction," OLTP vs. OLAP characteristics (Table 3-1), data warehousing, ETL pipeline, divergence of engines, star schemas, snowflake schemas, fact vs. dimension tables, wide tables | Book pp. 90–95 \| PDF pp. 112–117 |
| [03-Column-Oriented-Storage.md](03-Column-Oriented-Storage.md) | Column layout vs. row layout, Parquet/Dremel, bitmap encoding & RLE, bitwise AND/OR filtering, Cassandra/HBase column families distinction, vectorized processing & SIMD, sort order in column storage, C-Store/Vertica multiple sort orders, LSM writes for column stores, materialized views & OLAP data cubes | Book pp. 95–104 \| PDF pp. 117–126 |
| [04-Tradeoffs-and-Comparisons.md](04-Tradeoffs-and-Comparisons.md) | Side-by-side comparison matrices: Hash vs. LSM-Tree vs. B-Tree vs. In-Memory; OLTP vs. OLAP; Row vs. Column storage; Star vs. Snowflake schema; STCS vs. LCS; Materialized Views vs. Data Cubes vs. Raw Queries | Book pp. 69–104 \| PDF pp. 91–126 |
| [05-Interview-Questions.md](05-Interview-Questions.md) | 10 beginner, 10 intermediate, 10 advanced, and 5 scenario-based system design questions with detailed reasoning answers | Full chapter |
| [06-Revision-Notes.md](06-Revision-Notes.md) | High-density cheat sheet, key formulas, core trade-offs, pitfalls, real-world systems map, and quick-recall checklist | Full chapter |

---

## Core Takeaways at a Glance

- **Fundamental Index Trade-off:** Every index is derived metadata that accelerates reads, but slows down writes because every write must also update the index (Book p. 71 | PDF p. 93).
- **Sequential vs. Random I/O:** Log-structured engines convert random logical updates into sequential physical appends, yielding higher write throughput on HDDs and lower write amplification/fragmentation on SSDs (Book pp. 75, 84 | PDF pp. 97, 106).
- **Rule of Thumb (LSM vs. B-Tree):** LSM-trees are typically faster for writes; B-trees are typically faster for reads — with more predictable tail latency and simpler transactional range locking because each key lives in a single place (Book pp. 83–85 | PDF pp. 105–107).
- **OLTP vs. OLAP Bottleneck:** OLTP is usually bottlenecked by **disk seek time** (fetching small scattered records); OLAP is usually bottlenecked by **disk and memory bandwidth** (scanning and aggregating millions of rows across a few columns) (Book p. 103 | PDF p. 125).
- **Why In-Memory DBs Are Fast:** Not primarily because they skip disk reads (the OS page cache already keeps hot blocks in RAM), but because they avoid translating in-memory data structures into serialized disk formats (Book p. 89 | PDF p. 111).
- **Notation Used in These Notes:** All concepts directly from Kleppmann cite `Book p. X | PDF p. Y`. Extra derivations, complexity tables, or code snippets are explicitly labeled **`Additional explanation`** or **`Additional implementation example — not in book`**.

---

## Prerequisites & Connections to Other Chapters

- **Chapter 1** (Book pp. 3–26): Tail latency percentiles explain why LSM compaction stalls hurt p99 response times (referenced on Book p. 85 | PDF p. 107).
- **Chapter 2** (Book pp. 27–68): Foreign keys and relational/document models motivate secondary indexes and wide-row/document storage (Book pp. 85, 96 | PDF pp. 107, 118).
- **Chapter 4** (Book pp. 111–146): Binary encoding efficiency underpins compact on-disk segments and columnar compression.
- **Chapter 7** ([Transactions](../../02-Part-II-Distributed-Data/Chapter-07/README.md), Book pp. 221–272): Copy-on-write B-trees connect to snapshot isolation, and B-tree single-location keys simplify range locks for serializability (Book pp. 82, 85 | PDF pp. 104, 107).
- **Chapter 10** ([Batch Processing](../../03-Part-III-Derived-Data/Chapter-10/README.md), Book pp. 389–438): Contrasts interactive OLTP with periodic batch processing and ETL pipelines (Book p. 90 | PDF p. 112).
- **Also related:** **Previous:** [Chapter 2 — Data Models and Query Languages](../Chapter-02/README.md) · **Next:** [Chapter 4 — Encoding and Evolution](../Chapter-04/README.md) · [Ch 5 — Replication](../../02-Part-II-Distributed-Data/Chapter-05/README.md) (WAL/SSTable log shipping) · [Ch 6 — Partitioning](../../02-Part-II-Distributed-Data/Chapter-06/README.md) (key-range partitions & secondary indexes)

---

*Last updated from direct reading of PDF pp. 91–132. Original PDF remains unmodified.*
