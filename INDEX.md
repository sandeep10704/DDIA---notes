# Designing Data-Intensive Applications — Complete A-to-Z Knowledge Base

> Source: *Designing Data-Intensive Applications: The Big Ideas Behind Reliable, Scalable, and Maintainable Systems* by Martin Kleppmann (O'Reilly Media, First Edition, 2017; 613 PDF pages).
> Original PDF (unmodified): [Designing_Data_Intensive_Applications.pdf](Designing_Data_Intensive_Applications.pdf) (symlink to `../Designing Data Intensive Applications.pdf`).
> Page numbering convention across all notes: **`Book p. X | PDF p. Y`** where `PDF page = Book page + 22` (verified on Chapters 1, 5, 10, Glossary, and Index).

---

## Navigation

### Overview & Tracking
- [PROGRESS.md](PROGRESS.md) — Processing status, PDF page ranges, checkpoints, and extraction notes
- [00-Overview/01-Book-Overview-and-Preface.md](00-Overview/01-Book-Overview-and-Preface.md)
- [00-Overview/02-Learning-Roadmap.md](00-Overview/02-Learning-Roadmap.md)
- [00-Overview/03-PDF-Structure-and-Page-Map.md](00-Overview/03-PDF-Structure-and-Page-Map.md)

---

### Part I: Foundations of Data Systems (Book pp. 1–146 | PDF pp. 23–168)

#### [Chapter 1: Reliable, Scalable, and Maintainable Applications](01-Part-I-Foundations/Chapter-01/README.md) (Book pp. 3–26 | PDF pp. 25–48)
- [01-Thinking-About-Data-Systems.md](01-Part-I-Foundations/Chapter-01/01-Thinking-About-Data-Systems.md)
- [02-Reliability.md](01-Part-I-Foundations/Chapter-01/02-Reliability.md)
- [03-Scalability.md](01-Part-I-Foundations/Chapter-01/03-Scalability.md)
- [04-Maintainability.md](01-Part-I-Foundations/Chapter-01/04-Maintainability.md)
- [05-Tradeoffs-and-Summary.md](01-Part-I-Foundations/Chapter-01/05-Tradeoffs-and-Summary.md)
- [06-Interview-Questions.md](01-Part-I-Foundations/Chapter-01/06-Interview-Questions.md)
- [07-Revision-Notes.md](01-Part-I-Foundations/Chapter-01/07-Revision-Notes.md)

#### [Chapter 2: Data Models and Query Languages](01-Part-I-Foundations/Chapter-02/README.md) (Book pp. 27–68 | PDF pp. 49–90)
- [01-Relational-vs-Document-Model.md](01-Part-I-Foundations/Chapter-02/01-Relational-vs-Document-Model.md)
- [02-Query-Languages-for-Data.md](01-Part-I-Foundations/Chapter-02/02-Query-Languages-for-Data.md)
- [03-Graph-Like-Data-Models.md](01-Part-I-Foundations/Chapter-02/03-Graph-Like-Data-Models.md)
- [04-Tradeoffs-and-Comparisons.md](01-Part-I-Foundations/Chapter-02/04-Tradeoffs-and-Comparisons.md)
- [05-Interview-Questions.md](01-Part-I-Foundations/Chapter-02/05-Interview-Questions.md)
- [06-Revision-Notes.md](01-Part-I-Foundations/Chapter-02/06-Revision-Notes.md)

#### [Chapter 3: Storage and Retrieval](01-Part-I-Foundations/Chapter-03/README.md) (Book pp. 69–110 | PDF pp. 91–132)
- [01-Data-Structures-That-Power-Your-Database.md](01-Part-I-Foundations/Chapter-03/01-Data-Structures-That-Power-Your-Database.md)
- [02-Transaction-Processing-or-Analytics.md](01-Part-I-Foundations/Chapter-03/02-Transaction-Processing-or-Analytics.md)
- [03-Column-Oriented-Storage.md](01-Part-I-Foundations/Chapter-03/03-Column-Oriented-Storage.md)
- [04-Tradeoffs-and-Comparisons.md](01-Part-I-Foundations/Chapter-03/04-Tradeoffs-and-Comparisons.md)
- [05-Interview-Questions.md](01-Part-I-Foundations/Chapter-03/05-Interview-Questions.md)
- [06-Revision-Notes.md](01-Part-I-Foundations/Chapter-03/06-Revision-Notes.md)

#### [Chapter 4: Encoding and Evolution](01-Part-I-Foundations/Chapter-04/README.md) (Book pp. 111–146 | PDF pp. 133–168)
- [01-Formats-for-Encoding-Data.md](01-Part-I-Foundations/Chapter-04/01-Formats-for-Encoding-Data.md)
- [02-Modes-of-Dataflow.md](01-Part-I-Foundations/Chapter-04/02-Modes-of-Dataflow.md)
- [03-Compatibility-and-Tradeoffs.md](01-Part-I-Foundations/Chapter-04/03-Compatibility-and-Tradeoffs.md)
- [04-Interview-Questions.md](01-Part-I-Foundations/Chapter-04/04-Interview-Questions.md)
- [05-Revision-Notes.md](01-Part-I-Foundations/Chapter-04/05-Revision-Notes.md)

---

### Part II: Distributed Data (Book pp. 147–384 | PDF pp. 169–406)

#### [Chapter 5: Replication](02-Part-II-Distributed-Data/Chapter-05/README.md) (Book pp. 151–198 | PDF pp. 173–220)
- [01-Leaders-and-Followers.md](02-Part-II-Distributed-Data/Chapter-05/01-Leaders-and-Followers.md)
- [02-Problems-with-Replication-Lag.md](02-Part-II-Distributed-Data/Chapter-05/02-Problems-with-Replication-Lag.md)
- [03-Multi-Leader-Replication.md](02-Part-II-Distributed-Data/Chapter-05/03-Multi-Leader-Replication.md)
- [04-Leaderless-Replication.md](02-Part-II-Distributed-Data/Chapter-05/04-Leaderless-Replication.md)
- [05-Tradeoffs-and-Comparisons.md](02-Part-II-Distributed-Data/Chapter-05/05-Tradeoffs-and-Comparisons.md)
- [06-Interview-Questions.md](02-Part-II-Distributed-Data/Chapter-05/06-Interview-Questions.md)
- [07-Revision-Notes.md](02-Part-II-Distributed-Data/Chapter-05/07-Revision-Notes.md)

#### [Chapter 6: Partitioning](02-Part-II-Distributed-Data/Chapter-06/README.md) (Book pp. 199–220 | PDF pp. 221–242)
- [01-Partitioning-and-Replication.md](02-Part-II-Distributed-Data/Chapter-06/01-Partitioning-and-Replication.md)
- [02-Partitioning-of-Key-Value-Data.md](02-Part-II-Distributed-Data/Chapter-06/02-Partitioning-of-Key-Value-Data.md)
- [03-Partitioning-and-Secondary-Indexes.md](02-Part-II-Distributed-Data/Chapter-06/03-Partitioning-and-Secondary-Indexes.md)
- [04-Rebalancing-Partitions.md](02-Part-II-Distributed-Data/Chapter-06/04-Rebalancing-Partitions.md)
- [05-Request-Routing.md](02-Part-II-Distributed-Data/Chapter-06/05-Request-Routing.md)
- [06-Tradeoffs-and-Comparisons.md](02-Part-II-Distributed-Data/Chapter-06/06-Tradeoffs-and-Comparisons.md)
- [07-Interview-Questions.md](02-Part-II-Distributed-Data/Chapter-06/07-Interview-Questions.md)
- [08-Revision-Notes.md](02-Part-II-Distributed-Data/Chapter-06/08-Revision-Notes.md)

#### [Chapter 7: Transactions](02-Part-II-Distributed-Data/Chapter-07/README.md) (Book pp. 221–272 | PDF pp. 243–294)
- [01-Concept-of-a-Transaction.md](02-Part-II-Distributed-Data/Chapter-07/01-Concept-of-a-Transaction.md)
- [02-Weak-Isolation-Levels.md](02-Part-II-Distributed-Data/Chapter-07/02-Weak-Isolation-Levels.md)
- [03-Serializability.md](02-Part-II-Distributed-Data/Chapter-07/03-Serializability.md)
- [04-Tradeoffs-and-Comparisons.md](02-Part-II-Distributed-Data/Chapter-07/04-Tradeoffs-and-Comparisons.md)
- [05-Interview-Questions.md](02-Part-II-Distributed-Data/Chapter-07/05-Interview-Questions.md)
- [06-Revision-Notes.md](02-Part-II-Distributed-Data/Chapter-07/06-Revision-Notes.md)

#### [Chapter 8: The Trouble with Distributed Systems](02-Part-II-Distributed-Data/Chapter-08/README.md) (Book pp. 273–320 | PDF pp. 295–342)
- [01-Faults-and-Partial-Failures.md](02-Part-II-Distributed-Data/Chapter-08/01-Faults-and-Partial-Failures.md)
- [02-Unreliable-Networks.md](02-Part-II-Distributed-Data/Chapter-08/02-Unreliable-Networks.md)
- [03-Unreliable-Clocks.md](02-Part-II-Distributed-Data/Chapter-08/03-Unreliable-Clocks.md)
- [04-Knowledge-Truth-and-Lies.md](02-Part-II-Distributed-Data/Chapter-08/04-Knowledge-Truth-and-Lies.md)
- [05-Tradeoffs-and-Summary.md](02-Part-II-Distributed-Data/Chapter-08/05-Tradeoffs-and-Summary.md)
- [06-Interview-Questions.md](02-Part-II-Distributed-Data/Chapter-08/06-Interview-Questions.md)
- [07-Revision-Notes.md](02-Part-II-Distributed-Data/Chapter-08/07-Revision-Notes.md)

#### [Chapter 9: Consistency and Consensus](02-Part-II-Distributed-Data/Chapter-09/README.md) (Book pp. 321–384 | PDF pp. 343–406)
- [01-Consistency-Guarantees.md](02-Part-II-Distributed-Data/Chapter-09/01-Consistency-Guarantees.md)
- [02-Linearizability.md](02-Part-II-Distributed-Data/Chapter-09/02-Linearizability.md)
- [03-Ordering-Guarantees.md](02-Part-II-Distributed-Data/Chapter-09/03-Ordering-Guarantees.md)
- [04-Distributed-Transactions-and-Consensus.md](02-Part-II-Distributed-Data/Chapter-09/04-Distributed-Transactions-and-Consensus.md)
- [05-Tradeoffs-and-Comparisons.md](02-Part-II-Distributed-Data/Chapter-09/05-Tradeoffs-and-Comparisons.md)
- [06-Interview-Questions.md](02-Part-II-Distributed-Data/Chapter-09/06-Interview-Questions.md)
- [07-Revision-Notes.md](02-Part-II-Distributed-Data/Chapter-09/07-Revision-Notes.md)

---

### Part III: Derived Data (Book pp. 385–552 | PDF pp. 407–574)

#### [Chapter 10: Batch Processing](03-Part-III-Derived-Data/Chapter-10/README.md) (Book pp. 389–438 | PDF pp. 411–460)
- [01-Batch-Processing-with-Unix-Tools.md](03-Part-III-Derived-Data/Chapter-10/01-Batch-Processing-with-Unix-Tools.md)
- [02-MapReduce-and-Distributed-Filesystems.md](03-Part-III-Derived-Data/Chapter-10/02-MapReduce-and-Distributed-Filesystems.md)
- [03-Beyond-MapReduce.md](03-Part-III-Derived-Data/Chapter-10/03-Beyond-MapReduce.md)
- [04-Tradeoffs-and-Comparisons.md](03-Part-III-Derived-Data/Chapter-10/04-Tradeoffs-and-Comparisons.md)
- [05-Interview-Questions.md](03-Part-III-Derived-Data/Chapter-10/05-Interview-Questions.md)
- [06-Revision-Notes.md](03-Part-III-Derived-Data/Chapter-10/06-Revision-Notes.md)

#### [Chapter 11: Stream Processing](03-Part-III-Derived-Data/Chapter-11/README.md) (Book pp. 439–488 | PDF pp. 461–510)
- [01-Transmitting-Event-Streams.md](03-Part-III-Derived-Data/Chapter-11/01-Transmitting-Event-Streams.md)
- [02-Databases-and-Streams.md](03-Part-III-Derived-Data/Chapter-11/02-Databases-and-Streams.md)
- [03-Processing-Streams.md](03-Part-III-Derived-Data/Chapter-11/03-Processing-Streams.md)
- [04-Tradeoffs-and-Comparisons.md](03-Part-III-Derived-Data/Chapter-11/04-Tradeoffs-and-Comparisons.md)
- [05-Interview-Questions.md](03-Part-III-Derived-Data/Chapter-11/05-Interview-Questions.md)
- [06-Revision-Notes.md](03-Part-III-Derived-Data/Chapter-11/06-Revision-Notes.md)

#### [Chapter 12: The Future of Data Systems](03-Part-III-Derived-Data/Chapter-12/README.md) (Book pp. 489–552 | PDF pp. 511–574)
- [01-Data-Integration.md](03-Part-III-Derived-Data/Chapter-12/01-Data-Integration.md)
- [02-Unbundling-Databases.md](03-Part-III-Derived-Data/Chapter-12/02-Unbundling-Databases.md)
- [03-Aiming-for-Correctness.md](03-Part-III-Derived-Data/Chapter-12/03-Aiming-for-Correctness.md)
- [04-Doing-the-Right-Thing.md](03-Part-III-Derived-Data/Chapter-12/04-Doing-the-Right-Thing.md)
- [05-Tradeoffs-and-Summary.md](03-Part-III-Derived-Data/Chapter-12/05-Tradeoffs-and-Summary.md)
- [06-Interview-Questions.md](03-Part-III-Derived-Data/Chapter-12/06-Interview-Questions.md)
- [07-Revision-Notes.md](03-Part-III-Derived-Data/Chapter-12/07-Revision-Notes.md)

---

### Appendix, References, Global Revision, Diagrams & Glossary

- **04-Appendix-and-References/**
  - [01-Part-Introductions-Summary.md](04-Appendix-and-References/01-Part-Introductions-Summary.md)
  - [02-References-and-Further-Reading.md](04-Appendix-and-References/02-References-and-Further-Reading.md)
  - [03-PDF-Extraction-and-Image-Notes.md](04-Appendix-and-References/03-PDF-Extraction-and-Image-Notes.md)
- **05-Global-Revision/**
  - [01-Complete-Book-Summary.md](05-Global-Revision/01-Complete-Book-Summary.md)
  - [02-Distributed-Systems-Fundamentals.md](05-Global-Revision/02-Distributed-Systems-Fundamentals.md)
  - [03-Database-Architecture-Reference.md](05-Global-Revision/03-Database-Architecture-Reference.md)
  - [04-Replication-and-Partitioning-Reference.md](05-Global-Revision/04-Replication-and-Partitioning-Reference.md)
  - [05-Transactions-and-Consistency-Reference.md](05-Global-Revision/05-Transactions-and-Consistency-Reference.md)
  - [06-Stream-and-Batch-Processing-Reference.md](05-Global-Revision/06-Stream-and-Batch-Processing-Reference.md)
  - [07-System-Design-Tradeoffs.md](05-Global-Revision/07-System-Design-Tradeoffs.md)
  - [08-Most-Important-Diagrams.md](05-Global-Revision/08-Most-Important-Diagrams.md)
  - [09-Interview-Preparation-Handbook.md](05-Global-Revision/09-Interview-Preparation-Handbook.md)
- **06-Diagrams/**
  - [01-Centralized-vs-Distributed-Architecture.md](06-Diagrams/01-Centralized-vs-Distributed-Architecture.md)
  - [02-Database-Architecture.md](06-Diagrams/02-Database-Architecture.md)
  - [03-Replication-Architecture.md](06-Diagrams/03-Replication-Architecture.md)
  - [04-Partitioning-Architecture.md](06-Diagrams/04-Partitioning-Architecture.md)
  - [05-Transaction-Processing.md](06-Diagrams/05-Transaction-Processing.md)
  - [06-Distributed-System-Communication.md](06-Diagrams/06-Distributed-System-Communication.md)
  - [07-Stream-and-Batch-Processing.md](06-Diagrams/07-Stream-and-Batch-Processing.md)
  - [08-Data-Integration-and-Unbundling.md](06-Diagrams/08-Data-Integration-and-Unbundling.md)
- **07-Glossary/**
  - [README.md](07-Glossary/README.md)
  - [A-F.md](07-Glossary/A-F.md)
  - [G-L.md](07-Glossary/G-L.md)
  - [M-R.md](07-Glossary/M-R.md)
  - [S-Z.md](07-Glossary/S-Z.md)
- [COMPLETION-REPORT.md](COMPLETION-REPORT.md) *(created in Phase 7)*

---

## Recommended Learning Order

1. **First Pass (Foundations):** `00-Overview` → Ch 1 → Ch 2 → Ch 3 → Ch 4 (understand single-node fundamentals, data models, storage engines, serialization/compatibility).
2. **Core Distributed Systems:** Ch 5 → Ch 6 → Ch 7 → Ch 8 → Ch 9 (understand replication, partitioning, transactions/isolation, distributed faults/clocks, linearizability & consensus).
3. **Large-Scale Derived Data & Architecture:** Ch 10 → Ch 11 → Ch 12 (understand batch processing, stream processing, CDC/event sourcing, unbundling, correctness).
4. **Interview & Revision Pass:** `05-Global-Revision/` → `06-Diagrams/` → each chapter's `Interview-Questions.md` and `Revision-Notes.md` → `07-Glossary/`.
