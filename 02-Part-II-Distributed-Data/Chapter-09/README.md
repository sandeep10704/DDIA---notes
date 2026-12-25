# Chapter 9: Consistency and Consensus

> **Book pp. 321–384 | PDF pp. 343–406** *(Part II: Distributed Data)*
>
> *“Is it better to be alive and wrong or right and dead?”* — Jay Kreps (2013), opening epigraph (Book p. 321 | PDF p. 343)

Chapter 9 is the culmination of Part II of *Designing Data-Intensive Applications*. After examining replication (Chapter 5), partitioning (Chapter 6), transactions (Chapter 7), and the harsh reality of partial failures, unreliable networks, and drifting clocks (Chapter 8), this chapter asks: **what formal abstractions and guarantees can we build so applications don't have to handle every distributed fault manually?**

The chapter moves step by step from the weakest consistency guarantee (**eventual consistency**), through **linearizability** (strong/recency consistency), **ordering and causality** (partial vs. total order, Lamport timestamps, and Total Order Broadcast), to **distributed atomic commit (Two-Phase Commit / XA)** and **fault-tolerant consensus** (Paxos, Raft, Zab, VSR) along with coordination services (**ZooKeeper, etcd, Chubby**).

---

## Chapter Roadmap & Navigation

| File | Topic | Key Concepts | Book / PDF Pages |
| :--- | :--- | :--- | :--- |
| [01-Consistency-Guarantees.md](01-Consistency-Guarantees.md) | Consistency Guarantees | ACID `C` vs. eventual consistency vs. linearizability vs. serializability; Ch 9 roadmap | pp. 321–323 \| PDF pp. 343–345 |
| [02-Linearizability.md](02-Linearizability.md) | Linearizability | Recency guarantee, linearization points, CAS, linearizability vs. serializability, locking/uniqueness/cross-channel deps, replication architectures, CAP theorem & critiques, Attiya–Welch delay bound | pp. 324–338 \| PDF pp. 346–360 |
| [03-Ordering-Guarantees.md](03-Ordering-Guarantees.md) | Ordering Guarantees | Causality, partial vs. total order, causal consistency, noncausal sequence generators, Lamport timestamps, why timestamps fail uniqueness, Total Order Broadcast & linearizable storage | pp. 339–352 \| PDF pp. 361–374 |
| [04-Distributed-Transactions-and-Consensus.md](04-Distributed-Transactions-and-Consensus.md) | Distributed Transactions & Consensus | FLP impossibility, 2PC, in-doubt problem, 3PC, XA/JTA, fault-tolerant consensus (4 properties), epoch/ballot numbering, quorum voting, ZooKeeper / etcd / Chubby | pp. 352–375 \| PDF pp. 374–397 |
| [05-Tradeoffs-and-Comparisons.md](05-Tradeoffs-and-Comparisons.md) | Tradeoffs & Comparisons | Side-by-side matrices: consistency models, clocks/timestamps, 2PC vs. consensus, CAP matrix, TOB vs. consensus, decision guide | Synthesis across pp. 321–375 |
| [06-Interview-Questions.md](06-Interview-Questions.md) | Interview Questions | 10 beginner, 10 intermediate, 10 advanced, and 5 scenario-based system design Q&As with detailed reasoning | Synthesis & practice |
| [07-Revision-Notes.md](07-Revision-Notes.md) | Revision Notes | High-yield cheat sheet, key theorems, formulas, mental models, and common traps | Quick review |

> **Page Note:** Chapter 9 text and Summary end on Book p. 375 | PDF p. 397. References [1]–[68] span Book pp. 375–380 | PDF pp. 397–402, with remaining pages through Book p. 384 | PDF p. 406 finishing references and the blank divider before Part III (PDF p. 406 has no extractable text).

---

## The Big Picture: Equivalence of Consensus Problems

One of Chapter 9's central insights is that many seemingly different distributed-systems problems are **mathematically equivalent** — solving any one of them lets you solve the others (Book pp. 351–352, 373–374 | PDF pp. 373–374, 395–396):

```mermaid
flowchart TD
    CONS["Fault-Tolerant Consensus"]
    TOB["Total Order Broadcast (Atomic Broadcast)"]
    CAS["Linearizable Compare-and-Set (CAS) Register"]
    LOCK["Distributed Locks, Leases & Leader Election"]
    AC["Atomic Transaction Commit (Nonblocking)"]
    UNIQ["Uniqueness Constraints (e.g., Usernames)"]
    COORD["Membership & Coordination Services (ZK / etcd)"]

    CONS <-->|"Repeated rounds / equivalence"| TOB
    TOB <-->|"Wait for delivery / gap-free inc-and-get"| CAS
    CAS <-->|"Acquire lock if null"| LOCK
    CAS <-->|"Claim key if absent"| UNIQ
    CONS <-->|"Reducible (wait for all vs majority)"| AC
    TOB -->|"Replicate state & watches"| COORD
```

*Explanation:* In a distributed system with crash-stop nodes and asynchronous networks, fault-tolerant consensus is the core building block. Total order broadcast is repeated rounds of consensus; a linearizable compare-and-set register (or atomic increment-and-get) can implement total order broadcast and vice versa; and locks, leases, leader election, uniqueness constraints, and membership/coordination services like ZooKeeper and etcd all rely on this same foundation.

---

## Prerequisites & Related Chapters

- **Previous:** [Chapter 8: The Trouble with Distributed Systems](../Chapter-08/README.md) — partial failures, unbounded network delays, unreliable clocks, GC pauses, and fencing tokens.
- **Related:** [Chapter 5: Replication](../Chapter-05/README.md) (single-leader, multi-leader, leaderless, version vectors), [Chapter 7: Transactions](../Chapter-07/README.md) (isolation levels, 2PL, SSI, serializability).
- **Next:** Part III begins with [Chapter 10: Batch Processing](../../03-Part-III-Derived-Data/Chapter-10/README.md) and continues into [Chapter 11: Stream Processing](../../03-Part-III-Derived-Data/Chapter-11/README.md), where Total Order Broadcast and logs power derived data architectures.
