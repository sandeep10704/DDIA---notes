# References and Further Reading

> **Source:** *Designing Data-Intensive Applications* by Martin Kleppmann (O'Reilly Media, 2017). Preface: `Book p. xvi | PDF p. 18`.

The book does not include a separate bibliography appendix at the end; instead, every part introduction and every chapter concludes with its own numbered **References** list. The author also maintains a curated companion list of links to over **800 cited papers, blog posts, talks, documentation pages, bug trackers, and mailing list archives**:

- **Author-maintained reference repository:** `https://github.com/ept/ddia-references` (`Book p. xvi | PDF p. 18`)

---

## Where References Appear in the Source PDF

| Section | Approx. Reference Range in PDF | Notes |
|---|---|---|
| Part II Intro | PDF p. 170 (`Book p. 148`) | 4 references (Drepper NUMA, Stopford shared-disk/nothing, Stonebraker shared-nothing, McSherry COST) |
| Ch 1: Reliable, Scalable, Maintainable | PDF pp. 45–47 (`Book pp. 23–25`) | 34 references (incl. Dean & Barroso "Tail at Scale", Twitter fan-out, fault tolerance) |
| Ch 2: Data Models and Query Languages | PDF pp. 86–89 (`Book pp. 64–67`) | Relational, NoSQL, IMS/CODASYL, SPARQL, Cypher, Datalog |
| Ch 3: Storage and Retrieval | PDF pp. 125–130 (`Book pp. 103–108`) | Bitcask, LSM-Trees, B-Trees, C-Store, columnar compression |
| Ch 4: Encoding and Evolution | PDF pp. 162–165 (`Book pp. 140–143`) | 54 references (Thrift, Protobuf, Avro, REST/SOAP/RPC, actor frameworks) |
| Ch 5: Replication | PDF pp. 214–219 (`Book pp. 192–197`) | Leader/follower, CRDTs, Dynamo, vector clocks/version vectors |
| Ch 6: Partitioning | PDF pp. 239–241 (`Book pp. 217–219`) | Consistent hashing, secondary indexes, ZooKeeper, rebalancing |
| Ch 7: Transactions | PDF pp. 288–293 (`Book pp. 266–271`) | ACID, Berenson ANSI SQL critiques, MVCC, 2PL, Cahill SSI |
| Ch 8: Trouble with Distributed Systems | PDF pp. 334–340 (`Book pp. 312–318`) | 95 references (network faults, NTP, Spanner TrueTime, FLP, Byzantine) |
| Ch 9: Consistency and Consensus | PDF pp. 397–405 (`Book pp. 375–383`) | Herlihy & Wing linearizability, CAP, Lamport, 2PC, Paxos/Raft/Zab, ZooKeeper |
| Ch 10: Batch Processing | PDF pp. 453–458 (`Book pp. 431–436`) | 81 references (Unix, GFS/HDFS, MapReduce, Spark/Flink/Tez, Pregel, Hive/Pig) |
| Ch 11: Stream Processing | PDF pp. 501–509 (`Book pp. 479–487`) | Kafka, CDC, Event Sourcing, MillWheel, Dataflow model, Flink |
| Ch 12: The Future of Data Systems | PDF pp. 566–574 (`Book pp. 544–552`) | Unbundling, end-to-end argument, CALM, auditable systems, ethics & privacy |

---

## Foundational Papers Highlighted in DDIA

*(Curated reading guide — titles noted in the book's citations and chapters; check the author's repository above for direct links.)*

- **Storage & Analytics:** O'Neil et al. (LSM-Tree, 1996); Bayer & McCreight (B-Tree, 1972); Stonebraker et al. (C-Store, 2005).
- **Distributed Data:** DeCandia et al. (Amazon Dynamo, 2007); Chang et al. (Google Bigtable, 2006); Corbett et al. (Google Spanner, 2012).
- **Transactions & Isolation:** Berenson et al. (A Critique of ANSI SQL Isolation Levels, 1995); Cahill et al. (Serializable Snapshot Isolation, 2008).
- **Consistency & Consensus:** Lamport (Time, Clocks, and the Ordering of Events, 1978); Herlihy & Wing (Linearizability, 1990); Fischer, Lynch, Paterson (FLP Impossibility, 1985); Gilbert & Lynch (CAP Theorem, 2002); Lamport (Paxos, 1998/2001); Ongaro & Ousterhout (Raft, 2014); Hunt et al. (ZooKeeper, 2010).
- **Derived Data & Systems Philosophy:** Saltzer, Reed, Clark (End-to-End Arguments, 1984); Dean & Ghemawat (MapReduce, 2004); Kreps (The Log, 2013); Akidau et al. (The Dataflow Model, 2015); McSherry et al. (COST, 2015).

---

## Note on Source Attribution

Across all notes in this repository:
- Concepts drawn directly from the book cite **`Book p. X | PDF p. Y`**.
- Added explanations, mathematical derivations, and post-2017 context notes are explicitly labeled as additional commentary.
- Added code snippets (Python, SQL, Protobuf, Avro, Cypher, etc.) are explicitly labeled `"Additional implementation example — not in book"`.
