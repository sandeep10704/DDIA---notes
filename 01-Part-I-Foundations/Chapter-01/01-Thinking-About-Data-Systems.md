# 01 — Thinking About Data Systems

> **Source:** `Book pp. 1, 3–6 | PDF pp. 23, 25–28` (Part I Intro & Chapter 1 Opening)

---

## 1. Fundamentals: Data-Intensive vs. Compute-Intensive Applications

Kleppmann opens Chapter 1 with Alan Kay's observation that the Internet was engineered so cleanly that most people treat it like a natural resource rather than a human artifact (`Book p. 3 | PDF p. 25`). The same is becoming true of data infrastructure: developers routinely rely on powerful abstractions without thinking about how they work internally.

Most modern software systems are **data-intensive** rather than **compute-intensive** (`Book p. 3 | PDF p. 25`).

| Dimension | Compute-Intensive Systems | Data-Intensive Systems |
| :--- | :--- | :--- |
| **Primary bottleneck** | Raw CPU speed / FLOPS | Data **amount**, data **complexity**, and **speed of change** |
| **Typical workloads** | Video encoding, physics simulations, cryptography, 3D rendering | Social networks, e-commerce, analytics pipelines, banking ledgers, SaaS apps |
| **Core engineering challenge** | Optimizing algorithms, vectorization, GPU utilization | Correctness, consistency, durability, latency, schema evolution, fault tolerance |
| **Primary building blocks** | Compilers, math libraries, parallel compute kernels | Databases, caches, search indexes, stream processors, batch processors |

*Clarification (beyond book):* Modern AI/ML workloads often blend both categories—model training is compute-intensive, while feature stores, RAG pipelines, event ingestion, and inference logging are heavily data-intensive.

```mermaid
flowchart LR
    Problem["Application Problem"] --> Check{"Primary Bottleneck?"}
    Check -->|"CPU cycles, math kernels"| Compute["Compute-Intensive"]
    Check -->|"Volume, complexity, rate of change"| Data["Data-Intensive"]
    Data --> Blocks["Compose: DB + Cache + Search + Stream + Batch"]
    Blocks --> Goals["Optimize: Reliability, Scalability, Maintainability"]
```

*Explanation:* Choosing the right mental model begins by identifying whether CPU execution or data handling drives system limits. Data-intensive applications combine specialized data-management components and evaluate the resulting whole against reliability, scalability, and maintainability.

---

## 2. The Five Standard Building Blocks

Almost every data-intensive application combines a familiar set of general-purpose capabilities (`Book p. 3 | PDF p. 25`):

| Building Block | Primary Role | Core Access Pattern | Typical Real-World Examples *(examples beyond book)* |
| :--- | :--- | :--- | :--- |
| **Database** | Persist data so it can be retrieved later | Point lookups, range queries, updates, transactions | PostgreSQL, MySQL, MongoDB, Cassandra |
| **Cache** | Remember results of expensive operations to speed up reads | Key-value lookup with TTL or invalidation | Redis, Memcached, CDN edge caches |
| **Search index** | Allow keyword search or flexible multi-field filtering | Inverted-index / full-text / faceted queries | Elasticsearch, OpenSearch, Apache Solr |
| **Stream processing** | Send messages to another process to be handled asynchronously | Event append, pub/sub, continuous consumption | Apache Kafka, RabbitMQ, Apache Flink |
| **Batch processing** | Periodically crunch large volumes of accumulated data | High-throughput sequential scans & aggregations | Apache Spark, MapReduce/Hadoop, dbt |

These abstractions are so effective that teams rarely write a storage engine from scratch (`Book p. 3 | PDF p. 25`). Instead, the challenge is choosing the **right combination** of specialized tools because no single database system fits every workload (`Book p. 4 | PDF p. 26`).

---

## 3. Why Traditional Categories Are Blurring

Traditionally, databases, caches, and message queues were treated as completely separate categories. Superficially they overlap—both a database and a message queue store data for some period—but their **access patterns** differ sharply, yielding different performance characteristics and internal implementations (`Book p. 4 | PDF p. 26`).

Kleppmann groups them under the umbrella term **"data systems"** for two key reasons (`Book p. 4 | PDF p. 26`):

1. **Product boundaries are blurring:**
   - **Redis** is an in-memory datastore frequently used as a message queue.
   - **Apache Kafka** is a message queue offering database-like durability guarantees (referenced to Stonebraker & Çetintemel's *"One Size Fits All"* critique, Ref [1] — `Book pp. 4, 23 | PDF pp. 26, 45`).
2. **Applications increasingly require composite architectures:**
   - A single product rarely satisfies wide-ranging requirements (transactional writes + low-latency reads + full-text search + async emails + analytics).
   - Teams decompose work across specialized tools and **stitch them together in application code**—for example, keeping a Memcached cache or an Elasticsearch/Solr search index synchronized with a primary database (`Book p. 4 | PDF p. 26`).

---

## 4. Composite Data System Architecture (Adapted from Figure 1-1)

When you combine several tools behind a single service API, you have effectively built a **new, special-purpose data system** out of general-purpose parts (`Book p. 5 | PDF p. 27`).

```mermaid
flowchart TB
    Client["Client"]
    subgraph Sys["Composite Data System Boundary (Service API)"]
        App["Application Code"]
        Cache["In-Memory Cache"]
        DB["Primary Database"]
        Search["Full-Text Search Index"]
        Queue["Message Queue"]
        Worker["Async Worker Code"]
        CDC["Change Capture Code"]
    end
    Outside["Outside World (e.g., send email)"]

    Client -->|"API requests"| App
    App -->|"1. Read check first"| Cache
    App -->|"2. Cache misses and writes"| DB
    App -->|"3. Search requests"| Search
    App -->|"4. Async tasks"| Queue
    Queue --> Worker
    Worker -->|"Side effects"| Outside
    DB -->|"Capture changes to data"| CDC
    CDC -->|"Invalidate or update cache"| Cache
    CDC -->|"Apply updates to search index"| Search
```

*Explanation:* Adapted from **Figure 1-1** (`Book p. 5 | PDF p. 27`). The dashed boundary (subgraph) represents the unified API exposed to clients. Internally, synchronous application code coordinates reads, writes, searches, and enqueued tasks; a change-capture loop propagates primary database mutations to keep the cache and full-text index synchronized; and asynchronous workers process queued tasks such as sending emails. Clients only see the API contract, not the underlying component choreography.

### Dual Role: Application Developer and Data System Designer

Because clients interact only with your service API, **you are responsible for the guarantees of the composite system** (`Book p. 5 | PDF p. 27`). For example, if your application tells clients they will read their own writes, you must ensure writes correctly invalidate or update the cache. That makes you both:

- an **application developer** (building business logic on top of data tools), and
- a **data system designer** (ensuring the combined system behaves reliably, predictably, and consistently).

### Core Design Questions Raised by Composite Systems (`Book p. 5 | PDF p. 27`)

- How do you keep data **correct and complete** when an internal component fails (e.g., DB write succeeds, but cache invalidation or search-index update fails)?
- How do you maintain **consistently good performance** when one subsystem is degraded?
- How do you **scale** the system as load increases?
- What constitutes a **good service API** that hides internal complexity cleanly?

*Note on situational context:* No architecture exists in a vacuum. Optimal design depends on real-world constraints—**team skills and experience**, **legacy dependencies**, **delivery timescale**, **risk tolerance**, and **regulatory constraints** (`Book p. 5 | PDF p. 27`).

---

## 5. Functional vs. Nonfunctional Requirements

Chapter 1 distinguishes two classes of requirements (`Book p. 22 | PDF p. 44`):

| Requirement Type | Question It Answers | Examples |
| :--- | :--- | :--- |
| **Functional requirements** | *What* should the system do? | Store records, retrieve by ID, full-text search, deliver tweets, calculate balances, trigger emails |
| **Nonfunctional requirements** | *How well* and under *what conditions* should it operate? | Security, **reliability**, compliance, **scalability**, compatibility, **maintainability** |

*(Additional framing — not in book):* In practice, functional requirements are often written as user stories and API specs, while nonfunctional requirements drive architecture, failure handling, storage choices, SLOs, and operational tooling.

---

## 6. How Part I Sets Up the Rest of DDIA

Part I covers the foundations applicable to both single-node and clustered systems (`Book p. 1 | PDF p. 23`):

1. **Chapter 1 (`Book pp. 3–26`):** Core goals and terminology — reliability, scalability, maintainability.
2. **Chapter 2 (`Book pp. 27–68`):** Data models and query languages.
3. **Chapter 3 (`Book pp. 69–110`):** Storage engine internals and disk layout.
4. **Chapter 4 (`Book pp. 111–146`):** Data encoding formats and schema evolution.

Part II then tackles distributed data (replication, partitioning, transactions, distributed failures, consensus), and Part III revisits **composite multi-component systems** like Figure 1-1 through batch and stream processing (`Book pp. 1, 23 | PDF pp. 23, 45`).

---

## 7. Practical Example: Dual-Write Consistency Problem

*Additional implementation example — not in book.* When stitching a primary database and a cache/search index together in application code, the naïve dual-write pattern can silently lose consistency if a crash happens between writes:

```python
# Naive dual-write (fragile): if search_index.upsert fails or process crashes
# after db.commit(), the DB and search index diverge silently!
def create_product_naive(product):
    db.insert("products", product)         # Succeeds
    cache.delete(f"product:{product.id}")  # Might fail on network blip
    search_index.upsert(product)           # Might time out -> stale search!
```

This illustrates why Kleppmann highlights change capture (`Book p. 5 | PDF p. 27`)—writing to a single authoritative source (the primary database or log) and asynchronously deriving cache invalidations and search updates (explored deeply in Part III).

---

## Navigation

- **Previous:** [README.md](README.md)
- **Next:** [02-Reliability.md](02-Reliability.md)
