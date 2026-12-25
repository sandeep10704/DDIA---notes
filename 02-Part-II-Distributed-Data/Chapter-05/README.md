# Chapter 5: Replication

> Source: *Designing Data-Intensive Applications* by Martin Kleppmann, Chapter 5 (**Book pp. 151–197 | PDF pp. 173–219**; PDF p. 220 / Book p. 198 is a blank separator page. Part II: Distributed Data intro precedes on **PDF pp. 167–170**, with PDF pp. 171–172 as blank/divider pages with no extracted text).
> Page citation convention: **`Book p. X | PDF p. Y`**, where `PDF page = Book page + 22`.

---

## Part II Context: Why Distribute Data?

Chapter 5 opens **Part II: Distributed Data** (*PDF pp. 167–170*), which shifts focus from single-machine storage engines and data models (Part I) to **shared-nothing architectures**—clusters of independent machines (nodes), each with its own CPU, RAM, and disk, coordinated purely through software over a network. Compared to **shared-memory** (vertical scaling with superlinear cost and NUMA bottlenecks) and **shared-disk** (centralized NAS/SAN arrays constrained by lock contention), shared-nothing systems scale horizontally across commodity hardware and geographic regions—at the cost of exposing developers to partial failures, network delays, and consistency trade-offs.

There are two fundamental ways to distribute data across nodes:
1. **Replication** — keeping copies of the *same* data on multiple nodes (**Chapter 5**).
2. **Partitioning (sharding)** — splitting a large dataset into smaller subsets across nodes (**Chapter 6**).

Most real-world distributed databases combine both. Throughout Chapter 5, Kleppmann assumes the entire dataset still fits on a single machine so we can isolate the mechanics and anomalies of replication before introducing partitioning (Book p. 151 | PDF p. 173).

---

## Chapter Overview

Replication means maintaining a copy of the same data on multiple machines connected over a network (Book p. 151 | PDF p. 173). Organizations replicate data for three main reasons (and a fourth noted in the chapter summary, Book p. 192 | PDF p. 214):

- **Low latency:** Place data geographically closer to users.
- **High availability / fault tolerance:** Keep the system running when individual nodes or datacenters fail.
- **Read scalability:** Spread read queries across more machines to increase throughput.
- **Disconnected operation:** Let clients keep working offline and synchronize later (Book pp. 170, 192 | PDF pp. 192, 214).

Copying static data is easy; the real engineering challenge lies in handling **changes** to replicated data (Book p. 151 | PDF p. 173). Nearly all approaches fall into three algorithms: **single-leader**, **multi-leader**, and **leaderless** replication (Book p. 152 | PDF p. 174).

---

## Concept Map

```mermaid
flowchart TD
    A["Chapter 5: Replication"] --> B["Why Replicate?"]
    B --> B1["Latency (geo-proximity)"]
    B --> B2["Availability (fault tolerance)"]
    B --> B3["Read Scalability (throughput)"]
    B --> B4["Disconnected Operation (offline)"]

    A --> C["Single-Leader Replication"]
    C --> C1["Sync / Semi-Sync / Async"]
    C --> C2["Snapshots & Failover (Split Brain, Fencing)"]
    C --> C3["Replication Logs (Statement, WAL, Logical, Trigger)"]
    C --> C4["Replication Lag Anomalies"]
    C4 --> C4a["Read-Your-Writes"]
    C4 --> C4b["Monotonic Reads"]
    C4 --> C4c["Consistent Prefix Reads"]

    A --> D["Multi-Leader Replication"]
    D --> D1["Use Cases (Multi-DC, Offline, Collab)"]
    D --> D2["Write Conflicts (LWW, Merge, CRDTs, OT)"]
    D --> D3["Topologies (Circular, Star, All-to-All)"]

    A --> E["Leaderless Replication (Dynamo-Style)"]
    E --> E1["Read Repair & Anti-Entropy"]
    E --> E2["Quorums (w + r > n) & Limitations"]
    E --> E3["Sloppy Quorums & Hinted Handoff"]
    E --> E4["Concurrency (Happens-Before, Siblings, Version Vectors)"]
```

**Diagram explanation:** Chapter 5 builds around four goals of replication and examines three distinct replication architectures—single-leader, multi-leader, and leaderless. Single-leader focuses on log shipping, failover hazards, and read anomalies caused by replication lag; multi-leader introduces concurrent writes across multiple writable leaders and topology constraints; leaderless removes the leader entirely, relying on quorum math, background repair, and version vectors to detect concurrent updates and converge safely.

---

## Files in This Chapter

| File | Topic | Key Coverage |
|---|---|---|
| [01-Leaders-and-Followers.md](01-Leaders-and-Followers.md) | Single-Leader Architecture | Sync vs async vs semi-sync, chain replication, setting up new followers, catch-up recovery, failover pitfalls (split brain, fencing, GitHub incident), and 4 replication log formats (statement, WAL, logical/row-based, trigger) |
| [02-Problems-with-Replication-Lag.md](02-Problems-with-Replication-Lag.md) | Replication Lag & Guarantees | Eventual consistency, read-your-writes (including cross-device), monotonic reads, consistent prefix reads, and practical solutions |
| [03-Multi-Leader-Replication.md](03-Multi-Leader-Replication.md) | Multi-Leader Replication | Multi-DC, offline clients, collaborative editing, conflict avoidance & convergence (LWW, custom handlers, CRDTs, mergeable persistent data structures, OT), circular/star/all-to-all topologies, causality ordering |
| [04-Leaderless-Replication.md](04-Leaderless-Replication.md) | Leaderless (Dynamo-Style) | Read repair, anti-entropy, quorums (`w + r > n`), 6 quorum limitations, monitoring staleness (PBS), sloppy quorums & hinted handoff, multi-DC configs, happens-before, siblings, tombstones, version vectors vs vector clocks |
| [05-Tradeoffs-and-Comparisons.md](05-Tradeoffs-and-Comparisons.md) | Matrices & Trade-offs | Side-by-side comparisons: Single vs Multi vs Leaderless, Sync vs Semi-sync vs Async, replication logs, topologies, and consistency models |
| [06-Interview-Questions.md](06-Interview-Questions.md) | Interview Prep | 10 beginner, 10 intermediate, 10 advanced, and 5 scenario-based system design Q&As with detailed reasoning answers |
| [07-Revision-Notes.md](07-Revision-Notes.md) | Rapid Revision | High-yield cheat sheet, formulas, pitfalls, decision rules, and page-indexed glossary |

---

## Learning Objectives

After studying this chapter, you should be able to:

1. Explain the trade-offs between **synchronous**, **semi-synchronous**, and **asynchronous** replication—including durability loss during failover.
2. Walk through zero-downtime **new follower setup**, **catch-up recovery**, and **automatic vs manual failover**, identifying hazards like **split brain**, **fencing**, and **external storage ID reuse**.
3. Compare **statement-based**, **WAL shipping**, **logical (row-based)**, and **trigger-based** replication logs and explain why logical logs enable zero-downtime upgrades and Change Data Capture (CDC).
4. Diagnose and fix **eventual consistency** anomalies: **read-after-write**, **monotonic reads**, and **consistent prefix reads**.
5. Evaluate when **multi-leader replication** makes sense, explain why **Last Write Wins (LWW)** silently loses data, and compare **CRDTs**, **mergeable persistent data structures**, and **OT**.
6. Analyze **circular**, **star**, and **all-to-all** multi-leader topologies for fault tolerance, loop prevention, and causal ordering violations.
7. Design **leaderless quorums** (`w + r > n`), recognize why quorums are probabilistic rather than absolute guarantees, and contrast **strict quorums** with **sloppy quorums + hinted handoff**.
8. Trace the **happens-before** relation, **siblings**, **tombstones**, and **version vectors** (and why version vectors differ from vector clocks).

---

## Reading & Page Map

| Section | Book Pages | PDF Pages |
|---|---|---|
| Part II: Distributed Data Intro | — | pp. 167–170 *(pp. 171–172 blank/no text)* |
| Chapter 5 Introduction | pp. 151–152 | pp. 173–174 |
| Leaders and Followers (Intro, Sync/Async, New Followers) | pp. 152–156 | pp. 174–178 |
| Handling Node Outages (Catch-up, Failover Pitfalls) | pp. 156–158 | pp. 178–180 |
| Implementation of Replication Logs | pp. 158–161 | pp. 180–183 |
| Problems with Replication Lag | pp. 161–167 | pp. 183–189 |
| Multi-Leader Replication (Use Cases, Conflicts, Topologies) | pp. 168–177 | pp. 190–199 |
| Leaderless Replication (Quorums, Sloppy, Multi-DC, Concurrent Writes, Version Vectors) | pp. 177–191 | pp. 199–213 |
| Summary | pp. 192–193 | pp. 214–215 |
| References (`[1]–[61]`) | pp. 193–197 | pp. 215–219 |
| Blank Separator Page | — | p. 220 |

> **Navigation:** Previous: [Chapter 4 — Encoding and Evolution](../../01-Part-I-Foundations/Chapter-04/README.md) · Start: [01-Leaders-and-Followers.md](01-Leaders-and-Followers.md) · Next Chapter: [Chapter 6 — Partitioning](../Chapter-06/README.md)
> **Related:** [Ch 3 — Storage and Retrieval](../../01-Part-I-Foundations/Chapter-03/README.md) (WAL/SSTables) · [Ch 7 — Transactions](../Chapter-07/README.md) (LWW & lost updates) · [Ch 8 — Trouble with Distributed Systems](../Chapter-08/README.md) (clocks/failover) · [Ch 9 — Consistency and Consensus](../Chapter-09/02-Linearizability.md) (why `w+r>n` ≠ linearizability)
