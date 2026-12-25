# 02 — MapReduce and Distributed Filesystems

> **Source Range:** Book pp. 397–418 | PDF pp. 419–440
> **Key Idea:** A single MapReduce job behaves like a distributed Unix process: it reads immutable input files from a distributed filesystem, produces no side effects, and writes output files once sequentially.

---

## 1. Distributed Filesystems & Shared-Nothing Storage (**Book pp. 397–399 | PDF pp. 419–421**)

While Unix tools rely on local files and pipes, MapReduce reads and writes files on a **distributed filesystem**—most famously **HDFS** (Hadoop Distributed File System), an open-source reimplementation of the **Google File System (GFS)**.

Alternatives include:
- Other distributed filesystems: **GlusterFS**, **Quantcast File System (QFS)**.
- **Object storage services:** Amazon S3, Azure Blob Storage, OpenStack Swift.

### Shared-Nothing vs. Shared-Disk Architecture

| Dimension | Shared-Disk (NAS / SAN) | Shared-Nothing (HDFS) |
| :--- | :--- | :--- |
| **Hardware** | Specialized storage arrays, Fibre Channel interconnects | Commodity servers with local disks, ordinary datacenter Ethernet |
| **Fault tolerance** | Hardware RAID / redundant storage controllers | Software daemon on each node + replication (Ch 5) or erasure coding (e.g., Reed-Solomon) |
| **Metadata** | Centralized storage controller | Central **NameNode** tracking which machines store which file blocks |
| **Scale** | Limited by central array/interconnect | Tens of thousands of machines, hundreds of petabytes at lower cost |

> **Data locality caveat (book footnote iv, p. 398 | PDF p. 420):** HDFS can schedule compute directly on the machine holding a replica of an input block. Object stores typically decouple storage and compute, trading locality for elasticity. Even on HDFS, **erasure coding** sacrifices single-node data locality because reconstructing a block requires reading chunks from multiple machines.

---

## 2. MapReduce Job Execution (**Book pp. 399–400 | PDF pp. 421–422**)

A single MapReduce job executes **four steps**:

1. **Read & parse input:** Read files from HDFS and split them into records using an input format parser (e.g., one line per record in a log file).
2. **Map:** Call the **mapper** once per input record to emit **zero, one, or more key-value pairs**. Mappers are stateless and do no sorting or aggregation.
3. **Partition & sort (implicit):** Sort all key-value pairs by key so identical keys are grouped together.
4. **Reduce:** Call the **reducer** once per distinct key with the key and an **iterator** over all values associated with that key. Write output records to HDFS.

**Mapping back to the Unix log example:**

| Unix Pipeline Step | MapReduce Equivalent |
| :--- | :--- |
| `awk '{print $7}'` | **Mapper** — emits `(url, 1)` or `(url, record)` |
| `sort` | **Implicit shuffle & sort phase** between map and reduce |
| `uniq -c` | **Reducer** — iterates values for one URL and emits `(url, count)` |
| `sort -r -n` | **Second MapReduce job** — mapper emits `(count, url)` so MR sorts by count! |

Because MapReduce only sorts once per job, sorting the aggregated output by a *different* key (count instead of URL) requires **chaining a second job**. Although Hadoop Streaming lets you write mappers and reducers as plain Unix executables, most jobs are written in **Java** (or JavaScript in MongoDB/CouchDB, Book p. 46).

---

## 3. Distributed Execution & Shuffle (**Book pp. 400–402 | PDF pp. 422–424**)

*Refer to Book Figure 10-1 (Book p. 401 | PDF p. 423).*

```mermaid
flowchart LR
    subgraph HDFS_IN["HDFS Input Directory"]
        B1["Block m1"]
        B2["Block m2"]
        B3["Block m3"]
    end

    subgraph MAP["Map Tasks (Data-Local)"]
        M1["Map Task 1 (m1)"]
        M2["Map Task 2 (m2)"]
        M3["Map Task 3 (m3)"]
    end

    subgraph PART["Local Sorted Partition Files"]
        P1["(m1, r1..r3)"]
        P2["(m2, r1..r3)"]
        P3["(m3, r1..r3)"]
    end

    subgraph RED["Reduce Tasks (Merge + Reduce)"]
        R1["Reduce Task 1 (hash mod R = 0)"]
        R2["Reduce Task 2 (hash mod R = 1)"]
        R3["Reduce Task 3 (hash mod R = 2)"]
    end

    subgraph HDFS_OUT["HDFS Output Directory"]
        O1["Output r1"]
        O2["Output r2"]
        O3["Output r3"]
    end

    B1 --> M1 --> P1
    B2 --> M2 --> P2
    B3 --> M3 --> P3
    P1 -->|"Shuffle (HTTP copy)"| R1
    P1 --> R2
    P1 --> R3
    P2 --> R1
    P2 --> R2
    P2 --> R3
    P3 --> R1
    P3 --> R2
    P3 --> R3
    R1 --> O1
    R2 --> O2
    R3 --> O3
```

**Diagram explanation:** Adapted from DDIA Figure 10-1 (**Book p. 401 | PDF p. 423**). Each HDFS input block (typically hundreds of MB) spawns one **map task**, scheduled near a replica of that block ("putting computation near the data"). Each mapper hashes emitted keys to assign them to one of `R` reducers, sorts each partition locally into disk files (like SSTables), and waits. When a mapper finishes, reducers copy their assigned partition files over the network (the **shuffle**—which involves *no randomness*, just partitioning, sorting, and copying), merge the sorted runs preserving sort order, invoke the reducer with a streaming value iterator (so values need not fit in RAM), and write output files back to HDFS with replication.

### Key Operational Details

- **Task counts:** Number of map tasks is determined by the number of input file blocks; number of reduce tasks is configured explicitly by the job author.
- **Putting computation near data:** The scheduler copies the job code (e.g., JAR files) to machines that already store replicas of the input blocks (assuming free CPU/RAM), avoiding transferring terabytes of input over the network.
- **All-to-all shuffle cost:** Every reducer must fetch its partition from every mapper. Because the mapper sorts each partition before sending and writes it to local disk, the shuffle is fault-tolerant—if a reducer crashes, it simply re-fetches from the mapper's local disk.

---

## 4. MapReduce Workflows & Chaining (**Book pp. 402–403 | PDF pp. 424–425**)

- Hadoop MapReduce has **no built-in workflow concept**: jobs are chained implicitly by configuring Job B's input directory to be Job A's output directory.
- This resembles writing **temporary files** between commands rather than streaming through Unix pipes.
- **Atomicity of jobs:** Output files are only considered valid when the job succeeds; partial outputs from failed jobs are discarded so downstream jobs never consume corrupted data.
- **Workflow schedulers:** Production pipelines of **50–100 chained jobs** (e.g., recommendation systems) are orchestrated by tools such as **Oozie**, **Azkaban**, **Luigi**, **Airflow**, and **Pinball**.
- **Higher-level layers:** Because writing raw Java MapReduce is tedious, teams rapidly adopted **Pig**, **Hive**, **Cascading**, **Crunch**, and **FlumeJava** to express multi-job workflows cleanly.

---

## 5. Reduce-Side Joins and Grouping (**Book pp. 403–408 | PDF pp. 425–430**)

*(Book footnote v clarifies the chapter focuses on **equi-joins**, matching records on equality of an ID/field.)*

MapReduce has **no indexes**—every job performs a **full table scan**. That would be terrible for single-user lookups, but for analytics over a large fraction of the dataset, parallel sequential scans are fast and economical. Batch joins resolve **all occurrences of an association simultaneously**.

### Running Example: Star-Schema Join (*Figure 10-2, Book p. 404 | PDF p. 426*)

- **Activity events** (large fact table / clickstream): `(activity_time, user_id, url)`
- **User profiles** (dimension table): `(user_id, date_of_birth, ...)`
- Goal: Correlate viewed URLs with user age brackets.

### Why NOT Query the Production Database Per Record? (**Book pp. 404–405 | PDF pp. 426–427**)

1. **Latency:** Random network round-trips per event are orders of magnitude slower than local sequential reads.
2. **Overload:** Hundreds of parallel mappers can easily hammer and degrade the live OLTP database.
3. **Unpredictable cache hit rates** distort throughput.
4. **Nondeterminism:** Records in the production DB mutate while the batch job runs, so rerunning the job produces different answers.

**Solution:** Extract a point-in-time snapshot of the user database into HDFS (**ETL**, Ch 3 Book p. 91) and join it locally inside MapReduce.

### Sort-Merge Join & Secondary Sort (*Figure 10-3, Book pp. 405–406 | PDF pp. 427–428*)

```mermaid
flowchart TD
    E["Activity Events (Fact Table in HDFS)"] --> ME["Mapper A: emit (user_id, tag=2, ts, event)"]
    U["User Profiles Snapshot (Dim Table in HDFS)"] --> MU["Mapper B: emit (user_id, tag=1, profile)"]

    ME --> SH["Shuffle & Secondary Sort: Partition by user_id, Sort by (user_id, tag, ts)"]
    MU --> SH

    SH --> RED["Reducer for user_id=123"]
    RED --> S1["1. First record: tag=1 -> Store User Profile in RAM (1 record)"]
    S1 --> S2["2. Following records: tag=2 -> Stream Events in ts order"]
    S2 --> OUT["Emit (viewed_url, viewer_age)"]
```

**Diagram explanation:** Adapted from DDIA Figure 10-3 (**Book p. 405 | PDF p. 427**). Two mappers emit the same join key (`user_id`), tagged with their source table. MapReduce's **secondary sort** ensures records are partitioned solely by `user_id` (so both sources land on the same reducer) but sorted by `(user_id, tag, timestamp)`. Consequently, the reducer **always receives the user profile first**, buffers that single record in memory, and streams through all activity events without holding them in RAM or making any network call.

### Bringing Related Data Together & GROUP BY (**Book pp. 406–407 | PDF pp. 428–429**)

- Think of the mapper's key as a **destination address**: "mappers send messages to reducers." The framework handles all network I/O, buffering, sorting, and retries—cleanly separated from business logic.
- **GROUP BY** works identically: map records by grouping key, then aggregate in the reducer (`COUNT(*)`, `SUM()`, top-k).
- **Sessionization:** Collect all events from a user's session across many web servers into one reducer (keyed by session cookie or user ID) to measure funnels, A/B tests, or marketing attribution.

### Handling Skew / Hot Keys (**Book pp. 407–408 | PDF pp. 429–430**)

If one key has drastically more records than others—e.g., a celebrity with millions of followers (**linchpin objects**, Ajoux et al.)—one reducer gets overloaded while all others sit idle, stalling the entire job and every downstream stage.

```mermaid
flowchart TD
    subgraph Problem["Without Skew Handling"]
        HK1["Hot Key (celebrity_id)"] --> R0["Single Reducer (OVERLOADED / Straggler!)"]
    end

    subgraph TwoStage["Two-Stage Aggregation (GROUP BY)"]
        HK2["Hot Key"] --> M_RND["Mapper appends random salt (0..K-1)"]
        M_RND --> P1["Stage 1 Reducers: Partial Counts"]
        P1 --> P2["Stage 2 Reducer: Combine Partial Counts"]
    end

    subgraph SkewJoin["Skewed Join (Pig / Crunch)"]
        SK["Skewed Input (hot key)"] --> RND["Send to RANDOM reducer in subset"]
        NSK["Other Input (hot key)"] --> REP["REPLICATE to ALL reducers in subset"]
        RND --> SUB["Subset of Reducers Join in Parallel"]
        REP --> SUB
    end
```

**Diagram explanation:** Hot keys break the uniformity assumption of hash partitioning. For joins, **Pig's skewed join** runs a sampling pass to detect hot keys, then spreads the hot key's skewed-side records randomly across several reducers while **replicating** the matching records from the other input to all of those reducers. For aggregations (`GROUP BY`), **two-stage grouping** aggregates locally/randomly in Stage 1 and combines partial aggregates in Stage 2.

Other implementations mentioned in the book (**Book p. 408 | PDF p. 430**):
- **Crunch sharded join:** Same principle as Pig's skewed join, except hot keys are explicitly supplied (no sampling job needed).
- **Hive skewed join optimization:** Hot keys listed in table metadata are stored in separate files and joined via a **map-side join**.

---

## 6. Map-Side Joins (**Book pp. 408–410 | PDF pp. 430–432**)

Reduce-side joins are completely general—they make **zero assumptions** about input layout—but pay a heavy price in sorting, copying across the network, and writing intermediate files to disk. When input datasets satisfy specific physical preconditions, **map-side joins** run as **map-only jobs** (no shuffle, no sort, no reducers).

### 6.1 Three Map-Side Join Strategies

```mermaid
flowchart TD
    subgraph BHJ["1. Broadcast Hash Join"]
        BS["Small Input (fits in RAM)"] -->|"Copied to every mapper"| BM["Mapper Loads Hash Table + Scans 1 Block of Large Input"]
    end

    subgraph PHJ["2. Partitioned Hash Join"]
        PL["Large Input (N buckets, hash(key))"] --> PM["Mapper Loads Small Bucket i + Scans Large Bucket i"]
        PS["Small Input (same N buckets, same hash(key))"] --> PM
    end

    subgraph MMJ["3. Map-Side Merge Join"]
        ML["Input A (N buckets + SORTED by key)"] --> MM["Mapper Incrementally Merges Sorted Streams (O(1) RAM)"]
        MS["Input B (same N buckets + SORTED by key)"] --> MM
    end
```

**Diagram explanation:** Each map-side join removes reducers by relying on stronger preconditions. **Broadcast hash join** requires the smaller input to fit in mapper memory (loaded into a hash table by every mapper; Pig "replicated join", Hive "MapJoin", Impala). A variant stores the small input in a **read-only local disk index** (using OS page cache when it exceeds RAM). **Partitioned hash join** (Hive "bucketed map join") requires both inputs to share the same key, number of partitions, and hash function so each mapper only loads one bucket of the smaller table. **Map-side merge join** further requires both inputs to be sorted by the join key, enabling a streaming merge with minimal RAM.

### 6.2 Downstream Effect of Join Choice (**Book p. 410 | PDF p. 432**)

| Join Type | Output Partitioning & Ordering |
| :--- | :--- |
| **Reduce-side sort-merge join** | Partitioned and sorted by the **join key** |
| **Map-side join** | Partitioned and sorted identically to the **large input** |

Because downstream stages can skip sorting/repartitioning if inputs already have the right layout, **HCatalog** and the **Hive metastore** track this physical partitioning and sorting metadata.

---

## 7. Output of Batch Workflows (**Book pp. 411–414 | PDF pp. 433–436**)

Batch outputs are often *not* human-readable analytics dashboards—they are **derived data structures** queried by online services!

### 7.1 Building Search Indexes (**Book pp. 411–412 | PDF pp. 433–434**)

- Google's original motivation for MapReduce (5–10 jobs building a web search index; later replaced by **Percolator** for incremental updates). Still widely used to build **Lucene/Solr** indexes on Hadoop.
- Structure: a **term dictionary** mapping keywords to **postings lists** of matching document IDs.
- **Document-partitioned indexes** parallelize cleanly and are immutable once built.
- Trade-off: wholesale periodic rebuilds are simple and deterministic, whereas tiny frequent updates favor **incremental segment merging/compaction** (similar to LSM-trees; revisited in Ch 11).

### 7.2 Offline Key-Value Stores vs. Online Database Writes (**Book pp. 412–413 | PDF pp. 434–435**)

Common uses: machine-learning classifiers and recommendation systems ("people you may know", related products).

```mermaid
flowchart LR
    subgraph Bad["Anti-Pattern: Direct Writes from Batch"]
        BM1["Mappers / Reducers"] -->|"Slow network writes, retries"| PROD["Live Production DB (Overloaded + Partial State!)"]
    end

    subgraph Good["Recommended: Offline Immutable Build + Atomic Switch"]
        BJ["Batch Job"] -->|"Sequential write"| NEWDB["Immutable DB Files on HDFS (v2)"]
        NEWDB -->|"Copy to local disk"| SRV["Read-Only KV Servers (Serving v1)"]
        SRV -->|"Atomic switchover (instant rollback to v1)"| LIVE["Now Serving v2"]
    end
```

**Diagram explanation:** Writing directly from hundreds of parallel batch tasks into a live production database degrades online latency, swamps the DB, and breaks all-or-nothing atomicity when speculative tasks retry or fail. Instead, batch jobs write brand-new immutable database files (no WAL needed!) into HDFS and bulk-load them into read-only servers like **Voldemort**, **Terrapin**, **ElephantDB**, or **HBase bulk loading**. Servers keep serving `v1` while copying `v2` locally, then flip atomically—making rollback instantaneous.

### 7.3 Philosophy of Batch Outputs (**Book pp. 413–414 | PDF pp. 435–436**)

1. **Human fault tolerance (Nathan Marz):** Code bugs happen. Rolling back buggy code against a read-write DB does *not* undo bad writes—whereas immutable batch outputs let you switch back to the previous directory or fix the bug and rerun from untouched inputs.
2. **Minimizing irreversibility** accelerates Agile experimentation and lowers deployment fear.
3. **Automatic safe retries:** Failed tasks simply discard their output; immutable inputs guarantee repeatable results.
4. **Multiple consumers & monitoring:** Any number of downstream jobs or debuggers can inspect the same immutable output safely.
5. **Separation of logic and wiring:** Teams reuse shared datasets without tight coordination.
6. **Better formats than untyped Unix text:** **Avro** (Ch 4, Book p. 122) and **Parquet** (Ch 3, Book p. 95) give self-describing schemas and schema evolution.

---

## 8. Comparing Hadoop to Distributed Databases (**Book pp. 414–418 | PDF pp. 436–440**)

Every parallel join algorithm in MapReduce existed in **MPP (Massively Parallel Processing) databases** over a decade earlier (Gamma, Teradata, Tandem NonStop SQL). The real difference is architectural philosophy: **MPP databases are tightly integrated parallel SQL engines; Hadoop is a general-purpose distributed OS for arbitrary code.**

### 8.1 Diversity of Storage (**Book pp. 415–416 | PDF pp. 437–438**)

- **HDFS** stores arbitrary byte sequences—raw logs, images, genome sequences, sparse matrices—in one place.
- **"Indiscriminately dumping data"** (**data lake** / enterprise data hub): preserves raw data before you know all future questions.
- **Schema-on-read:** Data is written raw; the *reader* interprets/parses schema at query time (contrasts with **schema-on-write** in MPP data warehouses).
- **The Sushi Principle:** *"Raw data is better"* (preserve full fidelity; transform later). Hadoop is frequently used for **ETL** before loading cleaned tables into an MPP warehouse.

### 8.2 Diversity of Processing Models (**Book pp. 416–417 | PDF pp. 438–439**)

- MPP engines are monolithic and tuned for fast **SQL analytics** (great for BI tools like Tableau), but struggle to express ML, search relevance ranking, NLP, or image processing.
- Hadoop supports SQL (via **Hive** or **Impala**) *plus* arbitrary Java/Python/C++ processing models—and even OLTP (**HBase**) **on the same shared HDFS cluster** without moving data between silos.

### 8.3 Designing for Frequent Faults (**Book pp. 417–418 | PDF pp. 439–440**)

| Aspect | MPP Databases | MapReduce (on Borg / Hadoop) |
| :--- | :--- | :--- |
| **Typical query duration** | Seconds to minutes | Minutes to hours / days |
| **On single-node crash** | Often aborts entire query and retries it | Retries only the **failed individual task** |
| **Intermediate data** | Kept in RAM where possible | Eagerly spilled to local disk / HDFS |
| **Reason for design** | Dedicated analytics cluster | Mixed-use clusters (**Google Borg**): online services + low-priority batch jobs sharing hardware |

> **Key Borg statistic (Book p. 418 | PDF p. 440):** In Google's mixed-use datacenters, low-priority batch tasks are **preempted** ("pick up the scraps under the table") whenever high-priority online services need resources. A 1-hour task has roughly a **5% chance of preemption**—more than **10× higher** than hardware failure! For a job with **100 tasks running 10 minutes each**, there is a **>50% probability** that at least one task gets terminated before completion. *(Note: At book publication time, YARN CapacityScheduler supported queue-balancing preemption, while general priority preemption was not yet mature across YARN, Mesos, or Kubernetes.)*

---

## 9. Additional Implementation Example — Python MapReduce Sort-Merge Join Sketch

> **Additional implementation example — not in book:** Conceptual illustration of the tagged-mapper + secondary-sort reducer from Figure 10-3.

```python
# Mapper A (activity events): emits ((user_id, tag=2, ts), payload)
def map_activity(event_row):
    user_id, ts, url = event_row["user_id"], event_row["ts"], event_row["url"]
    # Partition key = user_id; Sort key = (user_id, 2, ts)
    yield (user_id, (2, ts, url))

# Mapper B (user profiles): emits ((user_id, tag=1, 0), payload)
def map_profile(profile_row):
    user_id, age = profile_row["user_id"], profile_row["age"]
    # tag=1 sorts BEFORE tag=2 for the same user_id
    yield (user_id, (1, 0, age))

# Reducer: receives all values for one user_id sorted by (tag, ts)
def reduce_join(user_id, sorted_tagged_values):
    current_age = None
    for tag, ts, payload in sorted_tagged_values:
        if tag == 1:
            current_age = payload  # Exactly 1 profile held in RAM
        elif tag == 2:
            yield {"user_id": user_id, "url": payload, "viewer_age": current_age, "ts": ts}
```

---

## Cross-References

- **Ch 3 (Book p. 91–95):** Star schemas, ETL, columnar formats (**Parquet**).
- **Ch 4 (Book p. 122):** Schema evolution with **Avro**.
- **Ch 5 & Ch 6 (Book p. 203):** Replication and hash-based partitioning used in HDFS and shuffle.
- **Ch 10 §3 ([03-Beyond-MapReduce.md](03-Beyond-MapReduce.md)):** How Spark, Tez, and Flink improve on MapReduce's execution model.
