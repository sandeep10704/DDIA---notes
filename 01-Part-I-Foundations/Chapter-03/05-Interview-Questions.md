# 05 — Interview Questions & Detailed Answers

> **Coverage:** 10 Beginner · 10 Intermediate · 10 Advanced · 5 Scenario-Based System Design Questions (35 total)  
> **Source Alignment:** Chapter 3 (Book pp. 69–110 | PDF pp. 91–132). Items expanding beyond the text are noted.

---

## Part A — Beginner Questions (1–10)

### Q1. What is a database "index," and what is the fundamental trade-off of adding one?
**Answer:**  
An index is an auxiliary data structure derived from the primary data that acts as a signpost so the database can locate records without scanning the entire dataset (Book p. 71 | PDF p. 93). Adding or removing an index never changes the logical data — only performance.  
**Trade-off:** Well-chosen indexes speed up **read queries**, **but every index slows down writes**, because the database must update the index every time data is inserted, updated, or deleted (Book p. 71 | PDF p. 93). That is why databases do not automatically index everything; engineers choose indexes manually to match query patterns.

### Q2. Why is appending to a log file fast, and what makes the toy Bash `db_get` slow?
**Answer:**  
Appending (`db_set`) adds bytes strictly at the end of a file — `O(1)` sequential I/O with no searching or shifting of existing bytes (Book pp. 70–71 | PDF pp. 92–93). By contrast, `db_get` runs `grep` across the entire file from start to finish and picks the last matching line (`tail -n 1`), giving **`O(n)`** read complexity: doubling the database doubles lookup time.

### Q3. How does a Bitcask-style hash index work, and what are its two main limitations?
**Answer:**  
It stores an **in-memory hash map** mapping every key to the **byte offset** of its latest record inside append-only log segments on disk (Book p. 72 | PDF p. 94). Reads take one hash lookup (`O(1)`) plus at most one disk seek (zero if cached by the OS).  
**Two main limitations (Book p. 75 | PDF p. 97):**
1. **All keys must fit in RAM** (on-disk hash maps suffer random I/O, costly resizing, and collision overhead).
2. **Range queries are inefficient** — keys are unordered, so scanning `kitty00000..kitty99999` requires looking up every key individually.

### Q4. How do log-structured databases delete keys if segment files are immutable?
**Answer:**  
They cannot erase bytes from the middle of an immutable file. Instead, deleting a key appends a special deletion marker called a **tombstone** (Book p. 74 | PDF p. 96). When background compaction merges segments, encountering a tombstone tells the merger to discard all older versions of that key.

### Q5. What is an SSTable, and how does it differ from an unsorted log segment?
**Answer:**  
A **Sorted String Table (SSTable)** is a segment file whose key-value pairs are **sorted by key**, with each key appearing at most once in a compacted segment (Book p. 76 | PDF p. 98). Unlike unsorted segments, SSTables allow (1) memory-bounded mergesort-style compaction, (2) a **sparse in-memory index** (one key per few KB instead of *all* keys), and (3) **block compression** of records between sparse index points (Book pp. 76–77 | PDF pp. 98–99).

### Q6. What is a memtable, and why does an LSM-tree also need a log on disk?
**Answer:**  
Because incoming writes arrive in random key order, an LSM-tree inserts them into an in-memory balanced search tree (red-black or AVL tree) called the **memtable** (Book p. 78 | PDF p. 100). Once full (a few MB), it flushes sequentially to disk as a sorted SSTable. Because the memtable lives in volatile RAM, a crash before flushing would lose recent writes; therefore, every write is also appended immediately to an **unsorted recovery log (WAL) on disk** so the memtable can be reconstructed on restart (Book p. 78 | PDF p. 100).

### Q7. Why do LSM-trees use Bloom filters?
**Answer:**  
Checking whether a **nonexistent key** exists is the worst-case read in an LSM-tree: the engine must check the memtable and every SSTable down to the oldest one (Book p. 79 | PDF p. 101). A **Bloom filter** is a tiny in-memory probabilistic set per SSTable that answers *"definitely NOT present"* (0% false negatives) or *"MAYBE present"* (small false-positive rate). When it says "no," the engine completely skips reading that SSTable from disk.

### Q8. How is a B-tree physically different from an SSTable/LSM-tree?
**Answer:**  
Both keep keys sorted, but **LSM-trees** write variable-size multi-MB segments **sequentially** and never overwrite them, whereas **B-trees** break the database into **fixed-size blocks/pages** (typically **4 KB**) and read/write/overwrite one page at a time in place (Book p. 80 | PDF p. 102).

### Q9. What is the difference between OLTP and OLAP workloads?
**Answer:**  
**OLTP (Online Transaction Processing)** serves end users with high volumes of low-latency, random-access reads/writes touching a few records by key; it stores the **latest state** and is bottlenecked by **disk seek time** (Book pp. 90–91, 103 | PDF pp. 112–113, 125).  
**OLAP (Online Analytic Processing)** serves internal analysts with fewer, heavier queries scanning millions/billions of rows across a few columns to compute aggregates; it stores **historical events** and is bottlenecked by **disk and memory bandwidth**.

### Q10. Why is a column-oriented database faster than a row-oriented database for analytics?
**Answer:**  
Fact tables often have 100+ columns, yet analytical queries usually access only 4–5 of them (Book p. 95 | PDF p. 117). Row-oriented engines must load and parse *every* column of every matching row from disk. Column-oriented engines store each column separately, so queries read and parse **only the columns they actually need** — and homogeneous column values compress dramatically better (Book pp. 96–98 | PDF pp. 118–120).

---

## Part B — Intermediate Questions (11–20)

### Q11. How does background compaction & merging happen without blocking live reads and writes?
**Answer:**  
When an active segment reaches its size limit, it is frozen and a new active segment accepts incoming writes (Book p. 73 | PDF p. 95). A background thread compacts and merges frozen segments into a brand-new segment file. During the merge, live reads still consult the old segments' hash maps/indexes and new writes append to the active segment. Once the merged file is fully written and synced, incoming read requests atomically switch to the new segment, and the obsolete files are deleted (Book pp. 73–74 | PDF pp. 95–96).

### Q12. How do Bitcask-style engines handle crash recovery and partial writes?
**Answer:**  
Two mechanisms work together (Book pp. 74–75 | PDF pp. 96–97):
- **Hash map snapshots:** Because in-memory hash maps vanish on restart, Bitcask writes periodic snapshots of each segment's hash map to disk so startup reloads quickly instead of rescanning gigabytes of logs.
- **Checksums:** Every record includes a checksum. If power fails mid-append leaving a truncated/corrupted trailing record, recovery verifies checksums and ignores the corrupted portion.

### Q13. Why does a 4-level B-tree rarely exceed 3–4 levels even for huge databases?
**Answer:**  
Because B-trees have a very high **branching factor `b`** (typically hundreds of child pointers per page), depth grows logarithmically as `O(log_b N)`. Using Kleppmann's calculation (Book p. 81 | PDF p. 103): with 4 KB pages and branching factor **500**, a **4-level tree** holds `500^4 = 62.5 billion` leaf pages × `4 KB` = **256 TB** (decimal; `~232.8 TiB` binary). Upper levels typically fit in RAM, so lookups hit disk for only 1–2 pages.

### Q14. What is a Write-Ahead Log (WAL) in a B-tree, and what exact corruption bug does it prevent?
**Answer:**  
Inserting into a full B-tree page splits it into **two half-full pages** and updates the **parent page** to reference the new boundary — requiring multiple separate page writes (Book pp. 81–82 | PDF pp. 103–104). A crash mid-split leaves the index corrupted with **orphan pages** unreachable from the root. Writing every modification to an append-only **WAL (redo log)** *before* touching any tree pages guarantees recovery can replay unfinished modifications to restore a consistent tree (Book p. 82 | PDF p. 104).

### Q15. Explain the difference between a secondary index pointing to a heap file, a clustered index, and a covering index.
**Answer:**  
- **Heap file:** Secondary index leaf stores a pointer to the row inside an unordered heap file. Avoids duplicating row data across indexes, but adds an extra I/O hop; if an updated row grows larger, it must move and either update all indexes or leave a **forwarding pointer** (Book p. 86 | PDF p. 108).
- **Clustered index:** Stores the **entire row directly inside the index** (e.g., MySQL InnoDB primary key), eliminating the heap hop at the cost of extra overhead (only one physical order per table; InnoDB secondary indexes store the PK).
- **Covering index:** Stores a *subset* of extra columns inside the index so queries touching only those columns are answered solely from the index ("covered"), trading extra storage and write overhead for faster reads (Book pp. 86–87 | PDF pp. 108–109).

### Q16. Why can a concatenated index on `(lastname, firstname)` NOT efficiently answer `WHERE firstname = 'Alice'`?
**Answer:**  
A concatenated index concatenates columns into a **single ordered key**, analogous to a paper phone book sorted by last name first, then first name (Book p. 87 | PDF p. 109). All `'Smith'` entries are contiguous, and all `'Smith, Alice'` entries are contiguous within `'Smith'`, **but `'Alice'` entries are scattered across every last name**. Only queries constraining a leading prefix of the key can use binary/tree search; filtering solely on `firstname` falls back to scanning the index or table.

### Q17. Why are Cassandra and HBase NOT true column-oriented databases?
**Answer:**  
Although they inherit Bigtable's term *"column families,"* within each column family they store **all columns of a row together** along with the row key and do **not** apply column compression (Book p. 99 sidebar | PDF p. 121). True columnar databases (Vertica, Redshift, Parquet) store values of each column contiguously across rows and compress them with techniques like bitmap encoding and RLE.

### Q18. How does ETL justify having a separate data warehouse instead of querying OLTP replicas?
**Answer:**  
Three reasons (Book p. 92 | PDF p. 114):
1. Large organizations have dozens of independent OLTP systems (web, POS, inventory, HR) that analysts need **combined** in one unified view.
2. Heavy analytical scans contend with customer traffic on OLTP machines.
3. Most importantly, OLTP storage engines (row-oriented B-trees) are poorly suited to wide analytical scans. **ETL (Extract–Transform–Load)** reshapes and cleans data into dimensional schemas loaded into a warehouse whose **storage engine itself** is optimized for analytics.

### Q19. Contrast a star schema and a snowflake schema. Why is the star schema often preferred?
**Answer:**  
Both place a central event-level **fact table** surrounded by **dimension tables** (who, what, where, when, how, why) (Book pp. 93–95 | PDF pp. 115–117). A **snowflake schema** further normalizes dimensions into subdimensions (e.g., `dim_product` referencing separate `dim_brand` and `dim_category` tables), reducing duplicate strings. However, **star schemas are often preferred** because flat dimensions require fewer joins and are simpler for analysts and BI tools to query (and dimension tables are much smaller than petabyte-scale fact tables anyway).

### Q20. What is the counterintuitive reason in-memory databases outperform disk-based databases?
**Answer:**  
Most engineers assume it's *"avoiding disk reads."* Kleppmann emphasizes that disk-based DBs already serve hot datasets from RAM via the **OS page cache** (Book p. 89 | PDF p. 111). In-memory DBs are primarily faster because they **avoid the CPU overhead of encoding and decoding in-memory data structures into formats suitable for disk storage**. As a bonus, they easily support complex native structures (like Redis sets and priority queues).

---

## Part C — Advanced Questions (21–30)

### Q21. Compare Size-Tiered Compaction (STCS) and Leveled Compaction (LCS) in terms of write, read, and space amplification.
**Answer:**  
- **STCS** merges similarly sized SSTables together into larger tiers.
  - *Write amp:* **Lower** (bytes rewritten fewer times).
  - *Read amp:* **Higher** (overlapping key ranges across many SSTables).
  - *Space amp:* **Higher** (up to ~2× peak disk during compaction of the largest tier).
- **LCS** partitions older data into levels of fixed-size SSTables with **disjoint, non-overlapping key ranges** per level (`L1+`).
  - *Write amp:* **Higher** (incremental merges repeatedly push data down through levels).
  - *Read amp:* **Lower** (at most one file per level can contain a key in `L1+`).
  - *Space amp:* **Lower** (far fewer duplicate obsolete records).
(Book pp. 79, 84 | PDF pp. 101, 106; amplification framing is *additional explanation* anchored to Ref [23].)

### Q22. Explain write amplification in B-trees vs. LSM-trees, and why SSDs still benefit from LSM-trees despite fast random reads.
**Answer:**  
**Write amplification** is one logical database write resulting in multiple physical disk writes over time (Book p. 84 | PDF p. 106).
- **B-trees** write data **at least twice** (WAL + modified page), plus split pages, writing an entire 4 KB page even for a few changed bytes, and often double-write buffers (e.g., InnoDB) to guard against torn pages during power loss.
- **LSM-trees** also amplify writes via repeated background compaction, *but* they write compact SSTables sequentially without page-alignment padding — frequently producing lower overall write amplification and higher write throughput.
- **Why SSDs still care:** Even though SSD firmware internally uses log-structured flash translation layers (reducing the random-vs-sequential speed gap), flash cells have **finite erase/program cycles** and must erase large blocks on overwrite. Lower write amplification and tighter compression extend SSD lifespan and preserve bandwidth (Book pp. 82, 84 | PDF pp. 104, 106).

### Q23. Why do LSM-trees suffer worse tail latency (p99/p99.9) than B-trees, and what operational failure mode can occur under sustained heavy writes?
**Answer:**  
In an LSM-tree, foreground writes (WAL + memtable flush) and background compaction **compete for the same finite disk I/O bandwidth** (Book p. 85 | PDF p. 107). A large compaction can stall or slow ongoing queries, causing sharp **tail latency spikes** at high percentiles even when average latency looks great.  
**Failure mode:** Because SSTable engines typically **do not throttle incoming writes**, if write volume persistently exceeds the remaining bandwidth left for compaction, unmerged SSTables accumulate indefinitely — eventually **exhausting disk space** and severely degrading read latency because reads must inspect ever more segments (Book p. 85 | PDF p. 107). Explicit monitoring of compaction lag is essential.

### Q24. Trace what happens if a transaction needs a serializable range lock on `user_id BETWEEN 100 AND 200` in a B-tree versus an LSM-tree with a memtable and 4 SSTables.
**Answer:**  
- **In a B-tree**, each key exists in **exactly one location** (`Book p. 85 | PDF p. 107`). The engine traverses to the leaf page(s) covering `[100, 200]` and attaches an **index-range lock** (Ch 7) directly to those pages/keys. Any concurrent insert of `user_id = 150` must visit that exact same leaf page and immediately encounters the lock—preventing phantoms cleanly.
- **In an LSM-tree**, keys in `[100, 200]` can be scattered across the **memtable and all 4 SSTables** (including older overwritten versions and tombstones), while a brand-new insert `150` lands purely in the memtable without touching existing SSTables. Enforcing a range lock therefore cannot attach to a single page; the engine must maintain a separate logical predicate/range-lock structure (or coordinate with MVCC/SSI tracking) decoupled from physical segment layout.

### Q25. How do Copy-on-Write (CoW) B-trees (like LMDB) eliminate the WAL and help concurrency?
**Answer:**  
Instead of overwriting pages in place (requiring a WAL for crash atomicity and latches for concurrent reads), a CoW B-tree writes every modified page to a **brand-new disk location** and writes new versions of ancestor pages all the way up to a new root pointing to the updated subtree (Book p. 82 | PDF p. 104). The old root and tree remain completely untouched until the root pointer switches atomically. This provides crash safety without a redo log and enables lock-free concurrent readers observing a consistent snapshot (snapshot isolation, Chapter 7).

### Q26. Why can't standard 1D B-trees or LSM-trees efficiently answer 2D geospatial bounding-box queries, and what are the two main solutions?
**Answer:**  
A 1D sorted index orders keys lexicographically by one axis first (e.g., `latitude`). A range query on `latitude` works, *but* within that latitude band, `longitude` values are unordered — just like `firstname` inside a `(lastname, firstname)` index.  
**Two solutions (Book p. 87 | PDF p. 109):**
1. **Space-filling curves** (e.g., Z-order / Hilbert curve) that map 2D coordinates into a 1D integer preserving spatial locality, indexed by a standard B-tree.
2. **Multi-dimensional spatial trees** such as **R-trees** (e.g., **PostGIS** built on PostgreSQL's **GiST** framework), which group nearby rectangles hierarchically.

### Q27. How does Lucene implement fast fuzzy full-text search (edit distance queries)?
**Answer:**  
Lucene stores its sorted term dictionary (mapping words to postings lists of document IDs) in SSTable-like immutable files merged in the background (Book p. 79 | PDF p. 101). To support **fuzzy queries** (e.g., edit distance 1 = one insertion, deletion, or substitution), Lucene keeps an **in-memory finite state automaton (FSA)** over term characters (like a trie) and transforms the query word into a **Levenshtein automaton**, intersecting the two automata to jump directly to matching dictionary entries without scanning all terms (Book p. 88 | PDF p. 110).

### Q28. How do bitmap encoding, RLE, sort order, and vectorized processing combine to maximize analytical scan speed?
**Answer:**  
1. **Sort order** places identical values of the primary sort key into **huge contiguous runs** (Book p. 100 | PDF p. 122).
2. **Bitmap + RLE encoding** shrinks sparse `n`-value bitmaps down to kilobytes even for billions of rows (Book pp. 98, 100 | PDF pp. 120, 122).
3. **Bitwise `AND`/`OR`** evaluates `WHERE` predicates directly on aligned bitmaps without decoding rows (Book pp. 98–99 | PDF pp. 120–121).
4. **Vectorized processing & SIMD** load compressed chunks straight into **L1 CPU cache**, running branch-free tight loops directly over compressed blocks — maximizing memory-to-CPU bandwidth and avoiding pipeline bubbles (Book p. 99 | PDF p. 121).

### Q29. Why can't you sort each column independently in a column store, and how do C-Store/Vertica support conflicting query sort orders?
**Answer:**  
Sorting columns independently destroys **row correspondence** — entry #23 in `date_key` would no longer belong to entry #23 in `quantity` (Book pp. 97, 100 | PDF pp. 119, 122). You must always sort entire rows consistently across all columns.  
To serve multiple conflicting query patterns (e.g., slicing by `date_key` vs. slicing by `product_sk`), **C-Store and Vertica** exploit replication: since data is replicated across machines for fault tolerance anyway, they store **redundant copies sorted in different orders** (Book p. 100 | PDF p. 122).

### Q30. Explain anti-caching vs. OS virtual-memory swapping for in-memory databases larger than RAM.
**Answer:**  
If an in-memory database relies on OS swapping when data exceeds RAM, the OS evicts fixed-size memory **pages** indiscriminately — mixing hot and cold records on the same page and causing thrashing. **Anti-caching** operates inside the DB at **record granularity**, evicting the least recently used (LRU) *records* to disk and faulting them back on demand, while keeping **indexes entirely in RAM** (similar to Bitcask) (Book p. 89 | PDF p. 111).

---

## Part D — Scenario-Based System Design Questions (31–35)

### Q31. Design the storage engine for a high-ingest IoT metrics service (1M writes/sec of `(device_id, timestamp, temp)`), mostly querying the last 1 hour per device.
**Detailed Reasoning:**
- **Workload profile:** Extremely write-heavy, time-ordered range queries (`device_id`, `timestamp` range), data much larger than RAM, rare updates/deletes.
- **Why NOT Bitcask?** All `(device_id, timestamp)` keys won't fit in RAM, and hash maps cannot perform timestamp range scans.
- **Why NOT a standard B-tree?** High write amplification (WAL + 4 KB page rewrites + splits) and random disk writes choke throughput (especially on HDDs, and burn SSD write cycles).
- **Recommended choice:** **LSM-tree** (e.g., RocksDB / Cassandra / time-series engine) with composite key `(device_id, timestamp)`:
  - Sequential WAL + memtable writes handle 1M writes/sec cleanly.
  - Sorted SSTables store each device's recent timestamps contiguously for fast range scans.
  - **Compaction strategy:** **Size-tiered (STCS)** or time-windowed compaction keeps write amplification low (minimal overwrites); older immutable data can expire cleanly by dropping entire time-partitioned segments (avoiding tombstone bloat!).
  - **Trade-off to manage:** Monitor compaction lag and provision spare disk I/O so compaction never starves foreground writes or causes tail-latency spikes (Book p. 85 | PDF p. 107).

### Q32. An e-commerce checkout database runs PostgreSQL (B-tree). Business analysts keep running heavy 5-year revenue aggregations on it, stalling checkout during business hours. How do you fix this?
**Detailed Reasoning:**
- **Root cause:** Running wide OLAP scans on a row-oriented OLTP B-tree pollutes caches, burns disk bandwidth/seeks, and stalls latency-sensitive customer checkouts (Book pp. 91–92 | PDF pp. 113–114). Even moving analytics to a PostgreSQL read replica keeps the **wrong storage engine** (row-oriented).
- **Recommended architecture:**
  1. Build a **separate column-oriented data warehouse** (e.g., Redshift, Vertica, ClickHouse, or Parquet + Presto/Spark SQL).
  2. Populate it via an **ETL/ELT pipeline** (batch or streaming CDC) from checkout, inventory, and promotion OLTP systems.
  3. Model data as a **star schema**: `fact_sales` (one row per line item event, preserving full raw flexibility) joined to flat `dim_date`, `dim_product`, `dim_store`, `dim_customer`, `dim_promotion` tables (Book pp. 93–95 | PDF pp. 115–117).
  4. Sort `fact_sales` by `(date_key, product_sk)` for blazing-fast recent-period compression and scans; layer **materialized views / OLAP cubes** only for fixed recurring executive dashboards (Book pp. 100–103 | PDF pp. 122–125).

### Q33. Your LSM-tree (RocksDB/Cassandra) cluster shows sudden p99 latency spikes from 5 ms to 600 ms every afternoon, and free disk space is shrinking toward 10% during peak traffic. Diagnose and remediate.
**Detailed Reasoning:**
- **Diagnosis:** Classic **LSM compaction starvation** (Book p. 85 | PDF p. 107). Finite disk write bandwidth is shared between incoming writes and background compaction. Under peak write load, compaction falls behind; unmerged SSTables pile up (consuming disk space), and read latency explodes because lookups must check far more SSTables.
- **Remediation steps:**
  1. Verify pending compaction backlog, L0 file count, and disk I/O saturation.
  2. Enable or tune **Bloom filters** to cut disk seeks for misses.
  3. Evaluate **compaction strategy:** If using STCS and hitting peak ~2× space overhead, consider **LCS** (lower space amp, better bounded read amp) *only if* disk write bandwidth can absorb LCS's higher write amplification — otherwise scale out shards or throttle/rate-limit ingest.
  4. Add explicit **write-throttling / backpressure** and compaction lag alerts (since SSTable engines don't throttle writes by default — Book p. 85 | PDF p. 107) and separate write/compaction I/O capacity or scale out to SSDs with higher IOPS.

### Q34. You need a durable key-value store for 500M user session IDs → 2 KB JSON blobs, high overwrite rate, strictly point lookups (`GET/PUT` by session ID, zero range queries), p99 < 2 ms. Compare Bitcask vs. LSM-tree vs. In-Memory DB.
**Detailed Reasoning:**
- **Capacity math (*additional calculation*):**
  - Values: `500M × 2 KB = 1 TB` (does NOT fit cheaply in single-node RAM).
  - Keys: Suppose 32-byte session ID + ~32-byte hash entry overhead ≈ `64 B × 500M ≈ 32 GB` — **easily fits in RAM!**
- **Option comparison:**
  - **Bitcask (Hash Index):** Strong fit! 32 GB key map fits in RAM, `O(1)` lookup + ≤1 disk seek for the 2 KB value (zero if hot in OS cache), sequential append handles high overwrite rate, zero range query penalty because none are needed. Use hash map snapshots for fast crash recovery and background compaction for superseded session blobs.
  - **LSM-tree:** Also viable if keys ever outgrow RAM later, *but* reads may check multiple SSTables and compaction spikes threaten the strict `< 2 ms` p99.
  - **In-Memory DB (e.g., Redis):** Fastest (zero disk encoding/decoding), *but* storing 1 TB of values in RAM costs vastly more than Bitcask's 32 GB RAM + SSD (unless anti-caching or eviction/TTL fits the budget).
- **Verdict:** **Bitcask** offers the best latency-to-cost ratio *provided* the key count stays bounded inside RAM and range queries will never be required; otherwise, shard an **LSM-tree** or **B-tree** with ample cache. *(Operational caveat: also budget extra RAM for **hash-map snapshots and compaction spikes**, and plan **replication/sharding** once 1 TB+ of session blobs outgrows a single node's disk, IOPS, or high-availability target.)*

### Q35. A ride-hailing app wants to find all available drivers within a 2 km bounding box of a rider's `(lat, lng)` AND support fuzzy search on destination street names. Which indexing structures do you combine?
**Detailed Reasoning:**
- **Two distinct query shapes require two specialized indexes** (no single B-tree or hash map handles both well — Book pp. 87–88 | PDF pp. 109–110):
  1. **Geospatial bounding-box query:** A standard 1D B-tree on `(lat, lng)` only filters `lat` efficiently, leaving `lng` scattered. Use either:
     - An **R-tree** spatial index (e.g., **PostGIS** on PostgreSQL GiST), *or*
     - A **space-filling curve** (geohash / Z-order / Hilbert curve) mapped into a 1D integer inside a B-tree / in-memory spatial grid (note: driver locations update constantly, so an in-memory spatial structure or partitioned write-optimized layer often pairs well with durability).
  2. **Fuzzy street-name search (typos, partial matches, proximity):** B-trees fail on edit-distance typos. Use **Apache Lucene** (via Elasticsearch / OpenSearch): an SSTable-like term dictionary paired with an **in-memory finite state automaton** converted to a **Levenshtein automaton** for fast edit-distance matching (Book p. 88 | PDF p. 110).
- **Key architectural lesson:** Real systems rarely force one storage engine to do everything — they combine purpose-built indexes derived from the primary data (foreshadowing Chapter 12's unbundling).

---

*Next: [06-Revision-Notes.md](06-Revision-Notes.md) — High-density one-page-style cheat sheet and review checklist.*
