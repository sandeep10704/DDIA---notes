# DDIA Knowledge Base — Study Priority Guide

> **Purpose:** Helps you learn distributed systems efficiently, ace backend & system design interviews, and revise without re-reading all 600 pages. Flags any topic where you should check [TECHNICAL-CORRECTIONS.md](TECHNICAL-CORRECTIONS.md) before memorizing code or citations.

---

## Priority Tiers

### Tier 1 — Must Master (Core Interviews & Everyday Production Engineering)

| Rank | Topic | Note Path | Why It Matters | Correction Watch-Out |
|---:|---|---|---|---|
| 1 | **Reliability, Scalability & Tail Latency** | [Ch 1/03-Scalability.md](01-Part-I-Foundations/Chapter-01/03-Scalability.md) | Percentiles (`p50/p95/p99/p99.9`), tail latency amplification, Twitter fan-out push vs. pull — asked in nearly every system design interview. | Minor: add `ORDER BY` note on Twitter SQL |
| 2 | **LSM-Trees, SSTables, B-Trees & OLTP/OLAP** | [Ch 3/01-Data-Structures...md](01-Part-I-Foundations/Chapter-03/01-Data-Structures-That-Power-Your-Database.md) | Explains *why* Postgres, MySQL, RocksDB, Cassandra, and ClickHouse behave completely differently under reads/writes/scans. | **Read C1 first** (Bitcask Python `compact()`/`__init__()` bug) |
| 3 | **Single-Leader, Multi-Leader & Leaderless Replication** | [Ch 5/README.md](02-Part-II-Distributed-Data/Chapter-05/README.md) | Failover, split brain, replication lag anomalies (read-your-writes, monotonic, consistent prefix), `w + r > n` limitations, sloppy quorums. | **Read M8 first** (`ReadRouter` LSN regression) |
| 4 | **Partitioning, Hot Spots, Secondary Indexes & Rebalancing** | [Ch 6/README.md](02-Part-II-Distributed-Data/Chapter-06/README.md) | Range vs. hash sharding, key salting, local vs. global indexes, why `hash mod N` breaks, fixed vs. dynamic rebalancing. | **Read M6 first** (inverted diagram in `Ch 6/03`) & **M14** (Cassandra rebalancing) |
| 5 | **Transactions & Weak Isolation vs. Serializability** | [Ch 7/README.md](02-Part-II-Distributed-Data/Chapter-07/README.md) | Read Committed, MVCC/Snapshot Isolation, Lost Updates, Write Skew, 2PL, SSI — prevents real financial/inventory bugs. | **Read C2 first** (SQL transfer bug) & **M12** (SSI `A6`) |
| 6 | **Networks, Clocks, Process Pauses & Fencing Tokens** | [Ch 8/README.md](02-Part-II-Distributed-Data/Chapter-08/README.md) | Partial failures, timeouts, NTP/monotonic clocks, GC pauses, broken leases, fencing tokens — explains why distributed locks fail. | — (all core concepts verified solid!) |
| 7 | **Linearizability, CAP, Total Order Broadcast, 2PC & Consensus** | [Ch 9/README.md](02-Part-II-Distributed-Data/Chapter-09/README.md) | Linearizability vs. serializability, CAP critique, Lamport clocks, 2PC blocking, Raft/Paxos/ZooKeeper. | **Read M5, M7, M13 first** (TOB liveness, 2PC retries, Round-1 value adoption) |
| 8 | **Partitioned Logs (Kafka), CDC, Event Sourcing & Stream Joins** | [Ch 11/README.md](03-Part-III-Derived-Data/Chapter-11/README.md) | Dual-write elimination, log compaction, CQRS, event vs. processing time, windowing, stream joins, idempotence. | **Read M9, M11 first** (`reverse_event` & `hopping_window_sum` bugs) + Kafka tx date note |

---

### Tier 2 — High-Value Architecture & Senior/Staff Depth

| Topic | Note Path | Why It Matters | Correction Watch-Out |
|---|---|---|---|
| **Schema Evolution & Compatibility** | [Ch 4/01-Formats-for-Encoding-Data.md](01-Part-I-Foundations/Chapter-04/01-Formats-for-Encoding-Data.md) | Forward/backward compatibility for rolling upgrades, Protobuf tags vs. Avro writer/reader schemas. | Note: Avro has no `optional`/`required` keywords (`Ch 4/05`) |
| **REST vs. RPC vs. Message Passing** | [Ch 4/02-Modes-of-Dataflow.md](01-Part-I-Foundations/Chapter-04/02-Modes-of-Dataflow.md) | Timeout uncertainty, idempotency, coupling across service boundaries. | — |
| **Column-Oriented Storage & Star/Snowflake** | [Ch 3/03-Column-Oriented-Storage.md](01-Part-I-Foundations/Chapter-03/03-Column-Oriented-Storage.md) | Compression (bitmap/RLE), vectorized execution, why warehouses crush OLTP for analytics. | — |
| **MapReduce Joins & Dataflow Engines (Spark/Flink)** | [Ch 10/02-MapReduce...md](03-Part-III-Derived-Data/Chapter-10/02-MapReduce-and-Distributed-Filesystems.md) | Sort-merge vs. broadcast hash vs. partitioned hash join; hot keys; materialization vs. lineage. | **Read M1, M4 first** (nginx output + `06-Diagrams/07` join definition) |
| **Unbundling, Lambda/Kappa & End-to-End Correctness** | [Ch 12/README.md](03-Part-III-Derived-Data/Chapter-12/README.md) | Derived data vs. 2PC, end-to-end idempotency, timeliness vs. integrity, auditable systems. | **Read M10 first** (SQLite `transfer` snippet) |
| **Relational vs. Document vs. Graph Models** | [Ch 2/README.md](01-Part-I-Foundations/Chapter-02/README.md) | Schema-on-read vs. write, data locality, recursive SQL vs. Cypher. | **Read M2 first** (Ch 2 citations off by 1 page) |

---

### Tier 3 — Specialized, Historical, or Governance Depth (Read Once, Revise Lightly)

- **IMS / CODASYL / Hierarchical & Network history** (`Ch 2/01`) — helpful context for why relational won.
- **RDF / Triple-stores / SPARQL / Datalog** (`Ch 2/03`) — niche unless working in knowledge graphs/authz policies (Zanzibar-style).
- **Byzantine Fault Tolerance** (`Ch 8/04`) — essential for blockchains/aerospace; rare in standard backend systems.
- **Unix pipes & classic Hadoop/Pig/Hive history** (`Ch 10/01, 03`) — great conceptual intuition, lower interview frequency than Spark/Flink/Kafka.
- **Ethics, Bias, Privacy & Regulation** (`Ch 12/04`) — increasingly vital for Staff+ design reviews & regulated industries (note `05-Global-Revision/` omits `12.4` — read `Ch 12/04` directly!).

---

## Recommended Study Plans

### Plan A: Rapid Pre-Interview Sprint (5–7 Days)
1. **Day 1:** [Ch 1/03](01-Part-I-Foundations/Chapter-01/03-Scalability.md) + [Ch 3/01](01-Part-I-Foundations/Chapter-03/01-Data-Structures-That-Power-Your-Database.md) + [05-Global-Revision/03](05-Global-Revision/03-Database-Architecture-Reference.md)
2. **Day 2:** [Ch 5/Revision](02-Part-II-Distributed-Data/Chapter-05/07-Revision-Notes.md) + [Ch 6/Revision](02-Part-II-Distributed-Data/Chapter-06/08-Revision-Notes.md) + [06-Diagrams/03 & 04](06-Diagrams/03-Replication-Architecture.md)
3. **Day 3:** [Ch 7/02 & 03](02-Part-II-Distributed-Data/Chapter-07/02-Weak-Isolation-Levels.md) + [Ch 7/04](02-Part-II-Distributed-Data/Chapter-07/04-Tradeoffs-and-Comparisons.md) (memorize Isolation × Anomaly matrix!)
4. **Day 4:** [Ch 8/03 & 04](02-Part-II-Distributed-Data/Chapter-08/03-Unreliable-Clocks.md) + [Ch 9/02, 03, 04](02-Part-II-Distributed-Data/Chapter-09/02-Linearizability.md)
5. **Day 5:** [Ch 11/01, 02, 03](03-Part-III-Derived-Data/Chapter-11/01-Transmitting-Event-Streams.md) + [Ch 12/03](03-Part-III-Derived-Data/Chapter-12/03-Aiming-for-Correctness.md)
6. **Day 6–7:** Work through [05-Global-Revision/07-System-Design-Tradeoffs.md](05-Global-Revision/07-System-Design-Tradeoffs.md), [09-Interview-Preparation-Handbook.md](05-Global-Revision/09-Interview-Preparation-Handbook.md), and Scenario questions (`S1–S5`) from Ch 3, 5, 6, 7, 9, 11, 12.

### Plan B: Deep Mastery Track (6 Weeks, ~1 hr/day)
- **Week 1:** Part I — Ch 1, Ch 2, Ch 3
- **Week 2:** Part I — Ch 4 + Part II — Ch 5
- **Week 3:** Part II — Ch 6, Ch 7 (do all SQL/sequence diagrams by hand!)
- **Week 4:** Part II — Ch 8, Ch 9 (pay special attention to fencing tokens, linearizability, TOB, 2PC, consensus)
- **Week 5:** Part III — Ch 10, Ch 11
- **Week 6:** Part III — Ch 12 (incl. `04-Doing-the-Right-Thing.md` directly!) + `05-Global-Revision/` + `06-Diagrams/` + skim `07-Glossary/`

### Plan C: Before Applying Corrections from `TECHNICAL-CORRECTIONS.md`
Use this order for maximum ROI if you want to patch the notes later:
1. **C1, C2** (Critical Bitcask & SQL transfer bugs)
2. **M1–M6** (nginx numbers, Ch 2/Ch 10 citations, join definition, TOB safety/liveness, inverted global index arrows)
3. **M7–M14** (2PC retries, `ReadRouter`, `reverse_event`, SQLite `transfer`, `hopping_window_sum`, SSI `A6`, Consensus Round-1 rule, Cassandra/Chandy-Lamport labels)
4. **Update 4 stale `05-Global-Revision/` files** for Chapter 12.4 (see [MISSING-TOPICS.md](MISSING-TOPICS.md#1-stale-synthesis-coverage-05-global-revision--high-priority))
