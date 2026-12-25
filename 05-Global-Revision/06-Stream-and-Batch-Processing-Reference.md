# 06 — Stream and Batch Processing Reference

> **Primary Sources:** [Chapter 10](../03-Part-III-Derived-Data/Chapter-10/README.md) (`Book pp. 389–438 | PDF pp. 411–460`), [Chapter 11](../03-Part-III-Derived-Data/Chapter-11/README.md) (`Book pp. 439–488 | PDF pp. 461–510`), and [Chapter 12](../03-Part-III-Derived-Data/Chapter-12/README.md) (`12.1–12.4`; `Book pp. 489–543 | PDF pp. 511–565`).

---

## 1. Three Paradigms of Data Systems (`Book pp. 385–387, 464 | PDF pp. 407–409, 486`)

| Paradigm | Input | Primary Metric | Example Systems |
| :--- | :--- | :--- | :--- |
| **Online (Services)** | Request/response | **Response time & availability** | Web APIs, OLTP DBs, caches |
| **Offline (Batch)** | Bounded, immutable snapshot | **Throughput** | Unix pipelines, MapReduce, Spark, Tez |
| **Nearline (Stream)** | Unbounded continuous events | **Low latency + throughput** | Kafka Streams, Flink, Samza, Storm |

- **System of record** = authoritative source of truth (each fact stored once). **Derived data** = recomputable view (indexes, caches, materialized views, ML models).
- **Stream processing** = batch processing that never ends (`Book p. 464 | PDF p. 486`).

---

## 2. Batch Processing: Unix, HDFS & MapReduce (`Book pp. 389–419 | PDF pp. 411–441`)

- **Unix philosophy:** Small single-purpose tools chained via `stdin`/`stdout`, immutable inputs, `sort` (external mergesort when exceeding RAM working set), pure side-effect-free steps.
- **HDFS (open-source GFS):** Shared-nothing commodity disks, central NameNode metadata, immutable blocks replicated across nodes. **Erasure coding** lowers storage overhead **but destroys single-node data locality**.
- **MapReduce execution:** `map` (emit `(key, val)`) → **Shuffle** (*deterministic* `hash(key)` partition + local sort + copy — **not random!**) → `reduce`. Materializes intermediate results to HDFS between stages (complex pipelines chain **50–100 jobs**, `Book p. 403 | PDF p. 425`).
- **Preemption reality (`Book p. 418 | PDF p. 440`):** On Google Borg, a 1-hour task has **~5%** preemption chance (>10× hardware failure rate!); 100 × 10-min tasks have **>50%** chance at least one gets killed → task-level fault tolerance is mandatory.
- **Immutable offline outputs (e.g., Voldemort, Terrapin, ElephantDB, HBase bulk load):** Avoid slow per-record writes to live OLTP DBs, guarantee atomic cutovers, skip WAL, and provide **human fault tolerance** (instant rollback `v2 → v1`).
- **Sushi principle:** *"Raw data is better"* — schema-on-read in data lakes preserves options vs. rigid schema-on-write in MPP warehouses.

### 2.1 Distributed Join Algorithms (`Book pp. 403–411 | PDF pp. 425–433`)

| Join Algorithm | Preconditions | Uses Reducers? | RAM Requirement | Output Order |
| :--- | :--- | :---: | :--- | :--- |
| **Sort-merge (reduce-side)** | None (most general) | Yes | 1 dim record (with secondary sort) | Join key |
| **Broadcast hash** | Small table fits in RAM *(or local index)* | **No** | Small table | Large input order |
| **Partitioned (bucketed) hash** | Same key, # buckets, hash function | **No** | 1 bucket of small table | Large input order |
| **Map-side merge** | Same buckets **+ pre-sorted** | **No** | O(1) streaming | Join key |

- **Hot-key / skew fixes:** **Pig skewed join** (sample + spray + replicate), **Crunch sharded join** (explicit hot keys), **Hive skewed join** (separate hot files + map-side), **two-stage aggregation** for `GROUP BY`.

### 2.2 MapReduce vs. Dataflow Engines vs. MPP Databases (`Book pp. 419–431 | PDF pp. 441–453`)

| Dimension | MapReduce | Dataflow (Spark / Tez / Flink) | MPP DB (Teradata / Redshift) |
| :--- | :--- | :--- | :--- |
| **Execution graph** | Rigid `map → sort → reduce` + HDFS barrier | Flexible operator **DAG**; pipelined/RAM | Tuned parallel SQL plan |
| **Sorting** | Always (even if unused) | Only when operator requires | Only when required |
| **Fault tolerance** | Per-task retry (reads HDFS) | Lineage (Spark) / checkpoints (Flink) | Often aborts whole query |
| **Expressiveness** | Arbitrary Java / streaming | UDFs + declarative SQL + vectorization | Mostly SQL |
| **Storage format** | Arbitrary bytes (schema-on-read) | Arbitrary + Parquet / Avro | Schema-on-write |

- **Pregel / BSP (iterative graphs):** "Think like a vertex" — state in RAM, synchronous supersteps delivering round `N` messages exactly once in `N+1`. **Check single-machine first!** (GraphChi / COST: network overhead often outweighs cluster gains). Note: a *dataflow DAG* (operators) ≠ a *graph dataset* (Pregel).
- **Determinism checklist:** No unseeded RNGs, unstable hash iteration order, wall-clock calls, or live DB queries from mappers (export a snapshot and use broadcast hash join instead!).

---

## 3. Event Streams: Traditional Brokers vs. Partitioned Logs (`Book pp. 440–451 | PDF pp. 462–473`)

Two design questions define messaging (`Book p. 441 | PDF p. 463`):
1. Producer faster than consumer? → **Drop**, **buffer**, or **backpressure**.
2. Node crashes? → **Durable** (disk/replicated) vs. best-effort loss.

| Property | Traditional Broker (AMQP / JMS / RabbitMQ) | Log-Based Broker (Kafka / Kinesis / DistributedLog) |
| :--- | :--- | :--- |
| **Retention** | Deletes message on consumer ack | Append-only ring buffer; retains days–weeks (replayable!) |
| **Fan-out** | Copies messages per queue/subscription | **Trivial** — multiple consumer groups read same log |
| **Load balancing** | Per-message dynamic dispatch | Per-partition assignment (**max parallel consumers = # partitions**) |
| **Ordering** | **Reorders under redelivery** (Fig. 11-2) | Strict order **within each partition** |
| **Slow message impact** | Only affects that worker | **Head-of-line blocking** within its partition |
| **Best fit** | Independent, slow, expensive jobs (task queues) | High-throughput ordered event streams, replay, CDC |

- **Offset** = consumer's bookmark in a partition (analogous to DB replication **LSN**, `Book p. 449 | PDF p. 471`).
- **Retention math (`Book p. 450 | PDF p. 472`):** `6 TB HDD / 150 MB/s sequential write ≈ 11 hours` at max saturation (typically days–weeks in practice).

---

## 4. State–Stream Duality: Dual Writes, CDC, Event Sourcing & CQRS (`Book pp. 451–463 | PDF pp. 473–485`)

> *"The truth is the log. The database is a cache of a subset of the log."* — Pat Helland (`Book p. 460 | PDF p. 482`)

$$\text{state}(t) = \int_0^t \text{events}(\tau)\,d\tau \qquad \text{and} \qquad \text{change stream}(t) = \frac{d}{dt}\text{state}(t)$$

- **Anti-pattern — Dual Writes (Fig. 11-4):** Writing to DB + search index from app code acts like multi-leader replication *without* conflict resolution → concurrent clients interleave in opposite orders and **silently diverge forever** (`Book p. 453 | PDF p. 475`).

| Dimension | Change Data Capture (CDC) | Event Sourcing |
| :--- | :--- | :--- |
| **What's logged** | Low-level DB row mutations (insert/update/delete) | Explicit, immutable **domain intent** events |
| **App awareness** | App stays normal CRUD (unaware of stream) | App models **commands** (rejectable) → **events** (facts) |
| **Log compaction** | **Safe** (keep latest value per key; `null` = tombstone) | **UNSAFE!** Drops earlier intent events (snapshots are optimization only) |
| **Examples / Tools** | Debezium, Maxwell, Bottled Water, Databus, Wormhole, GoldenGate | Event-sourced ledgers, order lifecycles, audit logs |

- **CQRS (Command Query Responsibility Segregation):** Separate the **write model** (normalized / event log) from multiple specialized **read models** (search indexes, caches, UI views) derived asynchronously (`Book p. 462 | PDF p. 484`).

---

## 5. Processing Streams: Time, Windows, Joins & Fault Tolerance (`Book pp. 464–479 | PDF pp. 486–501`)

### 5.1 Five Uses of Stream Processing (`Book pp. 465–468 | PDF pp. 487–490`)
1. **Complex Event Processing (CEP):** Store queries, stream events past them (Esper, Apama, SQLstream).
2. **Stream analytics:** Continuous aggregations/rollups; optional probabilistic structs (Bloom filter, HyperLogLog).
3. **Materialized views:** Continuously updated caches/indexes (Samza, Kafka Streams).
4. **Search on streams:** Invert the DB (Elasticsearch percolator).
5. **Message passing / RPC:** Actors vs. acyclic dataflow pipelines.

### 5.2 Event Time vs. Processing Time & Windowing (`Book pp. 468–472 | PDF pp. 490–494`)
- **Never use processing time for historical reports!** Restarting a crashed processor drains backlog and creates fake dips and spikes (Fig. 11-7).
- **Three-timestamp trick for skewed mobile clocks (`Book p. 471 | PDF p. 493`):**
  `offset ≈ t_recv(server) - t_sent(device)` → `adjusted_event_time ≈ t_event(device) + offset`.
- **Four window types (`Book p. 472 | PDF p. 494`):**
  - **Tumbling:** Fixed length, non-overlapping, grid-aligned.
  - **Hopping:** Fixed length, overlapping (smoothed; implement as aggregate of tumbling sub-windows).
  - **Sliding:** Events within a fixed interval of *each other* (event-aligned buffer).
  - **Session:** Variable length per user; closes after inactivity timeout.

### 5.3 Three Stream Joins (`Book pp. 472–476 | PDF pp. 494–498`)

| Join Type | Example | State Maintained |
| :--- | :--- | :--- |
| **Stream–Stream (Window)** | Search event ⋈ click event within 1 hour | Indexed recent events from both streams within window |
| **Stream–Table (Enrichment)** | User activity stream ⋈ local CDC copy of user profiles | Local replicated table (updated asynchronously via log) |
| **Table–Table (Materialized View)** | Tweets table ⋈ follows table → home timeline | Both tables local; product rule $(u \cdot v)' = u'v + uv'$ |

- **Determinism trap:** If dimension tables mutate over time (e.g., tax rate), replaying old sales joins against *today's* rate! Fix with **Slowly Changing Dimension (SCD)** version IDs — **and disable log compaction** on the dimension topic so historical versions survive (`Book p. 475 | PDF p. 497`).

### 5.4 Stream Fault Tolerance (`Book pp. 476–479 | PDF pp. 498–501`)
- **Microbatching (Spark Streaming):** ~1 s batches; implicit tumbling window; *internal only*.
- **Checkpointing (Flink):** Barrier-triggered rolling state snapshots; decouples window size from checkpoint interval; *internal only*.
- **Atomic commit (Dataflow, VoltDB; *planned for Kafka as of March 2017, shipped in Kafka 0.11 June 2017*):** Groups input offsets + output writes + state in one tx (`Book p. 478 | PDF p. 500`).
- **Idempotence + offset metadata (external sinks):** Store consumer offset alongside the written value; requires (1) deterministic replay, (2) strict ordering, (3) single writer + **fencing token** (`Book p. 301 | PDF p. 323`). *Rollback cannot undo external side effects like emails!*

---

## 6. Lambda vs. Kappa & Unbundling Databases (`Book pp. 497–515 | PDF pp. 519–537`)

| Dimension | Lambda Architecture (Nathan Marz) | Unified / Kappa Context *(DDIA omits the name "Kappa"; `Book p. 498 \| PDF p. 520`)* |
| :--- | :--- | :--- |
| **Pipelines** | **2 parallel stacks:** Batch (exact, slow) + Speed (approx, fast) | **1 unified stream engine** (replays history + live events) |
| **Logic & ops cost** | Duplicate business logic; double ops & debugging tax | Single codebase; upgrade by running `v2` alongside `v1` and cutting over |
| **Query merging** | Easy for additive counts; **very hard** for joins/sessions | No merge layer needed — one derived view |
| **Prerequisites** | Immutable append-only store + batch & stream engines | (1) Replayable long-retention log/object store, (2) effectively-once, (3) **event-time** windowing |

- **Unbundling databases (`Book pp. 499–504 | PDF pp. 521–526`):** Compose storage, indexing, and stream processors like Unix pipes over ordered logs (**write-focused** unbundling vs. **read-focused** federated polystores). Delivers fault containment and team autonomy — **for breadth, not depth** (if one DB suffices, keep it!).
- **Database inside-out & end-to-end write path (`Book pp. 504–515 | PDF pp. 526–537`):** App code becomes a deterministic derivation function outside the DB; eager **write path** meets lazy **read path** at derived views (Fig. 12-1), extends to offline-capable clients via SSE/WebSockets + offsets, and can even model **reads as events** for multi-partition joins and causal provenance.

---

## 7. End-to-End Correctness, Auditing & Ethics (`Book pp. 515–543 | PDF pp. 537–565`)

- **Correctness (`12.3`, [03-Aiming-for-Correctness.md](../03-Part-III-Derived-Data/Chapter-12/03-Aiming-for-Correctness.md)):** Apply the **end-to-end argument** — TCP dedup and 2PC cannot stop client retries; enforce client-generated `request_id` with `UNIQUE` constraints inside the write. Partitioned logs enable per-key uniqueness and deterministic multi-partition transfers without 2PC. Separate **integrity** from **timeliness** and verify continuously via scrubbing, backup tests, deterministic replay, and auditable append-only logs (Merkle trees / HSM signing).
- **Immutability vs. Privacy & Hard Deletion (`12.4`, [04-Doing-the-Right-Thing.md](../03-Part-III-Derived-Data/Chapter-12/04-Doing-the-Right-Thing.md)):** Immutable logs conflict with **right-to-be-forgotten / data purging** requirements (1995 EU Directive; post-2017 GDPR context). Mitigations include **data minimization** (don't log what you shouldn't keep), **crypto-shredding** (encrypt personal fields per user key and destroy the key), and selective rewriting/compaction policies—paired with bias/proxy testing and human appeal paths for predictive analytics pipelines.
