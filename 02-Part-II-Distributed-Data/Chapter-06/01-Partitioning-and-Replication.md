# 01 — Partitioning and Replication

> **Book Reference:** Book pp. 199–201 | PDF pp. 221–223

---

## Why Partition? (Goals of Partitioning)

Replication (Chapter 5) places full copies of the same dataset across multiple nodes. That solves availability and helps scale *reads* (in read-heavy workloads), but it does **not** solve two fundamental limits (Book p. 199 | PDF p. 221):

1. **Storage limit:** If your dataset exceeds the disk/memory capacity of a single machine, keeping a full copy on every node still cannot store it.
2. **Throughput limit:** If your write throughput (or total query load) exceeds what a single node's CPU, disk, or network can process, adding read replicas doesn't remove the single-leader write bottleneck.

**Partitioning** breaks a large database into smaller subsets called **partitions**. Normally, **each piece of data** (record, row, or document) belongs to **exactly one partition** (Book p. 199 | PDF p. 221). Conceptually, each partition acts as a small independent database of its own, even though the overall system may support operations spanning multiple partitions.

### Primary Goal: Scalability

In a **shared-nothing cluster** (Book p. 199–200 | PDF p. 221–222):
- **Storage scales horizontally:** A huge dataset is split across disks on many independent machines.
- **Query load scales horizontally:** Queries touching a single partition execute independently on the node hosting that partition, so aggregate throughput grows as you add nodes.
- **Large analytical queries can be parallelized:** Complex queries spanning many records can execute across multiple nodes in parallel—though coordinating them is significantly harder (covered in [05-Request-Routing.md](05-Request-Routing.md)).

### Historical Context & Workload Scope

Partitioning is not a new NoSQL invention (Book p. 200 | PDF p. 222):
- **1980s pioneers:** Relational systems like **Teradata** and **Tandem NonStop SQL** pioneered shared-nothing partitioning for large-scale processing.
- **Modern rediscovery:** Distributed NoSQL databases and Hadoop-based data warehouses popularized the same principles decades later.
- **OLTP and OLAP:** Partitioning is equally applicable to transactional (OLTP) databases and analytical (OLAP) data warehouses (see Chapter 3, Book p. 90).

---

## Terminological Confusion Across Databases

Different databases use different names for the exact same core concept—a subset of a partitioned dataset (Book p. 199 sidebar | PDF p. 221):

| Term | Used By | Notes |
|---|---|---|
| **Partition** | DDIA (general term), Kafka | Most established general term; used throughout the book |
| **Shard** | MongoDB, Elasticsearch, SolrCloud | Very common in web/application engineering |
| **Region** | HBase | Dynamically split/merged key-range chunks |
| **Tablet** | Bigtable | Contiguous sorted key range |
| **vnode** (virtual node) | Cassandra, Riak | Many virtual partitions mapped onto fewer physical nodes |
| **vBucket** | Couchbase | Fixed number of partitions mapped to cluster nodes |

> **Important Distinction (Book p. 199 fn. i | PDF p. 221):** Do not confuse *database partitioning* (intentional sharding for scalability) with *network partitioning* (an unplanned network fault / netsplit that isolates nodes, covered in Chapter 8).

---

## Combining Partitioning with Replication

In production systems, **partitioning is almost always combined with replication** (Book p. 200 | PDF p. 222):
- Each record belongs to **exactly one partition** (partitioning rule).
- That **entire partition** is copied onto multiple nodes (replication rule) for fault tolerance.
- A single physical node typically stores **multiple partitions** (not just one).

These two concerns are **mostly orthogonal** (Book p. 200 | PDF p. 222): whatever replication scheme you choose from Chapter 5 (single-leader, multi-leader, or leaderless) applies independently to each partition.

With **leader-follower replication** (Figure 6-1, Book p. 201 | PDF p. 223):
- Each partition has **one leader** on one node and **followers** on other nodes.
- A single node may act as the **leader** for some partitions and as a **follower** for other partitions simultaneously—balancing write leadership across the cluster instead of leaving one node to lead everything.

```mermaid
flowchart TB
    subgraph N1["Node 1"]
        N1_P1["Partition 1 (Leader)"]
        N1_P2["Partition 2 (Follower)"]
        N1_P3["Partition 3 (Follower)"]
    end

    subgraph N2["Node 2"]
        N2_P1["Partition 1 (Follower)"]
        N2_P2["Partition 2 (Leader)"]
        N2_P4["Partition 4 (Follower)"]
    end

    subgraph N3["Node 3"]
        N3_P1["Partition 1 (Follower)"]
        N3_P3["Partition 3 (Leader)"]
        N3_P4["Partition 4 (Leader)"]
    end

    N1_P1 -.->|"replicates to"| N2_P1
    N1_P1 -.->|"replicates to"| N3_P1
    N2_P2 -.->|"replicates to"| N1_P2
    N3_P3 -.->|"replicates to"| N1_P3
    N3_P4 -.->|"replicates to"| N2_P4
```

*Explanation:* Adapted conceptually from Figure 6-1 (Book p. 201 | PDF p. 223). Every partition exists on multiple nodes for fault tolerance (e.g., Partition 1 is led by Node 1 and replicated to Nodes 2 and 3). Because leadership is distributed across nodes—Node 1 leads P1, Node 2 leads P2, Node 3 leads P3 and P4—no single node becomes the sole write bottleneck for the entire cluster.

### Additional Clarification *(beyond brief book paragraph)*

Think of replication and partitioning as answering two separate questions:
- **Partitioning:** *"Which logical chunk owns key `k`?"* (horizontal scaling)
- **Replication:** *"Which physical nodes keep a copy of chunk `p` so we survive node failures?"* (durability & availability)

When Node 1 fails in the diagram above, only the partitions led by Node 1 (here, P1) require a leader failover onto Node 2 or Node 3; writes to P2, P3, and P4 continue unaffected.

---

## Key Takeaways

1. Partitioning splits a dataset so each record lives in **one** partition; its primary goal is **scalability** of storage and throughput (Book pp. 199–200 | PDF pp. 221–222).
2. Databases call the same concept *partition*, *shard*, *region*, *tablet*, *vnode*, or *vBucket* (Book p. 199 | PDF p. 221).
3. Partitioning and replication are complementary and largely independent: each partition is replicated across multiple nodes, and each node usually holds a mix of leader and follower partitions (Book pp. 200–201 | PDF pp. 222–223).
