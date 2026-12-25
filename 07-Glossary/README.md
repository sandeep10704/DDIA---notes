# Alphabetical Glossary — Designing Data-Intensive Applications

> Back to [Knowledge Base Index](../INDEX.md)

This glossary brings together **all 61 entries** from Martin Kleppmann's original DDIA Glossary (**Book pp. 553–558 | PDF pp. 575–580**), rewritten in clear original prose with direct links into our chapter notes, alongside **48 additional high-value technical terms** that recur throughout the book and system design interviews.

---

## Navigation

| Volume | Letter Range | Book Glossary Terms | Added DDIA Terms | Total Entries |
| :--- | :--- | :---: | :---: | :---: |
| [A–F.md](A-F.md) | A through F | 23 | 13 | 36 |
| [G–L.md](G-L.md) | G through L | 11 | 10 | 21 |
| [M–R.md](M-R.md) | M through R | 11 | 12 | 23 |
| [S–Z.md](S-Z.md) | S through Z | 16 | 13 | 29 |
| **Total** | **A–Z** | **61** | **48** | **109** |

---

## Attribution & Citation Convention

- **Book Glossary Terms (61 entries):** Every term appearing in the book's Glossary (*Book pp. 553–558 | PDF pp. 575–580*) is included and rewritten in original prose. Each entry cites its glossary location as `Book p. X | PDF p. Y` (using the verified offset `PDF page = Book page + 22`), lists main-text cross-references cited by the glossary, and links directly to the corresponding chapter Markdown note(s).
  - Note: *CAP theorem*, *idempotent* (*idempotence*), *two-phase commit (2PC)*, and *two-phase locking (2PL)* appear in the book's original glossary and are therefore cited as book glossary terms rather than added terms.
  - *flow control* appears in the book's glossary as a cross-reference to *backpressure* and is retained for completeness.
- **Additional DDIA Terms (48 entries):** Key technical concepts covered in the main chapters (and frequently tested in interviews) that do not have standalone entries in the book's glossary are explicitly tagged **`[Added term — not in book glossary]`**. These entries link directly to the chapter notes where they are explained in depth.

---

## Source Verification Notes

- Source PDF pages read: **PDF pp. 575–580** (**Book pp. 553–558**), 6 pages total.
- All 6 glossary pages extracted cleanly with no blank or unreadable pages.
- Every relative Markdown link in this folder targets an existing file in `DDIA-Complete-Notes/`.

---

## Quick Letter Jump

- **A–F:** [ACID](A-F.md#acid) · [asynchronous](A-F.md#asynchronous) · [atomic](A-F.md#atomic) · [Avro](A-F.md#avro-apache-avro) · [backpressure](A-F.md#backpressure) · [batch process](A-F.md#batch-process) · [Bloom filter](A-F.md#bloom-filter) · [bounded](A-F.md#bounded) · [Byzantine fault](A-F.md#byzantine-fault) · [cache](A-F.md#cache) · [CAP theorem](A-F.md#cap-theorem) · [causality](A-F.md#causality) · [CDC](A-F.md#change-data-capture-cdc) · [consensus](A-F.md#consensus) · [CRDT](A-F.md#crdt-conflict-free-replicated-data-type) · [Cypher](A-F.md#cypher) · [Datalog](A-F.md#datalog) · [data warehouse](A-F.md#data-warehouse) · [declarative](A-F.md#declarative) · [denormalize](A-F.md#denormalize) · [derived data](A-F.md#derived-data) · [deterministic](A-F.md#deterministic) · [distributed](A-F.md#distributed) · [dual writes](A-F.md#dual-writes) · [durable](A-F.md#durable) · [ETL](A-F.md#etl) · [event sourcing](A-F.md#event-sourcing) · [eventual consistency](A-F.md#eventual-consistency) · [failover](A-F.md#failover) · [fault-tolerant](A-F.md#fault-tolerant) · [fencing token](A-F.md#fencing-token) · [flow control](A-F.md#flow-control) · [follower](A-F.md#follower) · [full-text search](A-F.md#full-text-search)
- **G–L:** [graph](G-L.md#graph) · [happens-before](G-L.md#happens-before-relationship) · [hash](G-L.md#hash) · [hinted handoff](G-L.md#hinted-handoff) · [hot spot](G-L.md#hot-spot) · [idempotent](G-L.md#idempotent-idempotence) · [index](G-L.md#index) · [isolation](G-L.md#isolation) · [join](G-L.md#join) · [Kappa architecture](G-L.md#kappa-architecture) · [Lambda architecture](G-L.md#lambda-architecture) · [Lamport timestamp](G-L.md#lamport-timestamp) · [last write wins](G-L.md#last-write-wins-lww) · [leader](G-L.md#leader) · [lease](G-L.md#lease) · [linearizable](G-L.md#linearizable-linearizability) · [locality](G-L.md#locality) · [lock](G-L.md#lock) · [log](G-L.md#log) · [lost update](G-L.md#lost-update) · [LSM-tree](G-L.md#lsm-tree-log-structured-merge-tree)
- **M–R:** [MapReduce](M-R.md#mapreduce) · [materialize](M-R.md#materialize) · [memtable](M-R.md#memtable) · [monotonic clock](M-R.md#monotonic-clock) · [monotonic reads](M-R.md#monotonic-reads) · [MVCC](M-R.md#mvcc-multi-version-concurrency-control) · [node](M-R.md#node) · [normalized](M-R.md#normalized) · [OLAP](M-R.md#olap) · [OLTP](M-R.md#oltp) · [partial order](M-R.md#partial-order) · [partitioning](M-R.md#partitioning) · [percentile](M-R.md#percentile) · [phantom](M-R.md#phantom) · [primary key](M-R.md#primary-key) · [Protobuf](M-R.md#protobuf-protocol-buffers) · [quorum](M-R.md#quorum) · [read committed](M-R.md#read-committed) · [read repair](M-R.md#read-repair) · [read skew](M-R.md#read-skew) · [read-your-writes](M-R.md#read-your-writes) · [rebalance](M-R.md#rebalance) · [replication](M-R.md#replication)
- **S–Z:** [schema](S-Z.md#schema) · [secondary index](S-Z.md#secondary-index) · [serializable](S-Z.md#serializable) · [SSI](S-Z.md#serializable-snapshot-isolation-ssi) · [shared-nothing](S-Z.md#shared-nothing) · [skew](S-Z.md#skew) · [sloppy quorum](S-Z.md#sloppy-quorum) · [snapshot isolation](S-Z.md#snapshot-isolation) · [split brain](S-Z.md#split-brain) · [SSTable](S-Z.md#sstable-sorted-string-table) · [stored procedure](S-Z.md#stored-procedure) · [stream process](S-Z.md#stream-process) · [synchronous](S-Z.md#synchronous) · [system of record](S-Z.md#system-of-record) · [tail latency](S-Z.md#tail-latency) · [timeout](S-Z.md#timeout) · [tombstone](S-Z.md#tombstone) · [total order](S-Z.md#total-order) · [total order broadcast](S-Z.md#total-order-broadcast) · [transaction](S-Z.md#transaction) · [2PC](S-Z.md#two-phase-commit-2pc) · [2PL](S-Z.md#two-phase-locking-2pl) · [unbounded](S-Z.md#unbounded) · [varint](S-Z.md#varint) · [version vector](S-Z.md#version-vector) · [WAL](S-Z.md#write-ahead-log-wal) · [write skew](S-Z.md#write-skew) · [ZigZag encoding](S-Z.md#zigzag-encoding) · [ZooKeeper](S-Z.md#zookeeper)
