# 06 — Revision Notes (Chapter 10: Batch Processing)

> **Fast-review cheat sheet:** Everything high-yield from DDIA Chapter 10 (**Book pp. 389–431 | PDF pp. 411–453**) plus Part III context (**Book pp. 385–387 | PDF pp. 407–409**).

---

## 1. One-Line Mental Model

> **Batch processing takes immutable, bounded inputs on shared storage and runs fault-tolerant, partitioned, side-effect-free transformations to produce immutable derived outputs—scaling the Unix philosophy from one machine to thousands.**

---

## 2. Core Definitions & Distinctions

- **System of record:** Authoritative source of truth (each fact stored once, wins conflicts).
- **Derived data system:** Recomputable transformation of source data (caches, indexes, materialized views, recommendations). Depends on *usage*, not engine.
- **Services vs. Batch vs. Stream:**
  - *Online (service):* request/response → optimize **response time & availability**.
  - *Offline (batch):* bounded input → optimize **throughput**.
  - *Nearline (stream):* unbounded events → continuous low-latency processing (Ch 11).
- **Working set:** Data needing random access in RAM (distinct keys, *not* total rows). Exceeding RAM → **external mergesort** (sequential I/O, like SSTables/LSM-trees).
- **Shuffle:** Partition mapper outputs by `hash(key)` + sort locally + copy to reducers. **Zero randomness.**
- **HDFS:** Open-source GFS; **shared-nothing** (commodity disks + normal network + NameNode metadata + replication or erasure coding). Erasure coding and object stores sacrifice single-node data locality.
- **Human fault tolerance (Nathan Marz):** Immutable inputs/outputs let you roll back buggy code to `v1` and rerun cleanly—minimizing irreversibility.
- **Sushi principle:** *"Raw data is better"* (schema-on-read in data lakes vs. schema-on-write in MPP warehouses).

---

## 3. High-Yield Architecture Map

```mermaid
flowchart LR
    U["Unix Roots (stdin/stdout, sort, immutable files)"] --> MR["MapReduce (HDFS stages, task retries)"]
    MR --> J["Joins (Sort-Merge, Broadcast, Partitioned, Merge)"]
    MR --> OUT["Batch Outputs (Search Index, Read-Only KV)"]
    MR --> DF["Dataflow Engines (Spark, Tez, Flink DAGs)"]
    DF --> G["Graphs (Pregel / BSP)"]
    DF --> SQL["Declarative APIs (CBO, Vectorization, Codegen)"]
    OUT -.->|"Bounded -> Unbounded"| ST["Ch 11: Stream Processing"]
```

**Diagram explanation:** Unix principles power MapReduce's distributed execution, joins, and immutable outputs. Dataflow engines fix MapReduce's HDFS-materialization bottlenecks, adding iterative graph models (Pregel/BSP) and declarative SQL optimizers. Removing the "bounded input" assumption leads directly to Chapter 11 (stream processing).

---

## 4. Key Numbers & Facts to Remember

| Fact | Value / Detail | Source |
| :--- | :--- | :--- |
| PDF page offset | `PDF page = Book page + 22` | Verified |
| Ch 10 page range | Book pp. 389–438 \| PDF pp. 411–460 (81 references) | Ch 10 |
| Complex MR workflow size | **50–100 chained jobs** (e.g., recommendations) | Book p. 403 \| PDF p. 425 |
| Borg preemption rate (1-hr task) | **~5%** (>10× hardware failure rate!) | Book p. 418 \| PDF p. 440 |
| Preemption chance (100 × 10-min tasks) | **>50%** at least one task killed | Book p. 418 \| PDF p. 440 |
| Historical precursor | Hollerith punch cards (1890), IBM sorters (1940s–50s) | Book p. 390 \| PDF p. 412 |
| Google's original MR paper | Dean & Ghemawat, **2004** (index = 5–10 jobs → Percolator) | Book pp. 390, 411 |

---

## 5. Join Cheat Table (Must-Know for Interviews)

| Join | Preconditions | Reducers? | RAM Needed | Output Order |
| :--- | :--- | :--- | :--- | :--- |
| **Sort-merge (reduce-side)** | None (general) | Yes | 1 dim record (with secondary sort) | Join key |
| **Broadcast hash** | Small table fits in RAM *(or local index)* | **No** | Small table | Large input |
| **Partitioned/bucketed hash** | Same key, # buckets, hash fn | **No** | 1 bucket of small table | Large input |
| **Map-side merge** | Same buckets **+ sorted** | **No** | O(1) streaming | Join key |

**Skew fixes:** Pig skewed join (sample + spray + replicate) | Crunch sharded join (explicit hot keys) | Hive skewed join (separate files + map-side) | Two-stage aggregation (`GROUP BY`).

---

## 6. MapReduce vs. Dataflow Engines vs. MPP

| Feature | MapReduce | Spark / Tez / Flink | MPP DB |
| :--- | :--- | :--- | :--- |
| **Execution** | Rigid map→sort→reduce, HDFS barrier | Flexible DAG, pipelined/RAM | Tuned parallel SQL |
| **Sort** | Always | Only where required | Only where required |
| **Fault tolerance** | Per-task retry (HDFS intermediate) | Lineage (Spark) / checkpoint (Flink) | Often abort entire query |
| **Code flexibility** | Arbitrary Java/streaming | Arbitrary UDFs + SQL | Mostly SQL |
| **Storage** | Arbitrary bytes (schema-on-read) | Arbitrary + Parquet/Avro | Strict schema-on-write |

---

## 7. Quick Checklists

### Why Batch Outputs Should Be Immutable Offline Files (Not Direct DB Writes)
- [ ] Avoids slow network round-trips per record
- [ ] Prevents overwhelming live OLTP DB
- [ ] Preserves all-or-nothing atomicity on speculative/retried tasks
- [ ] Enables instant rollback (`v2` → `v1`) — **human fault tolerance**
- [ ] Zero WAL needed (read-only files: **Voldemort, Terrapin, ElephantDB, HBase bulk load**)

### Pregel / BSP Essentials
- [ ] "Thinking like a vertex" — state kept in RAM across iterations
- [ ] Synchronous supersteps: round `N` msgs delivered **exactly once** in round `N+1`
- [ ] Inactive vertices do zero work; periodic checkpointing for fault tolerance
- [ ] **Check single-machine first!** (GraphChi / COST paper — network traffic can dwarf graph)

### Dataflow Determinism Checklist
- [ ] No unseeded RNGs
- [ ] No dependence on unstable hash-table iteration order
- [ ] No system-clock calls or queries to live external DBs
- [ ] Materialize explicitly if intermediate data is tiny or very CPU-heavy

---

## 8. Common Misconceptions & Exam Traps

1. **Trap:** *"Shuffle randomly redistributes data."* → **False.** It deterministically hashes keys to reducers, sorts, and copies.
2. **Trap:** *"MapReduce handles hot keys automatically."* → **False.** Hash partitioning sends all records for a hot key to *one* straggler reducer unless you use skewed/sharded join or two-stage aggregation.
3. **Trap:** *"A dataflow DAG is the same as graph processing."* → **False.** Dataflow DAG = graph of *operators* over tuples; graph processing (Pregel) = *data itself* is a graph.
4. **Trap:** *"Distributed graph processing is always faster."* → **False.** Cross-node edges cause huge message overhead; single-machine engines often win when the graph fits on one host.
5. **Trap:** *"Sort operators can be fully pipelined."* → **False.** Sorting is blocking—it must read all input before emitting the first output record.
6. **Trap:** *"Querying the live DB from a mapper is fine for small enrichment tables."* → **False.** It breaks determinism and can crush the live DB—export a snapshot (ETL) and use a broadcast hash join.
7. **Trap:** *"MPP databases invented parallel joins after MapReduce."* → **False.** MPP systems (Gamma, Teradata, NonStop SQL) implemented them >10 years earlier.
8. **Trap:** *"Erasure coding keeps HDFS data locality."* → **False.** Reconstructing a block requires pulling chunks from multiple machines.
