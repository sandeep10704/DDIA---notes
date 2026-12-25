# 05 — Interview Questions (Chapter 10: Batch Processing)

> **Structure:** 10 Beginner, 10 Intermediate, 10 Advanced, and 5 Scenario-Based System Design Q&As — every answer includes detailed reasoning grounded in DDIA Chapter 10 (**Book pp. 389–431 | PDF pp. 411–453**).

---

## Beginner Questions (1–10)

### B1. What is the difference between a system of record and a derived data system?
**Answer:** A **system of record** (source of truth) is the authoritative datastore where new facts are written first, usually normalized so each fact appears once; if two systems disagree, the system of record wins. A **derived data system** transforms existing data into another view—caches, search indexes, materialized views, recommendation outputs—that is redundant but optimized for reads and can always be recreated from the source of truth (**Book p. 386 | PDF p. 408**). Crucially, the distinction describes *how your app uses* a database, not the technology itself.

### B2. Compare services (online), batch (offline), and stream (nearline) systems.
**Answer:** **Services** handle client requests synchronously with low **response time** and high **availability** as primary metrics. **Batch systems** process large, bounded datasets in background jobs (minutes to days) optimizing for **throughput**. **Stream systems** sit between them, continuously processing unbounded events shortly after arrival with lower latency than batch and no request/response cycle (**Book pp. 389–390 | PDF pp. 411–412**).

### B3. Explain what each command does in `cat access.log | awk '{print $7}' | sort | uniq -c | sort -r -n | head -n 5`.
**Answer:** `awk '{print $7}'` extracts the 7th whitespace-delimited field (the URL). `sort` groups identical URLs adjacently. `uniq -c` collapses consecutive identical lines and prefixes each with its count. `sort -r -n` sorts those counts numerically descending. `head -n 5` outputs the top 5 URLs (**Book pp. 391–392 | PDF pp. 413–414**).

### B4. What is the "working set" of a batch aggregation, and why does it matter for memory?
**Answer:** The working set is the data requiring random access in RAM. For counting URL hits, it depends on the number of **distinct URLs**, not total log lines (**Book p. 393 | PDF p. 415**). If distinct keys fit in RAM, an in-memory hash table is fast; if they exceed RAM, it thrashes or OOMs, whereas external `sort` + `uniq -c` spills sequentially to disk and keeps `uniq -c` at O(1) memory.

### B5. What are the core ideas of the Unix philosophy mentioned in Chapter 10?
**Answer:** Do one thing well; expect every program's output to become another unknown program's input (no extraneous headers/interactive prompts); prototype early and don't hesitate to rebuild; build/use tools rather than doing repetitive manual work (**Book pp. 394–395 | PDF pp. 416–417**). This yields a uniform byte-stream interface, separation of logic and wiring via `stdin`/`stdout` pipes, and high transparency/experimentation.

### B6. What is a shared-nothing distributed filesystem like HDFS, and how does it differ from NAS/SAN?
**Answer:** NAS/SAN (**shared-disk**) relies on specialized storage hardware and Fibre Channel interconnects. **HDFS** (**shared-nothing**) runs a daemon on commodity servers with local disks connected by ordinary datacenter Ethernet, using a central **NameNode** to track block locations and replicating blocks (or using erasure coding) across machines for fault tolerance at petabyte scale (**Book pp. 398–399 | PDF pp. 420–421**).

### B7. What are the four steps executed by a single MapReduce job?
**Answer:** (1) Read input files from HDFS and split into records; (2) Call the **mapper** per record to emit zero or more key-value pairs; (3) Implicitly partition and **sort** all pairs by key; (4) Call the **reducer** per distinct key with a streaming iterator over its values, writing output to HDFS (**Book pp. 399–400 | PDF pp. 421–422**).

### B8. Why does finding the top-N URLs by count take *two* MapReduce jobs instead of one?
**Answer:** Each MapReduce job performs only *one* implicit sort by mapper output key. Job 1 sorts by `url` so the reducer can count occurrences per URL. Sorting those results by `count` requires Job 2, whose mapper emits `(count, url)` so the framework sorts by count (**Book p. 400 | PDF p. 422**).

### B9. What does "shuffle" mean in MapReduce? Does it involve randomness?
**Answer:** No—despite the card-game name, there is **zero randomness**. Shuffle means partitioning mapper outputs by `hash(key)` (one partition per reducer), sorting each partition locally into files, and copying each reducer's partition from all mappers over the network (**Book p. 401 | PDF p. 423**).

### B10. What is the difference between a bounded input and an unbounded input?
**Answer:** A **bounded** input has a fixed, known size (e.g., yesterday's logs or a DB snapshot), so a batch job eventually completes. An **unbounded** input is a continuous event stream (Chapter 11) where new records may always arrive, so a stream job never finishes (**Book pp. 430–431 | PDF pp. 452–453**).

---

## Intermediate Questions (11–20)

### I1. Why does GNU `sort` beat a naive in-memory hash table on huge datasets?
**Answer:** GNU `sort` automatically performs **external mergesort**: it sorts RAM-sized chunks, writes sorted segment files sequentially to disk, and merges them sequentially—matching the sequential-I/O principle of SSTables/LSM-trees (Ch 3). It also parallelizes across CPU cores (**Book p. 394 | PDF p. 416**). Hash tables suffer random memory access and swap thrashing once distinct keys exceed RAM.

### I2. What does "putting computation near the data" mean in MapReduce, and when does it break down?
**Answer:** Rather than shipping terabytes over the network to a compute node, the scheduler copies tiny job code (JARs) to machines that already store a replica of the input HDFS block (**Book p. 400 | PDF p. 422**). This advantage breaks down with decoupled **object stores** (e.g., S3) and with **erasure coding**, where reconstructing one block requires pulling chunks from multiple machines (**Book p. 398 footnote iv | PDF p. 420**).

### I3. Why shouldn't a MapReduce mapper query the live production database to enrich activity events?
**Answer:** Four reasons (**Book pp. 404–405 | PDF pp. 426–427**): (1) random network round-trips are orders of magnitude slower than local sequential scans; (2) hundreds of parallel mappers can overwhelm the OLTP DB; (3) cache hit rates become unpredictable; (4) **nondeterminism**—if the DB changes mid-job, results aren't reproducible. Instead, copy a point-in-time DB snapshot into HDFS (ETL) and join locally.

### I4. Explain secondary sort in a reduce-side sort-merge join.
**Answer:** Partitioning uses only `user_id` so both user profile records and activity events land on the same reducer. Sorting uses the composite key `(user_id, tag, timestamp)` where the profile table has `tag=1` and events have `tag=2`. Thus the reducer **always sees the profile first**, buffers that single record in RAM, and streams through all activity events in timestamp order without holding the entire event list in memory (**Book pp. 405–406 | PDF pp. 427–428**).

### I5. Compare broadcast hash join, partitioned hash join, and map-side merge join.
**Answer:** All three are **map-only** (no shuffle, no reducers) (**Book pp. 408–410 | PDF pp. 430–432**):
- **Broadcast hash join:** smaller table fits in mapper RAM (or local read-only disk index); copied to every mapper.
- **Partitioned (bucketed) hash join:** both tables share identical join key, bucket count, and hash function; each mapper loads only one matching bucket of the smaller table.
- **Map-side merge join:** same bucketing *plus* both inputs sorted by join key; mapper merges incrementally with O(1) RAM.

### I6. How does join algorithm choice affect downstream stages?
**Answer:** A **reduce-side join** outputs data partitioned and sorted by the **join key**, whereas a **map-side join** preserves the partitioning and sorting of the **large input** (**Book p. 410 | PDF p. 432**). Metadata tools like **HCatalog** and the **Hive metastore** record these physical properties so downstream jobs can skip redundant sorting/repartitioning.

### I7. How do Pig, Crunch, and Hive mitigate hot-key skew?
**Answer:** **Pig skewed join** runs a sampling pass to find hot keys, sprays skewed-side records randomly across several reducers, and replicates matching records from the other table to those reducers. **Crunch sharded join** does the same using explicitly declared hot keys (no sampling). **Hive skewed join** stores metadata-flagged hot keys in separate files and uses a map-side join for them. For `GROUP BY`, **two-stage aggregation** partially aggregates randomly in Stage 1 and combines partials in Stage 2 (**Book pp. 407–408 | PDF pp. 429–430**).

### I8. Why is building a search index on MapReduce straightforward, and what is the tradeoff vs. incremental updates?
**Answer:** A document-partitioned inverted index (term dictionary → postings lists) is naturally parallelizable and immutable once built (**Book pp. 411–412 | PDF pp. 433–434**). Full batch rebuilds are simple and deterministic, but wasteful when only a small fraction of documents change—motivating incremental approaches like Lucene segment merging or Google's Percolator.

### I9. What is "human fault tolerance" and how do immutable batch outputs achieve it?
**Answer:** Coined by Nathan Marz, it means recovering cleanly from **developer bugs** (**Book p. 413 | PDF p. 435**). If buggy code corrupts a read-write DB, rolling back code does not undo bad writes. Because batch jobs leave inputs untouched and write brand-new immutable output directories (`v2`), you can roll back instantly to `v1`, fix the bug, and rerun cleanly—minimizing irreversibility and enabling faster Agile iteration.

### I10. Explain the "Sushi principle" and schema-on-read vs. schema-on-write.
**Answer:** The Sushi principle states *"raw data is better"* (**Book p. 416 | PDF p. 438**). Traditional MPP warehouses enforce **schema-on-write** (rigid schema & ETL before ingestion). Data lakes on HDFS dump raw bytes with **schema-on-read**, letting consumers interpret structure at query time—lowering ingestion friction and keeping full fidelity for unforeseen future questions (ML, NLP, ETL).

---

## Advanced Questions (21–30)

### A1. Why did Google design MapReduce for far higher task failure rates than MPP databases?
**Answer:** Google ran online services and low-priority batch jobs together in mixed-use **Borg** clusters to boost machine utilization (**Book pp. 417–418 | PDF pp. 439–440**). Batch tasks were routinely **preempted** to free capacity for latency-sensitive services. A 1-hour batch task faced roughly a **5% chance of preemption** (>10× hardware failure!). For a job with **100 tasks × 10 min each**, the probability at least one task is killed exceeds **50%**. Thus MapReduce retries at *individual task granularity* and spills to disk, whereas MPP databases on dedicated clusters often abort and restart an entire short query.

### A2. What exact calculation gives ">50% chance at least one task is terminated" for 100 tasks × 10 minutes?
**Answer:** *(Additional math derivation illustrating the book's statistic on **Book p. 418 | PDF p. 440**.)* If a 60-minute task has a 5% termination rate (`p_hr = 0.05`), the per-minute hazard rate is roughly `λ ≈ 0.05/60 ≈ 0.000833/min` (or per-10-min failure probability `p_10 ≈ 1 - (1 - 0.05)^(1/6) ≈ 0.0085`). Over 100 independent 10-minute tasks, the probability *all* 100 survive is `(1 - 0.0085)^100 ≈ 0.425` (≈42.5%)—so the chance that **at least one** task fails is `1 - 0.425 ≈ 57.5%`, comfortably over 50%!

### A3. Explain the three specific costs of MapReduce materializing intermediate state to HDFS, and how dataflow engines fix each.
**Answer:** (**Book pp. 420–422 | PDF pp. 442–444**)
1. **Stage barrier / stragglers:** Next job waits for *all* upstream tasks. Dataflow engines launch downstream operators as soon as inputs are ready and stream via RAM/local buffers.
2. **Redundant mappers:** Often just reread reducer output to prepare the next sort. Dataflow engines use flexible **operators** and fuse transforms so no dummy map stage is needed.
3. **Ephemeral replication:** Replicating private temporary files in HDFS wastes disk/network. Dataflow engines keep intermediate state in RAM/local disk and only materialize final/shared outputs. They also reuse JVMs and skip sorting when edges only require partitioning or broadcast.

### A4. Contrast Spark's fault tolerance with Flink's, and explain why determinism is mandatory in both.
**Answer:** Without HDFS replication of intermediate state, lost partitions must be rebuilt. **Spark** logs the **lineage** of transformations creating each **RDD** and replays only lost partitions from surviving upstream data. **Flink** periodically **checkpoints operator state** to resume failed operators (**Book pp. 422–423 | PDF pp. 444–445**). Both require **deterministic** operators: if a retried task differs due to unseeded RNG, unordered hash iteration, system clock reads, or external mutable calls, downstream operators see contradictory data, triggering cascading restarts or silent corruption.

### A5. Why can't a global sort operator be fully pipelined like `map` or `filter`?
**Answer:** Sorting is a **blocking** operator: even the very last record read from input could be the globally smallest key, so a sorter cannot safely emit its first output record until it has consumed *all* input records (**Book p. 423 | PDF p. 445**). By contrast, `map`, `filter`, and `uniq -c` (on pre-sorted input) stream output incrementally.

### A6. How does Pregel / BSP differ from MapReduce *and* from the actor model?
**Answer:** Unlike stateless MapReduce, Pregel vertices **retain state in memory** across iterations and only process active vertices that receive messages—eliminating re-reading the entire graph per pass (**Book pp. 424–425 | PDF pp. 446–447**). Unlike the classic actor model (Ch 4), Pregel executes in **synchronous supersteps** (messages from round `N` are delivered *exactly once* in round `N+1`) and adds **durable fault tolerance** via periodic vertex checkpointing (and optional deterministic message logging for selective partition recovery).

### A7. Why might a single-machine graph library outperform a distributed Pregel cluster?
**Answer:** Partitioning a graph arbitrarily across machines (e.g., by vertex ID hash) severs connected edges, generating massive cross-network message traffic—often **larger than the graph itself** (**Book pp. 425–426 | PDF pp. 447–448**). As McSherry et al.'s COST paper showed, eliminating distribution/serialization overhead allows a single server (in RAM, or disk-based like **GraphChi**) to run faster unless the graph genuinely cannot fit on one machine.

### A8. Why do declarative APIs (Spark SQL, Hive) achieve better CPU efficiency than arbitrary UDF callbacks?
**Answer:** Imperative callback functions force per-record virtual function calls across the engine/user boundary and act as black boxes to the optimizer (**Book pp. 427–428 | PDF pp. 449–450**). Declarative relational operators let **cost-based optimizers** reorder joins, choose join strategies, apply **columnar projection** (skipping unused Parquet columns), run **vectorized loops**, and compile tight native loops (**Spark** JVM bytecode / **Impala** LLVM codegen).

### A9. Why did Hadoop succeed despite MPP databases already having parallel join algorithms for over a decade?
**Answer:** Three reasons (**Book pp. 414–418 | PDF pp. 436–440**): (1) **Storage diversity**—HDFS/data lakes accept raw unstructured bytes without rigid schema-on-write; (2) **Processing diversity**—arbitrary code (ML, NLP, search indexing, image analysis) runs alongside SQL and even OLTP (HBase) on one shared cluster; (3) **Fault tolerance & cost**—task-level retry and disk spilling run cheaply on commodity hardware inside preemptible mixed-use clusters (Borg), whereas MPP engines focused on tuned, dedicated SQL appliances.

### A10. How did the Unix pipe limitation regarding sockets and multi-input/output shape distributed batch engines?
**Answer:** Unix pipes only support one linear `stdin`/`stdout` stream between local processes (BSD sockets broke the file-descriptor uniformity, requiring tools like `curl`/`netcat`; **Book pp. 396–397 | PDF pp. 418–419**). Distributed engines generalize pipes into **multi-input, multi-output DAGs** connected over the network while preserving the Unix virtues of loose coupling, immutability, late binding, and clean separation of compute logic from data wiring.

---

## Scenario-Based System Design Questions (31–35)

### S1. Design a daily "People You May Know" / Product Recommendation Batch Pipeline
**Context:** 500M users, 20B daily click/interaction events in HDFS (Parquet), user profile DB in PostgreSQL. Serving layer must return recommendations in <10 ms p99 without impacting production DB latency.

**Detailed Reasoning & Design:**
1. **Ingest snapshot (never query prod DB):** Export a nightly point-in-time PostgreSQL snapshot into HDFS/S3 to ensure determinism and protect OLTP latency (**Book pp. 404–405 | PDF pp. 426–427**).
2. **Compute pipeline in a dataflow engine (Spark/Flink):** Avoid 50–100 chained MapReduce jobs to eliminate HDFS barrier/replication overhead (**Book pp. 419–422 | PDF pp. 441–444**). Express joins declaratively so the CBO picks broadcast joins for small lookup tables and sort-merge/partitioned joins for large tables.
3. **Skew protection:** Celebrity/bot accounts generate hot keys—apply **two-stage aggregation** for counts or **salted/skewed joins** for graph edges (**Book pp. 407–408 | PDF pp. 429–430**).
4. **Offline KV output + atomic switchover:** Do *not* write recommendations directly into the serving DB from executors. Instead, build immutable key-value files inside the batch job (Voldemort / Terrapin / ElephantDB / HBase bulk-load pattern, **Book pp. 412–413 | PDF pp. 434–435**), copy to local disks of read-only serving nodes, and flip atomically from `v1` → `v2`. No WAL needed; instant rollback if a model bug ships (**human fault tolerance**).

### S2. Diagnosing a 6-Hour Batch Join That Gets Stuck at 99% Completion
**Context:** A nightly Hive/Spark job joining `ad_impressions` (10 TB) with `advertiser_campaigns` (500 MB) finishes 999/1000 tasks in 12 minutes, then hangs on 1 task for 5.5 hours before OOMing.

**Detailed Reasoning & Design:**
1. **Root cause 1 — Wrong join algorithm:** At 500 MB, `advertiser_campaigns` easily fits in executor RAM! Switching from a reduce-side sort-merge join to a **broadcast hash join** eliminates the entire 10 TB shuffle and sort (**Book p. 409 | PDF p. 431**).
2. **Root cause 2 — Hot-key skew (linchpin objects):** One huge advertiser (or `NULL` / anonymous `campaign_id`) routed millions of rows to a single reducer (**Book pp. 407–408 | PDF pp. 429–430**). Fix: filter/handle `NULL`s separately, enable **skewed join** (split hot keys across multiple reducers and replicate the other side), or use **two-stage aggregation** if grouping.
3. **Verify determinism & memory:** If using a local disk read-only index variant for broadcast join when the small table grows past RAM, let OS page cache hold hot entries rather than crashing executor heap (**Book p. 409 | PDF p. 431**).

### S3. Migrating a Legacy 80-Job MapReduce Workflow Without Losing Safety
**Context:** A company runs 80 chained Hadoop MR jobs daily taking 9 hours. Teams consume 5 "public" output tables, while 75 outputs are private intermediate directories.

**Detailed Reasoning & Design:**
1. **Keep the 5 published outputs materialized on HDFS/S3** (Avro/Parquet with schemas for evolution, **Book p. 414 | PDF p. 436**). This preserves loose coupling, auditability, multi-team reuse, and human fault tolerance.
2. **Collapse the 75 private stages into Spark/Tez/Flink DAGs** (e.g., switch Pig/Hive backend via config first, **Book p. 422 | PDF p. 444**). Gains: removes redundant mappers, removes unnecessary sorts, avoids HDFS replication of ephemeral state, reuses JVMs, and eliminates stage barriers.
3. **Audit for determinism before removing checkpoints:** Check for unseeded RNGs, hash-map iteration ordering, `System.currentTimeMillis()`, or external HTTP calls so lineage recomputation/checkpoints never corrupt outputs (**Book pp. 422–423 | PDF pp. 444–445**).
4. **Selectively materialize expensive checkpoints:** If one intermediate table shrinks 100× or took 2 hours of ML feature extraction, keep that single HDFS checkpoint because recomputing it on preemption costs more than storing it (**Book p. 423 | PDF p. 445**).

### S4. Choosing Between Distributed Pregel/GraphX vs. Single-Machine Graph Processing
**Context:** Fraud team wants PageRank + connected components run nightly on a transaction graph with 50M nodes and 600M edges (~15 GB compressed). They plan to spin up a 40-node Spark GraphX cluster.

**Detailed Reasoning & Design:**
1. **Check single-machine feasibility first:** 15 GB (even expanded 4–8× in memory to 60–120 GB) fits comfortably in RAM on a single modern high-memory instance (256–512 GB RAM), or on SSD via **GraphChi** (**Book pp. 425–426 | PDF pp. 447–448**).
2. **Avoid cross-network explosion:** A 40-node cluster arbitrarily partitioning vertices by ID sends messages across the network for ~97.5% of edges, creating message overhead larger than the graph itself (the COST paper insight).
3. **Recommendation:** Run on a single beefy machine first for speed, simplicity, and lower cost. Only adopt **Pregel/Giraph/GraphX/Gelly** (with BSP supersteps and periodic checkpointing) when the graph genuinely outgrows single-machine memory/SSD capacity.

### S5. Architecting a Batch + Analytics Lakehouse on Shared Object Storage
**Context:** An e-commerce company has raw clickstream logs, product images, ML training features, and structured order tables. Analysts want fast SQL in BI tools; data scientists want Python ML/NLP; engineers want low operational cost and zero data silos.

**Detailed Reasoning & Design:**
1. **Avoid Balkanization via a shared raw layer (data lake):** Store immutable raw inputs in HDFS/object storage (**Sushi principle**, schema-on-read, **Book pp. 415–416 | PDF pp. 437–438**). Be mindful that S3/object storage trades data locality for elasticity, and erasure coding similarly removes single-node locality (**Book p. 398 footnote iv | PDF p. 420**).
2. **Curated columnar layer:** Run batch ETL (Spark/Flink) to produce clean, partitioned **Parquet** (analytics) and **Avro** (row/evolution) datasets with metadata tracked in a catalog (Hive metastore / HCatalog pattern, **Book p. 410 | PDF p. 432**).
3. **Right engine per consumer on the same data:** BI analysts query Parquet via fast SQL/MPP/Impala (LLVM codegen, vectorized execution, schema-on-write guarantees on curated tables). Data scientists run Python/Spark ML/NLP on raw or curated layers without duplicating silos (**Book pp. 416–417, 428–429 | PDF pp. 438–439, 450–451**).
4. **Future-proof for Ch 11:** Design pipelines around immutable event logs and idempotent batch jobs so latency-sensitive views (e.g., search index updates, fraud alerts) can gradually move from periodic batch rebuilds to stream processing without rewriting the architecture.
