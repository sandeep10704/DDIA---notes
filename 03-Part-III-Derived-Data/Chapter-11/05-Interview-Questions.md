# 05 — Interview Questions & Answers

> **Source:** Synthesis of *Designing Data-Intensive Applications*, Chapter 11, **Book pp. 439–480 | PDF pp. 461–502**.
> Contains **10 beginner**, **10 intermediate**, **10 advanced**, and **5 scenario-based system design** questions — all with detailed reasoning answers.

---

## Beginner Questions (1–10)

### B1. What distinguishes stream processing from batch processing?
**Answer:** Batch processing operates on a **bounded** dataset of fixed size (`Book p. 439 | PDF p. 461`), so an operator like sorting can consume the entire input before producing its first output. Stream processing operates on **unbounded** data that arrives continuously over time (`Book p. 440 | PDF p. 462`). Rather than waiting hours or days for an artificial slice of data to finish, stream processing reacts event-by-event for low latency. Because streams never end, global sorting is impossible and fault tolerance cannot restart a multi-year job from scratch.

### B2. What is an "event" in stream processing?
**Answer:** An event is a small, self-contained, **immutable** record describing something that happened at a point in time, usually including a timestamp (`Book p. 440 | PDF p. 462`). It is generated once by a producer and may be read by many consumers, organized into named topics or streams.

### B3. Why is polling a database a poor substitute for a messaging system?
**Answer:** As consumers demand lower latency, they must poll more frequently (`Book p. 440 | PDF p. 462`). Most polls return zero new rows yet consume CPU, connections, and disk I/O. Dedicated messaging systems push or notify consumers of new events as they arrive.

### B4. What are the two defining questions that differentiate messaging systems?
**Answer:** (`Book pp. 441–442 | PDF pp. 463–464`):
1. What happens if **producers send faster than consumers can process**? Options: drop messages, buffer in a queue, or apply backpressure (flow control).
2. What happens if **nodes crash or go offline**? Must messages survive durably (disk/replication, trading throughput/latency), or can occasional drops be tolerated?

### B5. What is the difference between load balancing and fan-out?
**Answer:** In **load balancing** (shared queue), each message goes to **one** consumer in a group so workers share the workload. In **fan-out** (topic subscription), each message is delivered to **every** independent consumer (`Book pp. 444–445 | PDF pp. 466–467`, Fig. 11-1). Both can be combined by having multiple consumer groups (fan-out) with multiple workers per group (load balancing).

### B6. How do message brokers differ from databases?
**Answer:** Four practical differences (`Book pp. 443–444 | PDF pp. 465–466`): (1) databases retain data until explicitly deleted, while traditional brokers delete messages once acknowledged; (2) brokers assume short queues/small working sets and degrade when spilling to disk; (3) databases support secondary indexes and ad-hoc queries, while brokers use topic subscriptions; (4) databases return point-in-time snapshots, while brokers push live notifications.

### B7. What is a consumer offset in Kafka?
**Answer:** A monotonically increasing integer identifying the consumer's current position inside a single partition (`Book p. 449 | PDF p. 471`). It means all messages with offsets `< current_offset` have been processed. It is analogous to a log sequence number (LSN) in database replication (`Book p. 155`).

### B8. What is the dual-write problem?
**Answer:** When application code explicitly writes to two or more independent systems (e.g., an OLTP database and a search index), concurrent clients can interleave writes in opposite orders causing **silent permanent divergence**, and partial failures leave one system updated and the other stale (`Book pp. 452–453 | PDF pp. 474–475`, Fig. 11-4).

### B9. What is Change Data Capture (CDC)?
**Answer:** Extracting every committed write from a database's replication log (e.g., WAL, binlog, oplog) as an ordered stream of change events so derived systems (search indexes, caches, warehouses) act as followers of the single-leader database (`Book pp. 454–455 | PDF pp. 476–477`, Fig. 11-5).

### B10. What are the four types of stream windows?
**Answer:** (`Book p. 472 | PDF p. 494`):
- **Tumbling:** Fixed length, non-overlapping (each event in 1 window).
- **Hopping:** Fixed length, overlapping (smoothed metrics).
- **Sliding:** All events within an interval of each other (not grid-aligned).
- **Session:** Variable length per user, closed after an inactivity gap.

---

## Intermediate Questions (11–20)

### I1. How can combining load balancing and message redelivery reorder messages in AMQP/JMS?
**Answer:** Suppose Consumer 1 handles `m2` and Consumer 2 takes `m3` (`Book p. 446 | PDF p. 468`, Fig. 11-2). While Consumer 2 is stuck on `m3`, Consumer 1 receives and acks `m4`. Then Consumer 2 crashes before acking `m3`. The broker redelivers `m3` to Consumer 1, which processes `m2, m4, m3, m5` — out of order! This corrupts causally dependent updates unless each consumer has its own queue or you use a partitioned log.

### I2. Why does a log-based broker avoid throughput collapse under huge backlogs?
**Answer:** Memory-first brokers stay fast only while queues fit in RAM; spilling to disk triggers random I/O and sharp slowdowns (`Book p. 444 | PDF p. 466`). Log-based brokers **always** perform sequential append-only disk writes regardless of how much backlog exists, using segments as a fixed-size ring buffer (`Book p. 450 | PDF p. 472`). Throughput stays flat whether retaining 1 MB or 5 TB.

### I3. What limits horizontal scaling of consumers in a Kafka consumer group?
**Answer:** Because the broker assigns **entire partitions** to consumers (to preserve strict ordering and simple single-offset tracking), the maximum number of active consumers in a group equals the **number of partitions** (`Book p. 449 | PDF p. 471`). Additionally, a single slow message causes head-of-line blocking for that entire partition.

### I4. What happens if a Kafka consumer is shut down for maintenance for 24 hours?
**Answer:** While paused, it consumes zero CPU/memory on the broker — only its offset integer remains (`Book p. 451 | PDF p. 473`). When restarted, if its offset is still within the broker's retention window (e.g., 7 days), it seamlessly catches up. If the retention window expired and old segments were deleted, those messages are **permanently missed** — which is why monitoring consumer lag is essential (`Book p. 450 | PDF p. 472`).

### I5. How do you bootstrap a brand-new search index from a CDC stream when retention is only 7 days?
**Answer:** Take a **consistent snapshot** of the source database tied to a known log position/offset, load that snapshot into the search index, and then start consuming the CDC log strictly from that offset (`Book p. 455 | PDF p. 477`). Alternatively, if the CDC topic uses **log compaction**, the new index can read directly from offset 0 of the compacted topic (`Book p. 456 | PDF p. 478`).

### I6. How does log compaction handle deletes?
**Answer:** Deleting a key appends a special record with a `null` value called a **tombstone** (`Book p. 456 | PDF p. 478`). Consumers observing the tombstone delete the key from their local views. Later, background compaction removes both prior records for that key and eventually the tombstone itself so storage tracks only live keys.

### I7. How does Event Sourcing differ from CDC?
**Answer:** CDC observes a mutable database from the outside, emitting low-level row mutations; the application is unaware of CDC (`Book pp. 457–458 | PDF pp. 479–480`). Event Sourcing builds the application around immutable, high-level domain events that express **intent** (e.g., `StudentCancelledEnrollment` instead of deleting a row). Because intent events do not simply overwrite prior records, Event Sourcing generally cannot use key-based log compaction the way CDC can.

### I8. What is the difference between a command and an event in Event Sourcing?
**Answer:** A **command** is a user request that **can fail validation** and be rejected (e.g., username already taken). Once accepted, it becomes an **event** — an immutable historical fact (`Book p. 459 | PDF p. 481`). Downstream consumers cannot reject events because others may already have seen them. Validation must happen synchronously before publishing (e.g., serializable transaction or two-step reservation + confirmation).

### I9. Why is processing-time windowing dangerous during processor restarts?
**Answer:** When a processor pauses or restarts for 1 minute, incoming events queue up (`Book p. 470 | PDF p. 492`, Fig. 11-7). Processing-time windowing reports a **fake drop to 0** during downtime followed by a **fake spike** while draining the backlog — distorting dashboards and triggering bogus alerts even though real traffic was constant.

### I10. Why can't a stream processor simply embed the search query inside click events to avoid a stream–stream join?
**Answer:** Embedding the query inside the click event only works when a user actually clicks (`Book p. 473 | PDF p. 495`). You would completely miss **unclicked searches**, making it impossible to calculate click-through rate (CTR) or measure search relevance failures.

---

## Advanced Questions (21–30)

### A1. Explain the calculus analogy for state–stream duality and where it breaks down.
**Answer:** Integrating an event stream over time yields current state: $\text{state}(t) = \int_0^t \text{events}(\tau)\,d\tau$. Differentiating mutable state over time produces the changelog stream: $\text{change stream}(t) = \frac{d}{dt}\text{state}(t)$ (`Book pp. 459–460 | PDF pp. 481–482`, Fig. 11-6). Log compaction bridges them by storing latest state inside the log itself. The analogy breaks down at higher orders because a "second derivative" of state has no practical meaning.

### A2. Explain the calculus product-rule analogy for table–table joins.
**Answer:** Maintaining a materialized join of two tables $u$ (tweets) and $v$ (follows) requires responding to mutations in **either** table (`Book p. 475 | PDF p. 497`, Footnote iii): $(u \cdot v)' = u'v + uv'$. A new/deleted tweet joins with current followers ($u'v$); a follow/unfollow joins with current tweets ($uv'$). Storing both sides' current state inside the processor lets it emit exact incremental deltas to the materialized view.

### A3. How does the "three-timestamp trick" mitigate unreliable mobile device clocks?
**Answer:** Offline mobile devices upload buffered events hours later (`Book p. 471 | PDF p. 493`). Record (1) `t_event` on the device clock, (2) `t_sent` on the device clock when flushing, and (3) `t_recv` on the server clock on receipt. Assuming negligible network latency and constant clock skew, estimate `offset ≈ t_recv - t_sent` and compute `adjusted_event_time ≈ t_event + offset`. Note that clock drift between occurrence and send can still introduce residual error.

### A4. What are straggler events, and what are the architectural trade-offs of watermarks vs. corrections?
**Answer:** A straggler event arrives after its event-time window has already been closed (`Book p. 470 | PDF p. 492`). Watermarks assert *"no more events with timestamp < t"*, which lowers latency but risks dropping stragglers — requiring drop metrics/alerts and struggle when dynamic producers come and go. Publishing corrections (plus retractions) improves accuracy for late data, but forces every downstream consumer to support updates/retractions rather than immutable append-only window outputs.

### A5. Why do Slowly Changing Dimensions (SCDs) break log compaction in stream–table joins?
**Answer:** When joining an invoice stream with a tax-rate changelog, replaying history must join against the tax rate **effective at the time of sale**, not today's rate (`Book pp. 475–476 | PDF pp. 497–498`). The deterministic fix assigns a unique **version ID** to every tax-rate change and records that version ID on each invoice. However, because replays must still look up arbitrary historical versions, the tax-rate topic **cannot be log-compacted** — every version must be retained.

### A6. Why don't Spark Streaming microbatching and Flink checkpointing guarantee end-to-end exactly-once semantics by themselves?
**Answer:** Both checkpoint internal operator state and discard post-checkpoint results on failure (`Book p. 477 | PDF p. 499`). That guarantees exactly-once **only inside the processor's own closed world**. Once an operator writes to an external database, sends an email, or publishes to a downstream broker outside the framework's transaction boundary, rolling back cannot undo external side effects.

### A7. Under what exact conditions does offset-based idempotence guarantee effectively-once external writes?
**Answer:** Storing the Kafka offset alongside the external record lets the sink skip replays where `offset <= stored_offset` (`Book p. 478 | PDF p. 500`). This requires **all four** conditions: (1) replay delivers the exact same messages in the exact same order (log-based broker), (2) stream transformation is deterministic, (3) no other writer concurrently updates the same key, and (4) **fencing tokens** prevent a zombie/paused old consumer from overwriting state after failover (Ch. 8, `Book p. 301`).

### A8. How can event sourcing eliminate write-side locking while worsening read-your-writes?
**Answer:** On the write side, each self-contained event is a single atomic append. If the event log and derived state are partitioned by the same key, a **single-threaded consumer** updates state serially with zero locks or concurrency control (`Book p. 463 | PDF p. 485`). On the read side, because consumers update read views asynchronously, a client writing a command and immediately querying a read view may see stale data (violating read-your-writes, Ch. 5, `Book p. 162`).

### A9. Why is "hard deletion" (GDPR / leaked secrets) notoriously difficult with immutable event logs?
**Answer:** Appending a `"deleted"` event leaves the sensitive bytes sitting in older log segments and backups (`Book pp. 463–464 | PDF pp. 485–486`). Even tools offering history rewriting (Datomic *excision*, Fossil *shunning*) battle lower storage layers: copy-on-write filesystems, SSD wear-leveling, immutable cloud backups, and downstream derived caches. Practically, deletion shifts from guaranteeing physical impossibility of recovery to making data *substantially harder to retrieve* (and in modern practice, crypto-shredding per-user keys — *additional note not in book*).

### A10. Compare local-state + Kafka compacted changelog (Samza/Kafka Streams) vs. barrier checkpoints to HDFS (Flink) vs. remote DB for stream operator state.
**Answer:** (`Book pp. 478–479 | PDF pp. 500–501`):
- **Remote replicated DB:** Zero local rebuild; pays network latency on every single message lookup/update.
- **Compacted Kafka changelog (Samza/Kafka Streams):** Local embedded DB (e.g., RocksDB) gives fast reads/writes; every state mutation ships to a compacted changelog topic so recovery replays compacted state.
- **Periodic HDFS snapshots (Flink):** Fast local execution without streaming every mutation; on crash, restores last consistent barrier snapshot and replays only events since that barrier.

---

## Scenario-Based System Design Questions (S1–S5)

### S1. E-Commerce Search Index Always Out of Sync with PostgreSQL
**Scenario:** Your e-commerce app updates product prices in PostgreSQL and immediately updates Elasticsearch in the same request handler. During flash sales, 0.5% of products display stale or wrong prices indefinitely, with no errors in logs.
**Reasoning & Design:** This is a textbook **dual-write race condition + partial failure** (`Book pp. 452–453 | PDF pp. 474–475`, Fig. 11-4). Two concurrent price updates hit PostgreSQL in order `A -> B` and Elasticsearch in order `B -> A`. Fix: remove the Elasticsearch write from the app handler. Deploy **CDC** (e.g., Debezium reading PostgreSQL WAL) pushing into a **log-compacted Kafka topic** keyed by `product_id` (`Book pp. 454–456 | PDF pp. 476–478`). A single-writer indexer consumer applies changes strictly in partition order to Elasticsearch. Bootstrap new indexes from a consistent snapshot (or compacted topic offset 0). Address read-your-writes for merchant edits by reading the merchant's own view from PostgreSQL (or passing version/offset watermark) while shoppers read the fast search index.

### S2. Real-Time Click-Through Rate (CTR) and Search Relevance Pipeline
**Scenario:** You need real-time CTR per search query across 50M searches/day. Users sometimes click 20 minutes after searching, sometimes open multiple tabs, and sometimes never click.
**Reasoning & Design:** Model two event streams: `searches` and `clicks`, both partitioned by **`session_id`** so related events land on the same processor partition (`Book p. 473 | PDF p. 495`). Implement a **stream–stream window join** with e.g. a 1-hour event-time window. Maintain two indexed local state stores (recent searches, recent clicks) backed by a compacted changelog topic or Flink checkpoint. On search arrival, index it and probe clicks (handles out-of-order click-before-search); on click arrival, index it and probe searches. Emit `(matched_click)` immediately on join, and emit `(unclicked_search)` when the search expires from the 1-hour window. Partitioning by `session_id` keeps the join purely local without cross-node shuffles.

### S3. Mobile Fitness App Analytics With Offline Sync
**Scenario:** Millions of runners record workouts offline in tunnels and sync batches up to 48 hours later. Dashboards show massive fake traffic spikes at 6 PM and incorrect hourly calorie totals.
**Reasoning & Design:** Processing-time windowing turns delayed uploads into artificial spikes (`Book pp. 469–470 | PDF pp. 491–492`, Fig. 11-7). Switch to **event-time windowing** with **late-data corrections** (emit provisional hourly totals, then publish updated corrections + retractions when late uploads arrive within a 72-hour allowed lateness; track and alert on anything dropped beyond 72 hours). Because phone clocks can drift by hours, apply the **three-timestamp trick** (`Book p. 471 | PDF p. 493`): capture `t_event` (device), `t_sent` (device), and `t_recv` (server); compute `adjusted = t_event + (t_recv - t_sent)`. Use **tumbling** hourly windows for reports and **session** windows (e.g., 15-min inactivity gap) to group split workout segments.

### S4. Financial Billing System Requiring Exact Replays Across Tax Law Changes
**Scenario:** An international SaaS billing platform must compute invoice taxes accurately on live traffic AND allow auditors to replay 3 years of invoices with byte-for-byte identical totals even after VAT rates changed 14 times.
**Reasoning & Design:** This combines **Event Sourcing** (`Book pp. 457–461 | PDF pp. 479–483`) and **Slowly Changing Dimensions (SCDs)** (`Book pp. 475–476 | PDF pp. 497–498`). Store immutable domain events (`InvoiceIssued`, `PaymentRefunded`) rather than mutable invoice rows; handle errors via compensating reversal events. For the `tax_rates` dimension table, assign every rate revision a unique immutable `tax_rate_version_id`. At command validation time, stamp the active `tax_rate_version_id` directly onto the `InvoiceIssued` event. **Do NOT enable log compaction** on the `tax_rates` topic — retain all historical versions forever so any replay reproduces exact historical taxes deterministically. For idempotent external ledger writes, store the Kafka offset alongside each ledger entry inside the same DB transaction (`Book p. 478 | PDF p. 500`), guarded by a fencing token during consumer failover.

### S5. Choosing Between RabbitMQ and Kafka for a Hybrid Microservice Platform
**Scenario:** Your platform runs (a) video transcoding jobs taking 2–15 minutes per video, and (b) user-activity event ingestion at 200,000 events/sec feeding search indexing, fraud detection, recommendations, and an audit archive.
**Reasoning & Design:** Do not force one broker onto both workloads (`Book p. 449 | PDF p. 471`):
- **Video transcoding → Traditional broker (RabbitMQ / AMQP):** Per-message work is huge (minutes), jobs are independent (ordering doesn't matter), and you want dynamic message-level load balancing across elastic GPU workers without head-of-line blocking or partition-count limits.
- **User activity events → Log-based broker (Kafka):** High throughput (200k/s), fast per-message handling, multiple independent downstream consumers (fan-out without duplicating broker queues), strict per-user ordering (partition by `user_id`), and ability to replay history whenever recommendations or fraud models are updated.
