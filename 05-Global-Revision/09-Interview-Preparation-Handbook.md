# 09 — Interview Preparation Handbook

> **Purpose:** High-yield backend & distributed systems interview handbook synthesizing *Designing Data-Intensive Applications* (Ch 1–12, including `12.4`): 22 rapid-fire conceptual Q&As, 8 end-to-end system design blueprints, classic interview traps, and a pre-interview readiness checklist.

---

## Part A — 22 Rapid-Fire Conceptual Q&As (Across All Chapters)

1. **[Ch 1] Why is "average latency is 50 ms" useless? How do you aggregate `p99` across 20 servers?**
   - Mean hides slow outliers (often your most valuable customers). Use `p95`/`p99`/`p99.9` measured client-side via open-loop load testing. **Never average percentiles** — merge histograms (t-digest / HdrHistogram) (`Book pp. 14–16 | PDF pp. 36–38`).
2. **[Ch 1] Calculate tail latency amplification for 10 parallel calls each at `p99` = 1 s.**
   - $P(\text{slow}) = 1 - (1 - 0.01)^{10} \approx 9.6\%$. One slow backend drags the whole fan-out response down (`Book pp. 16–17 | PDF pp. 38–39`).
3. **[Ch 2] Relational vs. Document vs. Graph — how do you pick quickly?**
   - Document for 1:N self-contained trees read/written whole (schema-on-read + locality). Relational for normalized M:1/M:N joins and optimizer power. Graph (Cypher/SPARQL/Datalog) for variable-depth many-to-many traversals (`Book pp. 28–61 | PDF pp. 50–83`).
4. **[Ch 3] B-Tree vs. LSM-Tree — core physical trade-off?**
   - B-trees update fixed 4 KB pages in place (WAL + latches; predictable reads, ≥2× write amp). LSM-trees append to memtable → sorted immutable SSTables + Bloom filters (great sequential writes & compression, background compaction spikes) (`Book pp. 76–85 | PDF pp. 98–107`).
5. **[Ch 3] Why are in-memory DBs fast? Are Cassandra/HBase columnar?**
   - In-memory DBs mainly skip **disk-format encoding/decoding**, not disk reads (OS page caches already keep hot pages in RAM). Cassandra/HBase are **row-oriented column families**, *not* compressed columnar OLAP stores (`Book pp. 89, 99 | PDF pp. 111, 121`).
6. **[Ch 4] What breaks rolling upgrades in Protobuf/Avro?**
   - Reusing deleted Protobuf/Thrift tag numbers silently corrupts historical data; adding a `required` field breaks backward compatibility; old code doing read-modify-write drops unknown fields (Fig. 4-7); Avro `union` defaults must match the *first* branch (`Book pp. 112–130 | PDF pp. 134–152`).
7. **[Ch 5] Name the 3 concrete replication lag guarantees.**
   - **Read-your-writes** (route own recent writes to leader), **monotonic reads** (sticky user→replica), and **consistent prefix reads** (preserve causal order) (`Book pp. 162–165 | PDF pp. 184–187`).
8. **[Ch 5] Why doesn't `w + r > n` guarantee linearizability?**
   - Fails under sloppy quorum/hinted handoff, concurrent writes with LWW, concurrent read+write, partial failed writes (no rollback), stale replica restores, and even non-linearizable read-repair timing (`Book pp. 180–183, 334 | PDF pp. 202–205, 356`).
9. **[Ch 6] How do you stop a celebrity hot key under hash partitioning?**
   - Append a random salt (`00`–`99`) in the app layer to spread writes across 100 keys, then fan out and merge reads across those sub-keys (`Book p. 205 | PDF p. 227`).
10. **[Ch 6] Why does `hash(key) mod N` fail for rebalancing?**
    - Changing `N` remaps nearly every key (`123456 mod 10 = 6`, `mod 11 = 3`, `mod 12 = 0`). Use fixed partitions, dynamic split/merge (pre-split!), or vnodes proportional to nodes (`Book pp. 209–213 | PDF pp. 231–235`).
11. **[Ch 7] Lost update vs. write skew vs. phantom?**
    - Lost update = two RMWs overwrite the **same row**. Write skew = read shared premise, update **different rows** (two doctors off-call). Phantom = write changes result set of another txn's search (missing row double-booking) (`Book pp. 242–249 | PDF pp. 264–271`).
12. **[Ch 7] Compare Serial Execution, 2PL (SS2PL), and SSI.**
    - Serial: single thread + stored procs (fast in RAM, ~1k cross-part writes/s). 2PL: pessimistic locks (handles high contention, deadlocks/bad p99). SSI: optimistic MVCC + tripwires (non-blocking reads, aborts under heavy contention) (`Book pp. 251–262 | PDF pp. 273–284`).
13. **[Ch 8] Why is checking `lease.isValid()` broken? Fix?**
    - A GC pause or VM stall can expire the lease *between* checking and writing. Issue a monotonic **fencing token** from consensus and **enforce it at the storage server** (`Book pp. 301–302 | PDF pp. 323–324`).
14. **[Ch 8] Time-of-day vs. Monotonic clock?**
    - `CLOCK_REALTIME` jumps under NTP (unsafe for timeouts/durations/LWW). `CLOCK_MONOTONIC` slews ≤0.05% and never jumps (safe for durations *on 1 node only*, meaningless across nodes) (`Book pp. 287–290 | PDF pp. 309–312`).
15. **[Ch 9] Linearizability vs. Serializability vs. Causal Consistency?**
    - Linearizability = **single-object** real-time recency illusion. Serializability = **multi-object** tx equivalent to *some* serial order. Causal = partial order (`A→B`), strongest model available under partitions and unaffected by network delays (`Book pp. 324–341 | PDF pp. 346–363`).
16. **[Ch 9] Why is 2PC worse than Raft/Paxos for leader crash?**
    - 2PC is **blocking**: if the coordinator crashes after Phase 1 `prepare`, participants stay in-doubt holding locks until recovery. Consensus algorithms elect a new leader automatically using epochs + overlapping `2f+1` majority quorums (`Book pp. 356–375 | PDF pp. 378–397`).
17. **[Ch 10] Broadcast hash vs. Partitioned hash vs. Sort-merge join?**
    - Broadcast hash: small table fits in RAM (no reducer). Partitioned hash: both pre-bucketed identically (no reducer, 1 bucket in RAM). Sort-merge: general fallback (uses reducers/shuffle) (`Book pp. 403–411 | PDF pp. 425–433`).
18. **[Ch 11] Traditional broker (RabbitMQ) vs. Log-based broker (Kafka)?**
    - RabbitMQ deletes on ack, dynamically balances independent slow jobs, and reorders on retry. Kafka retains replayable partitioned logs with consumer offsets, trivial fan-out, strict per-partition order, and max consumers = # partitions (`Book pp. 443–451 | PDF pp. 465–473`).
19. **[Ch 11] CDC vs. Event Sourcing — and why is log compaction dangerous for one?**
    - CDC streams low-level DB mutations (safe to key-compact). Event sourcing logs immutable domain *intent* events — **compaction destroys prior history** needed for audit/replay (`Book pp. 454–459 | PDF pp. 476–481`).
20. **[Ch 12] Explain "timeliness vs. integrity" and the end-to-end argument.**
    - Timeliness = up-to-date reads (violation = temporary eventual consistency). Integrity = no corruption/loss (violation = permanent inconsistency). Because TCP/2PC can't stop browser retries, enforce client-generated `request_id` end-to-end with `UNIQUE` constraints (`Book pp. 517–525 | PDF pp. 539–547`).
21. **[Ch 12.4] Why are predictive-analytics feedback loops dangerous even without explicit protected attributes?**
    - Correlated **proxy features** (e.g., ZIP code, credit history) reproduce discrimination, and decisions shape future training data (e.g., credit checks blocking hiring deepen debt → "algorithmic prison") (`Book pp. 534–537 | PDF pp. 556–559`).
22. **[Ch 12.4] How do you reconcile immutable event logs with hard deletion / privacy laws?**
    - Minimize collected PII, isolate mutable personal fields outside the immutable log (reference by pseudonymous ID), or encrypt per-user PII with a destructible key (*crypto-shredding*); remember GDPR took effect in 2018 (*post-2017 context*; DDIA discusses the 1995 EU Directive) (`Book pp. 539–543 | PDF pp. 561–565`).

---

## Part B — 8 Complete End-to-End System Design Blueprints

### 1. Social Timeline (Twitter-Scale)
- **Core problem:** Skewed fan-out (avg ~75 followers vs. >30M celebrities; 300k reads/s vs. 4.6k–12k writes/s, `Book p. 11 | PDF p. 33`).
- **DDIA architecture:**
  - **Write path:** Regular users → async push fan-out via log-based broker (Kafka) into followers' in-memory timeline caches. Celebrities → **skip fan-out**, store once in author's tweet partition (write/read boundary dial, Ch 1 & Ch 12.2).
  - **Read path:** Merge precomputed cache + live pull from followed celebrities.
  - **Storage & IDs:** Snowflake-style IDs (sent as **both int + string** for JS JSON safety, `Book p. 115 | PDF p. 137`), compound partition key `(user_id, tweet_id)` for ordered reads (Ch 6).
  - **Failure & lag:** Ensure **read-your-writes** for own tweets; monitor open-loop `p99.9` and tail latency amplification on celebrity merges.

### 2. Distributed Key-Value Store (Dynamo-Style)
- **Core problem:** Always-writable, horizontally scalable KV store tolerating node/rack failures.
- **DDIA architecture:**
  - **Storage:** LSM-tree + SSTables + Bloom filters + compaction (LCS for reads / STCS for writes, Ch 3) OR Bitcask if all keys fit in RAM.
  - **Partitioning:** Consistent hashing with **vnodes** (e.g., 256/node, Ch 6) + gossip routing (no ZooKeeper SPOF).
  - **Replication:** Leaderless `n = 3` (or `5`), strict quorum `w + r > n` (optional sloppy quorum + hinted handoff for write HA, Ch 5).
  - **Conflict & repair:** **Dotted version vectors** (*causal context*) + tombstones + CRDTs (**avoid LWW** for mutable state!); read repair + Merkle-tree anti-entropy for cold keys.
  - **Hard limit to state clearly:** Does *not* guarantee linearizability or multi-key ACID transactions.

### 3. Global Multi-Region User Database
- **Core problem:** Low-latency local reads/writes worldwide + globally unique usernames/emails.
- **DDIA architecture:**
  - **Split guarantees (Ch 9, Ch 12.3):** Profile reads/writes can tolerate weak timeliness (causal consistency / multi-leader async replication with CRDTs or home-region routing).
  - **Unique username constraint:** Requires **consensus** (single leader, partitioned Raft group by `hash(username)`, or Spanner-like strict serializability) — OR **coordination-avoiding apology** if rare async rename is acceptable.
  - **Replication lag UX:** Sticky replica routing (**monotonic reads**) + read-your-writes for edited profiles (Ch 5).
  - **Encoding:** Protobuf/Avro with forward+backward compatibility for rolling global deploys (Ch 4).

### 4. Double-Entry Financial Ledger
- **Core problem:** Zero lost money, zero duplicates, balanced debits/credits, full auditability.
- **DDIA architecture:**
  - **End-to-end idempotence:** Client generates UUID `request_id` → enforced via `UNIQUE (request_id)` atomically in the ledger write (Example 12-2, `Book p. 518 | PDF p. 540`).
  - **Event sourcing (NOT CRUD updates):** Immutable append-only journal of domain commands → facts (`Book pp. 457–458 | PDF pp. 479–480`); **disable log compaction**.
  - **Multi-partition transfers:** Either single-DB `SERIALIZABLE` (SSI/2PL) when throughput fits, OR partitioned log + deterministic fan-out (debit `A`, credit `B`, both tagged `request_id`) + idempotent per-account dedup — avoiding blocking 2PC/XA (Ch 12.3).
  - **Verification:** Continuous reconciliation & **auditing** (sum of debits = sum of credits), hash-chained logs / Merkle trees, tested backup restores (`Book pp. 530–533 | PDF pp. 552–555`).

### 5. Real-Time Analytics & Fraud Detection Pipeline
- **Core problem:** Score transactions in <100 ms + compute accurate hourly/daily reports despite late mobile events and restarts.
- **DDIA architecture:**
  - **Ingestion:** Partitioned durable log (Kafka) partitioned by `user_id`/`account_id` (Ch 11).
  - **Stream processing (Unified/Kappa, Ch 12.1):** Apache Flink with barrier checkpoints (decouples window size from checkpoint interval).
  - **Windowing & time:** **Event-time** windowing (never processing time!) + three-timestamp clock skew adjustment for mobile devices (`Book p. 471 | PDF p. 493`).
  - **Joins:** **Stream–table join** against local CDC-replicated reputation tables (IP, email, billing/shipping — Ch 12.2 multi-partition fraud pattern, `Book p. 515 | PDF p. 537`), using **SCD version IDs** for deterministic historical replays.
  - **Cold analytics sink:** Write immutable **Parquet** columnar files to object storage / DW for ad hoc OLAP (Ch 3, Ch 10).

### 6. Search Index Fed by CDC (Zero Dual Writes)
- **Core problem:** Keep PostgreSQL (system of record) and Elasticsearch/Lucene (full-text search) perfectly consistent without dual-write drift.
- **DDIA architecture:**
  - **Initial bootstrap:** Take consistent Postgres snapshot → bulk-build search index → tail WAL from exact **LSN** (identical to adding a follower or `CREATE INDEX`, `Book p. 500 | PDF p. 522`).
  - **Ongoing sync:** **Debezium** reads logical row-based WAL → writes ordered, keyed messages to a **log-compacted Kafka topic** (null tombstone for deletes, Ch 11).
  - **Consumer:** Idempotently updates Elasticsearch using primary key + version/LSN guard so replays never revert newer docs.
  - **Reindex / evolution:** Spin up index `v2`, replay compacted log from offset 0, alias cutover atomically (railway dual-gauge pattern, `Book p. 496 | PDF p. 518`).

### 7. Distributed Lock / Lease Service
- **Core problem:** Mutual exclusion across nodes for leader election / single-writer storage jobs despite crashes and GC pauses.
- **DDIA architecture:**
  - **Consensus core:** 3 or 5 nodes (`2f + 1`) running **Raft/Paxos/Zab** (e.g., etcd or ZooKeeper) with monotonic epoch/term + overlapping majorities (Ch 9).
  - **Failure detection:** Ephemeral nodes tied to heartbeat sessions (auto-release on timeout); tune timeout conservatively to avoid flapping.
  - **CRITICAL safety step:** Issue strictly increasing **fencing token** (`zxid` / `cversion`) on every lock grant — **and require the target storage server to reject writes with `token < max_seen_token`** (Fig. 8-5, `Book p. 302 | PDF p. 324`).
  - **Linearizable reads:** Do *not* trust default ZK/etcd stale reads — use `sync()` or quorum reads (`Book p. 330 fn. iii | PDF p. 352`).

### 8. Collaborative Document Editor (Offline-Capable)
- **Core problem:** Multiple users edit the same ordered document simultaneously, including offline on flaky mobile networks, converging identically with zero lost keystrokes.
- **DDIA architecture:**
  - **Replication model:** **Multi-leader** (every client device holds a full local DB replica, Ch 5, `Book p. 170 | PDF p. 192`).
  - **Sync transport:** Persistent **WebSocket / SSE** push streams extending the write path to clients, resumable via **consumer offsets** on reconnect (Ch 12.2, `Book p. 512 | PDF p. 534`).
  - **Conflict resolution:** **OT** (Google Docs/Etherpad) or sequence **CRDTs** (never LWW!) with **tombstones** for deletions (`Book pp. 174, 191 | PDF pp. 196, 213`).
  - **UI architecture:** Local event log + unidirectional reducer (Elm/Redux style) treating screen pixels as a materialized view (`Book pp. 512–513 | PDF pp. 534–535`).

---

## Part C — Top 12 Interview Traps (Never Say These!)

1. ❌ *"System X is scalable."* → Always specify **load parameters** (RPS, read/write ratio, skew).
2. ❌ *"We'll average the `p99` across servers."* → **Wrong!** Merge histograms.
3. ❌ *"Document DBs are schemaless."* → Say **schema-on-read**.
4. ❌ *"Cassandra is a columnar database."* → No, it's **row-oriented column families**.
5. ❌ *"Dynamo and DynamoDB are the same."* → Dynamo = leaderless; **DynamoDB = single-leader**.
6. ❌ *"Consistent hashing guarantees consistency."* → It's a **partitioning** scheme, not replica/ACID consistency.
7. ❌ *"Use LWW to resolve conflicts."* → **Silently drops concurrent writes** under clock skew.
8. ❌ *"MySQL `REPEATABLE READ` prevents lost updates."* → **No!** Only PG/Oracle/SQL Server SI auto-detects them; and **Oracle 11g `SERIALIZABLE` is only SI**.
9. ❌ *"CAP means pick 2 of 3."* → It means **linearizable OR available during a network partition**.
10. ❌ *"Confusing 2PL with 2PC."* → **2PL** = locking (isolation); **2PC** = atomic commit (distributed tx).
11. ❌ *"Our app writes to DB and Elasticsearch in a try/catch."* → Classic **dual-write race**; use **CDC**.
12. ❌ *"Flink checkpointing gives end-to-end exactly-once with emails/payments."* → Rollback cannot undo external side effects; need **idempotent sinks + fencing**.

---

## Part D — Final Pre-Interview Checklist

- [ ] **Clarify requirements first:** Load parameters, read/write ratio, skew, durability vs. latency, integrity vs. timeliness.
- [ ] **Justify starting simple:** Mention single-node limits before sharding or unbundling.
- [ ] **Name exact guarantees:** Never say "consistent" unqualified — specify ACID invariant, eventual, causal, linearizable, or serializable.
- [ ] **Trace failure modes aloud:** Network timeout (unknown outcome), GC pause (fencing token), failover (lost async writes / split brain), clock skew (logical clocks), compaction lag (LSM), rebalancing storms.
- [ ] **Close the loop on operability, evolution & ethics:** Schema compatibility (rolling upgrades), observability (`p99`/`p99.9` histograms), idempotent retries (`request_id`), auditing/scrubbing, and data minimization / deletion / proxy-bias / human-recourse checks (`Ch 12.4`).
