# Glossary: G–L

> [Glossary Home](README.md) · [A–F](A-F.md) · **G–L** · [M–R](M-R.md) · [S–Z](S-Z.md) · [Index](../INDEX.md)

Contains **21 entries** (**11** from the DDIA Glossary, Book pp. 555–556 | PDF pp. 577–578, plus **10** additional key DDIA terms tagged `[Added term — not in book glossary]`).

---

## G

### graph
*Book p. 555 | PDF p. 577*

A data model built from two primitives: *vertices* (representing entities, also called nodes) and *edges* (representing directed connections or relationships between vertices, also called arcs). Especially well-suited for heavily interconnected, many-to-many datasets such as social networks, road maps, and knowledge bases.

- **Main text refs:** "Graph-Like Data Models" (Book p. 49 | PDF p. 71).
- **See notes:** [Ch 2 — Graph-Like Data Models](../01-Part-I-Foundations/Chapter-02/03-Graph-Like-Data-Models.md)
- **Related:** [Cypher](A-F.md#cypher), [Datalog](A-F.md#datalog), [join](#join)

---

## H

### Happens-Before Relationship
`[Added term — not in book glossary]`

The formal causal relationship between two operations in a distributed system: event *A* happens before event *B* if *B* knew about, depended on, or built upon *A*. If neither happens before the other, *A* and *B* are *concurrent*, meaning neither caused the other and conflicts must be resolved or preserved explicitly.

- **See notes:** [Ch 5 — Leaderless Replication](../02-Part-II-Distributed-Data/Chapter-05/04-Leaderless-Replication.md) · [Ch 9 — Ordering Guarantees](../02-Part-II-Distributed-Data/Chapter-09/03-Ordering-Guarantees.md)
- **Related:** [causality](A-F.md#causality), [version vector](S-Z.md#version-vector), [Lamport timestamp](#lamport-timestamp)

---

### hash
*Book p. 555 | PDF p. 577*

A deterministic function that maps arbitrary input data to a pseudorandom-looking fixed-size number. Identical inputs always yield the same output, while distinct inputs are very likely (though not guaranteed—a *collision* is possible) to map to distinct outputs. Widely used in hash indexes and hash-based partitioning to distribute keys evenly.

- **Main text refs:** "Partitioning by Hash of Key" (Book p. 203 | PDF p. 225).
- **See notes:** [Ch 3 — Data Structures That Power Your Database](../01-Part-I-Foundations/Chapter-03/01-Data-Structures-That-Power-Your-Database.md) · [Ch 6 — Partitioning of Key-Value Data](../02-Part-II-Distributed-Data/Chapter-06/02-Partitioning-of-Key-Value-Data.md)
- **Related:** [consistent hashing](A-F.md#consistent-hashing), [partitioning](M-R.md#partitioning), [Bloom filter](A-F.md#bloom-filter)

---

### Hinted Handoff
`[Added term — not in book glossary]`

A write-availability mechanism paired with *sloppy quorums* in leaderless databases: when a home replica for a key is temporarily unreachable, another node accepts and stores the write locally along with a "hint" identifying the intended owner. Once the home replica comes back online, the temporary holder forwards the buffered writes to it.

- **See notes:** [Ch 5 — Leaderless Replication](../02-Part-II-Distributed-Data/Chapter-05/04-Leaderless-Replication.md)
- **Related:** [sloppy quorum](S-Z.md#sloppy-quorum), [quorum](M-R.md#quorum), [read repair](M-R.md#read-repair)

---

### Hot Spot
`[Added term — not in book glossary]`

A partition or node that absorbs a disproportionately large share of data or read/write traffic (for example, all writes for a celebrity user ID or today's date timestamp), creating a throughput bottleneck even when the rest of the cluster is idle. See also *skew*.

- **See notes:** [Ch 6 — Partitioning of Key-Value Data](../02-Part-II-Distributed-Data/Chapter-06/02-Partitioning-of-Key-Value-Data.md)
- **Related:** [skew](S-Z.md#skew), [partitioning](M-R.md#partitioning), [rebalance](M-R.md#rebalance)

---

## I

### idempotent (Idempotence)
*Book p. 555 | PDF p. 577*

Describing an operation that produces the same final outcome whether executed once or retried multiple times. Idempotence is essential for achieving *exactly-once* semantics in unreliable networks and stream processors where at-least-once delivery and retries are unavoidable.

- **Main text refs:** "Idempotence" (Book p. 478 | PDF p. 500).
- **See notes:** [Ch 11 — Processing Streams](../03-Part-III-Derived-Data/Chapter-11/03-Processing-Streams.md) · [Ch 12 — Aiming for Correctness](../03-Part-III-Derived-Data/Chapter-12/03-Aiming-for-Correctness.md)
- **Related:** [deterministic](A-F.md#deterministic), [timeout](S-Z.md#timeout)

---

### index
*Book p. 555 | PDF p. 577*

An auxiliary data structure maintained alongside primary records to locate rows matching a specific key or field quickly without scanning the entire dataset. Indexes speed up reads at the cost of extra disk space and overhead on every write.

- **Main text refs:** "Data Structures That Power Your Database" (Book p. 70 | PDF p. 92).
- **See notes:** [Ch 3 — Data Structures That Power Your Database](../01-Part-I-Foundations/Chapter-03/01-Data-Structures-That-Power-Your-Database.md)
- **Related:** [B-Tree](A-F.md#b-tree), [LSM-Tree (Log-Structured Merge-Tree)](#lsm-tree-log-structured-merge-tree), [secondary index](S-Z.md#secondary-index), [derived data](A-F.md#derived-data)

---

### isolation
*Book p. 555 | PDF p. 577*

A transaction guarantee defining how strongly concurrent transactions are shielded from observing or interfering with one another's intermediate states. *Serializable* isolation offers the strongest protection, while weaker levels (such as Read Committed or Snapshot Isolation) trade away specific anomaly protections for higher concurrency and lower contention.

- **Main text refs:** "Isolation" (Book p. 225 | PDF p. 247).
- **See notes:** [Ch 7 — Concept of a Transaction](../02-Part-II-Distributed-Data/Chapter-07/01-Concept-of-a-Transaction.md) · [Ch 7 — Weak Isolation Levels](../02-Part-II-Distributed-Data/Chapter-07/02-Weak-Isolation-Levels.md) · [Ch 7 — Serializability](../02-Part-II-Distributed-Data/Chapter-07/03-Serializability.md)
- **Related:** [ACID](A-F.md#acid), [serializable](S-Z.md#serializable), [snapshot isolation](S-Z.md#snapshot-isolation), [read committed](M-R.md#read-committed)

---

## J

### join
*Book p. 555 | PDF p. 577*

Combining records that share a common relationship or key—most often following a foreign key, document ID reference, or graph edge to enrich one record with another. Joins can run interactively in OLTP databases, offline in distributed batch engines (e.g., sort-merge/reduce-side joins), or continuously inside stateful stream processors.

- **Main text refs:** "Many-to-One and Many-to-Many Relationships" (Book p. 33 | PDF p. 55), "Reduce-Side Joins and Grouping" (Book p. 403 | PDF p. 425).
- **See notes:** [Ch 2 — Relational vs Document Model](../01-Part-I-Foundations/Chapter-02/01-Relational-vs-Document-Model.md) · [Ch 10 — MapReduce and Distributed Filesystems](../03-Part-III-Derived-Data/Chapter-10/02-MapReduce-and-Distributed-Filesystems.md) · [Ch 11 — Processing Streams](../03-Part-III-Derived-Data/Chapter-11/03-Processing-Streams.md)
- **Related:** [normalized](M-R.md#normalized), [denormalize](A-F.md#denormalize), [graph](#graph)

---

## K

### Kappa Architecture
`[Added term — not in book glossary]`

A simplification of Lambda Architecture that removes the separate batch-processing layer and routes both real-time serving and historical reprocessing through a single stream-processing framework reading from a retained, replayable append-only event log (reprocessing old events with a new job instance to rebuild views). *(Note: DDIA describes this unified batch-and-stream approach on `Book p. 498 | PDF p. 520` without using the label "Kappa Architecture".)*

- **See notes:** [Ch 12 — Data Integration](../03-Part-III-Derived-Data/Chapter-12/01-Data-Integration.md)
- **Related:** [Lambda Architecture](#lambda-architecture), [stream process](S-Z.md#stream-process), [event sourcing](A-F.md#event-sourcing)

---

## L

### Lambda Architecture
`[Added term — not in book glossary]`

A hybrid analytics architecture combining a high-throughput **batch layer** (which periodically computes accurate, immutable views over the full historical dataset) with a low-latency **speed layer** (a stream processor handling recent events not yet covered by the batch run), merging both outputs at query time. It improves latency and fault recovery but requires maintaining and reconciling two separate codebases and processing engines.

- **See notes:** [Ch 12 — Data Integration](../03-Part-III-Derived-Data/Chapter-12/01-Data-Integration.md)
- **Related:** [Kappa Architecture](#kappa-architecture), [batch process](A-F.md#batch-process), [stream process](S-Z.md#stream-process)

---

### Lamport Timestamp
`[Added term — not in book glossary]`

A simple logical clock producing a globally unique total order consistent with causality: each node carries a counter incremented on every event, and attaches it to outgoing messages; receivers set their counter to `max(local, incoming) + 1`. Pairing `(counter, node_id)` breaks ties cleanly without relying on wall-clock synchronization, though it cannot reveal *real-time* ordering or distinguish concurrent writes on its own—and enforcing uniqueness constraints still requires coordination.

- **See notes:** [Ch 9 — Ordering Guarantees](../02-Part-II-Distributed-Data/Chapter-09/03-Ordering-Guarantees.md)
- **Related:** [causality](A-F.md#causality), [total order](S-Z.md#total-order), [version vector](S-Z.md#version-vector)

---

### Last Write Wins (LWW)
`[Added term — not in book glossary]`

A conflict-resolution strategy that tags each write with a timestamp and silently keeps only the write with the highest timestamp while discarding concurrent alternatives. While convenient for achieving convergence in multi-leader and leaderless databases, LWW can permanently drop committed writes due to concurrent updates or skewed physical clocks.

- **See notes:** [Ch 5 — Multi-Leader Replication](../02-Part-II-Distributed-Data/Chapter-05/03-Multi-Leader-Replication.md) · [Ch 5 — Leaderless Replication](../02-Part-II-Distributed-Data/Chapter-05/04-Leaderless-Replication.md) · [Ch 8 — Unreliable Clocks](../02-Part-II-Distributed-Data/Chapter-08/03-Unreliable-Clocks.md)
- **Related:** [CRDT (Conflict-free Replicated Data Type)](A-F.md#crdt-conflict-free-replicated-data-type), [version vector](S-Z.md#version-vector)

---

### leader
*Book p. 555 | PDF p. 577*

In replicated systems, the designated node permitted to accept and order writes before propagating them to followers. Leadership can be configured manually or elected via a consensus protocol. Also termed *primary* or *master*.

- **Main text refs:** "Leaders and Followers" (Book p. 152 | PDF p. 174).
- **See notes:** [Ch 5 — Leaders and Followers](../02-Part-II-Distributed-Data/Chapter-05/01-Leaders-and-Followers.md)
- **Related:** [follower](A-F.md#follower), [failover](A-F.md#failover), [split brain](S-Z.md#split-brain), [consensus](A-F.md#consensus)

---

### Lease
`[Added term — not in book glossary]`

A time-limited lock granted to a node (typically to act as leader or exclusive owner of a resource) that automatically expires if the holder fails to renew it before its deadline. Leases prevent a crashed holder from blocking progress forever, but because of unpredictable pauses and clock drift, they should be paired with *fencing tokens* to preserve safety.

- **See notes:** [Ch 8 — Knowledge, Truth, and Lies](../02-Part-II-Distributed-Data/Chapter-08/04-Knowledge-Truth-and-Lies.md)
- **Related:** [fencing token](A-F.md#fencing-token), [lock](#lock), [split brain](S-Z.md#split-brain)

---

### linearizable (Linearizability)
*Book p. 555 | PDF p. 577*

A strong recency consistency guarantee under which a replicated system behaves outwardly like a *single* shared copy of the data mutated by atomic operations. Once any client finishes a write (or reads a new value), every subsequent read from any client must observe that value or a newer one. Distinct from *serializability*, which isolates multi-object transactions.

- **Main text refs:** "Linearizability" (Book p. 324 | PDF p. 346).
- **See notes:** [Ch 9 — Linearizability](../02-Part-II-Distributed-Data/Chapter-09/02-Linearizability.md) · [Ch 9 — Tradeoffs and Comparisons](../02-Part-II-Distributed-Data/Chapter-09/05-Tradeoffs-and-Comparisons.md)
- **Related:** [CAP theorem](A-F.md#cap-theorem), [serializable](S-Z.md#serializable), [causality](A-F.md#causality)

---

### locality
*Book p. 555 | PDF p. 577*

A storage layout optimization that groups data items frequently read together into the same physical block, document, or column-family region so a single disk seek retrieves all of them at once.

- **Main text refs:** "Data locality for queries" (Book p. 41 | PDF p. 63).
- **See notes:** [Ch 2 — Relational vs Document Model](../01-Part-I-Foundations/Chapter-02/01-Relational-vs-Document-Model.md)
- **Related:** [cache](A-F.md#cache), [denormalize](A-F.md#denormalize)

---

### lock
*Book p. 556 | PDF p. 578*

A synchronization primitive restricting access to a resource so only one thread, transaction, or node may hold exclusive access at a time while competing contenders wait (shared locks allow multiple concurrent readers). Used both inside database concurrency control (e.g., 2PL) and across clusters for leader election (best paired with fencing tokens).

- **Main text refs:** "Two-Phase Locking (2PL)" (Book p. 257 | PDF p. 279), "The leader and the lock" (Book p. 301 | PDF p. 323).
- **See notes:** [Ch 7 — Serializability](../02-Part-II-Distributed-Data/Chapter-07/03-Serializability.md) · [Ch 8 — Knowledge, Truth, and Lies](../02-Part-II-Distributed-Data/Chapter-08/04-Knowledge-Truth-and-Lies.md)
- **Related:** [two-phase locking (2PL)](S-Z.md#two-phase-locking-2pl), [lease](#lease), [fencing token](A-F.md#fencing-token)

---

### log
*Book p. 556 | PDF p. 578*

A strictly append-only sequence of records on disk. Logs serve four pivotal roles in DDIA: *write-ahead logs* make B-trees crash-safe; *log-structured storage* uses immutable logs as the primary storage format; *replication logs* stream mutations from leaders to followers; and *partitioned event logs* (e.g., Kafka) carry durable streams of events to multiple independent consumers.

- **Main text refs:** "Making B-trees reliable" (Book p. 82 | PDF p. 104), "SSTables and LSM-Trees" (Book p. 76 | PDF p. 98), "Leaders and Followers" (Book p. 152 | PDF p. 174), "Partitioned Logs" (Book p. 446 | PDF p. 468).
- **See notes:** [Ch 3 — Data Structures That Power Your Database](../01-Part-I-Foundations/Chapter-03/01-Data-Structures-That-Power-Your-Database.md) · [Ch 5 — Leaders and Followers](../02-Part-II-Distributed-Data/Chapter-05/01-Leaders-and-Followers.md) · [Ch 11 — Transmitting Event Streams](../03-Part-III-Derived-Data/Chapter-11/01-Transmitting-Event-Streams.md)
- **Related:** [write-ahead log (WAL)](S-Z.md#write-ahead-log-wal), [LSM-Tree (Log-Structured Merge-Tree)](#lsm-tree-log-structured-merge-tree), [event sourcing](A-F.md#event-sourcing)

---

### Lost Update
`[Added term — not in book glossary]`

A classic read-modify-write concurrency anomaly where two transactions simultaneously read the same value, compute independent modifications, and write back—causing the second write to silently overwrite and erase the first. Prevented via atomic operations (`UPDATE ... SET x = x + 1`), explicit row locking, compare-and-set, or automatic conflict detection under snapshot/serializable isolation.

- **See notes:** [Ch 7 — Weak Isolation Levels](../02-Part-II-Distributed-Data/Chapter-07/02-Weak-Isolation-Levels.md)
- **Related:** [write skew](S-Z.md#write-skew), [snapshot isolation](S-Z.md#snapshot-isolation), [atomic](A-F.md#atomic)

---

### LSM-Tree (Log-Structured Merge-Tree)
`[Added term — not in book glossary]`

A write-optimized storage engine architecture (used in LevelDB, RocksDB, Cassandra, HBase) that buffers incoming writes in an in-memory sorted structure (*memtable*), flushes it sequentially to immutable sorted disk files (*SSTables*), and periodically merges and compacts segments in the background. It turns random writes into sequential I/O and compresses well, while relying on sparse indexes and Bloom filters to accelerate reads.

- **See notes:** [Ch 3 — Data Structures That Power Your Database](../01-Part-I-Foundations/Chapter-03/01-Data-Structures-That-Power-Your-Database.md) · [Ch 3 — Tradeoffs and Comparisons](../01-Part-I-Foundations/Chapter-03/04-Tradeoffs-and-Comparisons.md)
- **Related:** [SSTable (Sorted String Table)](S-Z.md#sstable-sorted-string-table), [memtable](M-R.md#memtable), [Bloom filter](A-F.md#bloom-filter), [tombstone](S-Z.md#tombstone), [B-Tree](A-F.md#b-tree)
