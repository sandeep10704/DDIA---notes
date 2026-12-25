# 07 — System Design Trade-Offs (Master Decision Guide)

> **Purpose:** Every major architectural fork in *Designing Data-Intensive Applications* condensed into decision matrices, failure modes, and a master selection flowchart — grounded strictly in Chapters 1–12 (`12.1–12.4`).

---

## 1. Master Architecture Selection Flowchart

```mermaid
flowchart TD
    START["New Data-Intensive System"] --> S1{"Fits on 1 Machine? (Cost, RAM, HA)"}
    S1 -->|"Yes"| SINGLE["Single Integrated DB (Postgres / MySQL + Backups)"]
    S1 -->|"No (HA, Geo, Scale, Breadth)"| W{"Primary Access Pattern?"}

    W -->|"OLTP (Low-Latency Point Ops)"| M{"Data Shape?"}
    W -->|"OLAP (Wide Scans / Aggregates)"| OLAP["Columnar DW (Parquet / Vertica / Redshift) + ETL"]
    W -->|"Multi-Store / Derived Views"| UNB["Unbundled Log Architecture (Kafka + CDC / Event Sourcing)"]

    M -->|"1:N Self-Contained Trees"| DOC["Document DB (Schema-on-Read, Locality)"]
    M -->|"Normalized / Joins / Multi-Object Tx"| REL["Relational DB (B-Tree + ACID)"]
    M -->|"Deep Many-to-Many Traversals"| GR["Graph DB (Cypher / Property Graph)"]

    REL --> REP{"Geo / Offline / Write HA?"}
    DOC --> REP
    REP -->|"Strong Order / Single Region"| SL["Single-Leader (Semi-Sync) + Shard When Needed"]
    REP -->|"Multi-DC / Offline Editing"| ML["Multi-Leader + CRDT / OT (Avoid LWW)"]
    REP -->|"Max Write Availability"| LL["Leaderless Quorum (w+r>n, Version Vectors)"]

    UNB --> PROC{"Latency Requirement?"}
    PROC -->|"Bounded / Historical Replay"| BAT["Batch Dataflow (Spark / Flink / Tez)"]
    PROC -->|"Continuous / Low-Latency"| STR["Unified Stream Engine (Event Time + Idempotence)"]
```

*Explanation:* Start with the simplest viable design (a single integrated database) and introduce distribution, replication topologies, specialized storage engines, or unbundled log pipelines **only** when a concrete requirement — high availability, geo-latency, write throughput, analytical scans, or heterogeneous derived views — forces the trade-off (`Book p. 18 | PDF p. 40`; `Book p. 311 | PDF p. 333`; `Book p. 503 | PDF p. 525`).

---

## 2. Scaling & Fan-Out Decisions ([Ch 1](../01-Part-I-Foundations/Chapter-01/README.md))

| Fork | Option A | Option B | Failure Mode / Watch-Out | Use A vs. Use B |
| :--- | :--- | :--- | :--- | :--- |
| **Scaling direction** | **Scale up** (vertical, bigger host) | **Scale out** (shared-nothing horizontal) | Distributed coordination, partial failures, network tail latency | **A** until cost/HA limits; **B** for massive scale or zero-downtime HA (`Book pp. 17–18 \| PDF pp. 39–40`) |
| **Fan-out** | **Pull** (join on read) | **Push** (fan-out on write) | Push explodes on celebrity skew (>30M followers); pull slow on 300k reads/s | **Hybrid**: push for normal users, pull for celebrities (`Book pp. 11–13 \| PDF pp. 33–35`) |
| **Load testing** | **Closed-loop** (wait for reply) | **Open-loop** (fixed arrival rate) | Closed-loop hides queueing delays & coordinated omission | Use **open-loop** to measure true client-side `p99`/`p99.9` (`Book p. 16 \| PDF p. 38`) |

---

## 3. Data Model & Storage Engine Decisions ([Ch 2](../01-Part-I-Foundations/Chapter-02/README.md), [Ch 3](../01-Part-I-Foundations/Chapter-03/README.md))

| Fork | Advantages | Disadvantages | Failure Mode | When to Choose / Avoid |
| :--- | :--- | :--- | :--- | :--- |
| **Relational vs. Document** | Rel: joins, normalization, optimizer. Doc: 1:N locality, schema-on-read | Rel: impedance mismatch. Doc: poor M:N joins, large nested doc rewrites | Doc write amp on growing arrays; duplicate data drift | Rel for M:1 / M:N / updates; Doc for self-contained trees read whole (`Book pp. 28–41 \| PDF pp. 50–63`) |
| **B-Tree vs. LSM-Tree** | B-Tree: predictable `p99` reads, single-page range locks. LSM: sequential writes, better compression | B-Tree: random writes, ≥2× write amp, fragmentation. LSM: compaction overhead, multi-level reads | LSM **compaction pile-up** fills disk & kills reads; B-Tree partial page write without WAL | B-Tree for read-heavy OLTP & strong range locks; LSM for write-heavy ingestion (`Book pp. 80–85 \| PDF pp. 102–107`) |
| **STCS vs. LCS (LSM)** | STCS: lower write amp. LCS: tighter disk space, faster point reads | STCS: ~2× temporary disk space. LCS: higher write amp | STCS runs out of disk during huge major compaction | STCS for write-heavy workloads; LCS for read-sensitive / space-constrained (`Book p. 79 \| PDF p. 101`) |
| **Row (OLTP) vs. Columnar (OLAP)** | Row: fast single-record seeks. Col: massive compression (bitmap+RLE), SIMD scans | Row: terrible wide-scan I/O. Col: slow random row updates | Sorting columns independently destroys row order! | Row for user-facing apps; Col for BI/analytics scanning 4–5 of 100+ cols (`Book pp. 90–100 \| PDF pp. 112–122`) |

---

## 4. Encoding & Compatibility Decisions ([Ch 4](../01-Part-I-Foundations/Chapter-04/README.md))

| Fork | Advantages | Disadvantages | Failure Mode | When to Choose / Avoid |
| :--- | :--- | :--- | :--- | :--- |
| **JSON/XML vs. Binary (Protobuf/Thrift/Avro)** | JSON: human-readable, ubiquitous. Binary: 2–3× smaller (`32–34 B` vs `81 B`), typed schema | JSON: verbose, precision loss > $2^{53}$, base64 +33%. Binary: needs tooling & schema | Reusing deleted Protobuf tag silently corrupts history; old code drops unknown fields (Fig. 4-7) | JSON for public external APIs; Protobuf/Thrift/Avro for internal high-volume RPC/storage/logs (`Book pp. 116–128 \| PDF pp. 138–150`) |
| **Protobuf/Thrift vs. Avro** | PB/Thrift: self-contained tags, simple RPC. Avro: smallest (zero tags), **dynamic schema gen** | PB/Thrift: manual tag tracking. Avro: requires writer schema delivery/registry | Avro `union` default mismatch (must match *first* branch!) | PB/Thrift for typed microservices; Avro for Hadoop/Kafka/dynamic DB schemas (`Book pp. 123–126 \| PDF pp. 145–148`) |
| **REST/RPC vs. Async Message Broker** | Sync: immediate reply, simple UX. Broker: buffers crashes, decouples, fan-out | Sync: cascading latency/outages. Broker: eventual consistency, reordering risk | Treating RPC like a local call (missing idempotence/timeouts) | Sync for interactive reads/commands; broker for async workflows & derived data (`Book pp. 131–138 \| PDF pp. 153–160`) |

---

## 5. Replication & Partitioning Decisions ([Ch 5](../02-Part-II-Distributed-Data/Chapter-05/README.md), [Ch 6](../02-Part-II-Distributed-Data/Chapter-06/README.md))

| Fork | Advantages | Disadvantages | Failure Mode | When to Choose / Avoid |
| :--- | :--- | :--- | :--- | :--- |
| **Single-Leader: Sync vs. Async vs. Semi-Sync** | Sync: zero data loss. Async: low write latency, high availability. Semi-sync: ≥2 durable copies | Sync: 1 dead follower halts writes. Async: loses acked writes on failover | Split brain on leader failover; external cache mismatch (GitHub MySQL+Redis) | **Semi-sync** as pragmatic default for OLTP; pure async only if rare loss acceptable (`Book pp. 154–158 \| PDF pp. 176–180`) |
| **Single- vs. Multi- vs. Leaderless** | Single: zero conflicts, easy tx. Multi: offline/multi-DC writes. Leaderless: no failover | Single: write SPOF. Multi/Leaderless: concurrent conflicts, complex reasoning | **LWW silently drops data** under clock skew; sloppy quorum breaks `w+r>n` | Single unless multi-DC write latency, offline clients, or extreme write HA demand Multi/Leaderless (`Book pp. 152–191 \| PDF pp. 174–213`) |
| **Key-Range vs. Hash Partitioning** | Range: fast ordered scans. Hash: uniform key spread | Range: timestamp hot spots. Hash: scatter/gather for ranges | Celebrity single hot key defeats hashing → **key salting** | Range for time-series/ordered scans; Hash (or Cassandra compound key) for uniform writes (`Book pp. 201–205 \| PDF pp. 223–227`) |
| **Local vs. Global Secondary Indexes** | Local: fast single-partition writes. Global: fast targeted reads | Local: scatter/gather reads + tail latency. Global: cross-partition writes (async lag) | Global index lags behind primary; local p99 spikes on large clusters | Local when reads filter by partition key or cluster small; Global for read-heavy lookups across partitions (`Book pp. 206–209 \| PDF pp. 228–231`) |
| **Rebalancing: Fixed vs. Dynamic vs. vnodes** | Fixed: simple, whole moves. Dynamic: adapts to data size. vnodes: scales with node count | Fixed: wrong initial count hurts. Dynamic: empty DB cold-start. vnodes: uneven random splits | Auto-rebalance + auto-failure-detect → cascading overload | Fixed for predictable growth; Dynamic (**pre-split!**) for growing range DBs; vnodes for heterogeneous clusters (`Book pp. 209–214 \| PDF pp. 231–236`) |

---

## 6. Transactions, Consistency & Coordination Decisions ([Ch 7](../02-Part-II-Distributed-Data/Chapter-07/README.md), [Ch 8](../02-Part-II-Distributed-Data/Chapter-08/README.md), [Ch 9](../02-Part-II-Distributed-Data/Chapter-09/README.md))

| Fork | Advantages | Disadvantages | Failure Mode | When to Choose / Avoid |
| :--- | :--- | :--- | :--- | :--- |
| **RC vs. SI (MVCC) vs. Serializability** | RC: cheap, stops dirty reads/writes. SI: non-blocking consistent reads. Ser: eliminates all anomalies | RC: read skew, lost updates. SI: write skew/phantoms. Ser: contention/lock cost | **MySQL RR misses lost updates**; **Oracle 11g `serializable` is only SI!** | RC for simple single-row updates; SI for backups/analytics; Ser (or explicit constraints) for invariants (`Book pp. 233–262 \| PDF pp. 255–284`) |
| **Serial Exec vs. 2PL vs. SSI** | Serial: zero locks, fast in RAM. 2PL: no retry storms at high contention. SSI: non-blocking reads, multi-core | Serial: ~1k cross-part writes/s. 2PL: deadlocks, bad p99. SSI: abort storms under contention | 2PL without index = full table lock! | Serial for small in-memory single-partition tx; 2PL for extreme write contention; SSI for general Postgres OLTP (`Book pp. 251–262 \| PDF pp. 273–284`) |
| **Linearizable vs. Causal vs. Eventual** | Lin: single-copy illusion (locks, uniqueness). Causal: strongest delay-free & partition-tolerant model | Lin: latency ≥ network delay uncertainty; unavailable on partition. Eventual: arbitrary stale reads | Assuming `w+r>n` is linearizable (it's not!) | **Lin** *only* for leaders/locks/uniqueness; **Causal** for multi-DC collaboration; **Eventual** for counters/feeds (`Book pp. 322–341 \| PDF pp. 344–363`) |
| **2PC/XA vs. Derived Data (Logs)** | 2PC: atomic cross-store commit. Logs: fault containment, high throughput, heterogeneous tools | 2PC: **blocking**, poor perf/HA, heuristic breaches. Logs: async (weaker timeliness) | Coordinator crash stalls participants holding locks forever | 2PC only inside homogeneous tightly coupled DBs; **logs + idempotence** across heterogeneous systems (`Book pp. 356–363, 492 \| PDF pp. 378–385, 514`) |
| **Strict Coord vs. Apology (Coordination-Avoiding)** | Strict: prevents conflicts upfront. Apology: high availability, low latency, preserves **integrity** | Strict: outages & high latency. Apology: rare compensations/refunds | Using apology for irreversible actions (e.g., ATM cash) | **Measure the "cost of the apology"**; coordinate only when irreversible/expensive (`Book pp. 524–528 \| PDF pp. 546–550`) |

---

## 7. Batch, Stream & Unbundling Decisions ([Ch 10](../03-Part-III-Derived-Data/Chapter-10/README.md), [Ch 11](../03-Part-III-Derived-Data/Chapter-11/README.md), [Ch 12](../03-Part-III-Derived-Data/Chapter-12/README.md))

| Fork | Advantages | Disadvantages | Failure Mode | When to Choose / Avoid |
| :--- | :--- | :--- | :--- | :--- |
| **MapReduce vs. Dataflow (Spark/Flink/Tez)** | MR: ultra-resilient via HDFS barriers. Dataflow: fast DAGs, no needless sorts | MR: slow multi-job chains. Dataflow: complex memory tuning / checkpointing | Unseeded RNG / live DB call breaks determinism on retry | MR for legacy massive batch; **Dataflow** for almost all new batch/ML/SQL pipelines (`Book pp. 419–431 \| PDF pp. 441–453`) |
| **AMQP/JMS Broker vs. Log-Based (Kafka)** | AMQP: dynamic load balancing, no HoL blocking. Kafka: replayable, trivial fan-out, ordered | AMQP: deletes on ack, reorders on retry. Kafka: max consumers = # partitions, HoL blocking | Expecting FIFO order in RabbitMQ with retries + multi-consumer | AMQP for slow independent task queues; **Kafka** for ordered event streams, CDC, analytics (`Book pp. 443–451 \| PDF pp. 465–473`) |
| **CDC vs. Event Sourcing** | CDC: transparent to CRUD apps; compaction safe. ES: rich domain intent & full audit | CDC: loses *why* change happened. ES: **no key-based compaction**, schema evolution harder | Enabling log compaction on Event Sourcing drops historical intent! | CDC for syncing legacy OLTP DBs; ES for ledgers, auditing, complex business workflows (`Book pp. 454–459 \| PDF pp. 476–481`) |
| **Lambda vs. Unified (Kappa)** | Lambda: mature batch exactness. Unified: 1 codebase, no query-merge layer | Lambda: **2× code/ops**, hard non-additive merges. Unified: needs long-retention log + event time | Processing-time windows create fake spikes on restart (Fig. 11-7) | Avoid Lambda for complex joins/sessions; prefer **unified engine** (Flink/Beam/Kafka Streams) (`Book pp. 497–498 \| PDF pp. 519–520`) |
| **Integrated DB vs. Unbundled Architecture** | Integrated: peak depth for 1 workload, low ops. Unbundled: **breadth**, fault isolation, team autonomy | Integrated: hits limits across diverse workloads. Unbundled: steep ops & config complexity | Premature microservices + Kafka when Postgres suffices | Integrated when 1 DB fits; Unbundled when combining OLTP + search + analytics + streams + ML (`Book pp. 502–503 \| PDF pp. 524–525`) |

---

## 8. Ethics, Privacy & Governance Trade-Offs ([Ch 12.4](../03-Part-III-Derived-Data/Chapter-12/04-Doing-the-Right-Thing.md))

| Fork | Option A | Option B | Failure Mode / Risk | Guidance |
| :--- | :--- | :--- | :--- | :--- |
| **Data retention** | **Data maximization** (keep forever) | **Data minimization** (TTL / collect only what's needed) | Unbounded data becomes a **toxic asset** (breach/surveillance/power risk) | Default to least data & shortest retention serving a legitimate user purpose (`Book pp. 539–542 \| PDF pp. 561–564`) |
| **Auditability vs. Erasure** | **Strict immutability** (append-only forever) | **Purgeable / crypto-shredded** personal data | Conflict with deletion obligations (EU Directive; post-2017 GDPR) | Separate immutable event facts from PII or use per-subject encryption keys (`Book pp. 542–543 \| PDF pp. 564–565`) |
| **Automated decisions** | **Opaque ML scoring** | **Explainable model + human appeal/recourse** | Feedback loops & proxy-feature discrimination ("algorithmic prison") | Audit proxies, monitor disparate impact, preserve appeals (`Book pp. 534–537 \| PDF pp. 556–559`) |
| **Data protection** | **Policy-only access control** | **Cryptographic access control / minimization** | Insider access, mission creep, legal compulsion | Don't retain readable data you cannot justify holding (`Book pp. 540–543 \| PDF pp. 562–565`) |
