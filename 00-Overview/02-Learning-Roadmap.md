# Learning Roadmap

> **Note:** This study guide is an *added organizational aid* (not from the book itself) built around Martin Kleppmann's chapter progression.

---

## Path A: Complete Mastery (A-to-Z)

| Stage | Chapters | Core Question Answered | Key Artifacts |
|---|---|---|---|
| 1. System Quality Goals | Ch 1 | What do reliability, scalability, and maintainability actually mean? | Percentiles, fan-out, fault taxonomy |
| 2. Data Representation | Ch 2 & Ch 4 | How should data be modeled, queried, encoded, and evolved safely? | Relational/doc/graph, Protobuf/Avro, compatibility rules |
| 3. Storage Internals | Ch 3 | How do databases lay out bytes on disk for OLTP vs. OLAP? | Hash index, LSM-Tree, B-Tree, columnar storage |
| 4. Scaling & Resilience | Ch 5 & Ch 6 | How do we copy and split data across machines? | Leader/multi-leader/leaderless, sharding, rebalancing, routing |
| 5. Concurrency & Safety | Ch 7 | What can go wrong when clients read and write concurrently? | ACID, Read Committed, SI/MVCC, 2PL, SSI |
| 6. Distributed Reality | Ch 8 & Ch 9 | Why do distributed systems fail, and how do nodes agree? | Partial failure, clocks, Fencing, Linearizability, CAP, 2PC, Consensus |
| 7. Data Integration | Ch 10 & Ch 11 | How do we derive datasets reliably offline and in real time? | MapReduce, joins, logs, CDC, event sourcing, stream time/windowing |
| 8. Architecture Synthesis | Ch 12 | How do we combine tools into correct, evolvable, ethical systems? | Unbundling, end-to-end correctness, privacy/ethics |

---

## Path B: Backend & System Design Interview Track

High-yield sequence for interview prep:
1. [Ch 1: Scalability & Percentiles](../01-Part-I-Foundations/Chapter-01/03-Scalability.md)
2. [Ch 3: LSM-Trees vs B-Trees & OLTP/OLAP](../01-Part-I-Foundations/Chapter-03/01-Data-Structures-That-Power-Your-Database.md)
3. [Ch 5: Replication & Lag Anomalies](../02-Part-II-Distributed-Data/Chapter-05/README.md)
4. [Ch 6: Partitioning, Hot Spots & Rebalancing](../02-Part-II-Distributed-Data/Chapter-06/README.md)
5. [Ch 7: Isolation Levels & Anomalies](../02-Part-II-Distributed-Data/Chapter-07/README.md)
6. [Ch 8: Unreliable Networks, Clocks & Fencing Tokens](../02-Part-II-Distributed-Data/Chapter-08/README.md)
7. [Ch 9: Linearizability, CAP, 2PC & Consensus](../02-Part-II-Distributed-Data/Chapter-09/README.md)
8. [Ch 11: Kafka/Partitioned Logs, CDC & Event Sourcing](../03-Part-III-Derived-Data/Chapter-11/README.md)
9. [Global Interview Handbook](../05-Global-Revision/09-Interview-Preparation-Handbook.md)

---

## Path C: Quick Revision Track (Before Interviews / Design Reviews)

1. Read each chapter's `Revision-Notes.md`.
2. Review [05-Global-Revision/07-System-Design-Tradeoffs.md](../05-Global-Revision/07-System-Design-Tradeoffs.md).
3. Trace diagrams in [06-Diagrams/](../06-Diagrams/01-Centralized-vs-Distributed-Architecture.md).
4. Spot-check unfamiliar terms in [07-Glossary/README.md](../07-Glossary/README.md).
