# Chapter 10: Batch Processing

> **Source:** *Designing Data-Intensive Applications* by Martin Kleppmann (O'Reilly, 2017)
> **Chapter Range:** Book pp. 389–438 | PDF pp. 411–460 *(note: Book pp. 431–436 are references; Book pp. 437–438 / PDF pp. 459–460 are blank)*
> **Part Context:** Part III — *Derived Data* (Introduction: Book pp. 385–388 | PDF pp. 407–410)
> **Page Convention:** `Book p. X | PDF p. Y`, where `PDF page = Book page + 22`

---

## Part III Context: Systems of Record vs. Derived Data

Parts I and II of DDIA focused on designing a **single database** serving online read/write requests. Part III widens the lens to real-world architectures that combine **multiple disparate data systems**—OLTP databases, caches, search indexes, data warehouses, and analytics engines—into one coherent system (**Book p. 385 | PDF p. 407**).

The core organizing distinction of Part III (**Book p. 386 | PDF p. 408**):

| Concept | Definition | Examples |
| :--- | :--- | :--- |
| **System of record** (*source of truth*) | Authoritative store where new data (e.g., user input) is written first. Each fact is represented once (typically normalized). Wins whenever two systems disagree. | Primary OLTP relational DB, authoritative event log |
| **Derived data system** | Result of taking existing data and transforming/processing it into another representation. Can always be recreated from the source of truth if lost. | Caches, search indexes, materialized views, denormalized copies, recommendation matrices |

> **Key insight (book):** A database or storage engine is not inherently a system of record or a derived data system—the distinction depends on *how your application uses it* (**Book p. 386 | PDF p. 408**). Clarifying dataflow (inputs, outputs, dependencies) prevents fragile ad-hoc synchronization.

Part III roadmap (**Book p. 387 | PDF p. 409**):
- **Chapter 10 (this chapter):** Batch-oriented dataflow systems operating on *bounded* datasets.
- **Chapter 11:** Stream processing operating on *unbounded* event streams with lower latency.
- **Chapter 12:** Combining these ideas to build reliable, scalable, maintainable, and ethical data systems.

---

## Chapter Learning Objectives

After studying Chapter 10, you should be able to:

1. Distinguish **services (online)**, **batch processing (offline)**, and **stream processing (nearline)** by workload shape and primary performance metric.
2. Explain how the **Unix philosophy** (pipes, uniform interface, separation of logic and wiring, immutability, transparency) directly inspired distributed batch processing.
3. Trace **MapReduce** execution end-to-end on a distributed filesystem (**HDFS** / **shared-nothing** storage), including splits, data locality, partitioned sorting, shuffle, merge, and workflow chaining.
4. Design and compare **reduce-side joins** (sort-merge join, secondary sort, hot-key/skew mitigation) and **map-side joins** (broadcast hash join, partitioned/bucketed hash join, map-side merge join).
5. Explain why batch workflows produce **immutable derived outputs** (search indexes, offline key-value stores) instead of mutating live production databases, and connect this to **human fault tolerance**.
6. Contrast **Hadoop** with **MPP data warehouses** across storage diversity (data lake / schema-on-read), processing model diversity, and fault tolerance under frequent preemption (**Borg**).
7. Explain how **dataflow engines** (**Spark**, **Tez**, **Flink**) eliminate MapReduce's unnecessary materialization and stage barriers, handle fault tolerance via lineage or state checkpoints, and require determinism.
8. Summarize specialized **iterative graph processing** (**Pregel / BSP**, single-machine caveats) and the shift toward **high-level declarative APIs**, cost-based optimization, and code generation.

---

## Chapter Architecture Overview

```mermaid
flowchart TD
    S["System of Record (OLTP DB, Event Logs)"] -->|"Periodic snapshot or log export"| FS["Distributed Filesystem or Object Store (HDFS, S3)"]
    FS --> U["Unix Philosophy Roots (Single-Machine Pipelines, Sort, Immutability)"]
    U -.->|"Scale beyond one machine"| MR["MapReduce (Chained Jobs, HDFS Materialization)"]
    U -.->|"Preserve pipelined streaming"| DF["Dataflow Engines (Spark, Tez, Flink DAGs)"]
    MR --> J["Distributed Joins and Grouping (Sort-Merge, Hash, Skew Handling)"]
    DF --> J
    DF --> G["Iterative Graph Engines (Pregel / BSP: Giraph, GraphX, Gelly)"]
    J --> H["High-Level APIs and Optimizers (Hive, Pig, Spark SQL, Flink)"]
    H --> O["Immutable Derived Outputs (Search Indexes, Read-Only KV Stores, Analytics)"]
    O -->|"Atomic switchover or bulk load"| Q["Serving Systems (Low-Latency Reads)"]
```

**Diagram explanation:** Batch processing starts by reading bounded snapshots or raw logs from systems of record stored in a distributed filesystem or object store. The design principles come straight from single-machine Unix pipelines—immutability, composable operators, and sorting for larger-than-RAM data. MapReduce scaled those ideas to thousands of machines using materialized HDFS stages, while modern dataflow engines (Spark, Tez, Flink) re-introduced pipelined, operator-DAG execution. Both support distributed joins, grouping, and high-level declarative APIs, ultimately emitting immutable derived outputs (such as search indexes or read-only key-value stores) that serving systems load atomically for fast online reads.

---

## Notes Index

| File | Topics Covered | Book / PDF Pages |
| :--- | :--- | :--- |
| [01-Batch-Processing-with-Unix-Tools.md](01-Batch-Processing-with-Unix-Tools.md) | Services vs. batch vs. stream; nginx log analysis pipeline; custom script vs. command chain; sorting vs. in-memory aggregation; Unix philosophy; uniform interface; separation of logic & wiring; transparency & experimentation | Book pp. 389–397 \| PDF pp. 411–419 |
| [02-MapReduce-and-Distributed-Filesystems.md](02-MapReduce-and-Distributed-Filesystems.md) | HDFS, shared-nothing & object stores; MapReduce execution, shuffle & chaining; reduce-side joins, secondary sort & skew handling; map-side joins; search indexes & offline KV store builds; output philosophy; Hadoop vs. MPP & fault tolerance | Book pp. 397–418 \| PDF pp. 419–440 |
| [03-Beyond-MapReduce.md](03-Beyond-MapReduce.md) | Materialization of intermediate state; dataflow engines (Spark, Tez, Flink); lineage vs. checkpoint fault tolerance & determinism; graph processing & Pregel/BSP; high-level APIs, declarative optimizers, vectorization & domain specialization | Book pp. 419–431 \| PDF pp. 441–453 |
| [04-Tradeoffs-and-Comparisons.md](04-Tradeoffs-and-Comparisons.md) | Comprehensive comparison matrices & decision flowchart: system types, execution engines, join algorithms, skew mitigation, offline vs. online writes, sorting vs. hashing, materialization vs. pipelining, schema-on-read vs. write | Cross-chapter synthesis |
| [05-Interview-Questions.md](05-Interview-Questions.md) | 10 Beginner, 10 Intermediate, 10 Advanced, and 5 Scenario-Based System Design Q&As with detailed reasoning answers | Full chapter |
| [06-Revision-Notes.md](06-Revision-Notes.md) | High-yield exam & interview cheat sheet: mental models, key stats, join table, engine comparison, common traps, and quick summary diagram | Full chapter |

---

## Book Figures & Key Citations

| Book Figure | Description | Location |
| :--- | :--- | :--- |
| Figure 10-1 | MapReduce job execution with 3 mappers, partitioned/sorted local files, shuffle, and 3 reducers | Book p. 401 \| PDF p. 423 |
| Figure 10-2 | Star-schema join between user activity events (fact table) and user profiles (dimension table) | Book p. 404 \| PDF p. 426 |
| Figure 10-3 | Reduce-side sort-merge join on `user_id` with secondary sort placing profile records before events | Book p. 405 \| PDF p. 427 |

> **References note:** Chapter 10 cites 81 references (**Book pp. 431–436 | PDF pp. 453–458**), notably Dean & Ghemawat's original MapReduce paper (2004), DeWitt & Stonebraker's critique (2008), McIlroy et al.'s Unix pipe principles (1978), Borg/Verma et al. on cluster preemption, Spark RDDs, Tez, Flink, Dryad, Pregel, FlumeJava, and McSherry et al.'s COST paper.

---

## Navigation & Cross-Chapter Links

- **Previous:** [Chapter 9 — Consistency and Consensus](../../02-Part-II-Distributed-Data/Chapter-09/README.md) · **Next:** [Chapter 11 — Stream Processing](../Chapter-11/README.md)
- **Related:** [Ch 2 — MapReduce Querying](../../01-Part-I-Foundations/Chapter-02/02-Query-Languages-for-Data.md) · [Ch 3 — OLAP & Columnar Storage](../../01-Part-I-Foundations/Chapter-03/03-Column-Oriented-Storage.md) · [Ch 4 — Avro & Encoding](../../01-Part-I-Foundations/Chapter-04/01-Formats-for-Encoding-Data.md) · [Ch 12 — Data Integration](../Chapter-12/01-Data-Integration.md)
