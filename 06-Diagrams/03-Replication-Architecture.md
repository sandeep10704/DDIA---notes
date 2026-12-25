# 03 — Replication Architecture

> Visual reference for single-leader replication (sync/async), failover & split-brain, replication lag anomalies, multi-leader topologies & conflict resolution, and leaderless Dynamo-style quorums with version vectors.
> Source convention: **`Book p. X | PDF p. Y`** (`PDF page = Book page + 22`).

---

## 1. Single-Leader Replication (Semi-Synchronous)

**Reference:** `Book pp. 152–155 | PDF pp. 174–177` (Ch. 5, Fig. 5-1 & Fig. 5-2)

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant F1 as Follower 1 (Sync)
    participant F2 as Follower 2 (Async)

    C->>L: Write (SET x = 42)
    L->>L: Commit locally
    L->>F1: Replicate x = 42
    L->>F2: Replicate x = 42
    F1-->>L: ACK (Durable)
    L-->>C: OK (Wait only for Sync F1)
    Note over F2: Still lags behind briefly
    F2-->>L: ACK (Later)
```

### Step-by-Step Explanation
1. **Leader handles writes:** All writes go to the single leader, which appends them to its local storage and replication log in a total order.
2. **Synchronous follower (`F1`):** Leader blocks the client response until `F1` confirms durability, guaranteeing an up-to-date backup if the leader dies.
3. **Asynchronous follower (`F2`):** Leader does not wait for `F2`. Making *all* followers synchronous would halt all writes if any single follower crashed or stalled.

**Key Takeaway:** Pure synchronous replication sacrifices availability; pure async risks losing committed writes on failover. Real systems commonly use **semi-synchronous** replication (1 sync follower, rest async).
- Chapter link: [Chapter 5 — Leaders and Followers](../02-Part-II-Distributed-Data/Chapter-05/01-Leaders-and-Followers.md)

---

## 2. Leader Failover and Split-Brain

**Reference:** `Book pp. 156–158 | PDF pp. 178–180` (Ch. 5, Failover)

```mermaid
flowchart TB
    L1["Old Leader (L1)\n(GC Pause / Network Partition)"]
    F1["Follower (F1)\nPromoted to New Leader"]
    C1["Client A"]
    C2["Client B"]
    MON["Failover Detector\n(Timeout Expired!)"]

    L1 -.->|"Heartbeat Missed"| MON
    MON -->|"Elect New Leader"| F1
    C1 -->|"Still Believes L1 Is Leader"| L1
    C2 -->|"Writes to New Leader F1"| F1
    L1 x--x|"Conflicting Writes!\n(Split Brain)"| F1
```

### Step-by-Step Explanation
1. **Failure detection:** Because nodes cannot distinguish a crash from a slow network or GC pause, failover relies on a timeout—risking unnecessary failovers during temporary stalls.
2. **New leader election:** The cluster promotes the follower with the most up-to-date replication log (consensus problem).
3. **Split-brain hazard:** If the old leader `L1` wakes up still believing it is leader, both `L1` and `F1` accept writes concurrently—silently diverging or losing data.
4. **Mitigation:** Use **fencing tokens** (Ch. 8) or STONITH ("Shoot The Other Node In The Head") to force old leaders to stand down.

**Key Takeaway:** Automated failover is fraught with edge cases (discarded async writes, split-brain, cascading timeouts); some teams prefer manual failover to avoid compounding partial failures.
- Chapter link: [Chapter 5 — Leaders and Followers](../02-Part-II-Distributed-Data/Chapter-05/01-Leaders-and-Followers.md)

---

## 3. Replication Lag Anomalies

**Reference:** `Book pp. 162–167 | PDF pp. 184–189` (Ch. 5, Fig. 5-3, Fig. 5-4, Fig. 5-5)

```mermaid
sequenceDiagram
    participant U as User (1234 / Observer)
    participant L as Leader
    participant F1 as Follower 1 (Up-to-date)
    participant F2 as Follower 2 (Lagging)

    Note over U,F2: 1. Read-Your-Writes Violation (Fig. 5-3)
    U->>L: POST comment
    L-->>U: OK
    U->>F2: Refresh comments
    F2-->>U: Comment missing!

    Note over U,F2: 2. Monotonic Reads Violation (Fig. 5-4)
    U->>F1: Read (t1)
    F1-->>U: Sees new comment
    U->>F2: Refresh (t2)
    F2-->>U: Comment vanishes (time goes backward)!

    Note over U,F2: 3. Consistent Prefix Violation (Fig. 5-5)
    F2-->>U: Shows Mrs. Cake's answer BEFORE Mr. Poons's question!
```

### Step-by-Step Explanation
1. **Read-your-writes (read-after-write):** A user who submits a write must always see their own change on refresh. Fix by reading the user's own editable data from the leader (or tracking a recent write timestamp).
2. **Monotonic reads:** A user should never see time move backward (seeing a newer state, then an older state on reload). Fix by pinning each user's reads to the same replica (e.g., hash of user ID).
3. **Consistent prefix reads:** If a sequence of writes happens in causal order (question → answer), observers must see them in that order. Occurs when partitioned replicas apply changes at different speeds; fix by placing causally related writes in the same partition or using causal tracking.

**Key Takeaway:** Eventual consistency leaves users bewildered when replicas lag. Enforce targeted client-facing guarantees (**read-your-writes**, **monotonic reads**, **consistent prefix**) without paying for full linearizability.
- Chapter link: [Chapter 5 — Problems with Replication Lag](../02-Part-II-Distributed-Data/Chapter-05/02-Problems-with-Replication-Lag.md)

---

## 4. Multi-Leader Topologies & Write Conflicts

**Reference:** `Book pp. 168–177 | PDF pp. 190–199` (Ch. 5, Fig. 5-6, Fig. 5-7, Fig. 5-8, Fig. 5-9)

```mermaid
flowchart TB
    subgraph CIRC["Circular Topology"]
        direction LR
        C1["L1"] --> C2["L2"] --> C3["L3"] --> C1
    end

    subgraph STAR["Star / Tree Topology"]
        direction TB
        S1["Root L1"] --> S2["L2"]
        S1 --> S3["L3"]
        S1 --> S4["L4"]
    end

    subgraph ALL["All-to-All Topology"]
        direction LR
        A1["L1"] <--> A2["L2"]
        A2 <--> A3["L3"]
        A1 <--> A3
    end
```

### Step-by-Step Explanation
1. **Circular topology:** Each leader forwards writes to one neighbor. A single failed node breaks replication for the whole ring until repaired.
2. **Star (tree) topology:** One root forwards writes to all other leaders. Avoids cycles but makes the root a single point of failure (note: unrelated to the OLAP star schema in Ch. 3).
3. **All-to-all topology:** Every leader sends writes directly to every other leader. Most fault-tolerant, but different network speeds can deliver dependent writes out of order (e.g., `UPDATE` arriving before `INSERT`, Fig. 5-9).
4. **Conflict resolution:** Because concurrent writes succeed independently on different leaders (Fig. 5-7), systems must resolve conflicts via **avoidance** (sticky routing to one DC), **convergent structures** (CRDTs, merge functions), **Last Write Wins (LWW)** (risks data loss!), or **custom app logic** on read/write.

**Key Takeaway:** Multi-leader replication reduces WAN write latency and improves datacenter outage tolerance, but introduces **asynchronous write conflicts** and **causal reordering** hazards.
- Chapter link: [Chapter 5 — Multi-Leader Replication](../02-Part-II-Distributed-Data/Chapter-05/03-Multi-Leader-Replication.md)

---

## 5. Leaderless Quorums, Sloppy Quorums & Version Vectors

**Reference:** `Book pp. 177–187 | PDF pp. 199–209` (Ch. 5, Fig. 5-10, Fig. 5-11, Fig. 5-12)

```mermaid
flowchart LR
    subgraph QUORUM["Strict Quorum (n=5, w=3, r=3 -> w+r > n)"]
        direction TB
        W["Write (v7)"] --> N1["Node 1 (v7)"]
        W --> N2["Node 2 (v7)"]
        W --> N3["Node 3 (v7)\n(Overlap!)"]
        R["Read (r=3)"] --> N3
        R --> N4["Node 4 (v6)"]
        R --> N5["Node 5 (v6)"]
    end

    subgraph SLOPPY["Sloppy Quorum & Hinted Handoff"]
        direction TB
        Client["Client Write"] --> Temp["Temp Neighbor Node\n(Stores Hint for Home Node)"]
        Temp -.->|"Handoff When Home\nNode Recovers"| Home["Home Node"]
    end

    subgraph VV["Version Vectors (Concurrency)"]
        direction TB
        S1["Node 1: (1, A)"]
        S2["Node 2: (1, B)"]
        S1 --> M["Merged Siblings:\n{A, B} with Version Vector"]
        S2 --> M
    end
```

### Step-by-Step Explanation
1. **Strict quorum (`w + r > n`):** Writing to `w` of `n` replicas and reading from `r` guarantees at least one overlapping node holding the latest write (here `Node 3`). Clients also perform **read repair** on stale replicas, backed by **anti-entropy** background sync.
2. **Sloppy quorum & hinted handoff:** During a network partition, if fewer than `w` *home* nodes are reachable, writes are temporarily stored on healthy non-home nodes with a "hint." Once home nodes return, the hints are handed off. Availability stays high, but `w + r > n` no longer guarantees seeing the latest write.
3. **Version vectors:** Each replica tracks a version counter per replica (collected by clients as a **version vector**). Comparing version vectors distinguishes causal overwrites (`A -> B`) from truly concurrent writes (**siblings**), preventing silent data loss unlike LWW.

**Key Takeaway:** Leaderless Dynamo-style systems trade linearizability and leader coordination for high availability and write tolerance—relying on quorums, repair loops, and version vectors to converge.
- Chapter link: [Chapter 5 — Leaderless Replication](../02-Part-II-Distributed-Data/Chapter-05/04-Leaderless-Replication.md)
