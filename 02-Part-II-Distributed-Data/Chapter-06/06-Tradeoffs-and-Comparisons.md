# 06 — Tradeoffs and Comparisons

> **Book Reference:** Synthesis across Chapter 6 (Book pp. 199–217 | PDF pp. 221–239)

---

## 1. Key-Range vs. Hash Partitioning (vs. Hybrid)

| Dimension | Key-Range Partitioning | Hash Partitioning | Hybrid Compound Key (Cassandra) |
|---|---|---|---|
| **Key ordering** | Preserved (sorted within partition) | Destroyed (scattered uniformly) | Ordered *within* each partition key |
| **Range queries** | **Efficient** (single partition / few contiguous partitions) | **Inefficient** (must hit all partitions, or unsupported) | **Efficient** for clustering columns of one partition key; unavailable across partition keys |
| **Write skew / hot spots** | High risk on sequential keys (e.g., timestamps) | Low risk for distinct keys; **still vulnerable** to single hot key | Low across users; single user can still get hot |
| **Boundary management** | Requires adapting boundaries to data density (manual or dynamic) | Simple evenly spaced or random hash ranges | Hash ring for partition key; sorted SSTable inside |
| **Typical systems** | Bigtable, HBase, RethinkDB, MongoDB (pre-2.4) | Riak, Couchbase, Voldemort, MongoDB (hash mode) | Cassandra |
| **Best for** | Time-series per entity, alphabetical/ordered scans | Uniform KV access by exact ID | One-to-many access (e.g., user timeline) |

---

## 2. Local vs. Global Secondary Indexes

| Dimension | Local (Document-Partitioned) | Global (Term-Partitioned) |
|---|---|---|
| **Index scope** | Covers only docs on same partition | Covers all docs across entire cluster |
| **Write latency / complexity** | **Low** — updates single partition locally | **High** — may update multiple index partitions on other nodes |
| **Read latency (by secondary attr)** | **High** — scatter/gather across ALL partitions | **Low** — queries only the partition holding that term |
| **Tail latency amplification** | **Severe** (waits for slowest partition) | Minimal for index lookup (fetching docs may still touch multiple nodes) |
| **Consistency of index** | Synchronous & easy (single partition) | Usually **asynchronous** (sync requires distributed txns) |
| **Range scans on indexed attr** | Scatter/gather across all partitions | Efficient if index is partitioned by *term* (not hash of term) |
| **Typical systems** | MongoDB, Riak, Cassandra, Elasticsearch, SolrCloud, VoltDB | Amazon DynamoDB (GSI), Riak Search, Oracle (option) |

---

## 3. Rebalancing Strategies

| Dimension | `hash mod N` (Anti-pattern) | Fixed # of Partitions | Dynamic Partitioning | Proportional to Nodes |
|---|---|---|---|---|
| **Data moved on node add** | **Catastrophic** (~`N/(N+1)` keys) | **Minimal** (whole partitions only) | Minimal (splits & moves halves) | Minimal (splits random existing partitions) |
| **# of partitions scales with** | N/A | Constant (fixed at setup) | **Dataset size** | **Number of nodes** |
| **Size of each partition** | N/A | Proportional to dataset size | **Bounded (min–max)** | Stable as cluster grows with data; grows if nodes fixed |
| **Key-range friendly?** | No | Awkward (risk of empty/full partitions) | **Yes** (natural fit) | No (requires hash partitioning) |
| **Hardware heterogeneity** | Poor | **Good** (assign more partitions to bigger nodes) | Possible via node load balancing | Usually assumes uniform nodes |
| **Cold-start / empty DB issue** | No | No | **Yes** (starts as 1 partition -> pre-split!) | No |
| **Max cluster size limit** | None | **Capped by fixed partition count** | None | None |
| **Tuning pain** | Broken | Hard to pick initial count for variable datasets | Must choose split/merge thresholds | Randomness needs many vnodes (e.g., 256) |
| **Typical systems** | Never use in DBs | Riak, Elasticsearch, Couchbase, Voldemort | HBase (10 GB split), RethinkDB, MongoDB v2.4+ | Cassandra, Ketama |

---

## 4. Automatic vs. Manual Rebalancing

| Dimension | Fully Automatic | Semi-Automatic (Suggest + Confirm) | Fully Manual |
|---|---|---|---|
| **Operational effort** | Very low | Low–medium | High |
| **Speed of response to node changes** | Fast | Moderate | Slow |
| **Risk of surprises / I/O storms** | **High** | Low | Very low |
| **Risk of cascading failure** | **High** (slow node mistaken for dead!) | Low (human gates execution) | Very low |
| **Typical systems** | HBase *(region splits/balancing)* | Couchbase, Riak, Voldemort *(Cassandra uses fixed partitions per node; operational add/remove still needs careful ops — Book pp. 213–214 \| PDF pp. 235–236)* | Early/static sharded RDBMS setups |

---

## 5. Request Routing Approaches

| Dimension | Approach 1: Any Node | Approach 2: Routing Tier | Approach 3: Partition-Aware Client |
|---|---|---|---|
| **Network hops (steady state)** | 1–2 hops (forward if wrong node) | 2 hops (client -> router -> DB node) | **1 hop** (direct to owner) |
| **Client complexity** | Minimal (just use DNS / LB) | Minimal (talk to router endpoint) | **Higher** (must embed routing & watch logic) |
| **Cluster node complexity** | Higher (must store routing table & forward) | Lower (DB nodes only serve own data) | Lower |
| **Language/driver ecosystem** | Easy for any HTTP/SQL client | Easy for any client | Requires smart client library per language |
| **Typical metadata mechanism** | Gossip protocol (Cassandra, Riak) | ZooKeeper + Helix (Espresso), `mongos` (MongoDB), `moxi` (Couchbase) | ZooKeeper watch in smart driver (HBase, Kafka, SolrCloud) |

---

## Partitioning Design Decision Tree

```mermaid
flowchart TD
    Start["Designing a Partitioned Store"] --> Q1{"Need range scans on primary key?"}
    Q1 -->|"Yes"| KR["Key-Range Partitioning (Beware timestamp hot spots -> prefix key)"]
    Q1 -->|"Yes, only within an entity"| HY["Compound Key: hash(entity) + sorted(timestamp)"]
    Q1 -->|"No, point lookups only"| HK["Hash Partitioning (Use MD5/FNV, never hashCode)"]

    KR --> Q2{"Dataset size predictable?"}
    HK --> Q2
    HY --> Q2
    Q2 -->|"Yes"| FIX["Fixed Partitions (Simple, caps max nodes)"]
    Q2 -->|"No, range-partitioned & grows huge"| DYN["Dynamic (with pre-splitting)"]
    Q2 -->|"No, hash-partitioned & grows huge"| PROP["Proportional to Nodes (fixed per node)"]

    FIX --> Q3{"Secondary index workload?"}
    DYN --> Q3
    PROP --> Q3
    Q3 -->|"Write-heavy or partition-scoped queries"| LOC["Local (Document-Partitioned) Index"]
    Q3 -->|"Read-heavy global attribute lookups"| GLO["Global (Term-Partitioned) Index (expect async lag)"]
```

*Explanation:* Start with your primary-key access pattern (range scan vs. point lookup vs. entity-scoped range scan), then match your rebalancing strategy to dataset predictability and key-range requirements, and finally choose local vs. global secondary indexes based on whether writes or cross-partition reads dominate.
