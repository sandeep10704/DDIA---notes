# 06 — Revision Notes (High-Yield Cheat Sheet)

> **Source:** *Designing Data-Intensive Applications*, Chapter 11, **Book pp. 439–488 | PDF pp. 461–510**.

---

## 1. One-Line Mental Models

- **Stream processing** = batch processing that never ends (`Book pp. 464, 479 | PDF pp. 486, 501`).
- **Log-based message broker** = the streaming equivalent of a filesystem (`Book p. 480 | PDF p. 502`).
- **Event** = small, self-contained, immutable record of something that happened (`Book p. 440 | PDF p. 462`).
- **Offset** = consumer's bookmark in a partition (like DB replication **LSN**, `Book p. 449 | PDF p. 471`).
- **Dual writes** = multi-leader replication without conflict resolution → silent divergence (`Book p. 453 | PDF p. 475`).
- **CDC** = turn the source DB into the single leader; stream its replication log to followers (`Book p. 454 | PDF p. 476`).
- **Log compaction** = keep only the latest value per key; `null` value (**tombstone**) deletes (`Book p. 456 | PDF p. 478`).
- **Event sourcing** = immutable domain *intent* events; current state is a derived cache (`Book pp. 457–458 | PDF pp. 479–480`).
- **CQRS** = separate write form (normalized/event log) from read form (multiple tailored views) (`Book p. 462 | PDF p. 484`).
- **CEP / Search on streams** = invert the DB: store queries, stream events past them (`Book pp. 465, 467 | PDF pp. 487, 489`).

---

## 2. Key Quotes & Equations

- **Pat Helland** (`Book p. 460 | PDF p. 482`): *"The truth is the log. The database is a cache of a subset of the log."*
- **State–Stream Duality** (`Book p. 460 | PDF p. 482`, Fig. 11-6):
  - $\text{state}(t) = \int_0^t \text{events}(\tau)\,d\tau$ (integrate/replay)
  - $\text{change stream}(t) = \frac{d}{dt}\text{state}(t)$ (differentiate/CDC)
- **Ring Buffer Retention Example** (`Book p. 450 | PDF p. 472`):
  - `6 TB HDD / 150 MB/s sequential write ≈ 11 hours` at max saturation (typically days–weeks in practice).
- **Three-Timestamp Trick** (`Book p. 471 | PDF p. 493`):
  - `offset ≈ t_recv(server) - t_sent(device)`
  - `adjusted_event_time ≈ t_event(device) + offset`
- **Table–Table Join Product Rule** (`Book p. 475 | PDF p. 497`, Footnote iii):
  - $(u \cdot v)' = u'v + uv'$

---

## 3. Must-Know Classifications

### Two Messaging Questions (`Book p. 441`)
1. Producer > consumer? → **Drop**, **buffer**, or **backpressure**.
2. Node crash? → Durable (disk/replication) vs. best-effort loss.

### Traditional Broker vs. Log-Based Broker (`Book pp. 443–451`)
- **AMQP/JMS:** delete on ack, per-msg load balancing, reordering under redelivery (Fig. 11-2), best for slow independent jobs.
- **Kafka/Kinesis/DistributedLog:** append-only partitioned log, consumer-controlled offset, replayable, trivial fan-out, max consumers = # partitions, head-of-line blocking, best for high-throughput ordered streams.

### CDC vs. Event Sourcing (`Book pp. 454–459`)
- **CDC:** low-level DB mutations, app unaware, log compaction OK, tools: Debezium, Maxwell, Bottled Water, Databus, Wormhole, Sherpa, GoldenGate.
- **Event Sourcing:** explicit immutable domain intent, **command** (rejectable) → **event** (fact), no key-based compaction, snapshots are optimization only.

### Five Uses of Stream Processing (`Book pp. 465–468`)
1. **CEP** (Esper, Apama, TIBCO StreamBase, SQLstream)
2. **Stream analytics** (Storm, Spark Streaming, Flink, Samza, Kafka Streams, Dataflow; optional probabilistic structs)
3. **Materialized views** (Samza, Kafka Streams + compacted topics)
4. **Search on streams** (Elasticsearch percolator)
5. **Message passing / RPC** (actors vs. dataflow pipelines)

### Four Window Types (`Book p. 472`)
1. **Tumbling** — fixed, non-overlapping (grid-aligned)
2. **Hopping** — fixed, overlapping (smoothed; aggregate tumbling sub-windows)
3. **Sliding** — events within interval of each other (event-aligned buffer)
4. **Session** — variable length per user, ends on inactivity timeout

### Three Stream Joins (`Book pp. 472–476`)
1. **Stream–Stream (Window):** search ⋈ click within 1 hr
2. **Stream–Table (Enrichment):** activity ⋈ local CDC copy of user profiles
3. **Table–Table (Materialized View):** tweets ⋈ follows → home timeline
- **Determinism fix:** **Slowly Changing Dimension (SCD)** → version ID per dimension change (**disables log compaction**).

### Fault Tolerance Mechanisms (`Book pp. 476–479`)
- **Microbatching (Spark Streaming):** ~1s blocks, implicit tumbling window, internal only.
- **Checkpointing (Flink):** barrier-triggered rolling snapshots, decouples window size, internal only.
- **Atomic commit:** Dataflow, VoltDB *(Kafka tx planned as of Mar 2017 per `Book p. 478 | PDF p. 500`; shipped in Kafka 0.11 Jun 2017)* — batches multiple messages per tx.
- **Idempotence + metadata:** store offset with value in external DB; needs deterministic replay, strict ordering, single writer + **fencing token** (`Book p. 301`).
- **State rebuild:** remote DB vs. local + replicated snapshot/compacted changelog vs. replay from input.

---

## 4. Common Traps to Avoid

- **Trap 1:** Assuming a single FIFO queue in RabbitMQ never reorders. *(Redelivery with multiple consumers reorders — Fig. 11-2!)*
- **Trap 2:** Thinking "dual writes to DB and search inside a try/catch" is atomic. *(Concurrent clients still silently diverge — Fig. 11-4!)*
- **Trap 3:** Assuming log compaction works for Event Sourcing. *(Compaction drops earlier intent events!)*
- **Trap 4:** Thinking stream analytics *must* be approximate. *(Bloom filters/HyperLogLog are optional memory optimizations, `Book p. 466`.)*
- **Trap 5:** Windowing by processing time for historical reports. *(Processor restarts create fake dips/spikes — Fig. 11-7!)*
- **Trap 6:** Calling Flink/Spark checkpointing "end-to-end exactly-once" without checking external sinks. *(Rollback cannot undo external side effects!)*
- **Trap 7:** Enabling log compaction on an SCD dimension topic used for historical replays. *(Destroys older versions needed by past invoices!)*

---

## 5. Key DDIA Figures Checklist

| Figure | Topic | Location |
| :--- | :--- | :--- |
| **Fig. 11-1** | Load balancing vs. fan-out | Book p. 445 \| PDF p. 467 |
| **Fig. 11-2** | Message reordering on redelivery | Book p. 446 \| PDF p. 468 |
| **Fig. 11-3** | Partitioned log & consumer group offsets | Book p. 448 \| PDF p. 470 |
| **Fig. 11-4** | Dual-write race condition (DB vs. search index) | Book p. 453 \| PDF p. 475 |
| **Fig. 11-5** | Change Data Capture (CDC) topology | Book p. 454 \| PDF p. 476 |
| **Fig. 11-6** | State–stream duality (integrate / differentiate) | Book p. 460 \| PDF p. 482 |
| **Fig. 11-7** | Processing-time restart artifact (fake dip & spike) | Book p. 470 \| PDF p. 492 |

---

## 6. Fast Self-Test (60-Second Recall)

1. Can you name the 4 differences between traditional message brokers and databases?
2. Why does `6 TB / 150 MB/s ≈ 11 hours` matter for scaling log-based brokers?
3. Draw dual writes (Fig. 11-4) vs. CDC (Fig. 11-5) from memory.
4. Why does Event Sourcing distinguish commands from events?
5. Contrast tumbling, hopping, sliding, and session windows in one sentence each.
6. What 4 assumptions are needed for offset-based idempotent sinks to give effectively-once delivery?
