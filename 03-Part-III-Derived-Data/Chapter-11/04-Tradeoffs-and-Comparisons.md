# 04 — Trade-offs and Comparisons

> **Source:** Synthesis of *Designing Data-Intensive Applications*, Chapter 11, **Book pp. 439–480 | PDF pp. 461–502**.

---

## 1. Traditional Message Broker vs. Partitioned Log

*(Grounded in `Book pp. 443–451 | PDF pp. 465–473`.)*

| Dimension | Traditional Broker (AMQP / JMS) | Log-Based Broker (Kafka / Kinesis / DistributedLog) |
| :--- | :--- | :--- |
| **Core mental model** | Transient task queue / async RPC | Durable append-only disk log with read notifications |
| **Deletion on ack** | **Yes** (destructive read) | **No** (read-only; segments expire by retention/size) |
| **Message replay** | Impossible after ack | Trivial — consumer rewinds its offset and replays |
| **Fan-out (pub/sub)** | Separate queue per subscriber (copies state) | Trivial — each subscriber tracks its own offset |
| **Load balancing** | Individual messages distributed across workers | Entire **partitions** assigned to consumers in a group |
| **Max consumers in group** | Unbounded (per-message parallelism) | Capped at **number of partitions** |
| **Ordering under redelivery** | **Can reorder** when combining load balancing + redelivery (Fig. 11-2) | **Strict total order within a partition**; no cross-partition order |
| **Slow message impact** | Only occupies one worker; other workers keep draining | **Head-of-line blocking** for that entire partition |
| **Backlog performance** | Memory-first; spilling large queues to disk hurts throughput | Always sequential disk I/O; constant throughput regardless of retention |
| **Dead / slow consumer** | Queue grows, steals broker memory | Only offset pointer stored; zero impact on others (data ages out if too slow) |
| **Best fit** | Expensive per-message work, order irrelevant, dynamic parallelism | High throughput, fast per-message work, ordering & replay required |

```mermaid
flowchart TD
    Q1{"Need replay, fan-out to future consumers, or strict per-key order?"}
    Q1 -->|"Yes"| Log["Log-Based Broker (Kafka / Kinesis)"]
    Q1 -->|"No"| Q2{"Expensive per-message jobs needing fine-grained worker parallelism?"}
    Q2 -->|"Yes"| Trad["Traditional Broker (RabbitMQ / ActiveMQ / JMS)"]
    Q2 -->|"No"| Either["Either works; prefer simplicity & operational familiarity"]
```

*Explanation:* Choose a log-based broker when derived data, replayability, high throughput, or strict per-key ordering matter. Choose a traditional AMQP/JMS broker for task queues where individual messages are slow and independent. *(Decision guide grounded in `Book p. 449 | PDF p. 471`.)*

---

## 2. Dual Writes vs. Change Data Capture (CDC) vs. Event Sourcing

*(Grounded in `Book pp. 452–464 | PDF pp. 474–486`.)*

| Dimension | Dual Writes | Change Data Capture (CDC) | Event Sourcing |
| :--- | :--- | :--- | :--- |
| **How stores stay in sync** | App explicitly writes to DB, search, cache, etc. | Single write to DB; replication log streamed to followers | App appends immutable domain events; all views derived from log |
| **Single leader / total order** | **No** (acts like multi-leader without conflict resolution) | **Yes** (source DB is single leader) | **Yes** (append-only event log is single source of truth) |
| **Race condition risk** | **High** — silent permanent divergence (Fig. 11-4) | **Low** — log preserves DB commit order | **Low** — serial order per partition |
| **Partial failure risk** | **High** — requires expensive 2PC / XA | **Low** — async replay catches up failed consumers | **Low** — async replay catches up failed consumers |
| **Application coupling** | Tightly coupled to every downstream store | App stays unaware of downstream consumers | App explicitly refactored around commands & events |
| **Event semantics** | None (ad-hoc writes) | Low-level row state (`INSERT`/`UPDATE`/`DELETE`) | High-level domain **intent** (`OrderCancelled`) |
| **Log compaction** | N/A | **Yes** — latest row per PK suffices | **No** — historical events carry distinct intent |
| **Retroactive analytics** | Lost on overwrite | Lost if only latest row compacted | **Preserved** — full history retained forever |
| **Implementation cost** | Looks simplest upfront; catastrophic bugs later | Moderate (Debezium / Maxwell / WAL parsing + snapshot) | Higher (domain modeling, command validation, view rebuilding) |
| **Read-your-writes** | Often broken on partial failure | Async lag unless synchronous fallback | Async lag unless atomic view update or linearizable read |

---

## 3. Event Time vs. Processing Time vs. Ingestion Time

*(Grounded in `Book pp. 468–471 | PDF pp. 490–493`; "ingestion time" is standard terminology for server-received time discussed on `Book p. 471 | PDF p. 493`.)*

| Dimension | Event Time | Processing Time | Ingestion Time |
| :--- | :--- | :--- | :--- |
| **Clock source** | Producer / device when event occurred | Stream processor node when executing operator | Broker / server when event entered system |
| **Deterministic on replay?** | **Yes** (embedded in event) | **No** (changes with wall clock & backlog) | **Yes** (fixed at ingestion, though misses client-side delay) |
| **Handles offline devices?** | Yes (needs 3-timestamp skew correction) | **No** (batches appear as fake spikes) | Partially (trustworthy clock, wrong occurrence time) |
| **Handles processor restarts?** | **Yes** — no fake spike/dip (Fig. 11-7) | **No** — produces phantom dip then spike | **Yes** — immune to processor restarts |
| **Needs straggler handling?** | **Yes** (watermarks, drop metrics, or corrections) | No (window closes strictly on local clock) | Minimal (only broker-side clock skew) |
| **Implementation complexity** | High (late data, watermarks, retractions) | Lowest | Low–moderate |
| **Best fit** | Billing, accurate historical analytics, replays | Ultra-simple operational alerting when lag is tiny | Fallback when client timestamps are completely absent/corrupt |

---

## 4. Window Types Comparison

*(Grounded in `Book p. 472 | PDF p. 494`.)*

| Window Type | Fixed Duration? | Overlapping? | Clock-Aligned? | Events per Window | Typical Use Case |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tumbling** | Yes | No | Yes | Exactly 1 | Minute-by-minute request counts, hourly revenue totals |
| **Hopping** | Yes | Yes | Yes | Multiple (`size / hop`) | Smoothed 5-min moving average updated every 1 min |
| **Sliding** | Yes | Yes (continuous) | **No** (event-driven) | Multiple | Alert if ≥ 5 failed logins within any 5-min span |
| **Session** | **No** | No | **No** (activity-driven) | Variable per user | User clickstream sessions (30-min inactivity gap) |

**Engineering note:** Hopping windows can be cheaply computed by summing adjacent tumbling sub-windows. Sliding windows require a time-sorted buffer that expires events older than `window_length`.

---

## 5. Stream Join Types Comparison

*(Grounded in `Book pp. 472–476 | PDF pp. 494–498`.)*

| Dimension | Stream–Stream (Window Join) | Stream–Table (Enrichment Join) | Table–Table (Materialized View) |
| :--- | :--- | :--- | :--- |
| **Inputs** | Two unbounded event streams | One event stream + one changelog (table) | Two changelogs (two tables) |
| **State retained** | Recent time window of **both** streams | Latest value per key of **table** (infinite window) | Latest value per key of **both** tables |
| **Example** | Search query ⋈ click within 1 hour | Activity event ⋈ user profile | Tweets ⋈ follows → home timeline |
| **Trigger** | Arrival on either stream | Arrival on event stream (table updates state silently) | Update on **either** table emits view delta |
| **Equivalence** | Bounded two-sided buffer | Stream–stream where table has infinite window | Calculus product rule: `(u·v)' = u'v + uv'` |
| **Determinism risk** | Out-of-order arrival across window | Tax rate / SCD drift on replay (fix with version ID) | Cross-partition interleaving on replay |

---

## 6. Fault Tolerance Strategies Comparison

*(Grounded in `Book pp. 476–479 | PDF pp. 498–501`.)*

| Strategy | System Examples | Latency | External Side-Effect Safety | Key Mechanism | Primary Trade-off |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Microbatching** | Apache Spark Streaming | Medium (~1s) | Internal only | Mini-batch jobs; implicit tumbling window | Small batch = scheduling overhead; large = latency |
| **Checkpointing** | Apache Flink | Low (sub-second) | Internal only | Barrier-triggered rolling state snapshots | Must discard or guard external side effects on rollback |
| **Restricted Atomic Commit** | Dataflow, VoltDB *(Kafka tx planned as of Mar 2017; shipped Jun 2017)* | Low–medium (batched) | **End-to-end** (within ecosystem) | State + output + offset committed atomically | Only works inside controlled/homogeneous infrastructure |
| **Idempotence + Metadata** | Storm Trident, custom sinks | Low | **End-to-end** (with DB guard) | Store broker offset with value; skip duplicates | Requires deterministic replay, strict ordering, fencing |

### State Recovery Trade-offs (`Book pp. 478–479 | PDF pp. 500–501`)

- **Remote replicated DB:** Easy to share state across restarts; slow per-event network round-trips.
- **Local state + periodic replication (Flink HDFS snapshot / Samza & Kafka Streams compacted changelog):** Fast local reads/writes; recovery takes time proportional to snapshot/changelog size.
- **Rebuild directly from input stream:** Zero extra storage; practical only for short windows or compactable CDC sources.
