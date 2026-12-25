# 04 — Partitioning Architecture

> Visual reference for key-range vs. hash partitioning, hot-spot key salting, local vs. global secondary indexes, rebalancing strategies, and request routing topologies.
> Source convention: **`Book p. X | PDF p. Y`** (`PDF page = Book page + 22`).

---

## 1. Key-Range vs. Hash Partitioning

**Reference:** `Book pp. 202–204 | PDF pp. 224–226` (Ch. 6, Fig. 6-2 & Fig. 6-3)

```mermaid
flowchart TB
    subgraph KR["Key-Range Partitioning (Fig. 6-2)"]
        direction LR
        KIn["Keys (Sorted)"] --> KP1["P1: A - F"]
        KIn --> KP2["P2: G - M"]
        KIn --> KP3["P3: N - S"]
        KIn --> KP4["P4: T - Z"]
    end

    subgraph HP["Hash Partitioning (Fig. 6-3)"]
        direction LR
        HIn["Keys"] --> HF["hash(key)\n(MD5 / MurmurHash)"]
        HF --> HP1["P1: 0x0000 - 0x3FFF"]
        HF --> HP2["P2: 0x4000 - 0x7FFF"]
        HF --> HP3["P3: 0x8000 - 0xBFFF"]
        HF --> HP4["P4: 0xC000 - 0xFFFF"]
    end
```

### Step-by-Step Explanation
1. **Key-range partitioning:** Keys are kept sorted within contiguous ranges per partition (like encyclopedia volumes). Range scans (`WHERE key BETWEEN 'G' AND 'K'`) are efficient, **but** sequential write patterns (like timestamps) hammer a single partition creating a hot spot.
2. **Hash partitioning:** A deterministic hash function distributes keys uniformly across partitions, breaking up sequential hot spots and reducing skew. **Trade-off:** keys lose sort order, so range queries must **scatter/gather** across every partition.

**Key Takeaway:** Choose *key-range* when range queries dominate (and guard against write skew); choose *hash* when uniform point-lookup and write distribution matter most.
- Chapter link: [Chapter 6 — Partitioning of Key-Value Data](../02-Part-II-Distributed-Data/Chapter-06/02-Partitioning-of-Key-Value-Data.md)

---

## 2. Hot-Spot Mitigation via Key Salting

**Reference:** `Book pp. 205–206 | PDF pp. 227–228` (Ch. 6, Skewed Workloads and Relieving Hot Spots)

```mermaid
flowchart LR
    Hot["Celebrity Key\nceleb_123\n(1M Writes/sec)"] --> Salt["Append Random Salt\n(00 to 99)"]
    Salt --> S0["celeb_123_00 -> P1"]
    Salt --> S1["celeb_123_01 -> P2"]
    Salt --> S9["celeb_123_99 -> P10"]

    Read["Reader Query\nfor celeb_123"] --> Gather["Read & Merge All\n100 Salted Sub-Keys"]
    S0 --> Gather
    S1 --> Gather
    S9 --> Gather
```

### Step-by-Step Explanation
1. **The problem:** Even with a perfect hash function, if millions of users interact with a single key (e.g., a celebrity's profile), every write hashes to the *exact same partition*—causing severe skew.
2. **Key salting:** The application appends a random 2-digit prefix/suffix (`00`–`99`) to the hot key, splitting write traffic evenly across 100 distinct keys and partitions.
3. **Read trade-off:** Readers must now fetch and combine all 100 salted keys, and the application must track *which* keys are hot (salting cold keys would waste read amplification).

**Key Takeaway:** Hash partitioning eliminates key-distribution skew but cannot fix single-key popularity skew; *salting* trades extra read fan-out for write scalability on identified hot keys.
- Chapter link: [Chapter 6 — Partitioning of Key-Value Data](../02-Part-II-Distributed-Data/Chapter-06/02-Partitioning-of-Key-Value-Data.md)

---

## 3. Local (Document) vs. Global (Term) Secondary Indexes

**Reference:** `Book pp. 206–209 | PDF pp. 228–231` (Ch. 6, Fig. 6-4 & Fig. 6-5)

```mermaid
flowchart TB
    subgraph LOC["Local / Document-Partitioned Index (Fig. 6-4)"]
        direction LR
        LQ["Query: color = red"] --> LP0["P0 (Docs 0-499)\nLocal Index: red -> [2, 19]"]
        LQ --> LP1["P1 (Docs 500-999)\nLocal Index: red -> [512, 880]"]
        LP0 --> LM["Merge Results\n(Scatter / Gather)"]
        LP1 --> LM
    end

    subgraph GLO["Global / Term-Partitioned Index (Fig. 6-5)"]
        direction LR
        GQ["Query: color = red"] --> GIP0["Index P0 (a - r)\nred -> [2, 19, 512, 880]"]
        GIP1["Index P1 (s - z)\nsilver -> [41, 700]"]
        NoteG["Write to Doc 512\nupdates Data P1\nAND Index P0 (Async)"]
    end
```

### Step-by-Step Explanation
1. **Local (document-partitioned) index:** Each partition indexes *only* the documents stored inside it. Writes are fast and touch only **one** partition, but secondary-index reads must **scatter/gather** across every partition (tail-latency amplification).
2. **Global (term-partitioned) index:** A single logical index covers all documents, itself partitioned by *term value* (`a–r` vs. `s–z`). Reads hit only the single index partition owning `red`, **but** writes must update multiple partitions—usually updated **asynchronously** to avoid slow distributed 2PC transactions.

**Key Takeaway:** Local indexes give *fast, atomic writes* with scatter/gather reads; global indexes give *targeted, low-latency reads* with slower or eventually consistent cross-partition writes.
- Chapter link: [Chapter 6 — Partitioning and Secondary Indexes](../02-Part-II-Distributed-Data/Chapter-06/03-Partitioning-and-Secondary-Indexes.md)

---

## 4. Partition Rebalancing Strategies

**Reference:** `Book pp. 209–213 | PDF pp. 231–235` (Ch. 6, Fig. 6-6)

```mermaid
flowchart TB
    subgraph FIX["1. Fixed Number of Partitions (Fig. 6-6)"]
        direction LR
        F1["4 Nodes -> 20 Partitions\n(5 per node)"] -->|"Add Node 5"| F2["5 Nodes -> 20 Partitions\n(Move only 4 partitions!)"]
    end

    subgraph DYN["2. Dynamic Partitioning"]
        direction LR
        D1["Partition > 10 GB"] -->|"Split"| D2["Two 5 GB Partitions\n(Move One to New Node)"]
        D3["Partition < Threshold"] -->|"Merge"| D4["Combined Partition"]
    end

    subgraph PROP["3. Proportional to Nodes (Cassandra)"]
        direction LR
        P1["Fixed Partitions per Node\n(e.g., 256 vnodes/node)"] -->|"New Node Joins"| P2["Randomly Splits Existing\nPartitions to Claim Share"]
    end
```

### Step-by-Step Explanation
1. **Avoid `hash(key) mod N`:** Changing `N` forces almost every key to move across nodes, crushing the network.
2. **Fixed number of partitions:** Create far more partitions than nodes up front (e.g., 1,000 partitions for 10 nodes). Adding a node simply steals a handful of *entire* partitions without changing key-to-partition assignments.
3. **Dynamic partitioning:** Partitions automatically split when exceeding a size limit (e.g., 10 GB) and merge when shrinking. Adapts naturally to total data volume, though empty tables need *pre-splitting* to avoid putting all initial writes on one node.
4. **Proportional to nodes:** Each node owns a fixed number of partitions (virtual nodes). Joining nodes randomly pick existing partitions to split and take half—keeping partition size stable as cluster size grows.

**Key Takeaway:** Good rebalancing moves *only the minimum data required* while keeping load even and never interrupting live reads/writes.
- Chapter link: [Chapter 6 — Rebalancing Partitions](../02-Part-II-Distributed-Data/Chapter-06/04-Rebalancing-Partitions.md)

---

## 5. Request Routing Patterns & ZooKeeper Coordination

**Reference:** `Book pp. 214–216 | PDF pp. 236–238` (Ch. 6, Fig. 6-7 & Fig. 6-8)

```mermaid
flowchart TB
    subgraph A["1. Contact Any Node"]
        direction LR
        CA["Client"] --> AN1["Node 1"] -->|"Forward"| AN2["Node 2\n(Owns Key)"]
    end

    subgraph B["2. Routing Tier (Proxy)"]
        direction LR
        CB["Client"] --> RT["Partition-Aware\nProxy / Router"] --> BN2["Node 2\n(Owns Key)"]
    end

    subgraph C["3. Partition-Aware Client"]
        direction LR
        CC["Smart Client"] -->|"Direct Call"| CN2["Node 2\n(Owns Key)"]
    end

    ZK["ZooKeeper Coordination Service\n(Authoritative Partition -> Node IP Map)"]
    BN2 -.->|"Register"| ZK
    CN2 -.->|"Register"| ZK
    ZK -.->|"Watch / Notify Updates"| RT
    ZK -.->|"Watch / Notify Updates"| CC
```

### Step-by-Step Explanation
1. **Contact any node (gossip):** Client connects to any node via round-robin load balancer. If that node owns the partition, it serves directly; otherwise it forwards the request internally.
2. **Routing tier (proxy):** A dedicated partition-aware proxy accepts all client traffic and forwards each request to the right node. Keeps clients simple at the cost of one extra network hop.
3. **Partition-aware client:** Clients connect directly to the partition owner with zero extra hops, but require language-specific smart drivers.
4. **ZooKeeper (Fig. 6-8):** Nodes register themselves in ZooKeeper, which tracks the authoritative partition-to-IP mapping. Whenever ownership changes during rebalancing or failover, ZooKeeper notifies all subscribed routing tiers and smart clients.

**Key Takeaway:** All three approaches need a reliable way to discover partition-ownership changes—either via a consensus coordinator like **ZooKeeper** or via decentralized **gossip protocols** (Cassandra/Riak).
- Chapter link: [Chapter 6 — Request Routing](../02-Part-II-Distributed-Data/Chapter-06/05-Request-Routing.md)
