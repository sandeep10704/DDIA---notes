# Chapter 7: Transactions

> *"We believe it is better to have application programmers deal with performance problems due to overuse of transactions as bottlenecks arise, rather than always coding around the lack of transactions."*
> — James Corbett et al., *Spanner: Google's Globally-Distributed Database* (2012), epigraph (`Book p. 221 | PDF p. 243`)

---

## Chapter Metadata

| Field | Value |
|---|---|
| **Book** | *Designing Data-Intensive Applications* (Martin Kleppmann, O'Reilly, 2017) |
| **Part** | Part II: Distributed Data |
| **Chapter** | Chapter 7: Transactions |
| **Book Pages** | pp. 221–272 (content pp. 221–267; references pp. 268–271) |
| **PDF Pages** | pp. 243–294 (`PDF page = Book page + 22`) |
| **Core Question** | What concurrency and partial-failure anomalies can corrupt data, and how do database isolation levels prevent them (and at what cost)? |

> [!NOTE]
> **PDF Page 294 (`Book p. 272`)**: This page contains no extractable text — visual inspection confirms it is a full-page rotated illustration introducing Chapter 8 (*The Trouble with Distributed Systems*, depicting the octopus "DISTRIBUTED SYSTEMS" with tentacles labeled "CLOCK ERROR", "PROCESS PAUSES", and "UNBOUNDED NETWORK DELAY" struck by "HARSH WINDS OF REALITY"). It is not blank or damaged.

---

## Chapter Structure & File Guide

| # | File | Topics Covered | Source Pages |
|---|---|---|---|
| 1 | [01-Concept-of-a-Transaction.md](01-Concept-of-a-Transaction.md) | Why transactions exist, history (IBM System R & NoSQL), ACID vs BASE, single-object vs multi-object operations, handling errors/aborts, 5 retry pitfalls | Book pp. 221–232 \| PDF pp. 243–254 |
| 2 | [02-Weak-Isolation-Levels.md](02-Weak-Isolation-Levels.md) | Read Committed, Snapshot Isolation & Repeatable Read (MVCC, visibility rules, indexes, naming confusion), Preventing Lost Updates, Write Skew & Phantoms, materializing conflicts | Book pp. 233–251 \| PDF pp. 255–273 |
| 3 | [03-Serializability.md](03-Serializability.md) | Actual Serial Execution (stored procedures, partitioning), Two-Phase Locking (SS2PL, predicate & index-range locks), Serializable Snapshot Isolation (SSI, optimistic conflict detection) | Book pp. 251–267 \| PDF pp. 273–289 |
| 4 | [04-Tradeoffs-and-Comparisons.md](04-Tradeoffs-and-Comparisons.md) | Full Isolation × Anomaly matrix, 2PL vs SSI vs Serial Execution, Single-Object vs Multi-Object, Lost Update & Write Skew fixes, ACID vs BASE, vendor naming matrix, selection flowchart | Book pp. 221–267 \| PDF pp. 243–289 |
| 5 | [05-Interview-Questions.md](05-Interview-Questions.md) | 10 Beginner, 10 Intermediate, 10 Advanced, and 5 Scenario-Based System Design Q&As with detailed reasoning | Full Chapter |
| 6 | [06-Revision-Notes.md](06-Revision-Notes.md) | High-density cheat sheet, visibility rules, anomaly fingerprints, vendor traps, key numbers, pre-interview walkthrough | Full Chapter |

---

## Learning Objectives

After studying these notes, you will be able to:

1. Explain what **ACID** actually guarantees in real databases (versus marketing hype) and why **BASE** is mostly defined as "not ACID."
2. Distinguish **single-object** atomicity/isolation from **multi-object** transactions and design safe **retry** logic that avoids the 5 classic retry pitfalls.
3. Trace, reproduce, and diagram all **six concurrency anomalies**: dirty reads, dirty writes, read skew (nonrepeatable reads), lost updates, write skew, and phantom reads.
4. Explain how **Read Committed**, **Snapshot Isolation (MVCC)**, and vendor-specific **Repeatable Read** implementations actually work under the hood (including visibility rules and copy-on-write vs pointer-based B-tree indexes).
5. Apply the right mitigation for **lost updates** (atomic writes, explicit locking, auto-detection, CAS, CRDTs/commutative ops) and recognize when **write skew / phantoms** defeat all of them.
6. Compare the three practical implementations of **Serializability**: **Actual Serial Execution**, **Two-Phase Locking (SS2PL)**, and **Serializable Snapshot Isolation (SSI)** — and articulate their latency, throughput, contention, and scaling trade-offs.

---

## Chapter Mental-Model Roadmap

```mermaid
flowchart LR
    A["Failure & Concurrency Hazards (Ch 7 Intro)"] --> B["Transaction Abstraction & ACID (Sec 1)"]
    B --> C["Weak Isolation Levels (Sec 2)"]
    C --> C1["Read Committed: No Dirty Reads or Writes"]
    C --> C2["Snapshot Isolation / MVCC: No Read Skew"]
    C --> C3["Lost Updates: RMW Races"]
    C --> C4["Write Skew & Phantoms"]
    C4 --> D["Serializability (Sec 3)"]
    D --> D1["Actual Serial Execution (Single Thread)"]
    D --> D2["Two-Phase Locking (Pessimistic SS2PL)"]
    D --> D3["Serializable Snapshot Isolation (Optimistic SSI)"]
    D1 --> E["Ch 8 & Ch 9: Distributed Faults, Linearizability & 2PC"]
    D2 --> E
    D3 --> E
```

**Diagram Explanation:** Chapter 7 moves up a ladder of safety guarantees. It starts by defining transactions and dissecting ACID and retry hazards (`Book pp. 221–232 | PDF pp. 243–254`). It then examines weak isolation levels and the progressively subtler race conditions that slip through them (`Book pp. 233–251 | PDF pp. 255–273`), before presenting the three techniques that achieve full serializability (`Book pp. 251–267 | PDF pp. 273–289`). This foundation prepares directly for distributed failures in Chapter 8 and distributed consensus/2PC in Chapter 9.

---

## Quick Preview: The Six Core Anomalies

| Anomaly | One-Line Description | First Prevented By | Book Ref |
|---|---|---|---|
| **Dirty Read** | Reading uncommitted data from another transaction | Read Committed | `Book pp. 234–235 \| PDF pp. 256–257` |
| **Dirty Write** | Overwriting uncommitted data from another transaction | Read Uncommitted / Read Committed | `Book pp. 235–236 \| PDF pp. 257–258` |
| **Read Skew** | Reading inconsistent state across two points in time | Snapshot Isolation | `Book pp. 237–238 \| PDF pp. 259–260` |
| **Lost Update** | Two concurrent read-modify-write cycles clobber each other | Snapshot Isolation (auto-detect, except MySQL InnoDB), Atomic Ops, Locking, CAS | `Book pp. 242–246 \| PDF pp. 264–268` |
| **Write Skew** | Two transactions read overlapping data, then update *different* rows to break an invariant | Serializability (or explicit locking / DB constraints) | `Book pp. 246–250 \| PDF pp. 268–272` |
| **Phantom Read** | One transaction's write changes the result set of another transaction's search query | Serializability (predicate / index-range locks, SSI tripwires, or materializing conflicts) | `Book pp. 250–251 \| PDF pp. 272–273` |

---

## Cross-Chapter Connections

- **[Chapter 3 (Storage and Retrieval)](../../01-Part-I-Foundations/Chapter-03/README.md)**: Write-ahead logs (WAL) for single-node durability (`Book p. 82 | PDF p. 104`), in-memory storage engines (`Book p. 88 | PDF p. 110`), and OLTP vs OLAP transaction profiles (`Book p. 90 | PDF p. 112`).
- **[Chapter 5 (Replication)](../Chapter-05/README.md)**: Replication lag and read-your-writes, async leader failure losing committed writes (`Book p. 156 | PDF p. 178`), conflict handling with siblings (`Book p. 184 | PDF p. 206`), and Last Write Wins (LWW) causing lost updates (`Book p. 186 | PDF p. 208`).
- **[Chapter 6 (Partitioning)](../Chapter-06/README.md)**: Consistent hashing (another meaning of "consistent", `Book p. 204 | PDF p. 226`), hot-spot skew vs read skew (`Book p. 205 | PDF p. 227`), and secondary indexes forcing cross-partition coordination (`Book p. 206 | PDF p. 228`).
- **[Chapter 8 (The Trouble with Distributed Systems)](../Chapter-08/README.md)**: Partial failures, unreliable networks, clocks, and pauses that invalidate single-node assumptions (`Book pp. 273–320 | PDF pp. 295–342`).
- **[Chapter 9 (Consistency and Consensus)](../Chapter-09/README.md)**: Linearizability vs serializability (`Book p. 324 | PDF p. 346`), distributed transactions and Two-Phase Commit (2PC — distinct from 2PL!, `Book p. 354 | PDF p. 376`), and why transactional outbox beats XA ([04-Distributed-Transactions-and-Consensus.md](../Chapter-09/04-Distributed-Transactions-and-Consensus.md)).
- **[Chapter 12 (The Future of Data Systems)](../../03-Part-III-Derived-Data/Chapter-12/03-Aiming-for-Correctness.md)**: Making retries safe via client-generated unique transaction IDs (`Book p. 516 | PDF p. 538`).
