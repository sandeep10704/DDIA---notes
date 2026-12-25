# 03 — Database Architecture Reference

> **Primary Sources:** [Chapter 2](../01-Part-I-Foundations/Chapter-02/README.md) (`Book pp. 27–68 | PDF pp. 49–90`), [Chapter 3](../01-Part-I-Foundations/Chapter-03/README.md) (`Book pp. 69–110 | PDF pp. 91–132`), and [Chapter 4](../01-Part-I-Foundations/Chapter-04/README.md) (`Book pp. 111–146 | PDF pp. 133–168`).

---

## 1. Data Models Comparison (`Book pp. 27–63 | PDF pp. 49–85`)

| Dimension | Relational (SQL) | Document (JSON/BSON) | Graph (Property / Triple / Datalog) |
| :--- | :--- | :--- | :--- |
| **Core unit** | Normalized rows in tables + foreign keys | Self-contained nested document trees | Vertices + directed edges (or `(subj, pred, obj)` triples) |
| **Best relationship fit** | Many-to-one & many-to-many (via joins) | **One-to-many trees** read/written together | **Complex many-to-many**, variable-depth traversals |
| **Schema enforcement** | **Schema-on-write** (static typing on write) | **Schema-on-read** (dynamic typing on read) | Flexible / optional constraints (ontology in RDF) |
| **Data locality** | Split across tables *(exceptions: Spanner interleaved tables, Oracle index clusters)* | **High** for full-doc reads; bad for mutating huge nested arrays | High for local graph neighborhoods; cross-node hops costly |
| **Query style** | Declarative SQL + cost-based optimizer | Key/doc API + aggregation pipeline | Cypher, SPARQL, Datalog, SQL `WITH RECURSIVE` |
| **Convergence** | Added `JSON` / `JSONB` columns | Added `$lookup`/joins & references | Multi-model engines |

- **Five reasons to normalize with opaque IDs (`Book p. 33 | PDF p. 55`):** consistent spelling/style, disambiguation, single-place updates, localization, and better search.
- **Impedance mismatch:** Friction mapping OOP object graphs to flat relational tables (`Book p. 30 | PDF p. 52`).
- **History lesson:** Document DBs copied IMS (1968) *only* for 1:N nesting; they wisely avoided CODASYL's (1970s) brittle manual pointer **access paths** (`Book pp. 36–38 | PDF pp. 58–60`).
- **Graph vs. CODASYL (4 differences, `Book p. 60 | PDF p. 82`):** no nesting restriction, direct ID/index lookup of any vertex, unordered edges, declarative queries.

### Query Language Comparison (`Book pp. 42–61 | PDF pp. 64–83`)
- **Declarative vs. Imperative:** Declarative languages (SQL, Cypher, SPARQL, CSS) specify *what* result pattern is wanted — giving (1) conciseness, (2) freedom for engine upgrades/indexes without app rewrites, and (3) automatic parallelization (`Book p. 43 | PDF p. 65`).
- **Same traversal ("US-born, living in Europe"):** **Cypher** (~4 lines, `Book p. 53 | PDF p. 75`), **SPARQL** (~6 lines, `Book p. 59 | PDF p. 81`), **Datalog** (reusable recursive rules, `Book p. 61 | PDF p. 83`), **PostgreSQL `WITH RECURSIVE`** (~29 lines, `Book pp. 54–55 | PDF pp. 76–77`).
- **MapReduce querying:** Requires **pure functions** (no side effects, no extra DB queries) for safe parallel retries (`Book p. 48 | PDF p. 70`). Confusing *language* with *engine* is a classic trap: SQL can be distributed and MapReduce can be single-node.

---

## 2. OLTP Storage Engines (`Book pp. 70–89 | PDF pp. 92–111`)

> **Universal Law of Indexing:** Every index speeds up reads **and slows down writes** (`Book p. 71 | PDF p. 93`).

### 2.1 Log-Structured vs. Page-Oriented Comparison

| Feature | Hash Index (Bitcask) | LSM-Tree + SSTable | B-Tree (Update-in-Place) |
| :--- | :--- | :--- | :--- |
| **Disk layout** | Append-only unsorted segments + snapshots | Sorted immutable SSTable segments + WAL + memtable | Fixed-size pages (typically **4 KB**), depth `3–4` |
| **Key-space constraint** | **All keys must fit in RAM** | Only sparse index + Bloom filters in RAM | Internal pages cached in RAM/OS page cache |
| **Range queries** | **Not supported** | Fast (sorted SSTables; check multiple levels) | Fast (keys stored sequentially in leaves) |
| **Write throughput** | Very high (sequential append) | **Very high** (sequential memtable flush + batch compaction) | Lower (random page writes + **≥ 2×** write amp: WAL + page) |
| **Read throughput** | O(1) disk seek (via RAM hash) | Slower if key absent/scattered (mitigated by **Bloom filter**) | **Predictably fast** (`O(log_b N)` hops) |
| **Space / Fragmentation** | Compaction drops duplicates; tombstones delete | Better compression; STCS ~2× temp space vs. LCS tight | Internal page fragmentation (unused space) |
| **Concurrency / Crash** | Simple (immutable segments + checksums) | Simple (immutable SSTables; atomic swaps) | **WAL** (redo log) + page **latches** (or **CoW** e.g. LMDB) |
| **Key pitfall** | Out-of-RAM keys | **Compaction fall-behind** eats disk & ruins p99 reads | Split/double-write overhead; lock contention |
| **Examples** | Riak (Bitcask) | LevelDB, RocksDB, Cassandra, HBase, Lucene | PostgreSQL, MySQL InnoDB, Oracle, SQL Server, LMDB |

### 2.2 Critical Storage Engine Internals
- **Tombstone:** Special deletion marker appended to an immutable log so compaction discards older values (`Book p. 74 | PDF p. 96`).
- **Bloom filter:** Probabilistic bit array with **0% false negatives** ("definitely not in this SSTable") and small false-positive rate; at 10 bits/key (`k ≈ 7`), false positives drop below **1%** (`Book p. 79 | PDF p. 101`).
- **Compaction strategies:** **Size-Tiered (STCS)** merges similar-sized SSTables (lower write amp, ~2× temporary disk space; Cassandra, HBase). **Leveled (LCS)** keeps disjoint key ranges per level (tighter space, faster reads, higher write amp; LevelDB, RocksDB, Cassandra option) (`Book p. 79 | PDF p. 101`).
- **B-tree capacity formula (`Book p. 81 | PDF p. 103`):** `Capacity = b^L × PageSize`. At `L = 4` levels, branching factor `b = 500`, `4 KB` pages → `500^4 × 4 KB = 256 TB` decimal (~232.8 TiB binary).
- **LSM compaction trap:** Engines rarely auto-throttle writes when compaction lags, causing disk exhaustion and huge tail-latency spikes (`Book p. 85 | PDF p. 107`).
- **Secondary indexes & row placement (`Book pp. 86–88 | PDF pp. 108–110`):**
  - **Heap file:** Unordered row storage referenced by index pointers.
  - **Clustered index:** Full row stored inside the index leaf (MySQL InnoDB PK). **Covering index:** Stores *some* extra columns to skip heap lookup.
  - **Concatenated index:** `(lastname, firstname)` helps `lastname` prefix queries — **useless** for `firstname` alone.
  - **R-tree / GiST:** Multi-dimensional spatial bounding boxes (alt: space-filling curve → 1D B-tree).
  - **Full-text fuzzy search:** Lucene uses SSTable-like term dictionaries + finite-state **Levenshtein automaton** for edit-distance queries.
- **In-memory databases (`Book p. 89 | PDF p. 111`):** Speed comes mainly from **avoiding disk-format encoding/decoding**, *not* avoiding disk reads (OS page cache already caches hot disk blocks!). Durable options: VoltDB, MemSQL, TimesTen, RAMCloud; **anti-caching** evicts LRU *records* (not OS pages) while keeping indexes in RAM.

---

## 3. OLTP vs. OLAP & Column-Oriented Storage (`Book pp. 90–103 | PDF pp. 112–125`)

| Dimension | OLTP (Transaction Processing) | OLAP (Analytics / Data Warehouse) |
| :--- | :--- | :--- |
| **Main read pattern** | Small number of records per query, fetched by key | Aggregate over **millions–billions of rows** |
| **Main write pattern** | Random-access, low-latency writes from user input | Bulk import (**ETL**) or event stream |
| **Typical bottleneck** | **Disk seek time** | **Disk & memory bandwidth** |
| **Primary user** | End user via web/mobile app | Internal analyst / BI / ML |
| **Data representation** | Latest state of data (normalized) | Historical sequence of events (**star / snowflake** schema) |
| **Dataset size** | GB to TB | TB to PB |

- **Data warehouse pattern:** Separate OLAP store fed via **ETL** (Extract–Transform–Load) so heavy scans never degrade live OLTP (`Book p. 92 | PDF p. 114`). Uses **star schema** (central **fact table** + denormalized **dimension tables**) or **snowflake schema** (further normalized subdimensions) (`Book pp. 93–95 | PDF pp. 115–117`). Note: "transaction" in OLTP means low-latency interactive unit, *not* necessarily ACID (`Book p. 90 | PDF p. 112`).

### 3.1 Column-Oriented Storage Mechanics (`Book pp. 95–103 | PDF pp. 117–125`)
- Analytical queries typically touch **4–5 columns out of 100+** (`Book p. 95 | PDF p. 117`). Storing each column separately reads only the needed bytes.
- **Compression:** **Bitmap encoding** (1 bitmap per distinct value, 1 bit/row) + **Run-Length Encoding (RLE)** enables `WHERE` filters via bitwise `AND`/`OR` (`Book pp. 98–99 | PDF pp. 120–121`).
- **Vectorized SIMD processing:** Tight branch-free loops execute directly on L1-cache-sized compressed chunks (`Book p. 99 | PDF p. 121`).
- **Sort order & trap:** Sorting improves RLE compression dramatically — **always sort entire rows together across all columns**! Sorting columns independently destroys row correspondence (`Book p. 100 | PDF p. 122`). **C-Store / Vertica** store redundant replicas sorted in *different orders* (no pointers).
- **Writes:** Updates are hard in compressed columns; use **LSM-style write buffers** merged periodically into column files (`Book p. 101 | PDF p. 123`).
- **Common trap:** **Cassandra and HBase are NOT columnar databases** — their Bigtable *column families* store all columns of a row together without column compression (`Book p. 99 | PDF p. 121`).
- **Materialized views & OLAP cubes:** Persist precomputed aggregates for blazing-fast fixed dashboards, **never** replacing raw events (cubes break ad hoc flexibility) (`Book pp. 101–103 | PDF pp. 123–125`).
- **File format:** **Apache Parquet** brings columnar storage with support for **nested documents** (Dremel-based).

---

## 4. Encoding, Formats & Schema Evolution (`Book pp. 111–140 | PDF pp. 133–162`)

- **Rolling upgrades** + **slow clients** + **"data outlives code"** require both:
  - **Backward compatibility:** newer code reads data written by older code.
  - **Forward compatibility:** older code reads data written by newer code (`Book p. 112 | PDF p. 134`).

### 4.1 Wire Format Ladder (Example 4-1, `Book pp. 116–123 | PDF pp. 138–145`)

| Format | Payload Size | Overhead / Key Mechanism |
| :--- | :--- | :--- |
| Minified JSON | **81 B** | Text keys, quotes, decimal digits; IEEE 754 loses precision > $2^{53}$ |
| MessagePack | **66 B** | Binary headers, **still ships full field name strings** |
| Thrift `BinaryProtocol` | **59 B** | 2B numeric field tags (drops names); fixed-width `i64` (8B) & lengths (4B) |
| Thrift `CompactProtocol` | **34 B** | 1B packed tag-delta + type, ZigZag varints, packed list header |
| Protocol Buffers | **33 B** | 1B tag + wire type, varints, `repeated` tag |
| Apache Avro | **32 B** | **Zero tags, zero types** — raw ZigZag/varint values + schema resolution |

- **Avoid language-specific serializers** (`pickle`, Java `Serializable`): lock-in, poor versioning, bloat, and **RCE security vulnerabilities** (`Book p. 114 | PDF p. 136`).
- **Varint & ZigZag (`Book p. 119 | PDF p. 141`):** Varints pack 7 data bits/byte (MSB = continuation). ZigZag folds signed ints (`0→0, -1→1, 1→2, -2→3`) via `(n << 1) ^ (n >> 63)` so `[-64, 63]` takes **1 byte**.

### 4.2 Schema Evolution Rules

| Schema Change | Thrift / Protobuf | Avro |
| :--- | :--- | :--- |
| Rename field | Safe (tags unchanged) | Backward only (via `aliases`) |
| Change tag number | **NEVER** (corrupts history) | N/A (no tags) |
| Add optional field w/ default | Safe (new tag) | Safe (must provide `default`) |
| Add required field | Breaks backward compat | Breaks backward compat |
| Remove optional field w/ default | Safe (**never reuse tag!**) | Safe (must provide `default`) |
| Change nullability | `optional` | Explicit `union { null, T }` (default = **first branch!**) |
| Dynamic schema generation | Awkward (manual tag tracking) | **Excellent** (name-based, no tags) |

- **Avro writer schema delivery (`Book pp. 125–126 | PDF pp. 147–148`):** (1) **Object container file** header (batch/Hadoop), (2) short version ID + **schema registry** (row DBs like LinkedIn Espresso), (3) **connection handshake** (Avro RPC).
- **Three dataflow traps (`Book pp. 129–139 | PDF pp. 151–161`):**
  1. **Databases & brokers (Fig. 4-7):** Read-modify-write in old code can silently **drop unknown fields** written by new code.
  2. **RPC / Services:** 6 flaws break location transparency — unpredictable failures, unknown timeout outcome, retries/idempotence, variable latency, parameter encoding, cross-language types.
  3. **Distributed actors (Akka, Orleans, Erlang OTP):** Async message passing matches networks better than RPC, **but replace default serializers** before rolling upgrades!
