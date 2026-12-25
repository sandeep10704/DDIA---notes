# 04 — Replication and Partitioning Reference

> **Primary Sources:** [Chapter 5](../02-Part-II-Distributed-Data/Chapter-05/README.md) (`Book pp. 151–198 | PDF pp. 173–220`) & [Chapter 6](../02-Part-II-Distributed-Data/Chapter-06/README.md) (`Book pp. 199–220 | PDF pp. 221–242`).

---

## 1. Replication Topologies (`Book pp. 151–192 | PDF pp. 173–214`)

Four reasons to replicate: **geo-latency**, **high availability**, **read scalability**, and **disconnected/offline operation**.

| Dimension | Single-Leader | Multi-Leader | Leaderless (Dynamo-Style) |
| :--- | :--- | :--- | :--- |
| **Write path** | All writes go to 1 leader | Any designated leader accepts writes | Client writes to `w` of `n` replicas in parallel |
| **Read path** | Leader or followers (lag risk) | Local leader / replicas | Client reads `r` of `n` replicas in parallel |
| **Conflict handling** | **None needed** (leader orders all writes) | **Required** (async cross-leader conflicts) | **Required** (concurrent writes / siblings) |
| **Failover** | Required (risk: lost writes, split brain) | Only per-DC failover | **No failover needed** |
| **Best use cases** | General OLTP, strict order, strong guarantees | **Multi-DC**, offline apps (CouchDB), collaborative editors | High write availability, geo-HA, tolerate stale/merged reads |
| **Examples** | Postgres, MySQL, MongoDB, Kafka, DynamoDB | Postgres BDR, Tungsten, CouchDB, Google Docs | Riak 2.0, Cassandra, Voldemort |

> **Trap:** Original **Dynamo** (2007) is leaderless; **AWS DynamoDB** is **single-leader**!

### 1.1 Single-Leader Internals (`Book pp. 152–161 | PDF pp. 174–183`)
- **Replication timing:**
  - **All-synchronous:** 1 dead node blocks all writes (impractical).
  - **Semi-synchronous:** **1 sync follower** + rest async → ≥ 2 up-to-date copies (Facebook MySQL).
  - **Asynchronous:** Fast, scales reads, **can lose acknowledged writes on leader crash**.
  - **Chain replication:** `Head → Middle → Tail`; writes enter head, reads/acks from tail (Azure Storage).
- **Zero-downtime new follower setup (4 steps):** (1) Consistent snapshot → (2) Copy to follower → (3) Request log changes since exact **LSN / binlog coords** → (4) Replay backlog until caught up.
- **Failover hazards:** Discarded unreplicated async writes; **external store mismatch** (GitHub MySQL + Redis reused auto-increment PKs and leaked private data!); **split brain** (2 leaders → fencing / STONITH); timeout dilemma (too long = slow outage, too short = flapping).
- **Four replication log formats:**
  1. **Statement-based:** Compact, breaks on `NOW()`/`RAND()`/row order/side effects (VoltDB avoids via determinism).
  2. **WAL shipping:** Byte-level physical log; tight storage-engine coupling → **blocks rolling upgrades** (Postgres/Oracle physical).
  3. **Logical (row-based):** Engine-agnostic row deltas → **enables rolling upgrades + CDC** (MySQL binlog row mode).
  4. **Trigger-based:** App-layer, flexible, slow & bug-prone (Databus, Bucardo).

---

## 2. Replication Lag Anomalies & Guarantees (`Book pp. 161–167 | PDF pp. 183–189`)

"Eventual consistency" only promises convergence *eventually* once writes stop — with **unbounded lag** (`Book p. 162 | PDF p. 184`). Use three concrete guarantees instead:

| Guarantee | Promise to User | Typical Implementation |
| :--- | :--- | :--- |
| **Read-your-writes** (read-after-write) | User always sees their own recent updates | Route user's editable data / recent write window / client LSN to leader; centralize metadata for cross-device |
| **Monotonic reads** | User never sees time move *backward* (newer then older) | Sticky routing (`hash(user_id)`) to the same replica |
| **Consistent prefix reads** | Causally related writes appear in order (answer never before question) | Co-locate causally linked writes in same partition, or track explicit causal deps |

---

## 3. Multi-Leader Topologies & Conflict Resolution (`Book pp. 168–177 | PDF pp. 190–199`)

- **Topologies:** **Circular** (MySQL default) & **Star** prevent loops via node-ID tag lists, but **1 dead node breaks propagation**. **All-to-all** avoids a SPOF, **but writes can overtake** (`UPDATE` arriving before `INSERT`) — requires **version vectors**, not wall clocks!
- **Semantic conflict trap:** Meeting-room booking inserts *different rows* for the same room & time — row-level conflict resolution misses it!
- **Conflict resolution strategies:**
  - **Last Write Wins (LWW):** Pick highest timestamp, discard others → **silent data loss** (+ clock skew hazard, `Book p. 292 | PDF p. 314`). Only safe for immutable write-once keys (UUID per write).
  - **Custom handlers (on write vs. on read):** Row-level only (not transactional); on-read preserves siblings for app merge (CouchDB).
  - **CRDTs (Conflict-free Replicated Datatypes):** Safe automatic 2-way merge (sets, counters, maps; Riak 2.0).
  - **Mergeable persistent data structures:** Git-like 3-way merge.
  - **Operational Transformation (OT):** Keystroke-level ordered-list editing (Google Docs, Etherpad).
- **Tombstones:** Naive add-only set union resurrects deleted items! Store explicit deletion markers (`Book p. 191 | PDF p. 213`).

---

## 4. Leaderless Replication, Quorums & Version Vectors (`Book pp. 177–192 | PDF pp. 199–214`)

- **Repair mechanisms:** **Read repair** (client writes newest value back to stale replicas — fixes hot keys) + **anti-entropy** (background Merkle-tree/diff sync — fixes cold keys; *note: Voldemort lacked anti-entropy*).
- **Strict quorum formula:** **`w + r > n`** (overlap ≥ 1 home node). Balanced majority for odd `n`: `w = r = (n + 1) / 2` (tolerates `< n / 2` dead nodes: 1 for `n=3`, 2 for `n=5`).
- **Six ways `w + r > n` still fails to guarantee strong consistency (`Book pp. 180–183 | PDF pp. 202–205`):**
  1. **Sloppy quorum + hinted handoff:** Writes land on non-home nodes during a partition → breaks overlap until handoff finishes. *(Default ON in Riak; OFF in Cassandra/Voldemort.)*
  2. **Concurrent writes + LWW:** Silent data loss.
  3. **Concurrent read + write:** Reader may see old or new value unpredictably.
  4. **Partial failed write (no rollback!):** Write reaches `< w` nodes and errors, yet surviving writes persist and leak into later reads.
  5. **Stale replica restore:** Node restored from old snapshot drops `r`/`w` fresh count.
  6. **Non-linearizable timing:** Edge case where `n=3, w=3, r=2` reads `1` then `0` (`Book p. 334 | PDF p. 356`).
- **Happens-before (`A → B`) vs. Concurrent (`A || B`):** Concurrency means *causally unaware*, **NOT** physical wall-clock overlap (`Book p. 186 | PDF p. 208`).
- **Version vectors (vs. vector clocks):** Per-replica, per-key counter map comparing *replica states* (Riak 2.0 encodes **dotted version vectors** as a *causal context*). Never use wall clocks for causality!

---

## 5. Partitioning (Sharding) (`Book pp. 199–217 | PDF pp. 221–239`)

> **Combine with replication:** Every record belongs to **1 partition**; every partition is replicated on **multiple nodes**; each node hosts many partitions (leader for some, follower for others) (`Book pp. 200–201 | PDF pp. 222–223`).
> **Terminology:** Partition = Shard (MongoDB, ES) = Region (HBase) = Tablet (Bigtable) = vnode (Cassandra, Riak) = vBucket (Couchbase).

### 5.1 Partitioning Key-Value Data (`Book pp. 201–205 | PDF pp. 223–227`)

| Strategy | Range Scans | Skew / Hot-Spot Risk | Mechanism & Examples |
| :--- | :--- | :--- | :--- |
| **Key-Range** | **Excellent** (sorted keys) | High (e.g., timestamp keys hammer today's shard) | Sorted boundaries; HBase, Bigtable, RethinkDB, MongoDB (<2.4) |
| **Hash** | **Broken** (scatter/gather) | Low for varied keys; **fails on single hot key!** | MD5 (Cassandra, MongoDB) or FNV (Voldemort) → **never** Java `hashCode()` / Ruby `#hash`! |
| **Compound Key (Hybrid)** | **Good within 1st col** | Low across partition keys | Hash 1st column (partition key), sort remaining cols (clustering key) — Cassandra |
| **Key Salting (App Layer)** | Needs fan-out merge | **Solves single celebrity hot key** | Append random `00`–`99` (100 sub-keys); read fans out & merges |

- **Consistent hashing (`Book p. 204 | PDF p. 226`):** Randomly chosen hash-range boundaries (Karger et al.) — **NOT** replica consistency or ACID consistency!

### 5.2 Secondary Indexes (`Book pp. 206–209 | PDF pp. 228–231`)

| Type | Partitioned By | Write Cost | Read Cost | Consistency & Examples |
| :--- | :--- | :--- | :--- | :--- |
| **Local (document-partitioned)** | Same node as primary doc | **Fast** (1 partition write) | **Slow** (scatter/gather ALL partitions + tail latency!) | Synchronous per partition; MongoDB, Cassandra, Riak, ES/SolrCloud |
| **Global (term-partitioned)** | Term / indexed value | **Complex** (touches multiple partitions; usually **async**) | **Fast** (1 or few index partitions) | Often eventually consistent (avoid distributed tx); DynamoDB GSI, Riak Search |

### 5.3 Rebalancing Strategies (`Book pp. 209–214 | PDF pp. 231–236`)

- **Why `hash mod N` fails (`Book p. 210 | PDF p. 232`):** `hash(key) = 123456`: `mod 10 = 6`, `mod 11 = 3`, `mod 12 = 0` — adding 1 node reshuffles almost the entire dataset!

| Strategy | How It Works | Pros | Cons / Pitfalls | Examples |
| :--- | :--- | :--- | :--- | :--- |
| **Fixed # partitions** | Create far more partitions than nodes (e.g., 1,000 for 10 nodes); move whole partitions | Simple; zero splits | Too few = stuck; too many = overhead | Riak, Couchbase, ES, Voldemort, Kafka |
| **Dynamic partitioning** | Split when > threshold (HBase: **10 GB**), merge when small | Scales naturally with data size | **Cold-start empty DB** hits 1 node → **pre-split!** | HBase, Bigtable, MongoDB (2.4+) |
| **Proportional to nodes** | Fixed **vnodes per node** (Cassandra default: **256**); split existing partitions on join | Keeps size per node balanced as hardware grows | Random splits can be unfair (improved in Cassandra 3.0) | Cassandra, Riak |

- **Operational rule:** Keep a **human in the loop** to confirm automatic rebalance commits — combining auto-rebalancing with auto failure detection risks cascading overload storms (`Book p. 214 | PDF p. 236`).

### 5.4 Request Routing & Service Discovery (`Book pp. 214–216 | PDF pp. 236–238`)

```mermaid
flowchart LR
    C1["Client A"] -->|"1. Contact Any Node"| N1["DB Node (Forwards via Gossip)"]
    C2["Client B"] -->|"2. Routing Tier"| RT["Proxy / mongos / moxi / Helix"]
    C3["Client C"] -->|"3. Partition-Aware Client"| N2["Owner Node Directly"]
    ZK["ZooKeeper / Config Server"] -.->|"Watches Metadata"| RT
    ZK -.->|"Watches Metadata"| C3
```

*Explanation:* Three routing models connect clients to the owning partition: (1) contact any node, which forwards via peer-to-peer **gossip** (Cassandra, Riak); (2) route through a stateless **routing tier** (`mongos`, `moxi`, LinkedIn Helix); or (3) let a **partition-aware client** talk directly to the owner. Coordination services (**ZooKeeper**, config servers) keep partition-to-node maps consistent.
