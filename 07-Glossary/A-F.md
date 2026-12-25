# Glossary: A–F

> [Glossary Home](README.md) · **A–F** · [G–L](G-L.md) · [M–R](M-R.md) · [S–Z](S-Z.md) · [Index](../INDEX.md)

Contains **36 entries** (**23** from the DDIA Glossary, Book pp. 553–555 | PDF pp. 575–577, plus **13** additional key DDIA terms tagged `[Added term — not in book glossary]`).

---

## A

### ACID
`[Added term — not in book glossary]`

Acronym describing the classic safety guarantees of database transactions: **Atomicity** (all writes succeed or all are aborted), **Consistency** (application-defined invariants remain preserved—a responsibility shared with application code rather than solely the database), **Isolation** (concurrent transactions do not interfere destructively with one another), and **Durability** (committed data survives faults). Contrast with weaker ad-hoc guarantees often nicknamed BASE.

- **See notes:** [Ch 7 — Concept of a Transaction](../02-Part-II-Distributed-Data/Chapter-07/01-Concept-of-a-Transaction.md)

---

### asynchronous
*Book p. 553 | PDF p. 575*

Operating without waiting for a prior step or remote interaction (such as sending a message across a network) to finish, and without assuming any fixed upper bound on how long it will take. In replication, asynchronous followers lag behind the leader; in networking, asynchronous models assume packets may be delayed, dropped, or reordered indefinitely.

- **Main text refs:** "Synchronous Versus Asynchronous Replication" (Book p. 153 | PDF p. 175), "Synchronous Versus Asynchronous Networks" (Book p. 284 | PDF p. 306), "System Model and Reality" (Book p. 306 | PDF p. 328).
- **See notes:** [Ch 5 — Leaders and Followers](../02-Part-II-Distributed-Data/Chapter-05/01-Leaders-and-Followers.md) · [Ch 8 — Unreliable Networks](../02-Part-II-Distributed-Data/Chapter-08/02-Unreliable-Networks.md) · [Ch 8 — Knowledge, Truth, and Lies](../02-Part-II-Distributed-Data/Chapter-08/04-Knowledge-Truth-and-Lies.md)
- **Related:** [synchronous](S-Z.md#synchronous), [unbounded](S-Z.md#unbounded)

---

### atomic
*Book p. 553 | PDF p. 575*

Used in two related senses in data systems:
1. **Concurrency:** An operation that appears to occur at a single indivisible instant, preventing concurrent readers or writers from observing an intermediate, partially updated state.
2. **Transactions:** A bundle of writes treated as an all-or-nothing unit—if a fault happens mid-way, either every write is committed or all of them are discarded (rolled back), even across multiple nodes in atomic commit protocols.

- **Main text refs:** "Atomicity" (Book p. 223 | PDF p. 245), "Atomic Commit and Two-Phase Commit (2PC)" (Book p. 354 | PDF p. 376).
- **See notes:** [Ch 7 — Concept of a Transaction](../02-Part-II-Distributed-Data/Chapter-07/01-Concept-of-a-Transaction.md) · [Ch 9 — Distributed Transactions and Consensus](../02-Part-II-Distributed-Data/Chapter-09/04-Distributed-Transactions-and-Consensus.md)
- **Related:** [isolation](G-L.md#isolation), [transaction](S-Z.md#transaction), [two-phase commit (2PC)](S-Z.md#two-phase-commit-2pc)

---

### Avro (Apache Avro)
`[Added term — not in book glossary]`

A compact binary serialization format that omits field tags from encoded records and relies on separate **writer's** and **reader's schemas** to interpret fields positionally by matching field names. Schema resolution rules cleanly support forward and backward compatibility across dynamically generated schemas without requiring manual tag numbers.

- **See notes:** [Ch 4 — Formats for Encoding Data](../01-Part-I-Foundations/Chapter-04/01-Formats-for-Encoding-Data.md) · [Ch 4 — Compatibility and Tradeoffs](../01-Part-I-Foundations/Chapter-04/03-Compatibility-and-Tradeoffs.md)
- **Related:** [Protobuf (Protocol Buffers)](M-R.md#protobuf-protocol-buffers), [schema](S-Z.md#schema)

---

## B

### B-Tree
`[Added term — not in book glossary]`

The most widely used database indexing structure. It organizes sorted keys and values into fixed-size pages (typically 4 KB) arranged in a balanced tree hierarchy, updating pages in place on disk. To stay crash-safe, B-trees pair in-place overwrites with a write-ahead log (WAL) and page latches.

- **See notes:** [Ch 3 — Data Structures That Power Your Database](../01-Part-I-Foundations/Chapter-03/01-Data-Structures-That-Power-Your-Database.md) · [Ch 3 — Tradeoffs and Comparisons](../01-Part-I-Foundations/Chapter-03/04-Tradeoffs-and-Comparisons.md)
- **Related:** [index](G-L.md#index), [LSM-Tree (Log-Structured Merge-Tree)](G-L.md#lsm-tree-log-structured-merge-tree), [write-ahead log (WAL)](S-Z.md#write-ahead-log-wal)

---

### backpressure
*Book p. 553 | PDF p. 575*

A mechanism by which a slower consumer signals an upstream producer to reduce its sending rate so buffers do not overflow and memory is not exhausted. Also referred to as *flow control* (for example, in TCP and streaming pipelines).

- **Main text refs:** "Messaging Systems" (Book p. 441 | PDF p. 463).
- **See notes:** [Ch 11 — Transmitting Event Streams](../03-Part-III-Derived-Data/Chapter-11/01-Transmitting-Event-Streams.md)
- **Related:** [flow control](#flow-control), [stream process](S-Z.md#stream-process)

---

### batch process
*Book p. 553 | PDF p. 575*

A computation that reads a finite, typically large input dataset and writes out a new derived dataset while leaving the original input untouched. Designed primarily for high throughput over large volumes of data rather than sub-second response times.

- **Main text refs:** Chapter 10 (Book pp. 389–438 | PDF pp. 411–460).
- **See notes:** [Ch 10 — Batch Processing Overview](../03-Part-III-Derived-Data/Chapter-10/README.md) · [Ch 10 — MapReduce and Distributed Filesystems](../03-Part-III-Derived-Data/Chapter-10/02-MapReduce-and-Distributed-Filesystems.md) · [Ch 10 — Beyond MapReduce](../03-Part-III-Derived-Data/Chapter-10/03-Beyond-MapReduce.md)
- **Related:** [bounded](#bounded), [derived data](#derived-data), [stream process](S-Z.md#stream-process)

---

### Bloom filter
`[Added term — not in book glossary]`

A compact, probabilistic set data structure commonly attached to SSTables in LSM-tree storage engines to check whether a key *definitely does not exist* in a segment. It can return occasional false positives (triggering a wasted lookup) but never false negatives, letting engines skip reading disk files for nonexistent keys.

- **See notes:** [Ch 3 — Data Structures That Power Your Database](../01-Part-I-Foundations/Chapter-03/01-Data-Structures-That-Power-Your-Database.md)
- **Related:** [LSM-Tree (Log-Structured Merge-Tree)](G-L.md#lsm-tree-log-structured-merge-tree), [SSTable (Sorted String Table)](S-Z.md#sstable-sorted-string-table)

---

### bounded
*Book p. 553 | PDF p. 575*

Possessing a known, finite upper limit on size or duration—such as a fixed-size dataset processed by a batch job, or a hypothetical network with guaranteed maximum packet delay.

- **Main text refs:** "Timeouts and Unbounded Delays" (Book p. 281 | PDF p. 303), Chapter 11 introduction (Book p. 439 | PDF p. 461).
- **See notes:** [Ch 8 — Unreliable Networks](../02-Part-II-Distributed-Data/Chapter-08/02-Unreliable-Networks.md) · [Ch 11 — Stream Processing Overview](../03-Part-III-Derived-Data/Chapter-11/README.md)
- **Related:** [unbounded](S-Z.md#unbounded), [batch process](#batch-process)

---

### Byzantine fault
*Book p. 553 | PDF p. 575*

A failure mode in which a node acts arbitrarily or adversarially—for instance, corrupting state, lying about what it observed, or sending conflicting messages to different peers. Protocols that survive such behavior (Byzantine fault-tolerant algorithms) are far more complex than crash-recovery protocols, and most internal data-center systems assume non-Byzantine (honest-but-crashable) nodes.

- **Main text refs:** "Byzantine Faults" (Book p. 304 | PDF p. 326).
- **See notes:** [Ch 8 — Knowledge, Truth, and Lies](../02-Part-II-Distributed-Data/Chapter-08/04-Knowledge-Truth-and-Lies.md)
- **Related:** [consensus](#consensus), [fault-tolerant](#fault-tolerant)

---

## C

### cache
*Book pp. 553–554 | PDF pp. 575–576*

A fast storage layer holding recently or frequently accessed data to accelerate subsequent reads of those items. Because caches normally retain only a subset of the full dataset, a cache miss falls back to an underlying, slower store that holds the complete copy.

- **See notes:** [Ch 1 — Scalability](../01-Part-I-Foundations/Chapter-01/03-Scalability.md) · [Ch 3 — Data Structures That Power Your Database](../01-Part-I-Foundations/Chapter-03/01-Data-Structures-That-Power-Your-Database.md) · [Ch 12 — Data Integration](../03-Part-III-Derived-Data/Chapter-12/01-Data-Integration.md)
- **Related:** [derived data](#derived-data), [denormalize](#denormalize), [locality](G-L.md#locality)

---

### CAP theorem
*Book p. 554 | PDF p. 576*

A theoretical result stating that a linearizable replicated store cannot remain fully available during a network partition; in DDIA's view, the popular "pick 2 of 3 (C, A, P)" framing is widely misunderstood and rarely helpful for real-world engineering decisions, since network partitions are unavoidable faults rather than design choices and the theorem covers only a narrow consistency/availability model.

- **Main text refs:** "The CAP theorem" (Book p. 336 | PDF p. 358).
- **See notes:** [Ch 9 — Linearizability](../02-Part-II-Distributed-Data/Chapter-09/02-Linearizability.md) · [Ch 9 — Tradeoffs and Comparisons](../02-Part-II-Distributed-Data/Chapter-09/05-Tradeoffs-and-Comparisons.md)
- **Related:** [linearizable](G-L.md#linearizable-linearizability), [distributed](#distributed)

---

### causality
*Book p. 554 | PDF p. 576*

The dependency relation linking events where one event precedes and potentially influences another—for example, a reply depending on the question it answers, or a later write overwriting a value it read. Events with no causal link between them are considered *concurrent*, making causality a *partial order* rather than a total order.

- **Main text refs:** "The 'happens-before' relationship and concurrency" (Book p. 186 | PDF p. 208), "Ordering and Causality" (Book p. 339 | PDF p. 361).
- **See notes:** [Ch 5 — Leaderless Replication](../02-Part-II-Distributed-Data/Chapter-05/04-Leaderless-Replication.md) · [Ch 9 — Ordering Guarantees](../02-Part-II-Distributed-Data/Chapter-09/03-Ordering-Guarantees.md)
- **Related:** [happens-before relationship](G-L.md#happens-before-relationship), [Lamport timestamp](G-L.md#lamport-timestamp), [partial order](M-R.md#partial-order), [total order](S-Z.md#total-order)

---

### Change Data Capture (CDC)
`[Added term — not in book glossary]`

The technique of observing every committed data change in a primary database (typically by parsing its replication log rather than running polling queries) and streaming those changes as ordered events to downstream derived systems such as search indexes, caches, or data warehouses. Often paired with log compaction and an initial snapshot so new consumers can bootstrap reliably.

- **See notes:** [Ch 11 — Databases and Streams](../03-Part-III-Derived-Data/Chapter-11/02-Databases-and-Streams.md) · [Ch 12 — Data Integration](../03-Part-III-Derived-Data/Chapter-12/01-Data-Integration.md)
- **Related:** [derived data](#derived-data), [dual writes](#dual-writes), [event sourcing](#event-sourcing), [log](G-L.md#log)

---

### consensus
*Book p. 554 | PDF p. 576*

A core distributed-systems problem: enabling multiple nodes to agree reliably on a single decision (such as who the current leader is, or the exact sequence of committed operations) despite crashes, delays, and network partitions. Fault-tolerant consensus (implemented by algorithms like Paxos, Raft, Zab, and Viewstamped Replication) is formally equivalent to *total order broadcast*.

- **Main text refs:** "Fault-Tolerant Consensus" (Book p. 364 | PDF p. 386).
- **See notes:** [Ch 9 — Distributed Transactions and Consensus](../02-Part-II-Distributed-Data/Chapter-09/04-Distributed-Transactions-and-Consensus.md)
- **Related:** [total order broadcast](S-Z.md#total-order-broadcast), [ZooKeeper](S-Z.md#zookeeper), [leader](G-L.md#leader)

---

### Consistent Hashing
`[Added term — not in book glossary]`

A hash-based partitioning technique that maps both keys and nodes (often via multiple virtual nodes) onto a circular hash ring so adding or removing a node shifts only a small fraction of keys rather than rehashing the entire dataset. Note that DDIA prefers the broader term *hash partitioning* with fixed partitions or dynamic splitting, cautioning that naive consistent hashing struggles with skewed distributions unless virtual nodes are used.

- **See notes:** [Ch 6 — Partitioning of Key-Value Data](../02-Part-II-Distributed-Data/Chapter-06/02-Partitioning-of-Key-Value-Data.md) · [Ch 6 — Rebalancing Partitions](../02-Part-II-Distributed-Data/Chapter-06/04-Rebalancing-Partitions.md)
- **Related:** [hash](G-L.md#hash), [partitioning](M-R.md#partitioning), [rebalance](M-R.md#rebalance)

---

### CRDT (Conflict-free Replicated Data Type)
`[Added term — not in book glossary]`

A family of replicated data structures (maps, sets, counters, graphs, ordered sequences) designed so concurrent edits from different replicas can be merged automatically and deterministically without central coordination, preserving sensible convergence semantics (for example, preserving concurrent adds to a set while tracking removals cleanly).

- **See notes:** [Ch 5 — Multi-Leader Replication](../02-Part-II-Distributed-Data/Chapter-05/03-Multi-Leader-Replication.md) · [Ch 12 — Aiming for Correctness](../03-Part-III-Derived-Data/Chapter-12/03-Aiming-for-Correctness.md)
- **Related:** [eventual consistency](#eventual-consistency), [last write wins (LWW)](G-L.md#last-write-wins-lww), [version vector](S-Z.md#version-vector)

---

### Cypher
`[Added term — not in book glossary]`

A declarative pattern-matching query language designed for property graph databases (popularized by Neo4j). Queries visually describe chains of vertices and directed edges using ASCII-art syntax like `(person)-[:BORN_IN]->(place)`, letting the query engine plan the traversal steps.

- **See notes:** [Ch 2 — Graph-Like Data Models](../01-Part-I-Foundations/Chapter-02/03-Graph-Like-Data-Models.md)
- **Related:** [Datalog](#datalog), [declarative](#declarative), [graph](G-L.md#graph)

---

## D

### Datalog
`[Added term — not in book glossary]`

A foundational declarative logic-based query language used with triple-store and graph databases (such as Datomic and Cascalog). Queries compose small, reusable *rules* derived from base facts, supporting recursive graph traversals naturally without specifying imperative execution loops.

- **See notes:** [Ch 2 — Graph-Like Data Models](../01-Part-I-Foundations/Chapter-02/03-Graph-Like-Data-Models.md)
- **Related:** [Cypher](#cypher), [declarative](#declarative), [graph](G-L.md#graph)

---

### data warehouse
*Book p. 554 | PDF p. 576*

A dedicated analytical database into which data from multiple operational (OLTP) systems is consolidated, cleaned, and reshaped (often using star or snowflake schemas and column-oriented storage) so business intelligence queries can scan and aggregate large histories without hurting live user traffic.

- **Main text refs:** "Data Warehousing" (Book p. 91 | PDF p. 113).
- **See notes:** [Ch 3 — Transaction Processing or Analytics](../01-Part-I-Foundations/Chapter-03/02-Transaction-Processing-or-Analytics.md) · [Ch 3 — Column-Oriented Storage](../01-Part-I-Foundations/Chapter-03/03-Column-Oriented-Storage.md)
- **Related:** [ETL](#etl), [OLAP](M-R.md#olap), [OLTP](M-R.md#oltp)

---

### declarative
*Book p. 554 | PDF p. 576*

Specifying *what* result or pattern is desired rather than writing step-by-step procedural instructions for *how* to compute it. Declarative query languages (like SQL, Cypher, CSS, and Datalog) hide storage details and let a query optimizer pick efficient execution plans and parallelize work automatically.

- **Main text refs:** "Query Languages for Data" (Book p. 42 | PDF p. 64).
- **See notes:** [Ch 2 — Query Languages for Data](../01-Part-I-Foundations/Chapter-02/02-Query-Languages-for-Data.md)
- **Related:** [Cypher](#cypher), [Datalog](#datalog)

---

### denormalize
*Book p. 554 | PDF p. 576*

Deliberately storing redundant copies of data inside a normalized model—similar to maintaining a cache or materialized view—so reads avoid expensive joins across records. The trade-off is extra write complexity to keep duplicated copies consistent when the underlying source value changes.

- **Main text refs:** "Single-Object and Multi-Object Operations" (Book p. 228 | PDF p. 250), "Deriving several views from the same event log" (Book p. 461 | PDF p. 483).
- **See notes:** [Ch 2 — Relational vs Document Model](../01-Part-I-Foundations/Chapter-02/01-Relational-vs-Document-Model.md) · [Ch 7 — Concept of a Transaction](../02-Part-II-Distributed-Data/Chapter-07/01-Concept-of-a-Transaction.md) · [Ch 11 — Databases and Streams](../03-Part-III-Derived-Data/Chapter-11/02-Databases-and-Streams.md)
- **Related:** [normalized](M-R.md#normalized), [derived data](#derived-data), [materialize](M-R.md#materialize)

---

### derived data
*Book p. 554 | PDF p. 576*

Any dataset produced deterministically from another source dataset via a repeatable transformation (batch job, stream processor, or database indexing engine). If corrupted or outdated, derived data can always be rebuilt from scratch. Examples include secondary indexes, caches, search indexes, and materialized views.

- **Main text refs:** Part III introduction (Book pp. 385–387 | PDF pp. 407–409).
- **See notes:** [Ch 12 — Data Integration](../03-Part-III-Derived-Data/Chapter-12/01-Data-Integration.md) · [Ch 12 — Unbundling Databases](../03-Part-III-Derived-Data/Chapter-12/02-Unbundling-Databases.md)
- **Related:** [system of record](S-Z.md#system-of-record), [materialize](M-R.md#materialize), [change data capture (CDC)](#change-data-capture-cdc)

---

### deterministic
*Book p. 554 | PDF p. 576*

Describing a function or computation that yields the exact same output every time it runs with the same input. A deterministic operation must not depend on hidden mutable state, random number generators, wall-clock time, or nondeterministic network timing—a critical property for replayable event logs, fault recovery, and active replication.

- **See notes:** [Ch 7 — Serializability](../02-Part-II-Distributed-Data/Chapter-07/03-Serializability.md) · [Ch 11 — Processing Streams](../03-Part-III-Derived-Data/Chapter-11/03-Processing-Streams.md) · [Ch 12 — Aiming for Correctness](../03-Part-III-Derived-Data/Chapter-12/03-Aiming-for-Correctness.md)
- **Related:** [idempotent](G-L.md#idempotent-idempotence), [event sourcing](#event-sourcing)

---

### distributed
*Book p. 554 | PDF p. 576*

Executing across multiple independent nodes connected over a network. The defining challenge of distributed systems is *partial failure*: individual machines or network links can misbehave while others keep running, and software frequently cannot tell with certainty which component failed or whether an in-flight request succeeded.

- **Main text refs:** "Faults and Partial Failures" (Book p. 274 | PDF p. 296).
- **See notes:** [Ch 8 — Faults and Partial Failures](../02-Part-II-Distributed-Data/Chapter-08/01-Faults-and-Partial-Failures.md)
- **Related:** [shared-nothing](S-Z.md#shared-nothing), [node](M-R.md#node), [timeout](S-Z.md#timeout)

---

### Dual Writes
`[Added term — not in book glossary]`

An anti-pattern where an application directly writes the same update to two separate data stores (such as a relational database and a search index or cache) without a shared atomic commit or log. Race conditions between concurrent writers and partial failures leave the two systems silently out of sync; DDIA recommends replacing dual writes with a single ordered log (CDC or event sourcing).

- **See notes:** [Ch 11 — Databases and Streams](../03-Part-III-Derived-Data/Chapter-11/02-Databases-and-Streams.md) · [Ch 12 — Data Integration](../03-Part-III-Derived-Data/Chapter-12/01-Data-Integration.md)
- **Related:** [change data capture (CDC)](#change-data-capture-cdc), [event sourcing](#event-sourcing), [derived data](#derived-data)

---

### durable
*Book p. 554 | PDF p. 576*

Persisting data so that once a write is acknowledged as committed, it is expected not to be lost even after crashes, power outages, or hardware failures. On a single node this typically means flushing to nonvolatile storage (with WAL and fsync); in replicated systems it means waiting until a safe number of replicas acknowledge the write.

- **Main text refs:** "Durability" (Book p. 226 | PDF p. 248).
- **See notes:** [Ch 7 — Concept of a Transaction](../02-Part-II-Distributed-Data/Chapter-07/01-Concept-of-a-Transaction.md)
- **Related:** [ACID](#acid), [write-ahead log (WAL)](S-Z.md#write-ahead-log-wal), [replication](M-R.md#replication)

---

## E

### ETL
*Book p. 554 | PDF p. 576*

**Extract–Transform–Load**: the pipeline that pulls data out of operational source databases, reshapes and cleans it into an analytics-friendly structure, and writes the result into a data warehouse or batch store.

- **Main text refs:** "Data Warehousing" (Book p. 91 | PDF p. 113).
- **See notes:** [Ch 3 — Transaction Processing or Analytics](../01-Part-I-Foundations/Chapter-03/02-Transaction-Processing-or-Analytics.md) · [Ch 12 — Data Integration](../03-Part-III-Derived-Data/Chapter-12/01-Data-Integration.md)
- **Related:** [data warehouse](#data-warehouse), [OLAP](M-R.md#olap), [batch process](#batch-process)

---

### Event Sourcing
`[Added term — not in book glossary]`

An architectural pattern that persists application state changes as an immutable, append-only log of domain events (written at the application level, unlike database-level CDC) rather than overwriting current state in place. Current read views and projections are derived by replaying or incrementally consuming that event log, preserving full history and auditability.

- **See notes:** [Ch 11 — Databases and Streams](../03-Part-III-Derived-Data/Chapter-11/02-Databases-and-Streams.md) · [Ch 12 — Unbundling Databases](../03-Part-III-Derived-Data/Chapter-12/02-Unbundling-Databases.md)
- **Related:** [change data capture (CDC)](#change-data-capture-cdc), [derived data](#derived-data), [log](G-L.md#log)

---

### Eventual Consistency
`[Added term — not in book glossary]`

A weak convergence guarantee offered by many asynchronously replicated systems: if no new writes occur for a given item, all replicas will *eventually* reflect the same value. It sets no bound on how long convergence takes or what stale reads clients might observe in the meantime.

- **See notes:** [Ch 5 — Problems with Replication Lag](../02-Part-II-Distributed-Data/Chapter-05/02-Problems-with-Replication-Lag.md) · [Ch 9 — Consistency Guarantees](../02-Part-II-Distributed-Data/Chapter-09/01-Consistency-Guarantees.md)
- **Related:** [linearizable](G-L.md#linearizable-linearizability), [read-your-writes](M-R.md#read-your-writes), [monotonic reads](M-R.md#monotonic-reads)

---

## F

### failover
*Book p. 554 | PDF p. 576*

In leader-based replication, the procedure of promoting one of the follower replicas to take over as the new leader when the previous leader fails or becomes unreachable, then reconfiguring clients and remaining followers to point at it. Failover carries subtle hazards such as split brain, lost writes under asynchronous replication, and cascading timeouts.

- **Main text refs:** "Handling Node Outages" (Book p. 156 | PDF p. 178).
- **See notes:** [Ch 5 — Leaders and Followers](../02-Part-II-Distributed-Data/Chapter-05/01-Leaders-and-Followers.md)
- **Related:** [leader](G-L.md#leader), [follower](#follower), [split brain](S-Z.md#split-brain), [fencing token](#fencing-token)

---

### fault-tolerant
*Book p. 555 | PDF p. 577*

Designed to keep functioning correctly—or recover automatically—when individual faults happen (such as a crashed server, corrupted disk, or severed network link). Fault tolerance is about anticipating specific classes of faults and preventing them from escalating into full system failures.

- **Main text refs:** "Reliability" (Book p. 6 | PDF p. 28).
- **See notes:** [Ch 1 — Reliability](../01-Part-I-Foundations/Chapter-01/02-Reliability.md)
- **Related:** [Byzantine fault](#byzantine-fault), [distributed](#distributed), [replication](M-R.md#replication)

---

### Fencing Token
`[Added term — not in book glossary]`

A monotonically increasing number issued by a lock service or consensus coordinator whenever a client acquires a lock or lease. Storage servers remember the highest token seen so far and reject any write carrying an older token—preventing a delayed, previously paused node (for instance after a long GC pause) from silently corrupting state with an expired lease.

- **See notes:** [Ch 8 — Knowledge, Truth, and Lies](../02-Part-II-Distributed-Data/Chapter-08/04-Knowledge-Truth-and-Lies.md) · [Ch 9 — Distributed Transactions and Consensus](../02-Part-II-Distributed-Data/Chapter-09/04-Distributed-Transactions-and-Consensus.md)
- **Related:** [lease](G-L.md#lease), [split brain](S-Z.md#split-brain), [lock](G-L.md#lock)

---

### flow control
*Book p. 555 | PDF p. 577*

Synonym for [backpressure](#backpressure): throttling a producer when a downstream consumer cannot process incoming data fast enough.

- **See notes:** [Ch 11 — Transmitting Event Streams](../03-Part-III-Derived-Data/Chapter-11/01-Transmitting-Event-Streams.md)

---

### follower
*Book p. 555 | PDF p. 577*

In leader-based replication, a replica node that never accepts direct client writes and instead applies change streams forwarded from the leader. Also called a *secondary*, *read replica*, *slave*, or *hot standby*. Clients can often offload read-only queries to followers to scale read throughput.

- **Main text refs:** "Leaders and Followers" (Book p. 152 | PDF p. 174).
- **See notes:** [Ch 5 — Leaders and Followers](../02-Part-II-Distributed-Data/Chapter-05/01-Leaders-and-Followers.md)
- **Related:** [leader](G-L.md#leader), [replication](M-R.md#replication), [failover](#failover)

---

### full-text search
*Book p. 555 | PDF p. 577*

Querying unstructured text by arbitrary words or phrases, frequently extended with fuzzy matching (edit distance, typos), stemming, and synonym expansion. Typically powered by a specialized inverted index (a form of secondary index) rather than a B-tree.

- **Main text refs:** "Full-text search and fuzzy indexes" (Book p. 88 | PDF p. 110).
- **See notes:** [Ch 3 — Data Structures That Power Your Database](../01-Part-I-Foundations/Chapter-03/01-Data-Structures-That-Power-Your-Database.md)
- **Related:** [index](G-L.md#index), [secondary index](S-Z.md#secondary-index)
