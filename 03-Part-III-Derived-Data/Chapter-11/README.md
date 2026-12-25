# Chapter 11: Stream Processing

> **Source:** Martin Kleppmann, *Designing Data-Intensive Applications* (O'Reilly, 2017), Part III: Derived Data, Chapter 11, **Book pp. 439–488 | PDF pp. 461–510**.
> **Page convention:** `Book p. X | PDF p. Y`, where `PDF page = Book page + 22`.
> **Extraction note:** Book pp. 439–480 (PDF pp. 461–502) contain the chapter prose, figures 11-1 through 11-7, and summary. Book pp. 481–487 (PDF pp. 503–509) contain references. Book p. 488 (PDF p. 510) is the full-page rotated illustration opening Chapter 12 (*"Sea of Derived Data" / "Realm of Dataflow"*).

---

## Chapter Overview

In Chapter 10 (Batch Processing), input datasets are **bounded** — fixed size, known end, so operations like sorting can read all inputs before producing the first output (`Book p. 439 | PDF p. 461`). In reality, most data is **unbounded**: events arrive continuously over time, and waiting until the end of a day or hour to run a batch job introduces unacceptable latency.

Chapter 11 generalizes batch processing to **unbounded, continuous streams** of immutable events. Kleppmann connects three pillars:

1. **Transmitting event streams** — Moving from ephemeral, destructive-ack message brokers (AMQP/JMS) to durable, replayable, **partitioned logs** (Apache Kafka, Amazon Kinesis, DistributedLog).
2. **Databases and streams** — Bridging mutable database state and append-only event streams via **Change Data Capture (CDC)**, **Event Sourcing**, **CQRS**, **log compaction**, and the **state–stream duality**.
3. **Processing streams** — Applying real-time analytics, CEP, materialized view maintenance, and search over unbounded data while confronting **time** (event time vs. processing time, stragglers, windows), **stream joins** (stream-stream, stream-table, table-table), and **fault tolerance** (microbatching, checkpointing, atomic commits, idempotence).

---

## Files in This Chapter

| File | Scope & Key Concepts | Book / PDF Range |
| :--- | :--- | :--- |
| [01-Transmitting-Event-Streams.md](01-Transmitting-Event-Streams.md) | Events, producers/consumers, topics, direct messaging, traditional message brokers vs. DBs, load balancing vs. fan-out, acks/redelivery/reordering, partitioned logs, consumer offsets, ring buffer retention, lagging consumers, replay | Book pp. 440–451 \| PDF pp. 462–473 |
| [02-Databases-and-Streams.md](02-Databases-and-Streams.md) | Keeping systems in sync, dual-write pitfalls, CDC, initial snapshot, log compaction, API change streams, Event Sourcing, commands vs. events, state–stream duality, immutability advantages & limits, CQRS, concurrency control | Book pp. 451–464 \| PDF pp. 473–486 |
| [03-Processing-Streams.md](03-Processing-Streams.md) | CEP, stream analytics, materialized views, search on streams, actors vs. streams, event/processing/ingestion time, stragglers, three-timestamp trick, window types, stream joins, SCDs, microbatching, checkpointing, atomic commit, idempotence, state recovery | Book pp. 464–480 \| PDF pp. 486–502 |
| [04-Tradeoffs-and-Comparisons.md](04-Tradeoffs-and-Comparisons.md) | Side-by-side comparison matrices: Broker vs. Log, Dual Writes vs. CDC vs. Event Sourcing, Event vs. Processing Time, Windows, Stream Joins, Fault Tolerance | Synthesis across Ch. 11 |
| [05-Interview-Questions.md](05-Interview-Questions.md) | 10 beginner, 10 intermediate, 10 advanced, and 5 scenario-based system design Q&As with detailed reasoning | Synthesis across Ch. 11 |
| [06-Revision-Notes.md](06-Revision-Notes.md) | High-yield cheat sheet, formulas/heuristics, key quotes, diagram checklist, cross-chapter links | Synthesis across Ch. 11 |

---

## Chapter Mental Map

```mermaid
flowchart TD
    A["Chapter 11: Stream Processing"] --> B["1. Transmitting Event Streams"]
    A --> C["2. Databases and Streams"]
    A --> D["3. Processing Streams"]

    B --> B1["Direct Messaging (UDP, ZeroMQ, webhooks)"]
    B --> B2["Traditional Brokers (AMQP, JMS, destructive ack)"]
    B --> B3["Partitioned Logs (Kafka, offsets, replay, ring buffer)"]

    C --> C1["Problem: Dual Writes (race conditions, partial failure)"]
    C --> C2["Change Data Capture (WAL/binlog, snapshot, compaction)"]
    C --> C3["Event Sourcing and CQRS (immutable intent events)"]
    C --> C4["State-Stream Duality (log is truth, DB is cache)"]

    D --> D1["Uses: CEP, Analytics, Materialized Views, Search"]
    D --> D2["Time: Event vs Processing, Stragglers, 4 Window Types"]
    D --> D3["Joins: Stream-Stream, Stream-Table, Table-Table"]
    D --> D4["Fault Tolerance: Microbatch, Checkpoint, Idempotence, 2PC"]
```

*Explanation:* Chapter 11 progresses from the **transport layer** (how immutable events reliably reach consumers), to the **storage/integration layer** (how databases and event logs represent the same truth from opposite angles), and finally to the **computation layer** (how unbounded streams are transformed, windowed, joined, and recovered on failure).

---

## Cross-Chapter Connections

| Concept in Chapter 11 | Related Earlier / Later Chapter |
| :--- | :--- |
| Replication logs as event streams | Ch. 5: Replication (`Book p. 158`) |
| Log sequence numbers (LSN) & consumer offsets | Ch. 5: Setting up new followers (`Book p. 155`) |
| Reading your own writes with async derived views | Ch. 5: Replication lag (`Book p. 162`) |
| Multi-leader conflicts & dual writes | Ch. 5: Multi-leader replication (`Book p. 168`) |
| Partitioning topics to scale throughput | Ch. 6: Partitioning (`Book pp. 199–220`) |
| Single-threaded partition consumer (no locks) | Ch. 7: Actual serial execution (`Book p. 252`) |
| Fencing tokens for failover writers | Ch. 8: Unreliable clocks & locks (`Book p. 301`) |
| Total order broadcast & state machine replication | Ch. 9: Ordering guarantees (`Book pp. 348–350`) |
| Two-phase commit / XA atomic commit | Ch. 9: Distributed transactions (`Book pp. 354–360`) |
| Hash index compaction analogy | Ch. 3: Bitcask log compaction (`Book p. 72`) |
| Bounded batch processing vs. unbounded streams | Ch. 10: Batch processing (`Book pp. 389–438`) |
| Unbundling databases into dataflow pipelines | Ch. 12: Future of data systems (`Book pp. 489–552`) |

---

## Core Takeaway

> *"A stream processor is in some sense a batch processor that never ends, and a log-based message broker is the streaming equivalent of a filesystem."* (paraphrased summary of `Book pp. 479–480 | PDF pp. 501–502`)

---

## Navigation & Cross-Chapter Links

- **Previous:** [Chapter 10 — Batch Processing](../Chapter-10/README.md) · **Next:** [Chapter 12 — The Future of Data Systems](../Chapter-12/README.md)
- **Related:** [Ch 4 — Message Brokers & Avro](../../01-Part-I-Foundations/Chapter-04/02-Modes-of-Dataflow.md) · [Ch 5 — Replication Logs](../../02-Part-II-Distributed-Data/Chapter-05/01-Leaders-and-Followers.md) · [Ch 8 — Clocks & Fencing Tokens](../../02-Part-II-Distributed-Data/Chapter-08/03-Unreliable-Clocks.md) · [Ch 9 — Total Order Broadcast](../../02-Part-II-Distributed-Data/Chapter-09/03-Ordering-Guarantees.md)
