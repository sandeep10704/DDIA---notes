# 03 — Partitioning and Secondary Indexes

> **Book Reference:** Book pp. 206–209 | PDF pp. 228–231

---

## Why Secondary Indexes Complicate Partitioning

Primary-key partitioning is straightforward when you only ever look up records by primary key. **Secondary indexes** break that neat mapping because they typically **do not uniquely identify a single record**—instead, they search for all records matching an attribute (Book p. 206 | PDF p. 228):
- All actions performed by `user_id = 123`
- All articles containing the word *"hogwash"*
- All used cars where `color = "red"`

Secondary indexes are the bread and butter of relational databases, common in document databases, avoided by some pure KV stores (e.g., HBase, Voldemort) due to complexity, added by others (e.g., Riak), and the entire *raison d'être* of full-text search servers (Solr, Elasticsearch) (Book p. 206 | PDF p. 228).

> **Warning on Manual Indexes (Book p. 206 fn. ii | PDF p. 228):** Trying to maintain secondary indexes yourself in application code on top of a KV store is notoriously error-prone—race conditions and intermittent write failures easily leave the primary data and secondary index out of sync (see Chapter 7, Book p. 231).

There are two fundamental approaches to partitioning secondary indexes: **by document (local index)** and **by term (global index)**.

---

## Approach 1: Partitioning Secondary Indexes by Document (Local Index)

Think of the book's **used-cars website** example (Figure 6-4, Book pp. 206–207 | PDF pp. 228–229): documents are partitioned by document ID (`0–499` on Partition 0, `500–999` on Partition 1). Each partition maintains **its own secondary indexes** covering *only* the documents stored inside that partition—hence the name **local index** (or **document-partitioned index**).

```mermaid
flowchart TD
    Q["Query: color = red"] --> P0["Partition 0 (Docs 0-499)"]
    Q --> P1["Partition 1 (Docs 500-999)"]

    subgraph L0["Local Index on P0"]
        I0["color:red -> 12, 340"]
    end
    subgraph L1["Local Index on P1"]
        I1["color:red -> 612, 799"]
    end

    P0 --- L0
    P1 --- L1
    P0 --> M["Merge Results (Scatter/Gather)"]
    P1 --> M
```

*Explanation:* Adapted conceptually from Figure 6-4 (Book p. 207 | PDF p. 229). Partition 0 knows only about red cars among documents `0–499`; Partition 1 knows only about red cars among documents `500–999`. Every write (insert, update, delete) touches **only the single partition** owning the document ID. Every secondary-index read must query **all partitions** and merge the results (**scatter/gather**).

### Characteristics & Tradeoffs
- **Fast, simple writes:** Adding a red car only updates the document partition where that document ID lives—no cross-partition coordination needed (Book p. 207 | PDF p. 229).
- **Expensive reads (Scatter/Gather):** Reading by `color = red` hits *every* partition, even if only one partition contains matching documents.
- **Tail latency amplification:** Even when partitions are queried in parallel, overall query latency is gated by the **slowest** partition (cross-ref Chapter 1, *Percentiles in Practice*, Book p. 16).
- **Widely used by:** **MongoDB**, **Riak**, **Cassandra**, **Elasticsearch**, **SolrCloud**, and **VoltDB** (Book p. 207 | PDF p. 229).
- **Optimization tip:** Vendors recommend aligning your partitioning key with common queries so secondary index lookups stay on a single partition—though that isn't always possible when querying multiple independent attributes (e.g., `color` *and* `make`).

---

## Approach 2: Partitioning Secondary Indexes by Term (Global Index)

Instead of each partition indexing only its own documents, construct a **global index** covering records across *all* partitions (Figure 6-5, Book pp. 208–209 | PDF pp. 230–231). Because a single-node global index would become a bottleneck and single point of failure, **the global index itself must be partitioned**—differently from the primary-key partitioning!

```mermaid
flowchart TD
    Q["Query: color = red"] --> IP1["Index Partition 1 (color: s - z)"]
    Q -.->|"Only hits owner!"| IP0["Index Partition 0 (color: a - r)"]

    subgraph G0["Global Index Part 0 (a-r)"]
        C0["color:blue -> doc 45, 701"]
        C1["color:red -> doc 12, 340, 612, 799"]
    end

    W["Write: Add doc 612 (color:red, make:honda)"] --> DP1["Data Partition 1 (doc 612)"]
    W -.->|"Async / Distributed Txn"| G0
    W -.->|"Async / Distributed Txn"| G1["Global Index Part (make: h-z)"]
```

*Explanation:* Adapted conceptually from Figure 6-5 (Book p. 208 | PDF p. 230). Note a small visual correction for clarity: `red` starts with `r`, so it lives in the `a–r` index partition (IP0) while `s–z` (IP1) does not need to be queried at all! All document IDs for `color:red`—whether the document itself lives on P0 or P1—are stored together in one index entry. (The name **term-partitioned** comes from full-text search indexes, where *terms* are all words appearing in a document.)

### How Global Index Terms Are Partitioned
- **By the term itself:** Enables efficient **range scans** on the indexed attribute (e.g., cars with asking price between `$5,000` and `$10,000`) (Book p. 208 | PDF p. 230).
- **By hash of the term:** Gives more even load distribution across index partitions, sacrificing range scans (Book p. 208 | PDF p. 230).

### Characteristics & Tradeoffs
- **Efficient reads:** A client only queries the single index partition owning that term—**no scatter/gather** needed! (Though fetching full documents afterwards may still hit multiple data partitions if the index only stores doc IDs.)
- **Slower, more complex writes:** A single document write may have to update **multiple index partitions** residing on different nodes (e.g., document partition + `color` index partition + `make` index partition) (Book pp. 208–209 | PDF pp. 230–231).
- **Consistency challenge:**
  - *Synchronous updates* require a **distributed transaction** across every affected partition—not supported by all databases and costly in latency/availability (Chapters 7 & 9).
  - *Asynchronous updates* are therefore common in practice: writes return quickly, and secondary indexes lag briefly behind the primary data (Book p. 209 | PDF p. 231).

### Real-World Implementations (Book p. 209 | PDF p. 231)
- **Amazon DynamoDB:** Global secondary indexes are updated **asynchronously**—normally within a fraction of a second, though lag can grow longer during infrastructure faults.
- **Riak Search:** Uses term-partitioned indexing.
- **Oracle data warehouses:** Let administrators choose between local and global indexing per index.
- *(See Chapter 12 for implementing term-partitioned derived indexes via event/change streams.)*

---

## Side-by-Side Comparison

| Dimension | Local (Document-Partitioned) | Global (Term-Partitioned) |
|---|---|---|
| **What each index covers** | Only documents in the same partition | All documents across all partitions |
| **Write path** | Single partition (fast, atomic locally) | Multiple index partitions across nodes (slow, complex) |
| **Read path** | Scatter/gather across **all** partitions | Single index partition (no scatter/gather for index lookup) |
| **Tail latency risk** | High (waits on slowest partition) | Low for index lookup |
| **Index freshness** | Easily kept synchronous with primary data | Usually **asynchronous** (unless distributed transactions used) |
| **Best suited for** | Write-heavy workloads, queries scoped to partition key | Read-heavy secondary lookups across the whole dataset |
| **Examples** | MongoDB, Riak, Cassandra, Elasticsearch, SolrCloud, VoltDB | DynamoDB GSIs, Riak Search, Oracle (option) |

---

## Key Takeaways

1. **Local (document-partitioned)** indexes make writes cheap and local, but force secondary-index reads into scatter/gather with tail-latency amplification (Book p. 207 | PDF p. 229).
2. **Global (term-partitioned)** indexes make secondary-index reads targeted and fast, but complicate writes across nodes and typically rely on **asynchronous** index updates (Book pp. 208–209 | PDF pp. 230–231).
3. Never hand-roll secondary indexes in application code without understanding race conditions and partial failure modes (Book p. 206 fn. ii | PDF p. 228).
