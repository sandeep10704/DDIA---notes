# 12.2 Unbundling Databases

> **Book pp. 499–515 | PDF pp. 521–537**
> Covers *Composing Data Storage Technologies*, *Designing Applications Around Dataflow*, and *Observing Derived State*.

---

## 1. The Unix vs. Relational Database Tradition

Abstractly, **databases, Hadoop, and operating systems** all perform the same core job: storing data and letting you process/query it ("information management systems", `Book p. 499 | PDF p. 521`). Hadoop is often described as a *distributed Unix*.

Since the early 1970s, two design philosophies have competed:
- **Unix:** low-level hardware abstraction, byte-sequence files, small composable tools chained via pipes.
- **RDBMS:** high-level declarative abstraction (SQL, transactions, query optimizer, secondary indexes, concurrency control, crash recovery).

NoSQL echoed Unix's lower-level philosophy for distributed OLTP (`Book p. 499 | PDF p. 521`). Chapter 12 argues for **composing** data tools using the Unix spirit — *unbundling* the features historically trapped inside a single database.

---

## 2. Composing Data Storage Technologies

Many built-in database features are actually **derived data systems** (`Book pp. 499–500 | PDF pp. 521–522`):
- Secondary indexes (`Book p. 85`)
- Materialized views (`Book p. 101`)
- Replication logs (`Book p. 158`)
- Full-text search indexes (`Book p. 88`)

### 2.1 Creating an Index

What happens when you execute `CREATE INDEX` in a relational database (`Book p. 500 | PDF p. 522`)?
1. Scan a **consistent snapshot** of the table.
2. Extract and sort the indexed field values.
3. Write the new index structure.
4. Process the **backlog of writes** that happened since the snapshot.
5. Continue applying new transactions as they arrive.

This is the **exact same pattern** as:
- Setting up a new follower replica (`Book p. 155`).
- Bootstrapping Change Data Capture (CDC, `Book p. 455`).

In all three cases, you reprocess a snapshot into a derived view and seamlessly tail the change log — highlighting the close relationship between **state snapshots** and **change logs** (`Book p. 459`).

---

### 2.2 The Meta-Database of Everything

Zooming out across a whole company, the collection of databases, caches, indexes, ETL jobs, and analytics systems resembles **one giant meta-database** (`Book pp. 500–501 | PDF pp. 522–523`):
- Batch jobs, stream processors, and ETL = triggers, stored procedures, and materialized view maintenance.
- Search indexes, caches, and warehouses = specialized index types.

There are two ways to compose this meta-database:

| Approach | Focus | Mechanism | Philosophy |
| :--- | :--- | :--- | :--- |
| **Federated databases (polystores)** | **Unifying reads** | Single query layer spanning heterogeneous DBs (e.g., PostgreSQL Foreign Data Wrappers) | Relational tradition (high-level read interface) |
| **Unbundled databases** | **Unifying writes** | Synchronize updates across tools via CDC and durable event logs | Unix tradition (small tools connected by pipes) |

---

### 2.3 Making Unbundling Work

Read federation is relatively manageable; **keeping writes synchronized across heterogeneous systems** is the hard problem (`Book p. 501 | PDF p. 523`).

- Distributed transactions across heterogeneous tools (e.g., XA) are brittle and poorly standardized (though transactions *within* a single stream/storage engine can work well, `Book p. 477`).
- **Ordered event log + idempotent consumers** (`Book p. 478`) is simpler, more reliable, and widely composable.

**Two major advantages of loose coupling via event logs (`Book pp. 501–502 | PDF pp. 523–524`):**
1. **System-level fault containment:** The log buffers slow or crashed consumers (`Book p. 450`). The producer and healthy consumers continue unaffected — unlike distributed transactions, where one slow/dead node stalls or aborts the whole operation (`Book p. 363`).
2. **Human-level organizational scalability:** Different teams independently build, deploy, and upgrade their own tools around well-defined log interfaces that offer **strong durability, ordering, and generality**.

---

### 2.4 Unbundled vs. Integrated Systems

Kleppmann is pragmatic — unbundling **does not replace databases** (`Book pp. 502–503 | PDF pp. 524–525`):
- Databases are still required inside stream processors to hold state and to serve derived query workloads (e.g., MPP data warehouses for exploratory analytics, `Book p. 414`).
- Operating many moving parts carries a steep learning curve, configuration bugs, and ops quirks.
- For a single target workload, an **integrated database** often achieves better, more predictable performance than a cobbled-together stack.
- Unbundling is about **breadth, not depth**: serving a *wider variety* of workloads than any single product can. **If one database handles everything you need, just use it.**

---

### 2.5 What's Missing?

Two major pieces are still missing to make unbundled databases feel effortless (`Book pp. 503–504 | PDF pp. 525–526`):
1. **A Unix-shell equivalent for distributed dataflows:** A concise declarative composition language — imagine writing `mysql | elasticsearch` as an unbundled `CREATE INDEX`.
2. **General-purpose declarative materialized views:** Automatically maintaining complex views that include **recursive graph queries and custom application logic**. Early research mentioned: **Differential Dataflow** (`Book p. 504 | PDF p. 526`).

---

## 3. Designing Applications Around Dataflow

Kleppmann popularized this pattern as **"turning the database inside-out"** (`Book p. 504 | PDF p. 526`). It is a *design pattern*, not a hype-driven silver bullet, with intellectual roots in:
- Dataflow languages (Oz, Juttle)
- Functional Reactive Programming / FRP (Elm)
- Declarative logic languages (Bloom)
- **Spreadsheets (VisiCalc, 1979):** When a cell changes, every formula depending on it recalculates automatically. Distributed data systems need that same reactive elegance, *plus* fault tolerance, scalability, durability, and polyglot team boundaries (`Book p. 504 | PDF p. 526`).

---

### 3.1 Application Code as a Derivation Function

Even inside a single application, most datasets are **derived via code** (`Book p. 505 | PDF p. 527`):
- **Secondary index:** extract key fields and sort.
- **Full-text search index:** run NLP pipelines (language detection, word segmentation, stemming/lemmatization, spell checking, synonyms) to build an inverted index.
- **Machine learning model:** derived from training data; predictions are derived from combining inputs with the model.
- **UI cache / read model:** shaped to match what the screen displays; rebuilt whenever the UI changes.

Because non-trivial derivations require custom code, traditional DB triggers, stored procedures, and UDFs have historically been an awkward afterthought (`Book p. 440`).

---

### 3.2 Separation of Application Code and State

Why not just run application code inside the database (`Book pp. 505–506 | PDF pp. 527–528`)?
- Databases are **poor deployment environments** for application code (weak package management, version control, rolling upgrades, observability, and outbound network integration).
- Tools like **Mesos, YARN, Docker, and Kubernetes** specialize in deploying and scaling app code.

As a result, most web apps adopt **stateless services + external databases** — humorously dubbed *"separation of Church and state"* (referring to Alonzo Church's lambda calculus, which has no mutable state; `Book p. 506 | PDF p. 528`).

**The flaw in the traditional model:** The database behaves like a **mutable shared variable** accessed synchronously. Services cannot naturally subscribe to changes like a spreadsheet cell; polling is the default, and native change streams were only beginning to emerge (`Book p. 456`).

---

### 3.3 Dataflow: Interplay Between State Changes and Application Code

In a dataflow application, **app code responds to state changes in one place by producing state changes in another** (`Book p. 507 | PDF p. 529`), echoing 1980s tuple spaces, actors (`Book p. 136`), and database change streams (`Book p. 451`).

Crucially, maintaining derived data is **NOT** the same as fire-and-forget asynchronous job queues (`Book p. 448`). Two stricter requirements apply (`Book p. 507 | PDF p. 529`):
1. **Stable ordering:** State changes must arrive in a consistent order so multiple derived views stay consistent with each other. (Many traditional brokers reorder messages on redelivery, `Book p. 445`, and dual writes diverge, `Book p. 452`.)
2. **Fault tolerance / durability:** Losing even a single message causes **permanent drift** between source and derived state. (Many actor frameworks keep state and messages in memory by default.)

---

### 3.4 Stream Processors and Services

Both **microservices** and **dataflow pipelines** achieve organizational scalability through loose coupling (`Book pp. 508–509 | PDF pp. 530–531`), with one sharp structural difference:
- **Microservices:** bidirectional, synchronous **REST/RPC** calls.
- **Dataflow:** one-directional, **asynchronous event streams**.

**Currency Conversion Example (`Book pp. 508–509 | PDF pp. 530–531`):**
- *Microservices style:* During checkout, the purchase service makes a **synchronous RPC** to the exchange-rate service. If the exchange-rate service is slow or down, checkout stalls or fails.
- *Dataflow style:* The purchase service **subscribes to the exchange-rate update stream** and caches the latest rates in its own local database. Checkout executes a fast local lookup — *"the fastest and most reliable network request is no network request at all!"* This is a **stream-table join** (`Book p. 473`).
  - *Caveat:* Because this join is **time-dependent**, reprocessing historical purchases later requires the **historical exchange rate** that was valid at the exact time of each purchase (`Book p. 475`).

```mermaid
flowchart LR
    subgraph RPC["Synchronous Microservice Style"]
        P1["Purchase Service"] -->|"Blocking RPC (Latency + Failure Coupling)"| FX1["Exchange-Rate Service"]
    end

    subgraph DF["Dataflow / Stream-Table Join Style"]
        FX2["Exchange-Rate Service"] -->|"Async Update Stream"| LOG["FX Rate Log"]
        LOG --> LOCAL["Local FX Table Inside Purchase Service"]
        P2["Purchase Service"] -->|"Fast Local Read (Zero Network Hop)"| LOCAL
    end
```

*Explanation:* Replacing a synchronous cross-service RPC with a subscribed local copy decouples purchase availability from exchange-rate service outages, while eliminating per-request network latency.

---

## 4. Observing Derived State

Dataflow applications split cleanly into two complementary halves (`Book pp. 509–510 | PDF pp. 531–532`):
- **Write path (eager evaluation):** Precomputing and updating derived datasets as events arrive.
- **Read path (lazy evaluation):** Executing user queries against those derived datasets on demand.

A derived dataset (cache, index, materialized view) is **where the write path and the read path meet** (`Book p. 509 | PDF p. 531`).

### Figure 12-1 Reconstruction: Write Path vs. Read Path in a Search Index (`Book p. 509 | PDF p. 531`)

```mermaid
flowchart LR
    subgraph WP["Write Path (Eager Precomputation)"]
        U1["User"] -->|"update document"| AS1["Application Server"]
        AS1 -->|"new document version"| LA["Linguistic Analysis"]
        LA -->|"terms appearing in document"| SI["Search Index (Meeting Point)"]
    end

    subgraph RP["Read Path (Lazy Query Execution)"]
        U2["User"] -->|"search query"| AS2["Application Server"]
        AS2 -->|"expanded search query"| QE["Search Query Executor"]
        QE -->|"search terms"| SI
        SI -->|"posting lists"| QE
        QE -->|"search results"| AS2
        AS2 -->|"search results"| U2
    end
```

*Explanation:* Based on Figure 12-1 (`Book p. 509 | PDF p. 531`), document updates flow eagerly through linguistic analysis into the inverted search index (write path). User queries meet the precomputed index lazily via the query executor, which fetches posting lists and returns ranked results (read path).

---

### 4.1 Materialized Views and Caching

Where you draw the boundary between write path and read path is a fundamental design dial (`Book pp. 510–511 | PDF pp. 532–533`):
- **No index / pure read path:** Cheapest writes, but every query scans the entire dataset (like `grep`).
- **Precompute every possible query / pure write path:** Instant reads, but **infinite/exponential** write work — impossible for open-ended queries.
- **Materialized views, indexes, and caches:** Precompute a *fixed set of common queries* to balance write cost against read latency.

This brings the entire book **full circle back to Chapter 1's Twitter example** (`Book p. 11`): for ordinary users, tweets are pushed eagerly into followers' home timeline caches (heavy write path); for celebrities with millions of followers, tweets are fetched and merged on read (heavy read path).

---

### 4.2 Stateful, Offline-Capable Clients

The classic stateless-client / stateful-server web model is eroding (`Book pp. 511–512 | PDF pp. 533–534`):
- Single-page apps (SPAs) and mobile devices carry substantial persistent local storage.
- **Offline-first apps** read/write a local on-device database and synchronize asynchronously in the background (`Book p. 170`).
- **Insight:** *Pixels on a screen are a materialized view of client model objects, which are themselves a local replica of remote datacenter state* (`Book p. 512 | PDF p. 534`).

---

### 4.3 Pushing State Changes to Clients

Traditional HTTP page loads deliver a **point-in-time snapshot** that starts growing stale immediately (RSS merely polls repeatedly).

Using **Server-Sent Events (`EventSource`)** or **WebSockets**, the server pushes updates directly over an open TCP connection (`Book p. 512 | PDF p. 534`):
- This extends the **write path all the way to the end user's device**!
- The read path is only needed to load the **initial state**.
- When an offline device reconnects, it resumes from its **consumer offset** (`Book p. 449`) so it never misses updates generated while disconnected.

---

### 4.4 End-to-End Event Streams

Modern UI frameworks such as **Elm** and **React/Flux/Redux** already model UI state changes internally as unidirectional event streams (`Book pp. 512–513 | PDF pp. 534–535`).

Connecting backend logs -> server push -> client state reducers creates a seamless **end-to-end write path** capable of propagating updates across devices in **under 1 second** (`Book p. 513 | PDF p. 535`).

```mermaid
flowchart LR
    DB["Datacenter Event Log"] --> SP["Stream Processor / Derived View"]
    SP -->|"SSE / WebSocket (with Offset)"| CL["Client Local Store (Offline-Capable)"]
    CL -->|"Unidirectional Reducer (Elm / Redux)"| UI["Rendered UI (Materialized View)"]
```

*Explanation:* Events flow continuously from the datacenter log through stream processors, across persistent push connections (resumable via consumer offsets), into client state reducers, and straight to the UI pixels — eliminating polling and stale snapshots.

**Main blocker (`Book p. 513 | PDF p. 535`):** The **request/response paradigm** is deeply baked into databases, frameworks, libraries, and HTTP protocols; relatively few datastores natively expose reliable change-stream subscriptions (`Book p. 456`).

---

### 4.5 Reads Are Events Too

A provocative idea at the end of Section 12.2 (`Book pp. 513–514 | PDF pp. 535–536`): if writes are event streams, **why not represent reads as event streams too?**

- Route both **read query events** and **write events** through the same stream processor, copartitioned by key (`Book pp. 214, 403`).
- Serving a read becomes a **stream-table join** between the read-request stream and the processor's local database state:
  - **One-off read:** transient join — emit current value once and forget the query.
  - **Subscription:** persistent join — emit current value *and* all matching future updates.
- **Provenance & causality bonus:** Durably logging read events records **what the user actually saw** before making a decision — e.g., the predicted shipping date and stock availability shown right before clicking *Buy* (`Book p. 514 | PDF p. 536`, connecting back to Section 12.1's causal event references on `Book p. 494`).
- **Trade-off:** Recording every read incurs substantial extra storage and I/O overhead (an open research area).

---

### 4.6 Multi-Partition Data Processing

For simple single-partition key lookups, routing reads through a stream processor is overkill. It shines for **complex queries spanning multiple partitions** (`Book pp. 514–515 | PDF pp. 536–537`):
- **Twitter follower-union example (Apache Storm distributed RPC, `Book p. 468`):** Computing the union of follower sets for every user who tweeted a given URL.
- **Fraud prevention example (`Book p. 515 | PDF p. 537`):** Evaluating a purchase event against separate partitioned reputation databases (IP address, email, billing address, shipping address) via a chain of stream joins across differently partitioned datasets.

This pattern closely resembles the internal distributed query execution graphs of **MPP data warehouses** (`Book p. 414`). Kleppmann's advice: use an MPP database when one fits your problem; reach for stream-based multi-partition query pipelines when off-the-shelf systems hit their limits.

---

## 5. Key Takeaways from Section 12.2

- **Unbundling databases** separates storage, indexing, and stream computation like Unix pipes connected by durable logs — improving fault containment and team autonomy.
- Unbundling is for **breadth, not depth**; use a single integrated database when it suffices.
- **"Database inside-out"** treats application code as deterministic derivation logic running outside the database in modern deployment platforms (Docker/Kubernetes).
- Dataflow decouples **write paths** (eager precomputation) from **read paths** (lazy query serving), and SSE/WebSockets + offline-capable stores extend the write path all the way to the user's screen.
- Modeling **reads as events** enables unified subscriptions, cross-partition stream joins, and durable **causal provenance** at the cost of extra I/O and storage.
