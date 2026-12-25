# 03 — Beyond MapReduce

> **Source Range:** Book pp. 419–431 | PDF pp. 441–453
> **Key Idea:** MapReduce solved distributed scale on commodity hardware, but materializing every intermediate step to HDFS made complex workflows slow and clunky. Dataflow engines (Spark, Tez, Flink), iterative graph frameworks (Pregel/BSP), and declarative query optimizers recovered the efficiency of Unix pipes and MPP databases while keeping fault tolerance and generality.

---

## 1. Materialization of Intermediate State (**Book pp. 419–420 | PDF pp. 441–442**)

Writing raw MapReduce jobs is simple to understand conceptually, yet laborious in practice—even a join must be hand-coded. Worse, MapReduce passes data from Job A to Job B by **fully materializing** Job A's output to HDFS files.

- **When materialization helps:** Datasets **published for wide reuse** across multiple jobs and teams benefit from HDFS directories (loose coupling, transparency, easy restart).
- **When materialization hurts:** **Private intermediate state** passed solely between consecutive stages of one workflow (e.g., 50–100 chained MapReduce jobs for recommendation systems).

### Three Downsides vs. Unix Pipes (**Book p. 420 | PDF p. 442**)

1. **Stage barrier (straggler delay):** Job B cannot start until *every single task* in Job A finishes. One skewed/slow straggler stalls the whole pipeline. Unix pipes, by contrast, start all processes concurrently and stream incrementally.
2. **Redundant mappers:** Mappers frequently just read the previous reducer's output and re-emit it for the next sort/partition—work that could be fused into the preceding reducer.
3. **Unnecessary HDFS replication:** Replicating ephemeral temporary files across multiple machines is overkill for transient state.

---

## 2. Dataflow Engines (**Book pp. 421–422 | PDF pp. 443–444**)

To overcome MapReduce's limitations, distributed **dataflow engines** emerged—most famously **Apache Spark**, **Apache Tez**, and **Apache Flink** (inspired by research systems **Dryad** and **Nephele**).

Instead of breaking a workflow into isolated alternating map/reduce jobs, a dataflow engine models the **entire workflow as one job** represented as a directed acyclic graph (DAG) of **operators**.

```mermaid
flowchart TD
    subgraph MR["Chained MapReduce Jobs (Rigid Stages + HDFS Barriers)"]
        I1["HDFS Input"] --> M1["Map 1"] --> R1["Reduce 1"]
        R1 --> H1["Materialize to HDFS (Replicated + Barrier!)"]
        H1 --> M2["Redundant Map 2"] --> R2["Reduce 2"]
        R2 --> H2["Materialize to HDFS"]
    end

    subgraph DF["Dataflow Engine DAG (Spark / Tez / Flink)"]
        I2["HDFS Input"] --> OP1["Operator 1 (Filter / Map)"]
        I3["Small Dim Input"] -->|"Broadcast edge"| OP2["Operator 2 (Hash Join)"]
        OP1 -->|"Partition edge (no sort!)"| OP2
        OP2 -->|"Repartition + Sort edge"| OP3["Operator 3 (Aggregate)"]
        OP3 --> O2["Final HDFS Output"]
    end
```

**Diagram explanation:** MapReduce enforces rigid Map→Shuffle/Sort→Reduce stages separated by full HDFS materialization and barriers. A dataflow engine runs the entire multi-stage workflow as a single job, connecting flexible **operators** with specialized data-movement edges—sorting *only* where required, fusing consecutive tasks to remove redundant mappers, and streaming records through RAM or local disk buffers rather than replicating temporary data in HDFS.

### Three Flexible Edge Types (**Book p. 421 | PDF p. 443**)

1. **Repartition and sort by key** (equivalent to MapReduce's shuffle): used for sort-merge joins and grouping.
2. **Partition by key without sorting:** used for **partitioned hash joins**, skipping the expensive sort step.
3. **Broadcast:** sends one operator's output to every partition of the downstream operator (**broadcast hash joins**).

### Six Advantages Over MapReduce (**Book pp. 421–422 | PDF pp. 443–444**)

1. **Sort only where needed** instead of unconditionally between every stage.
2. **Eliminate unnecessary map tasks** by folding stateless transforms into the preceding operator.
3. **Global DAG visibility for locality:** the scheduler knows all dependencies and can co-locate producer and consumer tasks on the same node using shared memory buffers.
4. **No HDFS replication for intermediate state:** kept in RAM or local disk only.
5. **Reduced stage barriers:** operators start as soon as their inputs are ready (especially pipelined execution).
6. **JVM reuse:** avoids launching a fresh JVM process per task as classic MapReduce does.

### Architectural Differences: Tez vs. Spark vs. Flink

| Engine | Architecture | Key Trait |
| :--- | :--- | :--- |
| **Apache Tez** | Thin execution library | Relies on **YARN's** existing shuffle service for copying data between nodes |
| **Apache Spark** | Full standalone framework | Own scheduler, network layer, and APIs; tracks lineage via **RDDs** |
| **Apache Flink** | Full standalone framework | Own scheduler, network layer, APIs; emphasizes **pipelined execution** & unified batch/stream |

> **Portability bonus:** High-level tools (**Pig**, **Hive**, **Cascading**) can switch their execution backend from MapReduce to **Tez** or **Spark** via a configuration change without rewriting pipeline logic (**Book p. 422 | PDF p. 444**).

---

## 3. Fault Tolerance in Dataflow Engines (**Book pp. 422–423 | PDF pp. 444–445**)

Because intermediate data is no longer replicated in HDFS, if a machine fails mid-job the engine must **recompute** the lost data from surviving upstream partitions or the original HDFS input.

```mermaid
flowchart LR
    subgraph Spark["Spark: Lineage Recomputation"]
        SI["HDFS Input"] --> S1["RDD 1 (Map)"] --> S2["RDD 2 (Filter)"] --> S3["Lost Partition!"]
        SI -.->|"Replay lineage graph"| S3
    end

    subgraph Flink["Flink: Operator State Checkpointing"]
        FI["HDFS Input"] --> F1["Op 1"] --> F2["Op 2 (Periodic State Snapshot)"] --> F3["Failed Op"]
        F2 -.->|"Restore latest checkpoint + replay"| F3
    end
```

**Diagram explanation:** Spark remembers *how* each **Resilient Distributed Dataset (RDD)** was derived (its lineage graph) and recomputes only lost partitions from upstream data. Flink periodically **checkpoints operator state** so failed operators resume without replaying the entire job from scratch. Both avoid the write amplification of eagerly replicating every intermediate step to HDFS.

### Why Determinism Is Critical (**Book pp. 422–423 | PDF pp. 444–445**)

- Recomputing lost state only produces consistent results if operators are **deterministic**—given the same input, they always emit the same output.
- Subtle sources of **nondeterminism**:
  - Iterating over hash tables with randomized iteration order
  - Unseeded random number generators (RNGs)
  - Reading the system clock or external mutable services
- If a recomputed record disagrees with records already consumed downstream, it causes **contradictions**—forcing cascading kills and restarts of downstream tasks (or silently corrupting outputs).
- **Fixes:** Use fixed RNG seeds, sort where order affects output, and isolate side effects.
- **Materialization vs. recomputation rule:** If an intermediate dataset is *much smaller* than its source or *very CPU-intensive* to compute, explicitly materializing it to disk/HDFS is cheaper than recomputing on failure.

### Pipelining vs. Blocking Operators (**Book p. 423 | PDF p. 445**)

- MapReduce ≈ writing temporary files between steps; dataflow engines ≈ Unix pipes (**pipelined execution**, especially Flink).
- **Exception:** Operators like **global sort** are inherently **blocking**—they must consume *all* input before emitting the very first output record (since the final input record could be the minimum key).
- Job **inputs** and **final outputs** typically remain immutable, materialized datasets on HDFS.

---

## 4. Graphs and Iterative Processing (**Book pp. 424–426 | PDF pp. 446–448**)

Many analytics workloads examine an entire graph iteratively—for example, **PageRank** or **transitive closure** (e.g., finding all ancestors of a node, DDIA Ch 2 Figure 2-6).

> **Terminology warning (book note box, p. 424 | PDF p. 446):** Do *not* confuse a **dataflow DAG** (the graph of *operators* processing relational tuples) with **graph processing** (where the *data itself* is a graph of vertices and edges).

### Why Plain MapReduce Fails at Iteration

MapReduce is strictly **single-pass**: an external scheduler loop must re-run a brand-new job for every iteration, re-reading the *entire* graph from HDFS even if only a tiny fraction of vertices changed state.

### Pregel & Bulk Synchronous Parallel (BSP) (**Book pp. 424–425 | PDF pp. 446–447**)

Inspired by Valiant's **BSP model** and Google's **Pregel**, implemented in **Apache Giraph**, **Spark GraphX**, and **Flink Gelly**:

```mermaid
flowchart LR
    V1["Vertex A (State in RAM)"] -->|"Send messages along edges"| BAR["Superstep Barrier (Deliver all round N msgs)"]
    V2["Vertex B (State in RAM)"] -->|"Send messages along edges"| BAR
    BAR -->|"Superstep N+1: Process msgs exactly once"| V1
    BAR -->|"Inactive vertices do zero work"| V3["Vertex C (Halted)"]
```

**Diagram explanation:** Pregel uses a **"thinking like a vertex"** model. Unlike stateless MapReduce mappers, each vertex **retains state in memory** across iterations and only wakes up when it receives messages. Execution proceeds in synchronous **supersteps**: messages sent along edges in round `N` are delivered *exactly once* in round `N+1`. Inactive subgraphs consume zero CPU, and the algorithm terminates when all vertices vote to halt.

- **Similarity to actor model (Ch 4, Book p. 138):** Each vertex resembles an actor exchanging messages, except BSP adds **fault tolerance / durability** and **fixed synchronous rounds**.
- **Fault tolerance:** Periodic **checkpointing** of all vertices to durable storage. On crash, either roll back all partitions to the last checkpoint, or (if deterministic with **message logging**) recover only the failed partition.

### The Single-Machine Graph Reality Check (**Book pp. 425–426 | PDF pp. 447–448**)

- Partitioning graphs arbitrarily by vertex ID puts connected vertices on different machines—creating massive network overhead where **inter-node messages can exceed the size of the graph itself**.
- Citing McSherry et al.'s **COST** paper (*Scalability! But at what COST?*): for graphs that fit in a single machine's RAM (or even SSD/disk using **GraphChi**), a **single-machine implementation often outperforms a distributed cluster**. Distributed graph engines become essential only when a graph genuinely cannot fit on one machine.

---

## 5. High-Level APIs and Languages (**Book pp. 426–429 | PDF pp. 448–451**)

Once scaling to 10,000+ machines and petabytes became a solved problem, engineering focus shifted to **programming model usability, execution efficiency, and domain breadth**.

- **High-level relational APIs:** Hive, Pig, Cascading, Crunch, Spark, and Flink (heavily inspired by Google's **FlumeJava**) expose high-level operators (`join`, `group`, `filter`, `aggregate`) and interactive shells that echo the Unix philosophy of fast experimentation.

### 5.1 Declarative Query Languages & Optimization (**Book pp. 427–428 | PDF pp. 449–450**)

- **Cost-based query optimizers** (Hive 0.14+, Spark SQL, Flink) analyze statistics and automatically choose join algorithms (broadcast vs. sort-merge vs. partitioned hash) and reorder joins—eliminating manual physical-plan tuning.
- **UDFs vs. performance:** Arbitrary callback functions let engineers import existing Maven/npm/PyPI libraries (ML, NLP, stats, image processing), but invoking a user callback per row adds CPU overhead.
- **Vectorization & code generation:** Declarative APIs let engines skip unused columns (**column-oriented projection**, Ch 3 Book p. 95) and emit tight loops (**vectorized execution**, Ch 3 Book p. 99):
  - **Spark** generates optimized **JVM bytecode** at runtime.
  - **Impala** generates native machine code via **LLVM**.

### 5.2 Specialization for Different Domains (**Book pp. 428–429 | PDF pp. 450–451**)

- **Machine Learning:** **Apache Mahout** (runs on MapReduce, Spark, Flink); **MADlib** (in-database ML inside MPP Apache HAWQ).
- **Spatial Analytics:** Specialized *k*-nearest-neighbor algorithms (e.g., quadtrees on Flink).
- **Bioinformatics / Genome Analysis:** Approximate string matching on Spark (e.g., GATK).
- **Grand convergence:** Batch dataflow engines increasingly resemble MPP databases (declarative SQL, cost-based optimizers, vectorization, codegen), while MPP databases adopt richer extensibility and HDFS/object-store formats.

---

## 6. Chapter Summary & Bridge to Stream Processing (**Book pp. 429–431 | PDF pp. 451–453**)

All distributed batch frameworks solve **two fundamental problems**:
1. **Partitioning:** Spreading data and computation across machines (hash partitioning, sorting, secondary sort, skew mitigation, map-side joins).
2. **Fault tolerance:** Surviving frequent hardware crashes and cluster preemptions (stateless operators, immutable inputs/outputs, safe retries, lineage/checkpoints).

The defining assumption of **batch processing** is that **input is bounded**—it has a fixed, known size, so every job eventually *completes*. **Chapter 11 (Stream Processing)** removes that assumption: inputs are **unbounded streams**, meaning a job never finishes because new events can always arrive.

---

## 7. Additional Implementation Example — Declarative PySpark SQL Equivalent

> **Additional implementation example — not in book:** Shows how a declarative DataFrame/SQL engine expresses the Chapter 10 star-schema join (Figure 10-2) and top-URL aggregation in a few lines, letting the optimizer pick broadcast vs. sort-merge join automatically.

```python
from pyspark.sql import SparkSession, functions as F

spark = SparkSession.builder.appName("ch10-demo").getOrCreate()
reference_year = 2026  # Pass explicitly (never read wall-clock inside job!)

events = spark.read.parquet("hdfs:///data/activity_events")      # Large fact table
users  = spark.read.parquet("hdfs:///data/user_profiles_snap")   # Snapshot dimension table

# Cost-based optimizer chooses broadcast hash join if users fits threshold,
# otherwise partitioned/sort-merge join; projects only needed columns!
result = (
    events.select("user_id", "url")
    .join(F.broadcast(users.select("user_id", "birth_year")), on="user_id", how="inner")
    .withColumn("age_bracket", (F.floor((F.lit(reference_year) - F.col("birth_year")) / 10) * 10))
    .groupBy("url", "age_bracket")
    .count()
    .orderBy(F.desc("count"))
)

result.write.mode("overwrite").parquet("hdfs:///derived/url_age_stats/v1")
```

---

## Cross-References

- **Ch 2 (Figure 2-6):** Transitive closure example revisited in graph processing.
- **Ch 3 (Book pp. 95, 99, 101):** Columnar projection, vectorized execution, and materialized views.
- **Ch 4 (Book p. 138):** Actor model comparison to Pregel/BSP.
- **Ch 11:** Stream processing — removing the *bounded input* assumption.
