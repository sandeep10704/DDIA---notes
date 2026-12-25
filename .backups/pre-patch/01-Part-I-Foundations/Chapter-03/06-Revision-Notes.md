# 06 — Quick Revision Notes (Chapter 3 Cheat Sheet)

> **Source:** *Designing Data-Intensive Applications*, Chapter 3: Storage and Retrieval (Book pp. 69–110 | PDF pp. 91–132)  
> **Use this file for:** Last-minute interview prep, spaced repetition, and rapid mental refresh.

---

## 1. The 60-Second Mental Model

- **Two workload worlds:** **OLTP** (interactive point lookups/writes; bottleneck = **disk seek time**) vs. **OLAP** (wide analytical scans/aggregates; bottleneck = **disk & memory bandwidth**) (Book p. 103 | PDF p. 125).
- **Two OLTP engine families:**
  1. **Log-structured (append-only, immutable segments):** Bitcask, SSTables, LSM-trees (LevelDB, RocksDB, Cassandra, HBase, Lucene).
  2. **Page-oriented (update-in-place fixed-size pages):** B-trees (PostgreSQL, MySQL InnoDB, Oracle, SQL Server, LMDB).
- **One OLAP engine paradigm:** **Column-oriented storage** + compression (bitmap + RLE) + sort order + vectorized SIMD execution + LSM-style bulk writes (+ optional materialized views / OLAP cubes).
- **Universal law of indexing:** Every index speeds up reads, **and slows down writes** (Book p. 71 | PDF p. 93).

---

## 2. Core Concepts Rapid-Fire

| Term | One-Line Definition | Citation |
|------|---------------------|----------|
| **Log** | Append-only sequence of records (usually binary, not necessarily human-readable) | p. 71 \| PDF 93 |
| **Compaction** | Removing duplicate keys in a log segment, keeping only the latest update | p. 73 \| PDF 95 |
| **Tombstone** | Special deletion marker appended to an immutable log so merges drop older values | p. 74 \| PDF 96 |
| **Bitcask** | Hash index in RAM (`key → byte offset`) over append-only segments; keys must fit in RAM, no range queries | pp. 72–75 \| PDF 94–97 |
| **SSTable** | Sorted String Table: immutable segment sorted by key, each key at most once; sparse index + block compression | pp. 76–77 \| PDF 98–99 |
| **Memtable** | In-memory balanced tree (red-black / AVL) buffering unsorted writes before flushing to SSTable; backed by WAL | p. 78 \| PDF 100 |
| **Bloom filter** | Compact probabilistic bit array; 0% false negatives ("definitely not in SSTable"), small false-positive rate | p. 79 \| PDF 101 |
| **STCS vs. LCS** | Size-tiered (merge similar sizes; lower write amp, ~2× space) vs. Leveled (disjoint ranges per level; less space, faster reads) | p. 79 \| PDF 101 |
| **B-Tree** | Balanced tree of fixed-size pages (typically 4 KB); branching factor `b` in hundreds; `O(log_b N)` depth | pp. 80–81 \| PDF 102–103 |
| **WAL (redo log)** | Append-only log recording B-tree changes *before* applying to pages; prevents crash corruption/orphan pages | p. 82 \| PDF 104 |
| **Latch** | Lightweight lock protecting internal B-tree page structures during concurrent access | p. 82 \| PDF 104 |
| **Copy-on-write (CoW)** | Write modified B-tree pages + ancestors to new locations instead of overwriting + WAL (e.g., LMDB) | p. 82 \| PDF 104 |
| **Write amplification** | One logical DB write causing multiple physical disk writes over time (≥2× in B-trees; compaction in LSM) | p. 84 \| PDF 106 |
| **Heap file** | Unordered row storage referenced by index pointers; moving a growing row needs updates or forwarding pointer | p. 86 \| PDF 108 |
| **Clustered / Covering** | Clustered: full row stored inside index (InnoDB PK). Covering: *some* extra columns included to avoid heap hop | pp. 86–87 \| PDF 108–109 |
| **Concatenated index** | Multi-column sorted key like `(lastname, firstname)`; useless for querying `firstname` alone | p. 87 \| PDF 109 |
| **R-tree / GiST** | Multi-dimensional spatial index for bounding-box queries (alt: space-filling curve → 1D B-tree) | p. 87 \| PDF 109 |
| **Levenshtein automaton** | FSA used by Lucene for fast fuzzy edit-distance search over sorted term dictionaries | p. 88 \| PDF 110 |
| **Anti-caching** | Evicting LRU *records* (not OS pages) to disk when in-memory DB exceeds RAM; indexes remain in RAM | p. 89 \| PDF 111 |
| **ETL** | Extract–Transform–Load pipeline copying & reshaping OLTP data into a read-only data warehouse | p. 92 \| PDF 114 |
| **Star / Snowflake** | Central event **fact table** + **dimension tables**; snowflake further normalizes dimensions into subdimensions | pp. 93–95 \| PDF 115–117 |
| **Bitmap + RLE** | One bitmap per distinct value (1 bit/row) compressed with run-length encoding; filter via bitwise `AND`/`OR` | pp. 98–99 \| PDF 120–121 |
| **Vectorized processing** | Tight branch-free loops + SIMD directly over L1-cache-sized compressed column chunks | p. 99 \| PDF 121 |
| **C-Store / Vertica** | Columnar DB storing redundant replicas sorted in **different orders** (no pointers like secondary indexes) | p. 100 \| PDF 122 |
| **Materialized view** | Precomputed query result persisted on disk (vs. virtual view); speeds reads, slows writes | p. 101 \| PDF 123 |
| **Data / OLAP cube** | Multi-dimensional grid of precomputed aggregates; blazing fast for fixed axes, inflexible for ad hoc queries | pp. 102–103 \| PDF 124–125 |

---

## 3. Must-Know Numbers & Formulas

- **B-tree capacity (Book p. 81 | PDF p. 103):**
  - `Capacity = b^L × PageSize`
  - **4 levels**, **branching factor `b = 500`**, **4 KB pages** → `500^4 × 4 KB = 6.25 × 10^10 × 4,096 B = 256 TB` (decimal; `~232.8 TiB` binary).
  - Real-world B-trees are almost always **3–4 levels deep**.
- **Bloom filter false positive rate *(Additional math)*:**
  - `p ≈ (1 - e^(-kn/m))^k`, optimal `k = (m/n) ln 2`. At 10 bits/key (`k ≈ 7`), `p < 1%`!
- **B-tree minimum write amplification:** **≥ 2×** (WAL + tree page, plus splits, full-page writes, and double-write buffers).
- **Typical analytical query width:** **4–5 columns** read out of **100+ columns** in a fact table (Book p. 95 | PDF p. 117).
- **Page size convention:** Traditionally **4 KB** for B-trees; multi-MB immutable segments for log-structured engines (Book p. 80 | PDF p. 102).

---

## 4. Classic Exam & Interview Traps (Don't Fall For These!)

1. **"Cassandra and HBase are column-oriented databases."** → **FALSE.** Their Bigtable-style *column families* store all columns of a row together without column compression (Book p. 99 | PDF p. 121).
2. **"In-memory DBs are fast mainly because they avoid disk reads."** → **FALSE.** OS page caches keep hot disk blocks in RAM; the real win is **avoiding disk-format encoding/decoding** (Book p. 89 | PDF p. 111).
3. **"Sorting each column separately in a column store speeds up queries."** → **CATASTROPHIC.** Destroys row correspondence! Always sort entire rows together across all columns (Book p. 100 | PDF p. 122).
4. **"LSM-trees have zero write amplification."** → **FALSE.** Compaction rewrites data repeatedly across levels/tiers; they *often* have lower write amp and better sequential throughput than B-trees, not zero (Book p. 84 | PDF p. 106).
5. **"SSTable engines automatically throttle writes when compaction falls behind."** → **FALSE (typically).** Unmonitored write bursts can fill the disk and crater read speed (Book p. 85 | PDF p. 107).
6. **"Transaction in OLTP means ACID."** → **NOT NECESSARILY.** Here it simply means interactive low-latency read/write units, vs. batch processing (Book p. 90 | PDF p. 112).
7. **"A `(a, b)` index speeds up `WHERE b = 5`."** → **FALSE.** Only leading prefixes (`a`, or `(a, b)`) work (Book p. 87 | PDF p. 109).
8. **"Data cubes replace raw data."** → **FALSE.** Cubes lose flexibility for unanticipated filters/dimensions; keep raw events and use cubes as targeted caches (Book p. 103 | PDF p. 125).

---

## 5. Real-World Systems Quick Map

| System | Storage / Indexing Category in Chapter 3 |
|--------|------------------------------------------|
| **Riak (Bitcask)** | Log-structured hash index (keys in RAM, snapshots on disk) |
| **LevelDB / RocksDB** | LSM-tree + SSTables + **Leveled Compaction (LCS)** |
| **Apache Cassandra** | Bigtable column families (NOT columnar!) + LSM-tree (**STCS** & **LCS**) |
| **Apache HBase** | Bigtable column families (NOT columnar!) + LSM-tree (**STCS**) |
| **Apache Lucene (ES / Solr)** | SSTable-like term dictionary + FSA + **Levenshtein automaton** |
| **PostgreSQL** | B-tree (update-in-place + WAL) + GiST / **PostGIS R-trees** |
| **MySQL InnoDB** | B-tree (**clustered PK**, secondary indexes hold PK) + double-write buffer |
| **LMDB** | **Copy-on-write (CoW)** B-tree (no WAL overwrite) |
| **VoltDB / MemSQL / TimesTen** | Durable in-memory relational DBs |
| **RAMCloud** | Log-structured KV store (both in RAM and on disk) |
| **Redis / Couchbase** | In-memory (weak/async durability by default; rich RAM data structures) |
| **Memcached** | Volatile in-memory cache only |
| **Vertica / C-Store** | Column-oriented DW, multiple sort orders, LSM writes |
| **Redshift (ParAccel) / Teradata / SAP HANA** | Commercial data warehouses (HANA/SQL Server run dual OLTP+OLAP engines) |
| **Hive / Spark SQL / Impala / Presto / Tajo / Drill** | Open-source SQL-on-Hadoop / Dremel-inspired engines |
| **Apache Parquet** | Column-oriented file format supporting **nested documents** (Dremel-based) |

---

## 6. Self-Test Checklist

Before moving to Chapter 4, verify you can explain from memory:
- [ ] Why append-only logs beat in-place overwrites (3 reasons: sequential I/O, simpler concurrency/crash recovery, no fragmentation).
- [ ] Bitcask lifecycle: append → segment → compact → merge → tombstone → snapshot → checksum.
- [ ] Full LSM-tree read and write path (WAL + memtable + immutable SSTables + Bloom filter + sparse index + compressed blocks).
- [ ] Why STCS vs. LCS trade off write amp, read amp, and space amp.
- [ ] B-tree split mechanics, WAL crash safety, latches, CoW alternative, and `500^4 × 4 KB = 256 TB`.
- [ ] B-tree vs. LSM-tree: writes, reads, tail latency, compaction pile-up, single-location range locks.
- [ ] Secondary indexes (postings list vs. composite unique key), heap vs. clustered vs. covering, concatenated vs. R-tree vs. Levenshtein automaton.
- [ ] Why OLTP and OLAP diverge; Table 3-1; ETL pipeline; star vs. snowflake schemas.
- [ ] Columnar storage: bitmap + RLE + bitwise AND/OR + SIMD vectorized execution + sort order compression + multiple sort orders + LSM writes.
- [ ] Materialized views vs. virtual views vs. OLAP data cubes (and why raw data stays king).

---

*End of Chapter 3 Notes — Proceed to Chapter 4: Encoding and Evolution.*
