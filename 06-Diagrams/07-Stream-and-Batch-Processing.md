# 07 — Stream and Batch Processing

> Visual reference for Unix pipes vs. MapReduce shuffle/sort, reduce-side vs. map-side joins, Dataflow DAG vs. MapReduce materialization, Kafka partitioned logs, CDC vs. dual writes, Event Sourcing + CQRS, window types, stream joins, and Flink checkpoint barriers.
> Source convention: **`Book p. X | PDF p. Y`** (`PDF page = Book page + 22`).

---

## 1. Unix Pipe vs. MapReduce Shuffle & Sort

**Reference:** `Book pp. 391–402 | PDF pp. 413–424` (Ch. 10, Fig. 10-1)

```mermaid
flowchart TB
    subgraph UNIX["Unix Pipeline (Single Machine)"]
        direction LR
        U1["cat access.log"] -->|"pipe"| U2["awk '{print $7}'"]
        U2 -->|"pipe"| U3["sort"]
        U3 -->|"pipe"| U4["uniq -c"]
        U4 -->|"pipe"| U5["sort -rn | head -n 5"]
    end

    subgraph MR["MapReduce Distributed Pipeline (Fig. 10-1)"]
        direction LR
        H1["HDFS Block 1"] --> M1["Mapper 1\n(Extract key, Sort)"]
        H2["HDFS Block 2"] --> M2["Mapper 2\n(Extract key, Sort)"]
        M1 -->|"Hash-Partition + Shuffle"| R1["Reducer 1\n(Merge-Sort, Aggregate)"]
        M2 -->|"Hash-Partition + Shuffle"| R1
        M1 -->|"Hash-Partition + Shuffle"| R2["Reducer 2\n(Merge-Sort, Aggregate)"]
        M2 -->|"Hash-Partition + Shuffle"| R2
        R1 --> OUT["HDFS Output\n(Replicated)"]
        R2 --> OUT
    end
```

### Step-by-Step Explanation
1. **Unix philosophy:** Small, composable, immutable-input tools chained via stdout/stdin pipes; streams records without mutating original files.
2. **MapReduce:** Scales that exact philosophy across thousands of machines via **HDFS**. Each map task runs near its input block ("move compute to data"), emits `(key, value)` pairs, hashes keys to target reducers, and sorts each partition locally.
3. **Shuffle & reduce:** Reducers pull their sorted partition files across the network (the **shuffle**), merge-sort them while preserving order, iterate values for each key, and write final output durably back to HDFS.

**Key Takeaway:** MapReduce is essentially a distributed, fault-tolerant Unix pipe—trading intermediate disk materialization for easy per-task retries on commodity hardware.
- Chapter links: [Chapter 10 — Batch Processing with Unix Tools](../03-Part-III-Derived-Data/Chapter-10/01-Batch-Processing-with-Unix-Tools.md) · [Chapter 10 — MapReduce and Distributed Filesystems](../03-Part-III-Derived-Data/Chapter-10/02-MapReduce-and-Distributed-Filesystems.md)

---

## 2. Reduce-Side Sort-Merge Join vs. Map-Side Joins

**Reference:** `Book pp. 404–411 | PDF pp. 426–433` (Ch. 10, Fig. 10-2 & Fig. 10-3)

```mermaid
flowchart TB
    subgraph RS["Reduce-Side Sort-Merge Join (Fig. 10-3)"]
        direction LR
        U["Users Table"] --> MU["Map: (user_id, tag=0, user)"]
        A["Activity Log"] --> MA["Map: (user_id, tag=1, event)"]
        MU -->|"Secondary Sort:\n(user_id, tag)"| RED["Reducer\n(Receives user FIRST,\nthen streams events!)"]
        MA -->|"Secondary Sort:\n(user_id, tag)"| RED
    end

    subgraph MS["Map-Side Broadcast / Partitioned Hash Join"]
        direction LR
        SMALL["Small Dimension Table\n(Fits in RAM)"] -->|"Broadcast Copy"| MEM["Mapper In-Memory\nHash Table"]
        BIG["Huge Fact Stream"] -->|"Stream Read (No Shuffle!)"| MEM
        MEM --> JOUT["Joined Output\n(Zero Reduce Phase!)"]
    end
```

### Step-by-Step Explanation
1. **Reduce-side sort-merge join:** Both datasets are mapped by `user_id` with a table tag (`tag=0` for user profile, `tag=1` for activity). **Secondary sort** orders records by `(user_id, tag)` so the reducer always sees the user record first, buffers just that single record, and streams all matching activity events.
2. **Map-side broadcast hash join:** When one dataset is small enough to fit in each mapper's RAM, load it completely into an in-memory hash table and stream the giant dataset directly past it—eliminating the expensive network shuffle and reducer phase entirely.
3. **Partitioned (bucketed) hash join:** When both inputs are already partitioned identically on the join key (same hash function and bucket count — **no sorting required**), each mapper loads one input's bucket into an in-memory hash table and probes it with the matching bucket from the other input, avoiding a network shuffle.
4. **Map-side merge join:** When both inputs are already partitioned identically **and sorted** by the join key, each mapper streams both buckets in lockstep using minimal buffer memory.

**Key Takeaway:** Reduce-side joins handle arbitrary unpartitioned data at the cost of a full shuffle; map-side joins skip the shuffle whenever size or pre-partitioning allows.
- Chapter link: [Chapter 10 — MapReduce and Distributed Filesystems](../03-Part-III-Derived-Data/Chapter-10/02-MapReduce-and-Distributed-Filesystems.md)

---

## 3. Dataflow DAG vs. MapReduce Intermediate Materialization

**Reference:** `Book pp. 419–424 | PDF pp. 441–446` (Ch. 10, Beyond MapReduce)

```mermaid
flowchart TB
    subgraph MR["Chained MapReduce Jobs (Rigid Materialization)"]
        direction LR
        MI["HDFS In"] --> MJA["Job 1:\nMap -> Shuffle -> Reduce"] --> MH1["HDFS\n(Full Write)"]
        MH1 --> MJB["Job 2:\nMap -> Shuffle -> Reduce"] --> MH2["HDFS\n(Full Write)"]
        MH2 --> MJC["Job 3:\nMap -> Shuffle -> Reduce"] --> MO["HDFS Out"]
    end

    subgraph DF["Dataflow Engine DAG (Spark / Tez / Flink)"]
        direction LR
        DI["Input"] --> OP1["Operator 1\n(Map / Filter)"] -->|"Stream / Memory Pipe"| OP2["Operator 2\n(Join / Shuffle)"] -->|"Stream / Memory Pipe"| OP3["Operator 3\n(Aggregate)"] --> DO["Output"]
    end
```

### Step-by-Step Explanation
1. **MapReduce limitation:** Multi-step workflows must materialize the entire intermediate dataset durably to HDFS between every job, adding massive disk I/O and preventing downstream jobs from starting until upstream jobs finish completely.
2. **Dataflow engines (Spark, Tez, Flink):** Express the entire computation as a **Directed Acyclic Graph (DAG)** of flexible operators (`map`, `filter`, `join`, `aggregate`). Operators stream records directly in memory/network whenever possible, sorting only where required, and recompute lost partitions from lineage/upstream state on node failure.

**Key Takeaway:** Dataflow DAG engines eliminate redundant HDFS round-trips and rigid map-then-reduce constraints—dramatically improving both throughput and iterative workload speed.
- Chapter link: [Chapter 10 — Beyond MapReduce](../03-Part-III-Derived-Data/Chapter-10/03-Beyond-MapReduce.md)

---

## 4. Kafka Partitioned Log & Consumer Offsets

**Reference:** `Book pp. 446–451 | PDF pp. 468–473` (Ch. 11, Fig. 11-3)

```mermaid
flowchart LR
    P["Producers"] -->|"Hash(key) -> Partition"| P0
    P --> P1

    subgraph TOPIC["Topic (Append-Only Partitioned Log — Fig. 11-3)"]
        direction TB
        P0["Partition 0:  [0] [1] [2] [3] [4] [5] [6] ->"]
        P1["Partition 1:  [0] [1] [2] [3] [4] ->"]
    end

    P0 -->|"offset = 4"| C1["Consumer Group A\nWorker 1"]
    P1 -->|"offset = 2"| C2["Consumer Group A\nWorker 2"]
    P0 -.->|"offset = 6 (Independent!)"| C3["Consumer Group B\nAnalytics Consumer"]
```

### Step-by-Step Explanation
1. A Kafka **topic** is split into multiple **partitions**, each an append-only sequential log on disk assigning monotonically increasing integer **offsets**.
2. Within a **consumer group**, each partition is assigned to one worker—preserving strict ordering within each partition while scaling horizontally across partitions.
3. Consumers track only **one integer offset per partition**, allowing independent consumer groups (e.g., analytics, search indexer) to read at completely different speeds and **replay history** simply by resetting offsets.

**Key Takeaway:** Log-based brokers combine the **durability & replayability** of databases with the **low-latency fan-out** of messaging—solving the redelivery reordering bug (Fig. 11-2) of traditional queues.
- Chapter link: [Chapter 11 — Transmitting Event Streams](../03-Part-III-Derived-Data/Chapter-11/01-Transmitting-Event-Streams.md)

---

## 5. Dual Writes Race Condition vs. Change Data Capture (CDC)

**Reference:** `Book pp. 452–457 | PDF pp. 474–479` (Ch. 11, Fig. 11-4 & Fig. 11-5)

```mermaid
flowchart TB
    subgraph DUAL["Anti-Pattern: Dual Writes (Fig. 11-4)"]
        direction LR
        D1["Client 1 (X=A)"] -->|"1st"| DDB["Database\nFinal: X = B"]
        D2["Client 2 (X=B)"] -->|"2nd"| DDB
        D2 -->|"1st (Faster!)"| IDX["Search Index\nFinal: X = A"]
        D1 -->|"2nd (Slower!)"| IDX
    end

    subgraph CDC["Solution: Change Data Capture (Fig. 11-5)"]
        direction LR
        APP["Application\n(Single Write!)"] --> SRC["Source Database\n(System of Record)"]
        SRC -->|"Replication Log"| CAP["CDC Connector\n(Debezium / Log Reader)"]
        CAP --> LOG["Ordered Log\n(Kafka + Compaction)"]
        LOG --> S1["Search Index"]
        LOG --> S2["Cache"]
        LOG --> S3["Data Warehouse"]
    end
```

### Step-by-Step Explanation
1. **Dual writes hazard (Fig. 11-4):** Client 1 (`X = A`) and Client 2 (`X = B`) write to both the DB and search index directly. Network timing delivers them in opposite orders, leaving the two stores **permanently out of sync** without raising any error.
2. **Change Data Capture (CDC, Fig. 11-5):** The application writes **once** to the source database. A CDC connector tails the database's committed replication log and publishes ordered events into a durable log (e.g., Kafka).
3. All derived stores consume the log in the **exact same commit order**, guaranteeing convergence and enabling full rebuilds via **log compaction** (retaining only the latest value per key).

**Key Takeaway:** Never let application code coordinate dual writes to multiple datastores—make one system the leader and feed all derived stores via **CDC** over an ordered log.
- Chapter link: [Chapter 11 — Databases and Streams](../03-Part-III-Derived-Data/Chapter-11/02-Databases-and-Streams.md)

---

## 6. Event Sourcing & CQRS

**Reference:** `Book pp. 457–462 | PDF pp. 479–484` (Ch. 11, Fig. 11-6)

```mermaid
flowchart LR
    CMD["Command\n(Write Side: e.g., Book Seat)"] --> ES["Immutable Event Log\n(Event Store — System of Record)"]
    ES -->|"Replay / Fold Events\n(Calculus: Integral)"| V1["Read View 1\n(Seat Availability Cache)"]
    ES -->|"Replay / Fold Events"| V2["Read View 2\n(Search Index)"]
    ES -->|"Replay / Fold Events"| V3["Read View 3\n(Billing & Audit Summary)"]
    Q["User Queries"] --> V1
    Q --> V2
```

### Step-by-Step Explanation
1. **Event Sourcing:** Instead of mutating current state in place, store every state change as an **immutable domain event** (e.g., *StudentCancelledEnrollment*, not *DELETE row*). Current state is derived by folding the log forward (Kleppmann's calculus analogy: *state = integral of events; changelog = derivative of state*, Fig. 11-6).
2. **CQRS (Command Query Responsibility Segregation):** Write models append validated events to the log; multiple independent read views materialize optimized projections asynchronously for queries.
3. **Key benefits:** Complete audit trail, bug recovery by fixing projection code and replaying history, and freedom to design brand-new read schemas without touching existing writes.

**Key Takeaway:** Event sourcing makes immutable history the source of truth; paired with CQRS, reads and writes evolve and scale completely independently.
- Chapter link: [Chapter 11 — Databases and Streams](../03-Part-III-Derived-Data/Chapter-11/02-Databases-and-Streams.md)

---

## 7. Stream Window Types

**Reference:** `Book pp. 471–472 | PDF pp. 493–494` (Ch. 11, Types of Windows)

```mermaid
flowchart TB
    T["Tumbling Window\n(Fixed, Non-Overlapping)\n[10:00-10:05] [10:05-10:10] [10:10-10:15]"]
    H["Hopping Window\n(Fixed, Overlapping: 5 min size, 1 min hop)\n[10:00-10:05] [10:01-10:06] [10:02-10:07]"]
    SL["Sliding Window\n(Events within 5 min of each other)\n[t_i - 5m .. t_i]"]
    SE["Session Window\n(Variable, Grouped by Activity Gap)\n[Burst 1] ---(30m idle)--- [Burst 2]"]

    T --- H --- SL --- SE
```

### Step-by-Step Explanation
1. **Tumbling window:** Fixed length with zero overlap (e.g., every 1-minute bucket). Every event belongs to *exactly one* window.
2. **Hopping window:** Fixed length with a smaller hop interval (e.g., 5-minute window sliding every 1 minute). Smooths metrics; each event belongs to multiple overlapping windows.
3. **Sliding window:** Contains all events falling within some duration of each other (e.g., 5 minutes), emitting a new window whenever an event enters or exits.
4. **Session window:** No fixed duration—groups closely spaced events for the same user/session and closes after an inactivity timeout (e.g., 30 minutes of silence).

**Key Takeaway:** Always pair windows with **event time** (embedded when the event happened) rather than **processing time** (local node clock) to avoid restart spikes (Fig. 11-7) and straggler corruption.
- Chapter link: [Chapter 11 — Processing Streams](../03-Part-III-Derived-Data/Chapter-11/03-Processing-Streams.md)

---

## 8. Three Types of Stream Joins

**Reference:** `Book pp. 472–476 | PDF pp. 494–498` (Ch. 11, Stream Joins)

```mermaid
flowchart TB
    subgraph SS["1. Stream-Stream Join (Window Join)"]
        direction LR
        S1["Search Event Stream"] --> W["State Window\n(Buffer Recent Events)"]
        S2["Click Event Stream"] --> W
        W --> O1["Click-Through Rate"]
    end

    subgraph ST["2. Stream-Table Join (Enrichment)"]
        direction LR
        EV["Activity Event Stream"] --> E1["Operator +\nLocal Profile Copy"]
        DB["User Profile DB\n(CDC Updates Table)"] --> E1
        E1 --> O2["Enriched Events"]
    end

    subgraph TT["3. Table-Table Join (Materialized View)"]
        direction LR
        T1["Tweets CDC Stream"] --> MV["Maintained Timeline\nView (Both Cached)"]
        T2["Follows CDC Stream"] --> MV
        MV --> O3["Live Home Timelines"]
    end
```

### Step-by-Step Explanation
1. **Stream-stream join:** Both inputs are unbounded event streams (e.g., searches and clicks). The processor indexes recent events from both streams inside a bounded **time window** and emits matches as pairs arrive.
2. **Stream-table join:** Enriches a live event stream (e.g., user activity) against a slowly changing reference table (e.g., user profiles). A CDC stream keeps a local copy of the table up to date so joins run without remote RPCs.
3. **Table-table join:** Both inputs are CDC changelogs of tables (e.g., `tweets` and `follows`). The processor maintains a continuously updated **materialized view** (equivalent to SQL `JOIN` kept live on every insert/update/delete).

**Key Takeaway:** All three joins require **local stateful indexing** inside the stream processor—and careful handling of **event-time ordering** when joining slowly changing tables (*time-dependence of joins*).
- Chapter link: [Chapter 11 — Processing Streams](../03-Part-III-Derived-Data/Chapter-11/03-Processing-Streams.md)

---

## 9. Flink Asynchronous Checkpointing Barrier

**Reference:** `Book pp. 477–478 | PDF pp. 499–500` (Ch. 11, Fault Tolerance)

```mermaid
flowchart LR
    SRC["Input Stream:\n[e4] [e3] |BARRIER n| [e2] [e1]"] --> OP1["Operator 1\n(Processes e1, e2)"]
    OP1 -->|"On Receiving Barrier n:\nSnapshot Local State"| S1["Durable Checkpoint n\n(Distributed Storage)"]
    OP1 -->|"Forward Barrier n"| OP2["Operator 2\n(Aligns Barriers, Snapshots)"]
    OP2 -->|"Ack Snapshot"| S1
    S1 -.->|"On Crash: Restore Checkpoint n\n& Replay Log From Offset n"| SRC
```

### Step-by-Step Explanation
1. Stream processors cannot wait for an unbounded stream to "finish" before writing durable output.
2. Flink implements barrier-based distributed snapshotting (*known externally as the **Chandy-Lamport** algorithm — DDIA describes the barrier mechanism without naming it explicitly*): periodically injecting special **checkpoint barriers** (`BARRIER n`) into every input stream.
3. When an operator receives `BARRIER n` on all inputs, it snapshots its local operator state asynchronously to durable storage and forwards the barrier downstream—creating a consistent global cut without halting the pipeline.
4. On crash, all operators roll back to the latest completed checkpoint `n` and replay input streams from offset `n`, achieving **effectively-once** semantics.

**Key Takeaway:** Checkpointing separates *input processing latency* from *fault-tolerance durability*—offering lower latency than microbatching while preserving exact state consistency across failures.
- Chapter link: [Chapter 11 — Processing Streams](../03-Part-III-Derived-Data/Chapter-11/03-Processing-Streams.md)
