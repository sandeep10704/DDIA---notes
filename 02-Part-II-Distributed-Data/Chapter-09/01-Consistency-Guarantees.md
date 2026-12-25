# 01 — Consistency Guarantees

> **Source:** Book pp. 321–323 | PDF pp. 343–345

---

## 1. Why Distributed Abstractions Exist

In Chapter 8 we catalogued the hostile realities of distributed systems: packets get lost, delayed, duplicated, or reordered; clocks drift and jump; processes pause unpredictably (e.g., GC pauses); and nodes crash silently (Book p. 321 | PDF p. 343).

Chapter 7 solved a similar problem on a single machine with **transactions**: rather than forcing every application developer to think about disk crashes, power loss, and concurrent memory writes, the database provides an abstraction (ACID) that hides those faults.

Chapter 9 asks the analogous question for **distributed systems**: what abstractions allow an application to remain correct in the face of node crashes and network faults? The most famous of these abstractions is **consensus** — getting all surviving nodes to agree on something, such as who the current leader is during failover, so the system avoids split brain (Book pp. 321–322 | PDF pp. 343–344).

---

## 2. Disambiguating the Overloaded Word "Consistency"

The word *consistency* means completely different things in different contexts in data systems. Mixing them up is one of the most common sources of confusion in distributed systems interviews and design reviews.

> **Additional explanation (synthesizing Ch 5, Ch 7, and Ch 9):** Kleppmann explicitly warns against confusing distributed consistency with transaction isolation (Book p. 323 | PDF p. 345) and earlier distinguishes ACID consistency from CAP/distributed consistency (Ch 7, Book p. 224). Keeping all four concepts crisp is essential.

| Term | Domain | What It Actually Means | Who Enforces It? |
| :--- | :--- | :--- | :--- |
| **ACID Consistency (`C`)** | Data modeling / invariants | Application-defined invariants hold (e.g., debits equal credits, foreign keys valid). | Primarily the **application** (database helps with constraints like unique/FK). |
| **Eventual Consistency** | Distributed replication | If writes stop and you wait an unspecified time, all replicas eventually converge to the same value (Book p. 322 \| PDF p. 344). | The replicated database (via async replication, anti-entropy, CRDTs, LWW, etc.). |
| **Linearizability** | Distributed replication (single object) | Recency guarantee: the system behaves as if there were only **one copy** of the data, and every operation takes effect atomically at some point between its invocation and response (Book p. 324 \| PDF p. 346). | Single-leader (with care), consensus protocols (Raft, Paxos, Zab), coordination services. |
| **Serializability** | Transaction isolation (multi-object) | Concurrent multi-object transactions produce the same result as if they executed one after another in **some** serial order — not necessarily real-time order (Book p. 329 \| PDF p. 351). | Concurrency control (actual serial execution, 2PL, SSI). |

### Distributed Consistency vs. Transaction Isolation

Kleppmann highlights that distributed consistency models and transaction isolation levels (Chapter 7) are **mostly independent concerns**, though they overlap in some places (Book p. 323 | PDF p. 345):

- **Transaction isolation** protects against race conditions when multiple **concurrent transactions** execute at the same time (e.g., dirty reads, lost updates, write skew).
- **Distributed consistency** coordinates the state of **replicas** in the face of network delays, replication lag, and node faults.

For example, a single-leader database can offer **snapshot isolation** (a transaction isolation level) while being **eventually consistent** on asynchronous read replicas — or **strict serializability** when it combines both linearizability and serializability (explored in [02-Linearizability.md](02-Linearizability.md)).

---

## 3. Eventual Consistency: The Weakest Guarantee

Most replicated databases offer at least **eventual consistency** (also called **convergence**): if you stop writing to the database and wait some unspecified length of time, eventually all read requests will return the same value (Book p. 322 | PDF p. 344).

Key properties and hazards (Book p. 322 | PDF p. 344):

1. **No bound on convergence time:** "Eventually" says nothing about whether convergence takes 5 milliseconds, 5 minutes, or 5 hours.
2. **Arbitrary intermediate anomalies:** Before replicas converge, reads can return stale values or nothing at all (for example, writing a record and immediately reading from a follower that hasn't received it yet — violating read-after-write consistency).
3. **Hard to test and debug:** Because eventual consistency often *appears* to work during local development or low traffic on a healthy network, subtle bugs only manifest during network faults or high concurrency.
4. **Application burden:** Developers must either tolerate stale reads or build compensating application logic (unlike strong guarantees that hide replication lag).

```mermaid
flowchart LR
    subgraph Weak["Weaker Guarantees (Higher Availability / Lower Latency)"]
        EC["Eventual Consistency (Convergence only)"]
        CC["Causal Consistency (Preserves cause-before-effect)"]
    end
    subgraph Strong["Stronger Guarantees (Higher Latency / Coordination Cost)"]
        SEQ["Sequential Consistency (Total order, not real-time)"]
        LIN["Linearizability (Single-copy real-time recency)"]
        SS["Strict Serializability (Linearizable + Serializable)"]
    end

    EC --> CC --> SEQ --> LIN --> SS
```

*Explanation:* Consistency models form a spectrum from weak to strong (note: Serializability is orthogonal to Linearizability because it governs multi-object transactions rather than single-object recency; combining them produces Strict Serializability). Moving left to right gives stronger guarantees to applications, making them easier to reason about, but requires more coordination, adds latency, and reduces fault-tolerance under network partitions.

> **Additional explanation — not explicitly drawn as a single spectrum in Ch 9:** The book discusses Eventual (p. 322), Linearizability (p. 324), Strict Serializability (p. 329), Causal Consistency (p. 340), and Sequential Consistency (p. 350–351) at their respective points in the chapter; the diagram above synthesizes them for intuition.

---

## 4. Roadmap of Chapter 9

Kleppmann organizes Chapter 9 around three escalating questions (Book p. 323 | PDF p. 345):

1. **Linearizability** ([02-Linearizability.md](02-Linearizability.md), Book pp. 324–338 | PDF pp. 346–360): What is the strongest single-object consistency model, where do real systems actually *need* it, which replication architectures support it, and what does it cost (CAP theorem & network delay bounds)?
2. **Ordering Guarantees** ([03-Ordering-Guarantees.md](03-Ordering-Guarantees.md), Book pp. 339–352 | PDF pp. 361–374): How do causality, partial orders, total orders, Lamport timestamps, and Total Order Broadcast relate to linearizability?
3. **Distributed Transactions and Consensus** ([04-Distributed-Transactions-and-Consensus.md](04-Distributed-Transactions-and-Consensus.md), Book pp. 352–375 | PDF pp. 374–397): How do we solve atomic commit (2PC/XA) and fault-tolerant consensus (Paxos, Raft, Zab, VSR) so nodes reliably agree despite crashes and network partitions — and how do coordination services like ZooKeeper and etcd expose these primitives?

---

## Summary Takeaways

- Never use the bare word "consistent" in system design without qualifying it: *ACID invariant*, *eventually consistent*, *causally consistent*, *linearizable*, or *serializable*.
- Eventual consistency guarantees only eventual convergence — with no time bound and no protection against stale/anomalous reads before convergence.
- Distributed consistency (replica coordination) and transaction isolation (concurrent multi-object transactions) are distinct concepts.
