# 01 — Centralized vs. Distributed Architecture

> Visual reference comparing single-node, replicated, and partitioned topologies, the three classes of data-intensive systems (services, batch, stream), online vs. derived data architectures, and Twitter's fan-out pull vs. push patterns.
> Source convention: **`Book p. X | PDF p. Y`** (`PDF page = Book page + 22`).

---

## 1. Single-Node vs. Replicated vs. Partitioned Topology

**Reference:** `Book pp. 151–153, 199–202 | PDF pp. 173–175, 221–224` (Ch. 5, Fig. 5-1; Ch. 6, Fig. 6-1)

```mermaid
flowchart TB
    subgraph S1["Single-Node Architecture"]
        direction TB
        C1["Clients"] --> N1["Single DB Node\n(All Reads + Writes + Data)"]
    end

    subgraph S2["Replicated Architecture (Ch. 5)"]
        direction TB
        C2["Clients"] -->|"Writes"| L1["Leader\n(Full Dataset)"]
        C2 -->|"Reads"| F1["Follower 1\n(Full Copy)"]
        C2 -->|"Reads"| F2["Follower 2\n(Full Copy)"]
        L1 -->|"Replication Log"| F1
        L1 -->|"Replication Log"| F2
    end

    subgraph S3["Partitioned + Replicated (Ch. 6)"]
        direction TB
        C3["Clients"] --> R["Router / Client Lookup"]
        R --> P1["Node 1: P1 (L), P2 (F)"]
        R --> P2["Node 2: P2 (L), P3 (F)"]
        R --> P3["Node 3: P3 (L), P1 (F)"]
    end
```

### Step-by-Step Explanation
1. **Single-node architecture:** One machine handles all reads, writes, and storage. Simple and naturally provides strong consistency, but bounded by one machine's CPU, RAM, disk, and single-point-of-failure risk.
2. **Replicated architecture:** Full copies of the dataset live on multiple machines. A leader serializes writes and streams changes to followers, enabling higher read throughput, geographic proximity, and failover resilience.
3. **Partitioned + replicated architecture:** When data or write throughput exceeds one machine, the dataset is split into partitions (`P1`, `P2`, `P3`). Each node leads some partitions (`L`) and follows others (`F`), eliminating any single write bottleneck while preserving fault tolerance.

**Key Takeaway:** Replication solves *availability, latency, and read scaling*; partitioning solves *dataset size and write scaling*. Production systems almost always combine both.
- Chapter links: [Chapter 5 — Leaders and Followers](../02-Part-II-Distributed-Data/Chapter-05/01-Leaders-and-Followers.md) · [Chapter 6 — Partitioning and Replication](../02-Part-II-Distributed-Data/Chapter-06/01-Partitioning-and-Replication.md)

---

## 2. Composite Data System Architecture

**Reference:** `Book pp. 4–6 | PDF pp. 26–28` (Ch. 1, Fig. 1-1)

```mermaid
flowchart LR
    Client["Client Application"]
    subgraph API["Unified Application API Boundary"]
        direction LR
        App["Application Code"]
        Primary["Primary Database\n(System of Record)"]
        Cache["Cache\n(Fast Reads)"]
        Search["Search Index\n(Full-Text)"]
        Queue["Message Queue\n(Async Tasks)"]
        Worker["Background Worker"]

        App -->|"Read / Write"| Primary
        App -->|"Lookup / Fill"| Cache
        App -->|"Query"| Search
        App -->|"Enqueue Task"| Queue
        Primary -.->|"Update Index / Cache"| Search
        Primary -.->|"Invalidate / Refresh"| Cache
        Queue --> Worker
    end
    Client -->|"Requests"| App
    Worker -->|"Email / Notifications"| Client
```

### Step-by-Step Explanation
1. **Single unified API:** Clients interact with one application contract without knowing that multiple specialized tools operate behind it.
2. **Specialized components:** The primary database stores authoritative state, the cache accelerates hot reads, the search index powers keyword lookups, and the message queue decouples slow work.
3. **Data synchronization:** Application code (or change capture in Part III) keeps the cache and search index synchronized with the primary database while workers process queued jobs asynchronously.

**Key Takeaway:** Most modern applications are *composite data systems* stitched together from single-purpose tools—meaning application designers inherit distributed consistency responsibilities.
- Chapter link: [Chapter 1 — Thinking About Data Systems](../01-Part-I-Foundations/Chapter-01/01-Thinking-About-Data-Systems.md)

---

## 3. Services vs. Batch vs. Stream Processing

**Reference:** `Book pp. 1, 385–388, 389–390, 439–440 | PDF pp. 23, 407–410, 411–412, 461–462` (Part III Intro; Ch. 10; Ch. 11)

```mermaid
flowchart TB
    subgraph SVC["Online Systems (Services)"]
        direction LR
        Req["Client Request"] --> Svc["Service / API"] --> Resp["Response\n(Latency: ms)"]
    end

    subgraph BATCH["Batch Processing (Offline)"]
        direction LR
        BigIn["Bounded Input\n(Files / Logs)"] --> Job["Batch Job\n(MapReduce / Spark)"] --> BigOut["Output Dataset\n(Latency: min to days)"]
    end

    subgraph STREAM["Stream Processing (Near-Real-Time)"]
        direction LR
        Ev["Unbounded Events"] --> SP["Stream Processor\n(Flink / Samza / Kafka Streams)"] --> Out["Live Derived State\n(Latency: ms to sec)"]
    end
```

### Step-by-Step Explanation
1. **Services (online):** Wait for a request from a client and try to send a response as quickly as possible. Primary performance metric is **response time (tail latency)** and availability.
2. **Batch processing (offline):** Consumes a large, *bounded* set of input data and runs a job that eventually produces output. Primary metric is **throughput** (time to process a huge volume).
3. **Stream processing (near-real-time):** Operates continuously on *unbounded* event streams shortly after events happen, occupying the middle ground between online request/response and offline batch jobs.

**Key Takeaway:** Choose the paradigm by data boundedness and latency target—services optimize *response latency*, batch optimizes *throughput*, and stream processing delivers *low-latency continuous derivation*.
- Chapter links: [Chapter 1 — Scalability](../01-Part-I-Foundations/Chapter-01/03-Scalability.md) · [Chapter 10 — MapReduce](../03-Part-III-Derived-Data/Chapter-10/02-MapReduce-and-Distributed-Filesystems.md) · [Chapter 11 — Transmitting Event Streams](../03-Part-III-Derived-Data/Chapter-11/01-Transmitting-Event-Streams.md)

---

## 4. Systems of Record vs. Derived Data Architecture

**Reference:** `Book pp. 385–387 | PDF pp. 407–409` (Part III Introduction)

```mermaid
flowchart LR
    Write["User Write"] --> SoR["System of Record\n(Source of Truth,\nNormalized, No Duplicates)"]
    SoR -->|"ETL / CDC / Event Log"| Batch["Batch & Stream Pipelines"]
    Batch --> Cache["Derived: Cache"]
    Batch --> Index["Derived: Search Index"]
    Batch --> OLAP["Derived: Data Warehouse"]
    Batch --> Recs["Derived: ML / Recommendations"]
```

### Step-by-Step Explanation
1. **System of record (source of truth):** Holds the authoritative version of each fact, typically normalized so every fact lives in exactly one place. If a conflict arises, this store wins.
2. **Derivation pipeline:** Change Data Capture (CDC), event logs, or periodic batch exports read immutable facts out of the system of record without blocking live writes.
3. **Derived data systems:** Caches, search indexes, analytical warehouses, and materialized views are all *redundant views* computed from the source of truth. If lost or corrupted, they can be rebuilt from scratch.

**Key Takeaway:** Separating *authoritative storage* from *derived views* lets each downstream system optimize its own index, layout, and query model without corrupting the source of truth.
- Chapter links: [Part Introductions Summary](../04-Appendix-and-References/01-Part-Introductions-Summary.md) · [Chapter 12 — Data Integration](../03-Part-III-Derived-Data/Chapter-12/01-Data-Integration.md)

---

## 5. Twitter Fan-Out: Pull (Read) vs. Push (Write)

**Reference:** `Book pp. 11–13 | PDF pp. 33–35` (Ch. 1, Fig. 1-2 & Fig. 1-3)

```mermaid
flowchart TB
    subgraph PULL["Approach 1: Fan-Out on Read (Pull — Fig. 1-2)"]
        direction LR
        PUser["Author Tweets\n(4.6k/s avg)"] --> PTweet["Insert into\ntweets table"]
        PReader["User Opens\nHome Timeline\n(300k/s)"] --> PJoin["Query follows +\nSELECT tweets\nORDER BY time"]
        PTweet --> PJoin
        PFollow["follows table"] --> PJoin
    end

    subgraph PUSH["Approach 2: Fan-Out on Write (Push — Fig. 1-3)"]
        direction LR
        WUser["Author Tweets\n(4.6k/s avg)"] --> WFan["Look up followers\n& push tweet ID"]
        WFan --> WBox1["Follower 1\nTimeline Cache"]
        WFan --> WBox2["Follower 2\nTimeline Cache"]
        WFan --> WBoxN["Follower N\nTimeline Cache"]
        WReader["User Opens\nHome Timeline\n(300k/s)"] -->|"O(1) Cache Read"| WBox1
    end
```

### Step-by-Step Explanation
1. **Fan-out on read (pull):** Posting a tweet is a single write into a global `tweets` table. Loading a home timeline queries all followed accounts, fetches their recent tweets, and merges/sorts them—very expensive at 300k reads/sec.
2. **Fan-out on write (push):** Each user has a precomputed home timeline cache (like a mailbox). Posting a tweet inserts the tweet ID into every follower's cache, turning timeline reads into fast single lookups.
3. **Hybrid solution (real Twitter):** Pushing a celebrity tweet to 30M+ followers creates a write spike (tail latency). Twitter therefore uses **push** for normal accounts and **pull** for celebrity accounts, merging the celebrity tweets at read time.

**Key Takeaway:** Scalability is driven by *load parameters* (here, read-to-write ratio and max followers per user), not vague user counts. Shift work to whichever side of the ratio is cheaper.
- Chapter link: [Chapter 1 — Scalability](../01-Part-I-Foundations/Chapter-01/03-Scalability.md)
