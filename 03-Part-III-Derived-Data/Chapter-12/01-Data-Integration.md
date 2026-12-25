# 12.1 Data Integration

> **Book pp. 489–498 | PDF pp. 511–520**
> Covers the Chapter 12 opening, *Combining Specialized Tools by Deriving Data*, and *Batch and Stream Processing*.

---

## 1. Why Data Integration Is Inevitable

Every database or storage engine makes structural trade-offs (`Book p. 490 | PDF p. 512`):
- **Storage engines (Ch. 3):** log-structured storage vs. B-trees vs. column-oriented storage.
- **Replication (Ch. 5):** single-leader vs. multi-leader vs. leaderless.

Trying to build one monolithic tool that excels at every access pattern almost guarantees a poor implementation. Even "general-purpose" databases optimize for a specific usage pattern (`Book p. 490 | PDF p. 512`). Therefore, real organizations face two distinct challenges:
1. Mapping each workload to the tool that fits it best (reading past vendor marketing).
2. **Integrating multiple specialized tools** when the same underlying data must serve diverse access patterns.

Examples of derived copies across an organization (`Book pp. 490–491 | PDF pp. 512–513`):
- OLTP database (system of record) + full-text search index (e.g., Elasticsearch/Lucene — PostgreSQL full-text search may suffice for simple cases, but specialized retrieval tools shine at scale and relevance tuning, while search indexes are poor durable systems of record).
- Analytics data warehouses, batch processing pipelines, and stream processors.
- Caches and denormalized UI read models.
- Machine learning, classification, ranking, and recommendation pipelines.
- Notification services triggered by data changes.

> **Book insight:** Kleppmann pushes back on claims like *"99% of people only need X"* — such remarks reflect the speaker's experience, not the breadth of real requirements. The need for data integration often only becomes visible when zooming out to **organization-wide dataflows** (`Book p. 491 | PDF p. 513`).

---

## 2. Combining Specialized Tools by Deriving Data

### 2.1 Reasoning About Dataflows

When copies of data live in multiple systems, you must explicitly answer (`Book p. 491 | PDF p. 513`):
- **Where is data written first?** (the system of record / single source of truth)
- **Which representations are derived from which sources?**
- **How are changes propagated in the right order and format?**

#### Anti-pattern: Dual Writes
Allowing the application to write directly to both the database and the search index allows concurrent clients to interleave conflicting writes in **different orders** on the two stores (as in Ch. 11, Figure 11-4). Neither store is in charge of ordering, so they diverge **permanently** (`Book p. 491 | PDF p. 513`).

#### Pattern: Single Ordered Input + Derived Systems
Funnel all user writes through **one system that decides write order** (via Change Data Capture from a DB, or an event-sourcing log). All derived stores consume that ordered log in the exact same sequence (`Book pp. 491–492 | PDF pp. 513–514`). This is an application of **state machine replication / total order broadcast** (Ch. 9, `Book p. 348`).

```mermaid
flowchart LR
    C1["Client Writes"] --> SOR["System of Record (Orders All Writes)"]
    SOR -->|"Ordered Log (CDC or Event Sourcing)"| LOG["Durable Event Log"]
    LOG --> IDX["Search Index (Derived)"]
    LOG --> CACHE["Cache / Denormalized View (Derived)"]
    LOG --> DW["Data Warehouse / Analytics (Derived)"]
    LOG --> ML["ML / Recommendation Pipeline (Derived)"]
    LOG --> NOTIF["Notification Service (Derived)"]
```

*Explanation:* Every write enters through a single authority that establishes a total order. Downstream systems deterministically and idempotently derive their own specialized views from the log, eliminating dual-write divergence.

> **Additional note (beyond book wording):** The principle matters more than the mechanism: whether the ordered log comes from database CDC (e.g., Debezium reading Postgres WAL) or an explicit event-sourcing topic (e.g., Kafka), there is only **one** ordering authority.

---

### 2.2 Derived Data vs. Distributed Transactions

Both approaches solve the same abstract goal — keeping multiple data systems consistent — using different mechanisms (`Book p. 492 | PDF p. 514`):

| Dimension | Distributed Transactions (2PC / XA) | Log-Based Derived Data (CDC / Event Sourcing) |
| :--- | :--- | :--- |
| **Write ordering** | Locks for mutual exclusion (2PL, `Book p. 257`) | Ordered event log (`Book p. 491`) |
| **Exactly-once effect** | Atomic commit (2PC, `Book p. 354`) | Deterministic retry + idempotent consumers (`Book p. 478`) |
| **Timing guarantee** | Usually linearizable; implies read-your-own-writes (`Book pp. 162, 324`) | Usually asynchronous; stale reads possible by default |
| **Fault tolerance & perf** | XA has poor fault tolerance & performance (`Book p. 360`); amplifies failures | Local fault containment; lagging consumers buffered by log |
| **Heterogeneous adoption** | Hard to standardize across diverse storage tools | Simple, widely supported via logs and consumers |

Kleppmann's position (`Book p. 492 | PDF p. 514`): XA is too flawed for general heterogeneous integration, and a widely adopted replacement is unlikely soon. Thus **log-based derived data** is the most promising path — *provided* we don't dismiss users with *"eventual consistency is inevitable, suck it up"*, and instead build stronger guarantees on top (explored in Section 12.3, `Book p. 515`).

---

### 2.3 The Limits of Total Ordering

Total order broadcast is feasible when all events fit through a single leader node (as in single-leader replicated databases). It breaks down as systems scale (`Book p. 493 | PDF p. 515`):

1. **Throughput exceeds one node:** You must partition the log (`Book p. 446`); the relative order of events across **different partitions** becomes ambiguous.
2. **Multiple geographic datacenters:** Network latency forces asynchronous multi-leader replication (`Book p. 168`), leaving events from different regions unordered relative to each other.
3. **Microservices with independent state:** When each service owns its private durable datastore (`Book p. 131`), events originating in different services have no global order.
4. **Offline-capable clients:** Clients update local state optimistically before contacting the server (`Book p. 170`), so clients and servers observe events in different orders.

> **Theoretical grounding (`Book p. 493 | PDF p. 515`):** Deciding a total order is **total order broadcast**, which is equivalent to **consensus** (Ch. 9, `Book p. 366`). Standard consensus algorithms assume one node can process the whole event stream; designing horizontally scalable, geo-distributed consensus remains an open research problem.

---

### 2.4 Ordering Events to Capture Causality

When events are **concurrent** (no causal link), arbitrary ordering is fine. When events affect the **same object ID**, route them to the same partition for total ordering (`Book pp. 493–494 | PDF pp. 515–516`).

**Subtle cross-object causality — The Unfriend & Message Example (`Book p. 494 | PDF p. 516`):**
1. Alice and Bob break up.
2. Alice **unfriends** Bob (written to the friendship store).
3. Alice **posts a rude message** about Bob to her remaining friends (written to the messages store).
4. If the notification service processes the `message_sent` event *before* the `unfriend` event (because friendship and messages have separate logs/partitions with no cross-stream causal link), **Bob receives a notification for the rude message** — a serious correctness/UX violation!

This is fundamentally a **time-dependent stream join** between messages and the friend list (`Book p. 475`).

```mermaid
sequenceDiagram
    participant Alice
    participant Friends as "Friendship Store / Log"
    participant Msgs as "Message Store / Log"
    participant Notif as "Notification Service"
    participant Bob as "Bob (Ex-Partner)"

    Alice->>Friends: "1. Unfriend Bob"
    Alice->>Msgs: "2. Post message to friends"
    Msgs-->>Notif: "message_sent arrives FIRST (race!)"
    Notif->>Friends: "Checks stale friend list (Bob still present!)"
    Notif->>Bob: "BUG: Sends rude message notification!"
    Friends-->>Notif: "unfriend arrives TOO LATE"
```

*Explanation:* Without capturing the causal link between the unfriend operation and the message post, the two events race across independent logs. An external side effect (sending a notification) cannot be undone later by a conflict-resolution algorithm.

**Three starting points proposed in the book (`Book p. 494 | PDF p. 516`):**
1. **Logical timestamps (Lamport / sequence numbers, `Book p. 343`):** Provide total order without synchronous coordination, though recipients must buffer/handle out-of-order delivery and carry extra metadata.
2. **Causal event references (logging observed state):** Record a unique event ID for the state the user saw before acting; later events reference that ID to explicitly encode the causal dependency (revisited in *"Reads are events too"*, `Book p. 513`).
3. **Conflict resolution algorithms (`Book p. 174`):** Converge state despite out-of-order events, **but do NOT prevent irreversible external side effects** like emailing or pushing a notification to a user.

---

## 3. Batch and Stream Processing

Data integration ensures data reaches *every destination in the right form* — consuming, transforming, joining, filtering, aggregating, training models, and writing outputs (`Book p. 494 | PDF p. 516`).

- Both batch and stream outputs are **derived datasets** (search indexes, materialized views, recommendations, aggregates; `Book pp. 411, 465`).
- The core difference is **bounded vs. unbounded input**: stream processors run on unbounded data of unknown end; batch processors run on fixed-size inputs.
- **The boundary is blurring (`Book p. 495 | PDF p. 517`):** Apache Spark simulates streams via microbatches on a batch engine; Apache Flink treats batch jobs as finite streams on a stream engine. Trade-offs remain — e.g., microbatching can perform poorly on hopping or sliding windows (`Book p. 495 | PDF p. 517`).

---

### 3.1 Maintaining Derived State

Batch processing has a **functional flavor** (`Book p. 495 | PDF p. 517`):
- Pure, deterministic functions whose output depends solely on their input.
- No hidden side effects; explicit append-only outputs; immutable inputs.
- Stream processing extends these operators with **managed, fault-tolerant state** (`Book p. 478`).

Determinism enables fault tolerance (idempotence, `Book p. 478`) and simplifies reasoning about org-wide dataflows.

**Why asynchronous derived views beat synchronous updates (`Book p. 495 | PDF p. 517`):**
- Traditional RDBMS secondary indexes are updated **synchronously** inside a transaction.
- Across distributed systems, synchronous updates require distributed transactions — if any target fails, the write aborts, amplifying local failures.
- **Asynchronous event-log propagation** isolates faults locally and stays available.
- Secondary indexes frequently cross partition boundaries (`Book p. 206`): term-partitioned indexes need multi-partition writes, while document-partitioned indexes need scatter-gather reads. Asynchronous maintenance is the most reliable and scalable pattern.

---

### 3.2 Reprocessing Data for Application Evolution

Batch and stream processing complement each other (`Book p. 496 | PDF p. 518`):
- **Stream processing:** rapidly reflects *recent* changes in derived views.
- **Batch processing:** reprocesses *large historical datasets* to build *new* derived views when requirements change.

Without historical reprocessing, schema evolution is restricted to additive tweaks (optional fields, new record types) — whether using schema-on-write or schema-on-read (`Book p. 39`). With reprocessing, you can transform historical data into an **entirely different data model** (`Book p. 496 | PDF p. 518`).

> **Sidebar — Schema Migrations on Railways (`Book p. 496 | PDF p. 518`):** In 19th-century England, competing railways adopted incompatible track gauges. After Parliament standardized the gauge in 1846, operators could not shut down the network to rebuild all tracks overnight. Instead, they laid **dual/mixed gauge** (a third rail) so old and new trains ran side by side during a gradual transition. Nonstandard legacy gauges still survive today (e.g., San Francisco's BART).

**Safe gradual evolution pattern (`Book pp. 496–497 | PDF pp. 518–519`):**
1. Keep the **old schema/view** serving existing traffic.
2. Run a batch/reprocessing job to derive the **new schema/view** alongside it from the same immutable source log.
3. Gradually shift users to the new view, testing and debugging against live traffic.
4. Once confident, remove the old view.
5. Because **every step is reversible**, the risk of irreversible damage drops sharply — enabling teams to **evolve faster and more safely**.

---

### 3.3 The Lambda Architecture

Proposed by Nathan Marz (`Book p. 497 | PDF p. 519`), the **Lambda Architecture** stores immutable events in an append-only store (event-sourcing style, `Book p. 457`) and maintains read views with **two parallel systems**:

```mermaid
flowchart LR
    EV["Immutable Event Log"] --> BATCH["Batch Layer (e.g., MapReduce) - Exact, High Latency"]
    EV --> STREAM["Speed / Stream Layer (e.g., Storm) - Approximate, Low Latency"]
    BATCH --> BV["Batch Views"]
    STREAM --> SV["Real-Time Views"]
    BV --> MERGE["Query Merge Layer"]
    SV --> MERGE
    MERGE --> Q["Client Query Results"]
```

*Explanation:* Incoming events feed both a slow, exact batch pipeline and a fast, approximate stream pipeline. Queries must merge outputs from both layers to combine historical accuracy with recent freshness.

**Three practical flaws highlighted by Kleppmann (`Book pp. 497–498 | PDF pp. 519–520`):**
1. **Duplicate logic & operational burden:** Implementing the same business logic in both a batch framework and a stream framework is expensive and error-prone (even with abstraction layers like Twitter's Summingbird). Running, debugging, and tuning two separate distributed stacks doubles ops overhead.
2. **Hard query merging:** Merging batch and stream outputs is easy for simple additive/tumbling-window counts, but **very difficult** for joins, sessionization, or outputs not structured as time series.
3. **Incremental batch complexity:** Reprocessing the *entire* history every cycle becomes prohibitively expensive, forcing hourly/incremental batches — which reintroduces **straggler events and cross-window boundary issues** (`Book p. 468`), undermining the simplicity promise of the batch layer.

---

### 3.4 Unifying Batch and Stream Processing (and Kappa Context)

Rather than running two separate frameworks, **unify batch (historical replay) and stream (live events) inside one engine** (`Book p. 498 | PDF p. 520`).

> **Terminology clarification (`Book p. 498 | PDF p. 520`):** DDIA discusses this unified approach directly (citing Jay Kreps's critiques of Lambda) without using the label **"Kappa Architecture"** in the main body prose. In industry literature, **Kappa Architecture** (coined by Jay Kreps) is the standard name for this exact single-engine, log-replay architecture.

**Three technical prerequisites for a unified engine (`Book p. 498 | PDF p. 520`):**
1. **Replay historical events through the same engine** — e.g., long-retention log-based brokers (`Book p. 451`), or stream processors reading directly from HDFS/object storage.
2. **Exactly-once semantics** — discard partial outputs of failed tasks so replays produce clean results without duplication (`Book p. 476`).
3. **Event-time windowing (not processing-time windowing)** — ensures historical reprocessing and live streaming produce identical windows (`Book p. 468`).

Examples cited: **Apache Beam** (unified API executed on **Apache Flink** or **Google Cloud Dataflow**).

```mermaid
flowchart LR
    LOG["Durable Replayable Log (Kafka / Object Store)"] -->|"Job v1 (Live Events)"| S1["Unified Stream Engine (v1)"]
    LOG -->|"Job v2 (Replay History + Live)"| S2["Unified Stream Engine (v2)"]
    S1 --> V1["View v1 (Serving)"]
    S2 --> V2["View v2 (Rebuilding / Cutover)"]
    V1 --> Q["Query Layer (Swap v1 to v2)"]
    V2 -.->|"Cutover when caught up"| Q
```

*Explanation:* Instead of maintaining separate batch and stream codebases, schema/logic upgrades run a new version of the *same* streaming job from the beginning of the replayable log. When View v2 catches up, traffic cuts over and View v1 is retired.

---

## 4. Key Takeaways from Section 12.1

- Organization-wide systems need **multiple specialized tools**; keeping them in sync via **dual writes** fails under concurrency and partial failures.
- **Single-input ordered logs + deterministic, idempotent consumers** replace fragile heterogeneous 2PC/XA transactions for most integration cases.
- **Total ordering hits fundamental walls** at partitioning, multi-DC, microservice, and offline-client boundaries — making **explicit causality tracking** essential for subtle cross-object invariants.
- **Immutability + reprocessing** turns risky migrations into safe, reversible side-by-side cutovers (the railway dual-gauge lesson).
- **Unified batch/stream processing** eliminates Lambda's dual-codebase and merge tax — provided you have replayable history, exactly-once semantics, and event-time windowing.
