# 08 — Most Important Diagrams (Curated End-to-End Gallery)

> **Purpose:** Twelve essential Mermaid diagrams synthesizing *Designing Data-Intensive Applications* end-to-end — from single-node composite systems and storage engines to distributed faults, consensus, streaming, and unbundled dataflows.

---

## 1. Composite Data System & CDC Loop ([Ch 1](../01-Part-I-Foundations/Chapter-01/README.md), `Book p. 5 | PDF p. 27`)

```mermaid
flowchart LR
    APP["Application Code (API)"] -->|"Primary Writes & Reads"| DB["Primary Database (System of Record)"]
    APP -->|"Fast Reads"| CACHE["Cache (e.g., Redis / Memcached)"]
    APP -->|"Full-Text Search"| SEARCH["Search Index (e.g., Elasticsearch)"]
    DB -->|"Async Log / CDC"| Q["Message Queue / Event Log"]
    Q --> SEARCH
    Q --> CACHE
    Q --> DW["Analytics / Data Warehouse"]
```

*Explanation:* Real-world applications stitch together specialized single-purpose stores into a **composite data system**. Your application owns the consistency, durability, and synchronization guarantees across the boundary — making the log/CDC path critical for preventing silent drift.

---

## 2. LSM-Tree Write & Read Path ([Ch 3](../01-Part-I-Foundations/Chapter-03/README.md), `Book pp. 76–79 | PDF pp. 98–101`)

```mermaid
flowchart LR
    W["Write (key, val)"] --> WAL["Append-Only WAL (Crash Safety)"]
    W --> MEM["Memtable (Sorted Tree in RAM)"]
    MEM -->|"Flush When Full"| L0["SSTable L0 (Immutable)"]
    L0 -->|"Compaction (STCS or LCS)"| L1["SSTable L1..Lk (Sorted, Merged)"]

    R["Read (key)"] --> MEM
    R --> BF["Bloom Filter (Skips Absent SSTables)"]
    BF -->|"Maybe Present"| IDX["Sparse Index + Binary Search"]
    IDX --> L0
    IDX --> L1
```

*Explanation:* LSM-trees convert random writes into sequential I/O: writes append to a WAL and insert into an in-memory sorted **memtable**, flushing periodically to immutable sorted **SSTables** merged by background compaction. Reads check memtable → Bloom filters (0% false negatives) → sparse indexes from newest to oldest segment.

---

## 3. B-Tree Page Structure & Crash Safety ([Ch 3](../01-Part-I-Foundations/Chapter-03/README.md), `Book pp. 80–82 | PDF pp. 102–104`)

```mermaid
flowchart TD
    WAL["Write-Ahead Log (WAL / Redo Log)"] -.->|"1. Record Mutation First"| ROOT["Root Page (4 KB, b ~ 500 keys)"]
    ROOT -->|"key < 200"| I1["Internal Page (Pointers + Ranges)"]
    ROOT -->|"key >= 200"| I2["Internal Page (Pointers + Ranges)"]
    I1 --> L1["Leaf Page (Values / Row Pointers)"]
    I1 --> L2["Leaf Page (Values / Row Pointers)"]
    I2 --> L3["Leaf Page (Values / Row Pointers)"]
```

*Explanation:* B-trees organize disk storage into fixed-size pages (typically 4 KB) updated in place. Every mutation is written to the **WAL** before modifying pages (and guarded by lightweight **latches**), preventing half-written splits and orphan pages after a crash. Depth stays at 3–4 levels (`500^4 × 4 KB = 256 TB`).

---

## 4. Schema Evolution & Unknown-Field Preservation ([Ch 4](../01-Part-I-Foundations/Chapter-04/README.md), `Book pp. 112, 130 | PDF pp. 134, 152`)

```mermaid
flowchart LR
    V2W["New App (v2)"] -->|"Write {id, name, tag_new}"| DB["Database Row"]
    DB -->|"Read (Old Code Ignores tag_new)"| V1["Old App (v1)"]
    V1 -->|"BAD: Rewrites {id, name} Only"| LOSS["tag_new Silently Lost! (Fig. 4-7)"]
    V1 -->|"GOOD: Preserves Unknown Bytes"| DB2["Database Row (tag_new Intact)"]
    DB2 -->|"Backward Compat Read"| V2R["New App (v2)"]
```

*Explanation:* During rolling upgrades, old and new code coexist. Old writers performing read-modify-write can silently strip newly added fields unless the encoding format and application preserve unknown fields (Figure 4-7).

---

## 5. Replication Topologies Compared ([Ch 5](../02-Part-II-Distributed-Data/Chapter-05/README.md), `Book pp. 152–183 | PDF pp. 174–205`)

```mermaid
flowchart LR
    subgraph SL["Single-Leader"]
        L1["Leader (All Writes)"] -->|"Sync / Async Log"| F1["Follower 1"]
        L1 -->|"Async Log"| F2["Follower 2"]
    end

    subgraph ML["Multi-Leader (Multi-DC)"]
        DC1["Leader DC-A"] <-->|"Async + Conflicts"| DC2["Leader DC-B"]
    end

    subgraph LL["Leaderless (Dynamo Quorum)"]
        CL["Client"] -->|"w=2 of n=3"| R1["Replica 1"]
        CL -->|"w=2 of n=3"| R2["Replica 2"]
        CL -.->|"Down / Slow"| R3["Replica 3"]
    end
```

*Explanation:* Single-leader eliminates write conflicts by funneling writes through one node. Multi-leader accepts writes in multiple DCs (or offline clients) and must resolve conflicts (CRDTs/OT). Leaderless replicas eliminate failover using parallel client quorum reads/writes (`w + r > n`) plus read repair and anti-entropy.

---

## 6. Partitioning, Secondary Indexes & Request Routing ([Ch 6](../02-Part-II-Distributed-Data/Chapter-06/README.md), `Book pp. 206–216 | PDF pp. 228–238`)

```mermaid
flowchart TD
    C["Client Query"] --> RT["Routing Tier / Partition-Aware Client"]
    ZK["ZooKeeper / Config Metadata"] -.->|"Partition Map"| RT
    RT -->|"Local Index: Scatter/Gather"| P1["Partition 1 (Data + Local Index)"]
    RT -->|"Local Index: Scatter/Gather"| P2["Partition 2 (Data + Local Index)"]
    RT -->|"Global Index: Targeted Lookup"| GI["Term-Partitioned Index Shard"]
    P1 -.->|"Async Term Update"| GI
    P2 -.->|"Async Term Update"| GI
```

*Explanation:* **Local (document-partitioned)** indexes keep writes fast inside one partition but require scatter/gather reads across all partitions (tail latency risk). **Global (term-partitioned)** indexes answer queries from one shard but need cross-partition (usually async) updates from data shards.

---

## 7. Isolation Levels & Anomaly Escalation Ladder ([Ch 7](../02-Part-II-Distributed-Data/Chapter-07/README.md), `Book pp. 233–266 | PDF pp. 255–288`)

```mermaid
flowchart LR
    RC["Read Committed (No Dirty R/W)"] --> SI["Snapshot Isolation / MVCC (No Read Skew)"]
    SI --> LU["Fix Lost Update (Atomic / FOR UPDATE / CAS)"]
    LU --> WS["Fix Write Skew / Phantoms (Constraints / Serial)"]
    WS --> SER["True Serializability"]
    SER --> S1["Serial Execution (1 Thread + RAM)"]
    SER --> S2["2PL / SS2PL (Pessimistic Locks)"]
    SER --> S3["SSI (Optimistic MVCC + Tripwires)"]
```

*Explanation:* Move up the isolation ladder only as high as your invariants demand: Read Committed blocks dirty reads/writes, Snapshot Isolation prevents read skew, and Serializability eliminates lost updates, write skew, and phantoms via single-threaded execution, pessimistic 2PL, or optimistic SSI.

---

## 8. Indistinguishable Network Timeout & Fencing Tokens ([Ch 8](../02-Part-II-Distributed-Data/Chapter-08/README.md), `Book pp. 278, 301–302 | PDF pp. 300, 323–324`)

```mermaid
sequenceDiagram
    participant C1 as "Client 1 (Old Lease)"
    participant LS as "Lock Service (Consensus)"
    participant ST as "Storage Server (Checks Token)"
    participant C2 as "Client 2 (New Lease)"

    C1->>LS: "Acquire Lock"
    LS-->>C1: "Token 33"
    Note over C1: "Process Pause (GC / VM Migration)"
    C2->>LS: "Acquire Lock (Lease Expired)"
    LS-->>C2: "Token 34"
    C2->>ST: "Write with Token 34"
    ST-->>C2: "OK (max_token = 34)"
    C1->>ST: "Write with Token 33"
    ST-->>C1: "REJECTED (Stale Token 33 < 34)"
```

*Explanation:* Because network silence and process pauses make leases unreliable, a monotonic **fencing token** issued by consensus must be checked and enforced by the **storage server itself** so zombie leaders can never overwrite newer state.

---

## 9. Two-Phase Commit (2PC) Blocking Window ([Ch 9](../02-Part-II-Distributed-Data/Chapter-09/README.md), `Book pp. 356–360 | PDF pp. 378–382`)

```mermaid
sequenceDiagram
    participant CO as "Coordinator"
    participant P1 as "Participant 1 (DB A)"
    participant P2 as "Participant 2 (DB B)"

    CO->>P1: "Phase 1: PREPARE"
    CO->>P2: "Phase 1: PREPARE"
    P1-->>CO: "YES (Point of No Return - Locks Held)"
    P2-->>CO: "YES (Point of No Return - Locks Held)"
    Note over CO: "COORDINATOR CRASHES HERE!"
    Note over P1,P2: "IN-DOUBT: Cannot Commit or Abort; Locks Blocked!"
    Note over CO: "Recovers from Durable WAL -> Sends COMMIT"
    CO->>P1: "Phase 2: COMMIT"
    CO->>P2: "Phase 2: COMMIT"
```

*Explanation:* Once participants vote `YES` in Phase 1, they give up the right to abort unilaterally. If the coordinator crashes before Phase 2, participants remain blocked holding locks until the coordinator recovers — the core weakness of blocking 2PC/XA protocols.

---

## 10. Dual Writes vs. Change Data Capture (CDC) ([Ch 11](../03-Part-III-Derived-Data/Chapter-11/README.md), `Book pp. 453–455 | PDF pp. 475–477`)

```mermaid
flowchart LR
    subgraph BAD["Anti-Pattern: Dual Writes (Fig. 11-4)"]
        A1["Client 1 (Sets X=A)"] --> DBB["DB (Order: A then B)"]
        A2["Client 2 (Sets X=B)"] --> DBB
        A1 --> IDXB["Search (Order: B then A - DIVERGED!)"]
        A2 --> IDXB
    end

    subgraph GOOD["Pattern: Single Leader + CDC (Fig. 11-5)"]
        C1["Client Writes"] --> SOR["System of Record (Single Order)"]
        SOR -->|"WAL / Binlog Stream"| LOG["Ordered Log (Kafka)"]
        LOG --> IDX["Search Index (Same Order)"]
        LOG --> CAC["Cache / Derived Views"]
    end
```

*Explanation:* Application-level dual writes behave like leaderless replication without conflict resolution, allowing concurrent updates to apply in opposite orders and silently diverge. Funneling writes through one system of record and streaming its log via CDC guarantees identical order across all derived stores.

---

## 11. State–Stream Duality & End-to-End Write Path ([Ch 11](../03-Part-III-Derived-Data/Chapter-11/README.md), [Ch 12.2](../03-Part-III-Derived-Data/Chapter-12/02-Unbundling-Databases.md), `Book pp. 460, 509–513`)

```mermaid
flowchart LR
    CMD["User Write / Command"] --> LOG["Immutable Event Log (Source of Truth)"]
    LOG -->|"Integrate / Replay"| SP["Stream Processor (Stateful Derivation)"]
    SP -->|"Eager Write Path"| MV["Derived View / Index (Meeting Point)"]
    MV -->|"SSE / WebSocket + Offset"| CL["Offline-Capable Client Store"]
    CL -->|"Unidirectional Reducer"| UI["Screen Pixels (Materialized View)"]
    Q["User Read Query"] -.->|"Lazy Read Path"| MV
```

*Explanation:* Combining Chapter 11's state–stream duality with Chapter 12's unbundled write/read path (Figure 12-1), immutable events flow continuously from the authoritative log through stream processors to derived indexes, across push connections with consumer offsets, straight into the user's client state and UI.

---

## 12. Multi-Partition Transfer Without 2PC ([Ch 12.3](../03-Part-III-Derived-Data/Chapter-12/03-Aiming-for-Correctness.md), `Book pp. 522–523 | PDF pp. 544–545`)

```mermaid
flowchart LR
    C["Client (UUID request_id = R)"] -->|"1. Atomic Single-Message Write"| RLOG["Request Log (Partitioned by R)"]
    RLOG --> SP["Deterministic Stream Processor"]
    SP -->|"2a. Debit A (Tag R)"| DLOG["Debit Log (Partitioned by A)"]
    SP -->|"2b. Credit B (Tag R)"| CLOG["Credit Log (Partitioned by B)"]
    DLOG --> PA["Account A Processor (Dedup by R)"]
    CLOG --> PB["Account B Processor (Dedup by R)"]
```

*Explanation:* Instead of running a blocking 2PC transaction across three partitions (`request_id`, payer `A`, payee `B`), the client supplies a unique `request_id = R`. An atomic single-partition append triggers deterministic fan-out; downstream per-account processors safely deduplicate retries using `R` — preserving strong **integrity** without distributed atomic commit.
