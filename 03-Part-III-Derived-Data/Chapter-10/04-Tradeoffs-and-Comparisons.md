# 04 — Tradeoffs and Comparisons

> **Purpose:** Consolidated side-by-side comparison matrices and a practical decision flowchart synthesizing every architectural tradeoff in DDIA Chapter 10 (**Book pp. 389–431 | PDF pp. 411–453**).

---

## 1. Services vs. Batch Processing vs. Stream Processing

*(Book pp. 389–390, 430–431 | PDF pp. 411–412, 452–453)*

| Dimension | Services (Online) | Batch Processing (Offline) | Stream Processing (Nearline) |
| :--- | :--- | :--- | :--- |
| **Input shape** | Individual client requests | **Bounded**, fixed-size dataset | **Unbounded**, continuous event stream |
| **Output** | Response returned to caller | Derived dataset/index written to storage | Output stream or continuously updated view |
| **Typical latency** | Milliseconds to seconds | Minutes to days | Sub-second to seconds/minutes |
| **Primary metric** | **Response time** & **availability** | **Throughput** (time per dataset size) | Latency + throughput |
| **Does a job finish?** | Per-request | **Yes** — terminates on completion | **No** — runs continuously |
| **User waiting?** | Yes | No (scheduled / background) | Usually no |

---

## 2. Unix Tools vs. MapReduce vs. Dataflow Engines vs. MPP Databases

*(Book pp. 391–429 | PDF pp. 413–451)*

| Dimension | Unix Tools | MapReduce (Hadoop) | Dataflow Engines (Spark, Tez, Flink) | MPP Data Warehouses (Teradata, Vertica, etc.) |
| :--- | :--- | :--- | :--- | :--- |
| **Scale** | Single machine (GBs–low TBs) | 10,000+ machines (PBs) | 10,000+ machines (PBs) | Large clusters (typically smaller than mega-Hadoop) |
| **Data model / schema** | Untyped text lines (ASCII `\n`) | Arbitrary files / schema-on-read (Avro, Parquet, logs) | Arbitrary files + DataFrames/SQL | Strict relational, **schema-on-write** |
| **Processing model** | Arbitrary composable CLI tools | Strict alternating `map` → `sort` → `reduce` | Flexible DAG of **operators** + SQL/UDFs | Primarily **SQL analytics** |
| **Intermediate state** | In-memory pipe buffer (streaming) | **Materialized + replicated in HDFS** | RAM / local disk; pipelined where possible | Mostly in-memory (pipelined) |
| **Sorting** | Explicit (`sort` tool) | Always between every map & reduce | **Only when edge requires it** | Only when query requires it |
| **Fault tolerance** | Manual rerun from saved file | **Per-task retry** (built for Borg preemption) | Lineage recomputation (Spark) / state checkpointing (Flink) | Often **aborts whole query** on node crash |
| **Best suited for** | Ad-hoc exploration, single-host logs | Legacy PB-scale ETL, mixed-use preemptible clusters | General batch ETL, ML, iterative analytics, SQL | Low-latency BI/SQL dashboards |
| **Operational weakness** | Cannot scale across cluster | Slow chaining, verbose APIs, disk/barrier overhead | Requires determinism; OOM tuning in RAM | Rigid schema, weak for non-SQL (ML/NLP) |

---

## 3. Reduce-Side vs. Map-Side Joins Matrix

*(Book pp. 403–410 | PDF pp. 425–432)*

| Join Algorithm | Input Assumptions | Shuffle / Network | Sort Required? | Memory Requirement | Output Layout | Best Use Case |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Reduce-side sort-merge join** | **None** | Full all-to-all shuffle of **both** datasets | Yes (secondary sort for dim-first) | O(1) for dim record + streaming events | Partitioned & sorted by **join key** | Two huge, unsorted, differently partitioned inputs |
| **Broadcast hash join** *(map-side)* | Smaller table **fits in mapper RAM** *(or local read-only disk index)* | Small table copied to each mapper (no large-table shuffle!) | No | Smaller table size | Same as **large input** | Large fact table × small dimension table |
| **Partitioned / bucketed hash join** *(map-side)* | **Same** join key, **same** # of partitions, **same** hash function | **None** (map-only) | No | One partition of smaller table | Same as **large input** | Two large tables already bucketed identically (e.g., Hive buckets) |
| **Map-side merge join** | Same partitioning **AND** both **sorted** by join key | **None** (map-only) | Already sorted | **O(1)** streaming merge | Partitioned & sorted by **join key** | Repeated joins over pre-partitioned, pre-sorted tables |

---

## 4. Handling Skew / Hot Keys

*(Book pp. 407–408 | PDF pp. 429–430)*

| Strategy | Workload | How It Works | Trade-off |
| :--- | :--- | :--- | :--- |
| **Pig skewed join** | Join | Sampling job finds hot keys; spreads skewed side randomly across subset of reducers; **replicates** other side's matching records | Extra sampling job + small replication overhead |
| **Crunch sharded join** | Join | Same sharding/replication, but hot keys specified **explicitly** by developer | Zero sampling cost, requires knowing hot keys ahead of time |
| **Hive skewed join** | Join | Stores known hot keys in separate metadata-tracked files; uses **map-side join** for them | Requires table metadata maintenance |
| **Two-stage aggregation** | `GROUP BY` | Stage 1 salts hot keys randomly to compute partial aggregates; Stage 2 merges partials | Needs 2 stages, works only for associative/commutative aggregates |

---

## 5. Online Database Writes vs. Offline Batch DB Builds

*(Book pp. 412–414 | PDF pp. 434–436)*

| Criterion | Direct Writes from Batch to Live DB | Offline Immutable DB Build + Atomic Switchover |
| :--- | :--- | :--- |
| **Write throughput** | Slow (random network round-trips) | Fast (sequential file creation inside HDFS) |
| **Impact on live traffic** | High — overloads production OLTP DB | **Zero** while building; minimal during file copy |
| **Atomicity / partial failure** | Broken — failed retries expose half-written results | **All-or-nothing** via atomic switch from `v1` to `v2` |
| **Rollback on buggy code** | Hard — bad writes already mutated live data | **Instant** — point servers back at `v1` |
| **WAL needed?** | Yes | **No** — output files are immutable |
| **Examples** | Anti-pattern in batch jobs | **Voldemort**, **Terrapin**, **ElephantDB**, **HBase bulk load** |

---

## 6. Sorting vs. In-Memory Hash Aggregation

*(Book pp. 393–394 | PDF pp. 415–416)*

| Criterion | In-Memory Hash Table | External Sorting + Streaming Scan |
| :--- | :--- | :--- |
| **RAM dependency** | **Distinct key count** (working set) | Fixed buffer size (spills to disk seamlessly) |
| **When working set fits in RAM** | Faster (single pass, no sorting/disk spill) | Slightly slower (sort overhead) |
| **When working set exceeds RAM** | Thrashing / swap / OOM crash | **Graceful degradation** via sequential mergesort I/O |
| **Disk access pattern** | Random (via virtual memory swap) | **Sequential** (same principle as SSTables/LSM-trees) |
| **Multithreading** | Manual locking / partitioning | Built into tools like GNU `sort` |

---

## 7. Materialization (MapReduce) vs. Pipelining / Recomputation (Spark, Flink)

*(Book pp. 419–423 | PDF pp. 441–445)*

| Criterion | HDFS Materialization (MapReduce) | In-Memory / Local DAG (Spark, Flink, Tez) |
| :--- | :--- | :--- |
| **Fault recovery speed** | Fast (reads replicated prior HDFS stage) | Recomputes lineage (Spark) or restores checkpoint (Flink) |
| **End-to-end latency** | Slower (stage barriers + disk + replication + JVM launch) | **Much faster** (pipelining, no redundant replication, JVM reuse) |
| **Determinism requirement** | Safer between jobs (already persisted) | **Strict** — nondeterminism causes cascading restarts |
| **Reusable shared datasets** | Ideal (published named directory) | Still materialize **final / shared** outputs to HDFS |
| **Rule of thumb** | Persist outputs that are small, CPU-expensive, or shared across teams | Pipeline private intermediate state between stages |

---

## 8. Schema-on-Read vs. Schema-on-Write

*(Book pp. 415–416 | PDF pp. 437–438)*

| Criterion | Schema-on-Read (Data Lake / HDFS) | Schema-on-Write (MPP Data Warehouse) |
| :--- | :--- | :--- |
| **Ingestion speed / friction** | Low — dump raw data immediately ("Sushi principle") | High — must design schema & ETL before loading |
| **Who interprets structure?** | Consumer/reader at query time | Producer/writer at load time |
| **Data diversity** | Text, logs, images, JSON, genomes, Parquet, Avro | Structured relational tables |
| **Query predictability** | Risk of inconsistent parsing / bad data discovery late | Cleaner, validated tables ready for BI tools |
| **Common real-world pairing** | Raw lake on HDFS/S3 for ML & ETL → feeds MPP warehouse | Curated warehouse for executive SQL/BI |

---

## 9. Batch Processing Decision Flowchart

```mermaid
flowchart TD
    START["New Batch Processing Workload"] --> Q1{"Fits comfortably on 1 machine?"}
    Q1 -->|"Yes"| UNIX["Unix Pipeline (awk/sort/uniq) or Single-Machine Tool (e.g., GraphChi for graphs)"]
    Q1 -->|"No"| Q2{"Primarily iterative graph algorithm?"}
    Q2 -->|"Yes"| BSP["Pregel / BSP Engine (Giraph, GraphX, Gelly)"]
    Q2 -->|"No"| Q3{"Pure SQL BI over curated structured tables?"}
    Q3 -->|"Yes"| MPP["MPP Data Warehouse (or Spark SQL / Impala on Parquet)"]
    Q3 -->|"No"| DF["Dataflow Engine (Spark / Flink / Tez) + High-Level API"]

    DF --> JQ{"Joining two tables?"}
    JQ -->|"Small table fits in RAM"| BHJ["Broadcast Hash Join"]
    JQ -->|"Same key + buckets + sorted"| MMJ["Map-Side Merge Join"]
    JQ -->|"Same key + buckets (unsorted)"| PHJ["Partitioned Hash Join"]
    JQ -->|"Unsorted / unaligned"| RSJ["Reduce-Side Sort-Merge Join (add Skewed Join if hot keys)"]
```

**Diagram explanation:** Start with the simplest tool that handles the data size—single-machine Unix pipelines or disk-backed graph tools often beat distributed overhead. For distributed workloads, match the engine to the workload (BSP for massive iterative graphs, MPP/SQL engines for curated BI analytics, dataflow engines for general ETL/ML pipelines), then pick the lightest join algorithm whose input preconditions actually hold.
