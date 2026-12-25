# Glossary: S–Z

> [Glossary Home](README.md) · [A–F](A-F.md) · [G–L](G-L.md) · [M–R](M-R.md) · **S–Z** · [Index](../INDEX.md)

Contains **29 entries** (**16** from the DDIA Glossary, Book pp. 557–558 | PDF pp. 579–580, plus **13** additional key DDIA terms tagged `[Added term — not in book glossary]`).

---

## S

### schema
*Book p. 557 | PDF p. 579*

A formal description of data's structure, naming its fields and their datatypes. Systems differ in *when* they enforce schemas—*schema-on-write* (relational databases, Avro, Protobuf) validates data as it is written, whereas *schema-on-read* (document databases) interprets structure lazily when queried—and schemas must be carefully evolved over time for backward and forward compatibility.

- **Main text refs:** "Schema flexibility in the document model" (Book p. 39 | PDF p. 61), Chapter 4 (Book pp. 111–146 | PDF pp. 133–168).
- **See notes:** [Ch 2 — Relational vs Document Model](../01-Part-I-Foundations/Chapter-02/01-Relational-vs-Document-Model.md) · [Ch 4 — Formats for Encoding Data](../01-Part-I-Foundations/Chapter-04/01-Formats-for-Encoding-Data.md) · [Ch 4 — Compatibility and Tradeoffs](../01-Part-I-Foundations/Chapter-04/03-Compatibility-and-Tradeoffs.md)
- **Related:** [Avro (Apache Avro)](A-F.md#avro-apache-avro), [Protobuf (Protocol Buffers)](M-R.md#protobuf-protocol-buffers)

---

### secondary index
*Book p. 557 | PDF p. 579*

An auxiliary index built on top of primary storage to find records matching non-primary-key attributes or query predicates. In partitioned databases, secondary indexes are structured either as *local (document-partitioned)* indexes—requiring scatter/gather reads—or *global (term-partitioned)* indexes—requiring cross-partition updates.

- **Main text refs:** "Other Indexing Structures" (Book p. 85 | PDF p. 107), "Partitioning and Secondary Indexes" (Book p. 206 | PDF p. 228).
- **See notes:** [Ch 3 — Data Structures That Power Your Database](../01-Part-I-Foundations/Chapter-03/01-Data-Structures-That-Power-Your-Database.md) · [Ch 6 — Partitioning and Secondary Indexes](../02-Part-II-Distributed-Data/Chapter-06/03-Partitioning-and-Secondary-Indexes.md)
- **Related:** [primary key](M-R.md#primary-key), [index](G-L.md#index), [full-text search](A-F.md#full-text-search)

---

### serializable
*Book p. 557 | PDF p. 579*

The strongest transaction isolation guarantee: even when many transactions execute concurrently, the database ensures the end result is indistinguishable from running them one after another in some serial order, ruling out all concurrency anomalies (including write skew and phantoms).

- **Main text refs:** "Serializability" (Book p. 251 | PDF p. 273).
- **See notes:** [Ch 7 — Serializability](../02-Part-II-Distributed-Data/Chapter-07/03-Serializability.md)
- **Related:** [two-phase locking (2PL)](#two-phase-locking-2pl), [serializable snapshot isolation (SSI)](#serializable-snapshot-isolation-ssi), [isolation](G-L.md#isolation), [linearizable](G-L.md#linearizable-linearizability)

---

### Serializable Snapshot Isolation (SSI)
`[Added term — not in book glossary]`

An *optimistic* concurrency control algorithm providing full serializable isolation on top of MVCC Snapshot Isolation with minimal locking overhead. Transactions execute freely against a consistent snapshot, while the engine tracks stale reads and concurrent writes crossing read predicates; if a potentially dangerous read/write conflict cycle is detected at commit time, one transaction is aborted and retried.

- **See notes:** [Ch 7 — Serializability](../02-Part-II-Distributed-Data/Chapter-07/03-Serializability.md) · [Ch 7 — Tradeoffs and Comparisons](../02-Part-II-Distributed-Data/Chapter-07/04-Tradeoffs-and-Comparisons.md)
- **Related:** [snapshot isolation](#snapshot-isolation), [MVCC (Multi-Version Concurrency Control)](M-R.md#mvcc-multi-version-concurrency-control), [two-phase locking (2PL)](#two-phase-locking-2pl), [serializable](#serializable)

---

### shared-nothing
*Book p. 557 | PDF p. 579*

A horizontal scaling architecture where independent machines—each possessing dedicated CPU, memory, and disk—coordinate strictly by passing messages over an ordinary network, as opposed to shared-memory (vertical) or shared-disk designs. Reduces contention and cost using commodity hardware while introducing distributed-system failure modes.

- **Main text refs:** Part II introduction (Book pp. 147–149 | PDF pp. 169–171).
- **See notes:** [Ch 1 — Scalability](../01-Part-I-Foundations/Chapter-01/03-Scalability.md) · [Ch 6 — Partitioning Overview](../02-Part-II-Distributed-Data/Chapter-06/README.md)
- **Related:** [distributed](A-F.md#distributed), [node](M-R.md#node), [partitioning](M-R.md#partitioning)

---

### skew
*Book p. 557 | PDF p. 579*

Used in two distinct contexts across DDIA:
1. **Load imbalance:** Uneven distribution of records or requests across partitions, concentrating traffic on a few overloaded *hot spots* while other nodes sit underutilized.
2. **Anomalous ordering:** Events observed in a confusing, non-sequential order—such as *read skew* (non-repeatable reads), *write skew* (disjoint writes breaking a shared invariant), or *clock skew* (physical clocks drifting apart across machines).

- **Main text refs:** "Skewed Workloads and Relieving Hot Spots" (Book p. 205 | PDF p. 227), "Handling skew" (Book p. 407 | PDF p. 429), "Snapshot Isolation and Repeatable Read" (Book p. 237 | PDF p. 259), "Write Skew and Phantoms" (Book p. 246 | PDF p. 268), "Timestamps for ordering events" (Book p. 291 | PDF p. 313).
- **See notes:** [Ch 6 — Partitioning of Key-Value Data](../02-Part-II-Distributed-Data/Chapter-06/02-Partitioning-of-Key-Value-Data.md) · [Ch 7 — Weak Isolation Levels](../02-Part-II-Distributed-Data/Chapter-07/02-Weak-Isolation-Levels.md) · [Ch 8 — Unreliable Clocks](../02-Part-II-Distributed-Data/Chapter-08/03-Unreliable-Clocks.md) · [Ch 10 — MapReduce and Distributed Filesystems](../03-Part-III-Derived-Data/Chapter-10/02-MapReduce-and-Distributed-Filesystems.md)
- **Related:** [hot spot](G-L.md#hot-spot), [read skew](M-R.md#read-skew), [write skew](#write-skew)

---

### Sloppy Quorum
`[Added term — not in book glossary]`

A write-availability variant of quorums in leaderless systems: during a network partition when fewer than `w` designated home replicas are reachable, writes are still accepted by the first `w` healthy nodes elsewhere in the cluster. While writes remain available, subsequent reads from home nodes may miss them until connectivity returns and *hinted handoff* forwards the buffered writes back.

- **See notes:** [Ch 5 — Leaderless Replication](../02-Part-II-Distributed-Data/Chapter-05/04-Leaderless-Replication.md)
- **Related:** [hinted handoff](G-L.md#hinted-handoff), [quorum](M-R.md#quorum)

---

### Snapshot Isolation
`[Added term — not in book glossary]`

A widely adopted isolation level ensuring every transaction reads from a consistent, point-in-time snapshot of committed data as it stood when the transaction began—eliminating dirty reads, dirty writes, and *read skew* without blocking writers (typically powered by MVCC). However, it does *not* prevent *write skew* or all forms of phantoms.

- **See notes:** [Ch 7 — Weak Isolation Levels](../02-Part-II-Distributed-Data/Chapter-07/02-Weak-Isolation-Levels.md)
- **Related:** [MVCC (Multi-Version Concurrency Control)](M-R.md#mvcc-multi-version-concurrency-control), [read committed](M-R.md#read-committed), [serializable snapshot isolation (SSI)](#serializable-snapshot-isolation-ssi), [write skew](#write-skew)

---

### split brain
*Book p. 557 | PDF p. 579*

A dangerous failure state in which two separate nodes simultaneously act as the leader (usually due to a network partition or a long process pause), causing both to accept conflicting writes and silently violate system safety or lose data. Guarded against using majority quorums, consensus protocols, and fencing tokens.

- **Main text refs:** "Handling Node Outages" (Book p. 156 | PDF p. 178), "The Truth Is Defined by the Majority" (Book p. 300 | PDF p. 322).
- **See notes:** [Ch 5 — Leaders and Followers](../02-Part-II-Distributed-Data/Chapter-05/01-Leaders-and-Followers.md) · [Ch 8 — Knowledge, Truth, and Lies](../02-Part-II-Distributed-Data/Chapter-08/04-Knowledge-Truth-and-Lies.md)
- **Related:** [failover](A-F.md#failover), [fencing token](A-F.md#fencing-token), [leader](G-L.md#leader), [lease](G-L.md#lease)

---

### SSTable (Sorted String Table)
`[Added term — not in book glossary]`

An immutable, on-disk log-structured segment whose key-value pairs are sorted by key and appear at most once per segment. Sorting enables efficient mergesort compaction, sparse in-memory indexes (keys between sampled entries are scanned sequentially inside small compressed blocks), and fast range queries inside LSM-tree storage engines.

- **See notes:** [Ch 3 — Data Structures That Power Your Database](../01-Part-I-Foundations/Chapter-03/01-Data-Structures-That-Power-Your-Database.md)
- **Related:** [LSM-Tree (Log-Structured Merge-Tree)](G-L.md#lsm-tree-log-structured-merge-tree), [memtable](M-R.md#memtable), [Bloom filter](A-F.md#bloom-filter), [tombstone](#tombstone)

---

### stored procedure
*Book p. 557 | PDF p. 579*

Transaction logic packaged to execute entirely inside the database server in one round trip rather than exchanging interactive queries back and forth with an external client. This enables *actual serial execution* (single-threaded, in-memory databases like VoltDB/Redis Lua scripts) to run fast transactions without holding locks across network latency.

- **Main text refs:** "Actual Serial Execution" (Book p. 252 | PDF p. 274).
- **See notes:** [Ch 7 — Serializability](../02-Part-II-Distributed-Data/Chapter-07/03-Serializability.md)
- **Related:** [serializable](#serializable), [transaction](#transaction)

---

### stream process
*Book p. 557 | PDF p. 579*

A long-running, continuous computation that consumes an open-ended, unbounded stream of events as they arrive and emits updated views, alerts, or derived streams in near real time (as opposed to a batch job over a fixed dataset).

- **Main text refs:** Chapter 11 (Book pp. 439–488 | PDF pp. 461–510).
- **See notes:** [Ch 11 — Stream Processing Overview](../03-Part-III-Derived-Data/Chapter-11/README.md) · [Ch 11 — Processing Streams](../03-Part-III-Derived-Data/Chapter-11/03-Processing-Streams.md)
- **Related:** [unbounded](#unbounded), [batch process](A-F.md#batch-process), [backpressure](A-F.md#backpressure)

---

### synchronous
*Book p. 557 | PDF p. 579*

The opposite of [asynchronous](A-F.md#asynchronous): waiting for a prior step or remote replica acknowledgment to finish before returning, or operating under bounded timing guarantees. Synchronous replication guarantees up-to-date followers at the cost of higher write latency and blocking if the synchronous follower stalls.

- **See notes:** [Ch 5 — Leaders and Followers](../02-Part-II-Distributed-Data/Chapter-05/01-Leaders-and-Followers.md) · [Ch 8 — Unreliable Networks](../02-Part-II-Distributed-Data/Chapter-08/02-Unreliable-Networks.md)
- **Related:** [asynchronous](A-F.md#asynchronous), [bounded](A-F.md#bounded)

---

### system of record
*Book p. 557 | PDF p. 579*

The primary, authoritative database holding the canonical version of a dataset (the *source of truth*). Original facts are written here first, usually in a normalized form; secondary indexes, caches, search engines, and warehouses are maintained as *derived data* regenerated from it.

- **Main text refs:** Part III introduction (Book pp. 385–387 | PDF pp. 407–409).
- **See notes:** [Ch 12 — Data Integration](../03-Part-III-Derived-Data/Chapter-12/01-Data-Integration.md)
- **Related:** [derived data](A-F.md#derived-data), [change data capture (CDC)](A-F.md#change-data-capture-cdc), [event sourcing](A-F.md#event-sourcing)

---

## T

### Tail Latency
`[Added term — not in book glossary]`

The slow end of a service's response-time distribution (typically measured at `p95`, `p99`, or `p999`). In fan-out architectures where one user page triggers dozens of parallel backend calls, the slowest single response dictates overall latency—a phenomenon known as *tail latency amplification*.

- **See notes:** [Ch 1 — Scalability](../01-Part-I-Foundations/Chapter-01/03-Scalability.md)
- **Related:** [percentile](M-R.md#percentile)

---

### timeout
*Book p. 557 | PDF p. 579*

A common heuristic for inferring that a remote node or link has failed when no reply arrives within a chosen duration. Critically, a timeout is ambiguous: the remote node may have crashed, the request may have been lost, the reply may have been dropped after execution, or the node/network may simply be slow.

- **Main text refs:** "Timeouts and Unbounded Delays" (Book p. 281 | PDF p. 303).
- **See notes:** [Ch 8 — Unreliable Networks](../02-Part-II-Distributed-Data/Chapter-08/02-Unreliable-Networks.md)
- **Related:** [distributed](A-F.md#distributed), [idempotent](G-L.md#idempotent-idempotence), [monotonic clock](M-R.md#monotonic-clock)

---

### Tombstone
`[Added term — not in book glossary]`

A special deletion marker appended to an immutable log-structured store (LSM-tree/SSTable), replicated database, or compacted Kafka topic to represent the removal of a key. Simply omitting the key would allow older segments or lagging replicas to resurrect the deleted value; compaction later discards both the key and its tombstone safely once older entries are gone.

- **See notes:** [Ch 3 — Data Structures That Power Your Database](../01-Part-I-Foundations/Chapter-03/01-Data-Structures-That-Power-Your-Database.md) · [Ch 11 — Databases and Streams](../03-Part-III-Derived-Data/Chapter-11/02-Databases-and-Streams.md)
- **Related:** [LSM-Tree (Log-Structured Merge-Tree)](G-L.md#lsm-tree-log-structured-merge-tree), [SSTable (Sorted String Table)](#sstable-sorted-string-table), [log](G-L.md#log)

---

### total order
*Book pp. 557–558 | PDF pp. 579–580*

An ordering relation permitting a definite comparison (`<`, `>`, or `=`) between *every* pair of items (such as integers or sequence numbers). In contrast, a *partial order*—such as causality in distributed systems—leaves concurrent items incomparable.

- **Main text refs:** "The causal order is not a total order" (Book p. 341 | PDF p. 363).
- **See notes:** [Ch 9 — Ordering Guarantees](../02-Part-II-Distributed-Data/Chapter-09/03-Ordering-Guarantees.md)
- **Related:** [partial order](M-R.md#partial-order), [total order broadcast](#total-order-broadcast), [Lamport timestamp](G-L.md#lamport-timestamp)

---

### Total Order Broadcast
`[Added term — not in book glossary]`

A distributed messaging protocol (also called *atomic broadcast*) that guarantees two properties across all participating nodes: **reliable delivery** (*liveness/agreement* — if a message is delivered to one node, it is eventually delivered to all non-failed nodes) and **totally ordered delivery** (*safety* — all nodes deliver messages in the exact same sequence). Formally equivalent to fault-tolerant *consensus*, it underpins state-machine replication and coordination services like ZooKeeper.

- **See notes:** [Ch 9 — Ordering Guarantees](../02-Part-II-Distributed-Data/Chapter-09/03-Ordering-Guarantees.md) · [Ch 9 — Distributed Transactions and Consensus](../02-Part-II-Distributed-Data/Chapter-09/04-Distributed-Transactions-and-Consensus.md)
- **Related:** [consensus](A-F.md#consensus), [total order](#total-order), [ZooKeeper](#zookeeper)

---

### transaction
*Book p. 558 | PDF p. 580*

A logical grouping of one or more database reads and writes executed as a single unit, allowing application code to ignore low-level crash recovery and many concurrency edge cases by delegating them to the database's commit/abort and isolation machinery.

- **Main text refs:** Chapter 7 (Book pp. 221–272 | PDF pp. 243–294).
- **See notes:** [Ch 7 — Transactions Overview](../02-Part-II-Distributed-Data/Chapter-07/README.md) · [Ch 7 — Concept of a Transaction](../02-Part-II-Distributed-Data/Chapter-07/01-Concept-of-a-Transaction.md)
- **Related:** [ACID](A-F.md#acid), [atomic](A-F.md#atomic), [isolation](G-L.md#isolation), [durable](A-F.md#durable)

---

### two-phase commit (2PC)
*Book p. 558 | PDF p. 580*

An atomic commit protocol ensuring a transaction spanning multiple nodes or partitions either commits everywhere or aborts everywhere. A *coordinator* first sends a *prepare* request asking every participant to promise it can commit; only if all vote "yes" does the coordinator persist the commit decision and broadcast *commit*. Its major drawback is being a *blocking* protocol—if the coordinator crashes after participants prepare, participants must hold locks indefinitely waiting for recovery.

- **Main text refs:** "Atomic Commit and Two-Phase Commit (2PC)" (Book p. 354 | PDF p. 376).
- **See notes:** [Ch 9 — Distributed Transactions and Consensus](../02-Part-II-Distributed-Data/Chapter-09/04-Distributed-Transactions-and-Consensus.md)
- **Related:** [atomic](A-F.md#atomic), [consensus](A-F.md#consensus), [two-phase locking (2PL)](#two-phase-locking-2pl)

---

### two-phase locking (2PL)
*Book p. 558 | PDF p. 580*

A pessimistic concurrency control algorithm that enforces serializable isolation: transactions acquire shared locks for reads and exclusive locks for writes (blocking writers against readers and vice versa, plus predicate/index-range locks against phantoms) and hold all acquired locks until the transaction commits or aborts. Simple in concept, but prone to deadlocks and unstable tail latency under contention. (Do not confuse with *2PC*.)

- **Main text refs:** "Two-Phase Locking (2PL)" (Book p. 257 | PDF p. 279).
- **See notes:** [Ch 7 — Serializability](../02-Part-II-Distributed-Data/Chapter-07/03-Serializability.md) · [Ch 7 — Tradeoffs and Comparisons](../02-Part-II-Distributed-Data/Chapter-07/04-Tradeoffs-and-Comparisons.md)
- **Related:** [lock](G-L.md#lock), [serializable](#serializable), [serializable snapshot isolation (SSI)](#serializable-snapshot-isolation-ssi), [two-phase commit (2PC)](#two-phase-commit-2pc)

---

## U

### unbounded
*Book p. 558 | PDF p. 580*

Lacking any known finite upper limit on size, rate, or duration—for instance, an ongoing stream of events processed by a stream processor, or network packet delays on the internet. Opposite of [bounded](A-F.md#bounded).

- **See notes:** [Ch 8 — Unreliable Networks](../02-Part-II-Distributed-Data/Chapter-08/02-Unreliable-Networks.md) · [Ch 11 — Stream Processing Overview](../03-Part-III-Derived-Data/Chapter-11/README.md)
- **Related:** [bounded](A-F.md#bounded), [stream process](#stream-process)

---

## V

### Varint
`[Added term — not in book glossary]`

Variable-length integer encoding used by binary formats like Protocol Buffers and Thrift: each byte reserves 1 continuation bit and stores 7 bits of the integer payload, allowing small nonnegative numbers to occupy a single byte while larger integers expand seamlessly across more bytes. For signed negative numbers, raw varint is inefficient unless combined with *ZigZag encoding*.

- **See notes:** [Ch 4 — Formats for Encoding Data](../01-Part-I-Foundations/Chapter-04/01-Formats-for-Encoding-Data.md)
- **Related:** [ZigZag encoding](#zigzag-encoding), [Protobuf (Protocol Buffers)](M-R.md#protobuf-protocol-buffers)

---

### Version Vector
`[Added term — not in book glossary]`

A collection of `(replica_id, version_number)` pairs tracking causal knowledge across *all* replicas for a key (or partition) in leaderless and multi-leader stores. Comparing version vectors lets nodes tell whether one write strictly overwrote another or whether two writes occurred *concurrently* and must be preserved as siblings rather than silently discarded.

- **See notes:** [Ch 5 — Leaderless Replication](../02-Part-II-Distributed-Data/Chapter-05/04-Leaderless-Replication.md)
- **Related:** [happens-before relationship](G-L.md#happens-before-relationship), [causality](A-F.md#causality), [last write wins (LWW)](G-L.md#last-write-wins-lww)

---

## W

### Write-Ahead Log (WAL)
`[Added term — not in book glossary]`

An append-only crash-recovery log to which every modification is durably flushed *before* updating primary index structures (such as B-tree pages on disk or in-memory LSM-tree memtables). After an abrupt crash or power loss, replaying the WAL restores the engine to a consistent state.

- **See notes:** [Ch 3 — Data Structures That Power Your Database](../01-Part-I-Foundations/Chapter-03/01-Data-Structures-That-Power-Your-Database.md)
- **Related:** [log](G-L.md#log), [B-Tree](A-F.md#b-tree), [memtable](M-R.md#memtable), [durable](A-F.md#durable)

---

### Write Skew
`[Added term — not in book glossary]`

A subtle multi-object anomaly permitted by *Snapshot Isolation*: two concurrent transactions read an overlapping precondition (e.g., "at least one doctor is on call"), then update *different* rows based on that premise (each removes themselves), leaving the shared invariant violated when both commit. Prevented by explicit `SELECT ... FOR UPDATE` locks, materialized conflict rows, 2PL, or SSI.

- **See notes:** [Ch 7 — Weak Isolation Levels](../02-Part-II-Distributed-Data/Chapter-07/02-Weak-Isolation-Levels.md) · [Ch 7 — Serializability](../02-Part-II-Distributed-Data/Chapter-07/03-Serializability.md)
- **Related:** [phantom](M-R.md#phantom), [snapshot isolation](#snapshot-isolation), [lost update](G-L.md#lost-update), [serializable snapshot isolation (SSI)](#serializable-snapshot-isolation-ssi)

---

## Z

### ZigZag Encoding
`[Added term — not in book glossary]`

A bijective mapping that interleaves signed integers so small negative and positive magnitudes both become small nonnegative integers (`0 → 0, -1 → 1, 1 → 2, -2 → 3, 2 → 4, ...`). Pairing ZigZag with *varint* encoding keeps small negative values compact (1 byte instead of the 10 bytes standard two's-complement varints require).

- **See notes:** [Ch 4 — Formats for Encoding Data](../01-Part-I-Foundations/Chapter-04/01-Formats-for-Encoding-Data.md)
- **Related:** [varint](#varint), [Protobuf (Protocol Buffers)](M-R.md#protobuf-protocol-buffers)

---

### ZooKeeper
`[Added term — not in book glossary]`

A widely deployed distributed coordination service (built on the Zab consensus protocol) used by systems like HBase, Kafka, and SolrCloud to maintain small amounts of critical shared metadata—not application bulk data. Provides linearizable key-value storage, total order broadcast, failure detection, ephemeral nodes, watches, leader election, and distributed locks/fencing tokens (`zxid`).

- **See notes:** [Ch 6 — Request Routing](../02-Part-II-Distributed-Data/Chapter-06/05-Request-Routing.md) · [Ch 9 — Distributed Transactions and Consensus](../02-Part-II-Distributed-Data/Chapter-09/04-Distributed-Transactions-and-Consensus.md)
- **Related:** [consensus](A-F.md#consensus), [total order broadcast](#total-order-broadcast), [fencing token](A-F.md#fencing-token), [linearizable](G-L.md#linearizable-linearizability)
