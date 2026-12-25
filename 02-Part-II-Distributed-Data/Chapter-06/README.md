# Chapter 6: Partitioning

> **Source:** *Designing Data-Intensive Applications* by Martin Kleppmann — **Book pp. 199–220 | PDF pp. 221–242** (Chapter 6 text and references end on Book p. 219 | PDF p. 241; Book p. 220 | PDF p. 242 is the full-page illustration introducing Chapter 7).
> **Page Citation Convention:** `Book p. X | PDF p. Y` where `PDF page = Book page + 22`.

---

## Chapter Overview

In [Chapter 5: Replication](../Chapter-05/README.md), we saw how storing multiple copies of the *same* data on different nodes improves availability, fault tolerance, and read latency. However, replication alone breaks down when a dataset outgrows a single machine's storage or when write/query throughput exceeds what a single node can handle (Book p. 199 | PDF p. 221).

**Partitioning** (also known as **sharding**) solves this scalability problem by splitting a large dataset into smaller, independent subsets called *partitions*, distributed across a **shared-nothing cluster** so that storage and query load are spread across many disks and CPUs (Book pp. 199–200 | PDF pp. 221–222).

> **Disambiguation:** Chapter 6 is about *intentionally* breaking a database into smaller pieces for scalability—not *network partitions* (netsplits), where network faults disconnect nodes from one another, which are covered in Chapter 8 (Book p. 199 fn. i | PDF p. 221).

---

## Big-Picture Architecture Map

```mermaid
flowchart TD
    Root["Chapter 6: Partitioning (Sharding)"]
    Root --> PR["Partitioning + Replication (Fault Tolerance + Scalability)"]
    Root --> KV["Key-Value Partitioning"]
    Root --> SI["Secondary Indexes"]
    Root --> RB["Rebalancing Partitions"]
    Root --> RR["Request Routing & Parallel Execution"]

    KV --> KR["Key Range (Sorted, Range Scans, Hot-Spot Risk)"]
    KV --> HK["Hash of Key (Uniform Load, Loses Ordering)"]
    KV --> HY["Hybrid Compound Key (Cassandra)"]
    KV --> HS["Relieving Hot Keys (Key Salting)"]

    SI --> DOC["Document-Partitioned / Local Index (Fast Writes, Scatter/Gather Reads)"]
    SI --> TRM["Term-Partitioned / Global Index (Fast Reads, Async/Distributed Writes)"]

    RB --> BAD["Avoid: hash mod N"]
    RB --> FIX["Fixed Number of Partitions (Riak, ES, Couchbase)"]
    RB --> DYN["Dynamic Splitting/Merging (HBase, RethinkDB, MongoDB)"]
    RB --> PROP["Proportional to Nodes (Cassandra, Ketama)"]
    RB --> OPS["Auto vs. Manual Rebalancing"]

    RR --> R1["Approach 1: Contact Any Node (Gossip)"]
    RR --> R2["Approach 2: Routing Tier (mongos, moxi, Helix)"]
    RR --> R3["Approach 3: Partition-Aware Client"]
    RR --> ZK["Coordination Service (ZooKeeper)"]
    RR --> MPP["Parallel Query Execution (MPP)"]
```

*Explanation:* Chapter 6 answers five interlocking architectural questions: (1) how partitioning combines with replication for both scalability and fault tolerance, (2) how records are assigned to partitions without creating hot spots, (3) how secondary indexes work when records live on different nodes, (4) how partitions move safely when nodes or data volume change, and (5) how clients find the right node for each request or execute parallel analytical queries.

---

## Notes Index

| File | Topic | Key Book Coverage |
|---|---|---|
| [01-Partitioning-and-Replication.md](01-Partitioning-and-Replication.md) | Why partition, combining with replication, database terminology | Book pp. 199–201 \| PDF pp. 221–223 |
| [02-Partitioning-of-Key-Value-Data.md](02-Partitioning-of-Key-Value-Data.md) | Skew, hot spots, key-range vs. hash partitioning, consistent hashing sidebar, compound keys, key salting | Book pp. 201–205 \| PDF pp. 223–227 |
| [03-Partitioning-and-Secondary-Indexes.md](03-Partitioning-and-Secondary-Indexes.md) | Local (document-partitioned) vs. global (term-partitioned) secondary indexes | Book pp. 206–209 \| PDF pp. 228–231 |
| [04-Rebalancing-Partitions.md](04-Rebalancing-Partitions.md) | Why not `hash mod N`, fixed/dynamic/node-proportional strategies, auto vs. manual rebalancing | Book pp. 209–214 \| PDF pp. 231–236 |
| [05-Request-Routing.md](05-Request-Routing.md) | Three routing approaches, ZooKeeper, gossip protocol, DNS, parallel query execution (MPP) | Book pp. 214–217 \| PDF pp. 236–239 |
| [06-Tradeoffs-and-Comparisons.md](06-Tradeoffs-and-Comparisons.md) | Side-by-side comparison matrices and decision tree | Synthesis (Book pp. 199–217 \| PDF pp. 221–239) |
| [07-Interview-Questions.md](07-Interview-Questions.md) | 10 beginner, 10 intermediate, 10 advanced, 5 scenario-based system design Q&As with full reasoning | Interview Prep |
| [08-Revision-Notes.md](08-Revision-Notes.md) | High-yield cheat sheet, database matrix, formulas, and pre-interview checklist | Quick Revision |

---

## Real-World Systems Mentioned in Chapter 6

- **Key-range partitioning:** Bigtable, HBase, RethinkDB, MongoDB (before v2.4, and optionally since v2.4)
- **Hash partitioning:** Cassandra (MD5), MongoDB (MD5, hash mode since v2.4), Voldemort (FNV), Riak, Couchbase
- **Local (document-partitioned) secondary indexes:** MongoDB, Riak, Cassandra, Elasticsearch, SolrCloud, VoltDB
- **Global (term-partitioned) secondary indexes:** Amazon DynamoDB, Riak Search, Oracle data warehouse (offers both local and global)
- **Fixed partitions:** Riak, Elasticsearch, Couchbase, Voldemort
- **Dynamic partitions:** HBase (10 GB default split), RethinkDB, MongoDB (v2.4+)
- **Node-proportional partitions:** Cassandra (256 vnodes/node default), Ketama
- **Coordination & routing:** ZooKeeper (HBase, SolrCloud, Kafka, LinkedIn Espresso via Helix), MongoDB config server + `mongos`, Couchbase `moxi`, Cassandra/Riak gossip protocol
- **MPP / historical pioneers:** Teradata, Tandem NonStop SQL, Hadoop-based data warehouses

---

## Connections to Other Chapters

- **Backward:**
  - *Chapter 1* (Book p. 16): Tail latency amplification explains why scatter/gather queries degrade p99 latency.
  - *Chapter 3* (Book pp. 76, 79, 87, 90): SSTables/LSM-trees, B-tree page splitting (analogous to dynamic partitioning), multi-column concatenated indexes, and OLTP vs. OLAP.
  - *Chapter 5*: Every replication strategy (leader-follower, multi-leader, leaderless) applies independently to each partition.
- **Forward:**
  - *Chapter 7*: Multi-partition writes, ACID consistency vs. consistent hashing, distributed transactions for global secondary indexes.
  - *Chapter 8*: Network partitions (netsplits) and partial failures that make auto-rebalancing dangerous.
  - *Chapter 9*: Consensus protocols (why ZooKeeper exists instead of rolling your own cluster coordination).
  - *Chapter 10*: Parallel execution across partitions in batch processing / dataflow engines.
  - *Chapter 12*: Building term-partitioned indexes using derived data streams.
