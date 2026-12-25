# Glossary: M–R

> [Glossary Home](README.md) · [A–F](A-F.md) · [G–L](G-L.md) · **M–R** · [S–Z](S-Z.md) · [Index](../INDEX.md)

Contains **23 entries** (**11** from the DDIA Glossary, Book pp. 556–557 | PDF pp. 578–579, plus **12** additional key DDIA terms tagged `[Added term — not in book glossary]`).

---

## M

### MapReduce
`[Added term — not in book glossary]`

A distributed batch-processing framework that splits large input files across a cluster of commodity machines, executes parallel `map` tasks to extract key-value records, sorts and shuffles matching keys together, and runs `reduce` tasks to aggregate outputs into immutable files on a distributed filesystem (such as HDFS). Later engines (Spark, Tez, Flink) generalize it to multi-stage dataflow graphs to avoid writing intermediate state to disk between every step.

- **See notes:** [Ch 10 — MapReduce and Distributed Filesystems](../03-Part-III-Derived-Data/Chapter-10/02-MapReduce-and-Distributed-Filesystems.md) · [Ch 10 — Beyond MapReduce](../03-Part-III-Derived-Data/Chapter-10/03-Beyond-MapReduce.md)
- **Related:** [batch process](A-F.md#batch-process), [materialize](#materialize), [join](G-L.md#join)

---

### materialize
*Book p. 556 | PDF p. 578*

Eagerly computing a query or pipeline result and persisting the output to storage—as in materialized views, data cubes, or MapReduce intermediate files—instead of recomputing it dynamically on every read. Materialization accelerates reads at the cost of extra disk usage and work to keep results up to date.

- **Main text refs:** "Aggregation: Data Cubes and Materialized Views" (Book p. 101 | PDF p. 123), "Materialization of Intermediate State" (Book p. 419 | PDF p. 441).
- **See notes:** [Ch 3 — Column-Oriented Storage](../01-Part-I-Foundations/Chapter-03/03-Column-Oriented-Storage.md) · [Ch 10 — Beyond MapReduce](../03-Part-III-Derived-Data/Chapter-10/03-Beyond-MapReduce.md)
- **Related:** [derived data](A-F.md#derived-data), [denormalize](A-F.md#denormalize), [data warehouse](A-F.md#data-warehouse)

---

### Memtable
`[Added term — not in book glossary]`

The in-memory balanced sorted tree (such as a red-black tree or AVL tree) that absorbs recent writes inside an LSM-tree storage engine. Once its size crosses a configured threshold, it is flushed sequentially to disk as a new immutable *SSTable* segment while a companion write-ahead log protects un-flushed entries against crashes.

- **See notes:** [Ch 3 — Data Structures That Power Your Database](../01-Part-I-Foundations/Chapter-03/01-Data-Structures-That-Power-Your-Database.md)
- **Related:** [LSM-Tree (Log-Structured Merge-Tree)](G-L.md#lsm-tree-log-structured-merge-tree), [SSTable (Sorted String Table)](S-Z.md#sstable-sorted-string-table), [write-ahead log (WAL)](S-Z.md#write-ahead-log-wal)

---

### Monotonic Clock
`[Added term — not in book glossary]`

A local hardware clock guaranteed only to move forward at a roughly steady rate (never jumping backward due to NTP corrections), making it appropriate for measuring elapsed *durations* and request timeouts on a single machine—but meaningless for comparing absolute timestamps across different nodes.

- **See notes:** [Ch 8 — Unreliable Clocks](../02-Part-II-Distributed-Data/Chapter-08/03-Unreliable-Clocks.md)
- **Related:** [timeout](S-Z.md#timeout), [last write wins (LWW)](G-L.md#last-write-wins-lww)

---

### Monotonic Reads
`[Added term — not in book glossary]`

A session-level replication guarantee ensuring a user never appears to travel backward in time: after observing a newer value from one replica, subsequent reads by that same user will never return an older value from a lagging replica. Commonly implemented by routing each user's reads consistently to the same replica (sticky routing).

- **See notes:** [Ch 5 — Problems with Replication Lag](../02-Part-II-Distributed-Data/Chapter-05/02-Problems-with-Replication-Lag.md)
- **Related:** [read-your-writes](#read-your-writes), [eventual consistency](A-F.md#eventual-consistency)

---

### MVCC (Multi-Version Concurrency Control)
`[Added term — not in book glossary]`

A concurrency control implementation technique—used to support Snapshot Isolation and Read Committed—that retains multiple timestamped/transaction-ID-tagged versions of modified rows instead of overwriting them in place. Readers see a consistent snapshot as of their transaction's start without acquiring read locks, so readers never block writers and writers never block readers.

- **See notes:** [Ch 7 — Weak Isolation Levels](../02-Part-II-Distributed-Data/Chapter-07/02-Weak-Isolation-Levels.md)
- **Related:** [snapshot isolation](S-Z.md#snapshot-isolation), [serializable snapshot isolation (SSI)](S-Z.md#serializable-snapshot-isolation-ssi), [isolation](G-L.md#isolation)

---

## N

### node
*Book p. 556 | PDF p. 578*

A single running instance of software on a machine (physical server, VM, or container) that collaborates with other instances over a network to perform distributed work.

- **See notes:** [Ch 8 — Faults and Partial Failures](../02-Part-II-Distributed-Data/Chapter-08/01-Faults-and-Partial-Failures.md)
- **Related:** [distributed](A-F.md#distributed), [shared-nothing](S-Z.md#shared-nothing)

---

### normalized
*Book p. 556 | PDF p. 578*

Data structured to avoid duplicating facts: each logical attribute lives in exactly one canonical place, referenced elsewhere by identifiers (such as foreign keys). Updates happen in a single location with no risk of stale copies diverging, though reads may require joins.

- **Main text refs:** "Many-to-One and Many-to-Many Relationships" (Book p. 33 | PDF p. 55).
- **See notes:** [Ch 2 — Relational vs Document Model](../01-Part-I-Foundations/Chapter-02/01-Relational-vs-Document-Model.md)
- **Related:** [denormalize](A-F.md#denormalize), [join](G-L.md#join)

---

## O

### OLAP
*Book p. 556 | PDF p. 578*

**Online Analytic Processing**: a workload pattern dominated by relatively infrequent queries that scan large numbers of records (often just a few columns) to calculate aggregates such as counts, sums, averages, and trends. Typically backed by data warehouses and column-oriented storage.

- **Main text refs:** "Transaction Processing or Analytics?" (Book p. 90 | PDF p. 112).
- **See notes:** [Ch 3 — Transaction Processing or Analytics](../01-Part-I-Foundations/Chapter-03/02-Transaction-Processing-or-Analytics.md) · [Ch 3 — Column-Oriented Storage](../01-Part-I-Foundations/Chapter-03/03-Column-Oriented-Storage.md)
- **Related:** [OLTP](#oltp), [data warehouse](A-F.md#data-warehouse), [ETL](A-F.md#etl)

---

### OLTP
*Book p. 556 | PDF p. 578*

**Online Transaction Processing**: a workload pattern characterized by high volumes of low-latency, interactive requests that look up or mutate a small set of records—usually by primary key or secondary index.

- **Main text refs:** "Transaction Processing or Analytics?" (Book p. 90 | PDF p. 112).
- **See notes:** [Ch 3 — Transaction Processing or Analytics](../01-Part-I-Foundations/Chapter-03/02-Transaction-Processing-or-Analytics.md)
- **Related:** [OLAP](#olap), [transaction](S-Z.md#transaction), [index](G-L.md#index)

---

## P

### Partial Order
`[Added term — not in book glossary]`

An ordering in which some pairs of elements are comparable (one causally precedes the other) while other pairs are *incomparable* (concurrent—neither comes before the other). Causality naturally defines a partial order, whereas timestamps or consensus logs impose a *total order*.

- **See notes:** [Ch 9 — Ordering Guarantees](../02-Part-II-Distributed-Data/Chapter-09/03-Ordering-Guarantees.md)
- **Related:** [total order](S-Z.md#total-order), [causality](A-F.md#causality), [happens-before relationship](G-L.md#happens-before-relationship)

---

### partitioning
*Book p. 556 | PDF p. 578*

Dividing a dataset or workload that exceeds a single machine's capacity into smaller disjoint subsets (partitions or *shards*) spread across multiple nodes. Partitioning is usually combined with replication so each partition survives node outages while scaling write throughput and storage capacity.

- **Main text refs:** Chapter 6 (Book pp. 199–220 | PDF pp. 221–242).
- **See notes:** [Ch 6 — Partitioning Overview](../02-Part-II-Distributed-Data/Chapter-06/README.md) · [Ch 6 — Partitioning of Key-Value Data](../02-Part-II-Distributed-Data/Chapter-06/02-Partitioning-of-Key-Value-Data.md)
- **Related:** [rebalance](#rebalance), [skew](S-Z.md#skew), [consistent hashing](A-F.md#consistent-hashing), [replication](#replication)

---

### percentile
*Book p. 556 | PDF p. 578*

A statistical summary capturing the shape of a response-time distribution rather than just its average. For example, the 95th percentile (`p95`) is the latency threshold below which 95% of requests complete while the slowest 5% exceed it. High percentiles (`p95`, `p99`, `p999`) expose *tail latency* affecting the heaviest or most important users.

- **Main text refs:** "Describing Performance" (Book p. 13 | PDF p. 35).
- **See notes:** [Ch 1 — Scalability](../01-Part-I-Foundations/Chapter-01/03-Scalability.md)
- **Related:** [tail latency](S-Z.md#tail-latency)

---

### Phantom
`[Added term — not in book glossary]`

A concurrency anomaly in which a write in one transaction changes the set of rows matching a search predicate (`WHERE ...`) read by another concurrent transaction—for example, inserting a new booking that satisfies a "no conflicting bookings exist" check. Phantoms drive write skew and cannot be prevented by locking existing rows alone; they require *predicate locks*, *index-range locks*, or SSI conflict tracking.

- **See notes:** [Ch 7 — Weak Isolation Levels](../02-Part-II-Distributed-Data/Chapter-07/02-Weak-Isolation-Levels.md) · [Ch 7 — Serializability](../02-Part-II-Distributed-Data/Chapter-07/03-Serializability.md)
- **Related:** [write skew](S-Z.md#write-skew), [two-phase locking (2PL)](S-Z.md#two-phase-locking-2pl), [serializable snapshot isolation (SSI)](S-Z.md#serializable-snapshot-isolation-ssi)

---

### primary key
*Book p. 556 | PDF p. 578*

A unique identifier (often an integer, UUID, or string) distinguishing a single record inside a table or collection. Frequently assigned automatically by the system on insert (sequentially or randomly) rather than chosen directly by end users.

- **See notes:** [Ch 3 — Data Structures That Power Your Database](../01-Part-I-Foundations/Chapter-03/01-Data-Structures-That-Power-Your-Database.md) · [Ch 6 — Partitioning and Secondary Indexes](../02-Part-II-Distributed-Data/Chapter-06/03-Partitioning-and-Secondary-Indexes.md)
- **Related:** [secondary index](S-Z.md#secondary-index), [index](G-L.md#index)

---

### Protobuf (Protocol Buffers)
`[Added term — not in book glossary]`

Google's schema-driven binary encoding library that replaces verbose JSON field names with compact numeric field tags and variable-length integer encoding (*varints* and *ZigZag* encoding for signed integers). Numeric tags let schemas evolve with backward and forward compatibility simply by adding optional fields with new tags and never reusing retired ones.

- **See notes:** [Ch 4 — Formats for Encoding Data](../01-Part-I-Foundations/Chapter-04/01-Formats-for-Encoding-Data.md) · [Ch 4 — Compatibility and Tradeoffs](../01-Part-I-Foundations/Chapter-04/03-Compatibility-and-Tradeoffs.md)
- **Related:** [Avro (Apache Avro)](A-F.md#avro-apache-avro), [varint](S-Z.md#varint), [ZigZag encoding](S-Z.md#zigzag-encoding), [schema](S-Z.md#schema)

---

## Q

### quorum
*Book p. 556 | PDF p. 578*

The minimum number of replicas that must acknowledge an operation for it to be deemed successful. In leaderless systems with `n` replicas, choosing write quorum `w` and read quorum `r` such that `w + r > n` ensures the reading and writing sets overlap on at least one up-to-date node (though strict linearizability is still not automatically guaranteed without extra care).

- **Main text refs:** "Quorums for reading and writing" (Book p. 179 | PDF p. 201).
- **See notes:** [Ch 5 — Leaderless Replication](../02-Part-II-Distributed-Data/Chapter-05/04-Leaderless-Replication.md) · [Ch 8 — Knowledge, Truth, and Lies](../02-Part-II-Distributed-Data/Chapter-08/04-Knowledge-Truth-and-Lies.md)
- **Related:** [sloppy quorum](S-Z.md#sloppy-quorum), [read repair](#read-repair), [consensus](A-F.md#consensus)

---

## R

### Read Committed
`[Added term — not in book glossary]`

A widely used baseline weak isolation level guaranteeing only two properties: **no dirty reads** (transactions observe only data that has committed) and **no dirty writes** (transactions overwrite only committed data). It does *not* prevent non-repeatable reads (*read skew*), lost updates, or write skew.

- **See notes:** [Ch 7 — Weak Isolation Levels](../02-Part-II-Distributed-Data/Chapter-07/02-Weak-Isolation-Levels.md)
- **Related:** [snapshot isolation](S-Z.md#snapshot-isolation), [read skew](#read-skew), [isolation](G-L.md#isolation)

---

### Read Repair
`[Added term — not in book glossary]`

A lazy consistency-healing technique in leaderless replication: when a client queries multiple replicas in parallel and receives a stale version from one node alongside a newer version from another, the client writes the fresher value back to the stale replica. Often paired with periodic background *anti-entropy* processes to fix rarely read keys.

- **See notes:** [Ch 5 — Leaderless Replication](../02-Part-II-Distributed-Data/Chapter-05/04-Leaderless-Replication.md)
- **Related:** [quorum](#quorum), [hinted handoff](G-L.md#hinted-handoff), [eventual consistency](A-F.md#eventual-consistency)

---

### Read Skew
`[Added term — not in book glossary]`

Also called a *non-repeatable read*: a transaction observes two inconsistent points in time—for instance, reading one bank account before a transfer commits and another account after it commits, temporarily seeing money appear or vanish. Eliminated by *Snapshot Isolation* (via MVCC).

- **See notes:** [Ch 7 — Weak Isolation Levels](../02-Part-II-Distributed-Data/Chapter-07/02-Weak-Isolation-Levels.md)
- **Related:** [skew](S-Z.md#skew), [snapshot isolation](S-Z.md#snapshot-isolation), [MVCC (Multi-Version Concurrency Control)](#mvcc-multi-version-concurrency-control)

---

### Read-Your-Writes
`[Added term — not in book glossary]`

Also called *read-after-write consistency*: a guarantee that after a user submits a change, that same user will always immediately see their own update on reload (for example, by serving their own profile reads from the leader or tracking recent write timestamps), even if other users still observe slightly lagging followers.

- **See notes:** [Ch 5 — Problems with Replication Lag](../02-Part-II-Distributed-Data/Chapter-05/02-Problems-with-Replication-Lag.md)
- **Related:** [monotonic reads](#monotonic-reads), [eventual consistency](A-F.md#eventual-consistency), [follower](A-F.md#follower)

---

### rebalance
*Book p. 556 | PDF p. 578*

Shifting partitions, data, or workload responsibility across cluster nodes when machines are added, removed, or unequally loaded, aiming to spread storage and traffic fairly while moving as little data as possible and keeping the cluster available during the transition.

- **Main text refs:** "Rebalancing Partitions" (Book p. 209 | PDF p. 231).
- **See notes:** [Ch 6 — Rebalancing Partitions](../02-Part-II-Distributed-Data/Chapter-06/04-Rebalancing-Partitions.md)
- **Related:** [partitioning](#partitioning), [skew](S-Z.md#skew), [consistent hashing](A-F.md#consistent-hashing)

---

### replication
*Book pp. 556–557 | PDF pp. 578–579*

Maintaining copies of the same dataset across multiple nodes (*replicas*) connected over a network to achieve high availability during node outages, reduce read latency for geographically distributed users, and increase read throughput. DDIA categorizes replication architectures into single-leader, multi-leader, and leaderless designs.

- **Main text refs:** Chapter 5 (Book pp. 151–198 | PDF pp. 173–220).
- **See notes:** [Ch 5 — Replication Overview](../02-Part-II-Distributed-Data/Chapter-05/README.md) · [Ch 5 — Tradeoffs and Comparisons](../02-Part-II-Distributed-Data/Chapter-05/05-Tradeoffs-and-Comparisons.md)
- **Related:** [leader](G-L.md#leader), [follower](A-F.md#follower), [quorum](#quorum), [partitioning](#partitioning)
