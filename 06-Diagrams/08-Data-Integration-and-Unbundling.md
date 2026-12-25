# 08 — Data Integration and Unbundling

> Visual reference for integrated databases vs. unbundled dataflow, Lambda vs. Kappa architecture, pushing derived state end-to-end to clients, end-to-end idempotency & duplicate suppression, and auditable data verification loops.
> Source convention: **`Book p. X | PDF p. Y`** (`PDF page = Book page + 22`).

---

## 1. Integrated Database vs. Unbundled Dataflow Architecture

**Reference:** `Book pp. 499–507 | PDF pp. 521–529` (Ch. 12, Unbundling Databases)

```mermaid
flowchart TB
    subgraph INT["Integrated Database (Monolithic)"]
        direction LR
        App1["App Server"] -->|"SQL + ACID Tx"| DB["Single Database\n(Storage + Indexes + Views\n+ Query Engine + Cache)"]
    end

    subgraph UNB["Unbundled Dataflow System (Unix-Style Composition)"]
        direction LR
        W["Write Event"] --> LOG["Ordered Event Log\n(Kafka / System of Record)"]
        LOG --> IDX["Search Index\n(Derived)"]
        LOG --> CACHE["Key-Value Cache\n(Derived)"]
        LOG --> DW["Columnar Analytics\n(Derived)"]
        LOG --> VIEW["Materialized Views\n(Derived)"]
    end
```

### Step-by-Step Explanation
1. **Integrated database:** One tightly coupled product owns storage, indexes, materialized views, transactions, and queries. Great when one engine fits all access patterns, hard to extend across heterogeneous tools.
2. **Unbundled dataflow:** Applies the Unix composition philosophy to an entire organization's data. One immutable ordered log acts as the **glue**, and specialized tools (search, cache, analytics, ML) act as pure, derived **views** computed via stream/batch dataflow functions.
3. Application code becomes a *derivation function* bridging state changes into downstream views—cleanly separating mutable state updates from read serving.

**Key Takeaway:** Unbundling replaces fragile ad-hoc dual writes and heavy distributed transactions with **asynchronous, replayable dataflows** between best-in-breed storage engines.
- Chapter link: [Chapter 12 — Unbundling Databases](../03-Part-III-Derived-Data/Chapter-12/02-Unbundling-Databases.md)

---

## 2. Lambda Architecture vs. Kappa Architecture

**Reference:** `Book pp. 496–498 | PDF pp. 518–520` (Ch. 12, Batch and Stream Processing)

```mermaid
flowchart TB
    subgraph LAM["Lambda Architecture (Dual Engines)"]
        direction LR
        LE["Immutable Events"] --> LB["Batch Layer\n(MapReduce / Spark\nRecomputes Full Views)"]
        LE --> LS["Speed Layer\n(Stream Processor\nLow-Latency Delta)"]
        LB --> LM["Merge at Query Time\n(Serving Layer)"]
        LS --> LM
    end

    subgraph KAP["Kappa Architecture (Unified Single Engine)"]
        direction LR
        KE["Long-Retention Event Log\n(Event-Time Stamped)"] --> KS["Single Stream Engine\n(Live + Historical Replay)"]
        KS --> KV["Materialized Views\n(Serving Layer)"]
    end
```

### Step-by-Step Explanation
1. **Lambda architecture:** Maintains *two separate codebases*: a slow, exact **batch layer** reprocessing immutable history and a fast, approximate **speed layer** handling recent events, merging their outputs at query time. High operational burden because business logic must be written and kept consistent twice.
2. **Kappa architecture:** *(Coined by Jay Kreps; described conceptually on Book p. 498 without the label.)* Eliminates the duplicate batch codebase by using **one unified stream engine** with **event-time windowing**. Reprocessing historical data simply spins up a new instance of the same job reading from the start of the long-retention log.

**Key Takeaway:** Unifying batch (finite replay) and stream (live events) inside one event-time engine removes dual-codebase drift while keeping historical reprocessing simple.
- Chapter link: [Chapter 12 — Data Integration](../03-Part-III-Derived-Data/Chapter-12/01-Data-Integration.md)

---

## 3. Pushing Derived State Changes End-to-End to Clients

**Reference:** `Book pp. 508–514 | PDF pp. 530–536` (Ch. 12, Fig. 12-1 & Observing Derived State)

```mermaid
flowchart LR
    U1["User Action\n(Write Event)"] --> LOG["Event Log\n(Partitioned)"]
    LOG --> SP["Stream Processor\n(Transform / Join / Index)"]
    SP --> MV["Materialized View\n(Server-Side Cache / DB)"]
    MV -->|"Push via WebSocket /\nSSE / Long-Poll"| CLI["Stateful Offline-Capable\nClient Device (Local Cache)"]
    CLI -.->|"Offline Write Queue"| U1
```

### Step-by-Step Explanation
1. **Traditional pull model:** Servers compute derived views and wait passively for clients to poll (request/response boundary stops at the server database).
2. **End-to-end event stream (Fig. 12-1 write/read path extended to the browser):** Treat the client's local cache/UI as the **final materialized view** in the dataflow pipeline!
3. Mutations flow continuously from the originating write through the event log and stream processor out over WebSockets / Server-Sent Events directly to subscribed clients—enabling instant live UIs and offline-first local state.

**Key Takeaway:** Extending reactive dataflows all the way to end-user devices turns the whole stack—from storage log to browser UI—into one coherent **stream-to-view** pipeline.
- Chapter link: [Chapter 12 — Unbundling Databases](../03-Part-III-Derived-Data/Chapter-12/02-Unbundling-Databases.md)

---

## 4. End-to-End Idempotency & Duplicate Suppression

**Reference:** `Book pp. 516–520 | PDF pp. 538–542` (Ch. 12, Examples 12-1 & 12-2)

```mermaid
sequenceDiagram
    participant Client as Client (Generates UUID)
    participant API as App Server
    participant DB as Database (requests + balances)

    Note over Client,DB: Client retries safely after timeout!
    Client->>API: POST /transfer (request_id = abc-123, $11)
    API->>DB: BEGIN; INSERT INTO requests(id=abc-123); UPDATE balances; COMMIT
    Note over DB: Response LOST in network!
    API--xClient: Timeout (Did it commit? Unknown!)
    Client->>API: RETRY POST /transfer (SAME request_id = abc-123, $11)
    API->>DB: BEGIN; INSERT INTO requests(id=abc-123)
    DB-->>API: UNIQUE CONSTRAINT VIOLATION (Already executed — verify payload & return original committed result!)
    API-->>Client: Return OK (Zero double charge!)
```

### Step-by-Step Explanation
1. **Why lower layers fail (Example 12-1):** TCP deduplicates packets only within a single connection; a dropped HTTP response followed by a client retry creates a brand-new connection and **double-charges** the user!
2. **End-to-end argument (Example 12-2):** The **client** generates a unique `request_id` (UUID) for the logical operation and sends it across every retry and network hop.
3. **Atomic check-and-apply:** Inside a single database transaction, insert `request_id` into a `requests` table (with a `UNIQUE` constraint) alongside the balance update. Retries hit the constraint and are safely suppressed.

**Key Takeaway:** True exactly-once semantics cannot be guaranteed by lower network layers alone; push **unique operation IDs** end-to-end from the originating client to the final datastore.
- Chapter link: [Chapter 12 — Aiming for Correctness](../03-Part-III-Derived-Data/Chapter-12/03-Aiming-for-Correctness.md)

---

## 5. Auditable Data Verification Loop ("Trust, but Verify")

**Reference:** `Book pp. 529–533 | PDF pp. 551–555` (Ch. 12, Trust, but Verify)

```mermaid
flowchart LR
    OP["Operations & Writes"] --> LOG["Immutable Append-Only\nEvent Log (Audit Trail)"]
    LOG --> PROC["Stream / Batch\nProcessing Pipelines"]
    PROC --> VIEWS["Derived Views\n& Account Balances"]
    LOG --> AUDIT["Independent Periodic\nIntegrity Verification\n(Recompute / Checksums /\nDouble-Entry Checks)"]
    VIEWS --> AUDIT
    AUDIT -->|"Mismatch Detected!"| ALERT["Alert Engineers &\nReplay / Repair Views"]
```

### Step-by-Step Explanation
1. **Hardware and software fail silently:** Even with ACID transactions and consensus, silent disk bit rot, network errors evading TCP checksums, and application bugs still corrupt data over time.
2. **Immutable audit trail:** Designing systems around append-only event logs makes every transformation reproducible and inspectable—just like **double-entry bookkeeping**.
3. **Independent verification:** Periodically run independent audit jobs comparing derived views against freshly recomputed aggregates, cryptographic hashes, or invariants—catching silent corruption *early* while logs are still available to repair it.

**Key Takeaway:** Correctness is not just a property you assume from your database's marketing sheet—design **auditable, replayable systems** and continuously **verify** end-to-end integrity.
- Chapter link: [Chapter 12 — Aiming for Correctness](../03-Part-III-Derived-Data/Chapter-12/03-Aiming-for-Correctness.md)
