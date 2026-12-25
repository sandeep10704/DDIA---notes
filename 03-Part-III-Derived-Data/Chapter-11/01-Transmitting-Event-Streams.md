# 01 — Transmitting Event Streams

> **Source:** *Designing Data-Intensive Applications*, Chapter 11, **Book pp. 439–451 | PDF pp. 461–473**.

---

## 1. What Is a Stream and an Event?

Batch processing assumes a **bounded input** of known size (`Book p. 439 | PDF p. 461`). An operation such as sorting must consume the entire dataset before emitting its first output record. In contrast, real-world data arrives gradually over time — a user clicks a button, a sensor records a reading, a service handles a request. This unbounded, incrementally arriving flow is a **stream** (`Book p. 440 | PDF p. 462`).

Examples of streams already familiar from everyday programming include Unix `stdin`/`stdout`, lazy lists, `FileInputStream` in Java, TCP byte streams, and audio/video streaming (`Book p. 440 | PDF p. 462`).

In stream processing terminology (`Book p. 440 | PDF p. 462`):

- **Event:** A small, self-contained, **immutable** object containing the details of something that happened at some point in time. It usually carries a time-of-day timestamp (see Ch. 8, `Book p. 288`).
- **Encoding:** Text string, JSON, or compact binary formats such as Avro, Protocol Buffers, or Thrift (Ch. 4).
- **Producer** *(publisher / sender)*: Generates an event once.
- **Consumer** *(subscriber / recipient)*: Reads and processes the event (there may be multiple independent consumers).
- **Topic** *(or stream)*: A named grouping of related events.

### Why Not Just Poll a Database?

If a producer writes events to a database and consumers poll periodically (`SELECT * FROM events WHERE ts > last_ts`), polling becomes increasingly wasteful as the required latency drops (`Book p. 440 | PDF p. 462`). Most polls return zero rows yet consume CPU, I/O, and connections. Database triggers can notify on writes, but historically they are limited in capability and treated as an afterthought. This gap motivated dedicated **messaging systems** (`Book p. 441 | PDF p. 463`).

---

## 2. Messaging Systems: Two Defining Questions

In a publish/subscribe messaging model, producers publish messages to topics and consumers subscribe to topics (`Book p. 441 | PDF p. 463`). Different systems diverge fundamentally in how they answer **two questions**:

1. **What happens if producers send messages faster than consumers can process them?**
   - **Drop messages:** Acceptable only when loss is tolerated (e.g., high-frequency metrics).
   - **Buffer in a queue:** Absorbs temporary spikes. You must monitor whether the queue grows unboundedly, runs out of memory, or spills to disk and hurts performance.
   - **Apply backpressure (flow control):** Block the producer from sending until the consumer catches up (as in Unix pipes and TCP, which maintain fixed-size buffers).

2. **What happens if nodes crash or go temporarily offline — are any messages lost?**
   - Durability requires writing messages to disk and/or replicating them across nodes, which adds latency and reduces peak throughput.
   - Periodic sensor readings can tolerate occasional dropped samples (though large silent drops distort monitoring). Event counting (e.g., billing or click totals) requires durable, reliable delivery (`Book pp. 441–442 | PDF pp. 463–464`).

---

## 3. Direct Messaging (Brokerless)

Direct messaging systems transmit events directly from producers to consumers over the network without an intermediary server (`Book pp. 442–443 | PDF pp. 464–465`):

| Mechanism | Typical Use | Trade-offs |
| :--- | :--- | :--- |
| **UDP multicast** | Financial market feeds (low latency) | Unreliable at network layer; requires application-level recovery/retransmission |
| **Brokerless libraries** (ZeroMQ, nanomsg) | Low-latency internal pub/sub over TCP or IP multicast | Lightweight, no broker bottleneck; app must handle offline peers |
| **StatsD / Brubeck** | Operational metrics collection over UDP | Fast and non-blocking, but counters are approximate under packet loss |
| **Direct HTTP / RPC / Webhooks** | Service-to-service callbacks across organizations | Simple integration; caller must manage retries and timeouts |

**Key limitation (`Book p. 443 | PDF p. 465`):** Direct messaging requires both producer and consumer to be online simultaneously and puts the burden of fault tolerance on application code. If a consumer crashes, messages sent while it is down may be lost; if a producer crashes, its in-memory retry buffer disappears.

---

## 4. Traditional Message Brokers

A **message broker** (also called a **message queue**) is a specialized server — effectively a database optimized for message streams — that sits between producers and consumers (`Book p. 443 | PDF p. 465`). It centralizes message data so clients can come and go freely, and durability lives on the broker rather than in application memory. Producers write asynchronously: they only wait for the broker to confirm receipt, not for consumers to finish processing.

Examples of traditional brokers and standards (`Book p. 444 | PDF p. 466`): **JMS** and **AMQP** standards; **RabbitMQ**, **ActiveMQ**, **HornetQ**, **Qpid**, **TIBCO EMS**, **IBM MQ**, **Azure Service Bus**, and **Google Cloud Pub/Sub**.

### Message Brokers vs. Databases

Although some brokers support XA/JTA two-phase commit to participate in transactions alongside databases (Ch. 9, `Book p. 360`), brokers differ from databases in four practical ways (`Book pp. 443–444 | PDF pp. 465–466`):

| Dimension | Database | Traditional Message Broker |
| :--- | :--- | :--- |
| **Data retention** | Keeps data until explicitly deleted | Auto-deletes a message once consumers acknowledge delivery |
| **Working set & backlog** | Designed for large, durable datasets on disk | Assumes short queues / in-memory working set; disk spillover sharply degrades throughput |
| **Indexes & queries** | Secondary indexes and ad-hoc query engines | Topic name/pattern subscriptions rather than arbitrary queries |
| **Read model** | Point-in-time snapshot; does not push future updates | Push-based notification of new messages; no historical ad-hoc queries |

---

## 5. Multiple Consumers: Load Balancing vs. Fan-Out

When several consumers read from the same topic, brokers use two primary delivery patterns (`Book pp. 444–445 | PDF pp. 466–467`, Figure 11-1):

1. **Load balancing (shared queue / shared subscription):** Each message is delivered to **one** of the consumers so the group shares expensive processing work.
2. **Fan-out (topic broadcast):** Each message is delivered to **all** consumers independently (e.g., sending a single order event to billing, analytics, and email services).

Both patterns can be combined: multiple independent consumer groups receive a full copy via fan-out, and within each group, consumers load-balance the work.

```mermaid
flowchart LR
    subgraph LB["Load Balancing (Shared Queue)"]
        P1["Producer"] --> Q1["Topic / Queue: m1, m2, m3, m4"]
        Q1 --> C1["Consumer 1 (m1, m3)"]
        Q1 --> C2["Consumer 2 (m2, m4)"]
    end

    subgraph FO["Fan-Out (Broadcast)"]
        P2["Producer"] --> Q2["Topic: m1, m2, m3"]
        Q2 --> C3["Consumer A (m1, m2, m3)"]
        Q2 --> C4["Consumer B (m1, m2, m3)"]
    end
```

*Explanation:* In load balancing, messages are partitioned across workers so each message is handled once by the group. In fan-out, every subscriber receives every message independently. *(Concept adapted from DDIA Figure 11-1, Book p. 445 | PDF p. 467.)*

---

## 6. Acknowledgments, Redelivery, and Reordering

In traditional brokers, consumers may crash mid-processing. To avoid losing messages, brokers require explicit **acknowledgments (acks)** (`Book pp. 445–446 | PDF pp. 467–468`). A message is deleted from the queue only after the consumer confirms processing is complete. If the consumer disconnects or times out without acking, the broker **redelivers** the message to another consumer.

Note that if the consumer actually *finished* processing the message and crashed right before sending the ack, redelivery causes the message to be processed **twice** (requiring atomic commit or idempotence — covered in [03-Processing-Streams.md](03-Processing-Streams.md)).

### The Reordering Hazard (Figure 11-2)

Combining **load balancing** with **redelivery** can silently reorder messages — even on brokers that otherwise guarantee FIFO order (`Book p. 446 | PDF p. 468`, Figure 11-2):

```mermaid
sequenceDiagram
    participant Broker as "Broker Queue (m1..m5)"
    participant C1 as "Consumer 1"
    participant C2 as "Consumer 2"

    Broker->>C1: "Deliver m2"
    Broker->>C2: "Deliver m3"
    C1-->>Broker: "Ack m2"
    Broker->>C1: "Deliver m4"
    Note over C2: "C2 crashes while processing m3!"
    C1-->>Broker: "Ack m4"
    Broker->>C1: "Redeliver m3 (unacked)"
    Broker->>C1: "Deliver m5"
    Note over C1: "C1 processed order: m2, m4, m3, m5 (REORDERED)"
```

*Explanation:* Because Consumer 2 failed after Consumer 1 had already received and processed `m4`, the redelivered `m3` arrives *after* `m4`. If messages are independent, reordering is harmless. If `m3` and `m4` have causal dependencies (e.g., `CREATE` then `UPDATE` on the same record), reordering corrupts downstream state. Avoiding this requires a separate queue per consumer (no shared load balancing) or a partitioned log. *(Concept adapted from DDIA Figure 11-2, Book p. 446 | PDF p. 468.)*

---

## 7. Partitioned Logs (Log-Based Message Brokers)

Traditional brokers treat messages as **transient**: once acknowledged, messages vanish. This breaks replayability and prevents newly added services from reading historical events (`Book pp. 446–447 | PDF pp. 468–469`).

A **log-based message broker** hybridizes two ideas:
1. The **durable append-only log** of databases (write-ahead logs, replication logs).
2. The **low-latency notification** capability of messaging systems (analogous to `tail -f` on a log file).

To scale beyond a single disk or machine, the log is **partitioned** (Ch. 6). A **topic** is a set of partitions, each hosted on a node and replicated for fault tolerance (`Book pp. 447–448 | PDF pp. 469–470`, Figure 11-3). Within each partition, the broker appends messages strictly sequentially and assigns each a monotonically increasing integer called an **offset**.

- **Ordering guarantee:** Total order **within a partition**; **no ordering guarantee across partitions** (`Book p. 448 | PDF p. 470`).
- **Representative systems:** **Apache Kafka**, **Amazon Kinesis Streams**, and **Twitter DistributedLog**. *(Kleppmann notes Google Cloud Pub/Sub uses a similar architecture behind a JMS-style API.)*

```mermaid
flowchart LR
    P["Producers"] -->|"hash(key) or round-robin"| T

    subgraph T["Topic B (3 Partitions)"]
        P0["Partition 0: [1][2][3][4]"]
        P1["Partition 1: [1][2][3][4][5][6][7]"]
        P2["Partition 2: [1][2][3]...[9][10][11][12]"]
    end

    subgraph CG["Consumer Group"]
        CC1["Consumer Client 1 (B.0 offset=4, B.1 offset=5)"]
        CC2["Consumer Client 2 (B.2 offset=9)"]
    end

    P0 --> CC1
    P1 --> CC1
    P2 --> CC2
```

*Explanation:* Each partition is an independent append-only log with sequential offsets. A consumer group divides partitions among its clients; each client reads its assigned partitions sequentially and tracks only one offset integer per partition. *(Concept adapted from DDIA Figure 11-3, Book p. 448 | PDF p. 470.)*

---

## 8. Logs vs. Traditional Messaging

Because reading from a log is non-destructive, **fan-out is trivial**: many independent consumers can read the same partition at completely different speeds without interfering with one another (`Book p. 448 | PDF p. 470`).

For **load balancing**, instead of handing individual messages to workers, the broker assigns **entire partitions** to nodes in a consumer group. Each consumer typically processes its assigned partitions in a single-threaded sequential loop.

This design introduces two constraints (`Book p. 449 | PDF p. 471`):
1. **Parallelism cap:** The maximum number of active consumers in a group equals the **number of partitions** (Footnote i notes sharing a partition via even/odd offsets or thread pools complicates offset tracking).
2. **Head-of-line blocking (Ch. 1, `Book p. 13`):** One slow message blocks processing of all subsequent messages in that partition until it completes or times out.

**Rule of thumb (`Book p. 449 | PDF p. 471`):**
- Use **traditional brokers (JMS/AMQP)** when per-message processing is expensive, you want to parallelize message-by-message, and message ordering is unimportant.
- Use **log-based brokers (Kafka/Kinesis)** when message throughput is high, per-message processing is fast, and ordering matters.

---

## 9. Consumer Offsets

Tracking an offset means the consumer guarantees it has processed **all messages with offsets less than the current offset** (`Book p. 449 | PDF p. 471`). This is directly analogous to the **log sequence number (LSN)** used by followers in single-leader database replication (Ch. 5, `Book p. 155`).

- Brokers do **not** track per-message acks; consumers commit offsets periodically in batches, allowing heavy pipelining and extreme throughput.
- If a consumer crashes, another node in the consumer group takes over its partition and resumes from the last committed offset.
- **Duplicate window:** If the consumer crashed *after* processing messages `101–105` but *before* committing offset `106`, the replacement consumer will re-read and re-process `101–105` (at-least-once delivery).

---

## 10. Disk Space Usage, Ring Buffer, and Retention

An append-only log cannot grow infinitely on a finite disk. In practice, the log is split into **segments**; old segments are periodically deleted or archived to colder storage (`Book p. 450 | PDF p. 472`). The broker thus acts as a massive disk-based **circular buffer (ring buffer)**.

### Back-of-the-Envelope Retention Calculation (Book p. 450 | PDF p. 472)

- Consider a single **6 TB HDD** with a sequential write throughput of **150 MB/s**:
  $$\text{Time to fill} = \frac{6 \times 10^{12}\text{ bytes}}{150 \times 10^{6}\text{ bytes/s}} = 40{,}000\text{ s} \approx \mathbf{11\text{ hours}}$$
- Because real workloads rarely saturate disk write bandwidth 24/7, a typical broker retains **days to weeks** of messages.
- Critically, because the log *always* writes sequentially to disk, **throughput stays constant regardless of how much backlog is retained** — unlike memory-first brokers whose throughput drops sharply once queues spill onto disk (`Book p. 450 | PDF p. 472`).

---

## 11. When Consumers Cannot Keep Up & Replaying Old Messages

A log-based broker acts as a large fixed-size buffer (`Book pp. 450–451 | PDF pp. 472–473`):

- **Lagging consumers:** If a consumer falls so far behind that the oldest segment it still needs is deleted, it silently misses messages. Operators monitor **consumer lag** (`latest_offset - consumer_offset`) and alert before data ages out.
- **Isolation:** One slow or paused consumer does **not** degrade other consumers or steal broker memory. A shut-down consumer leaves behind only its tiny offset pointer. This makes it safe to attach experimental dev/debug consumers directly to production logs.
- **Replaying old messages:** Traditional acks are destructive. Reading a log is read-only — just like reading a file. Because **the consumer controls its offset**, it can rewind to yesterday's offset and re-run a new version of its code, writing results to a fresh output location to compare outputs safely. This mirrors batch processing's core virtue: keeping immutable input separate from derived output so transformations are repeatable (`Book p. 451 | PDF p. 473`).

---

## Additional Implementation Example — Not in Book

*(Additional implementation example — not in book. Minimal Python sketch illustrating a partitioned append-only log, segment retention, and consumer group offset tracking.)*

```python
from dataclasses import dataclass, field
from typing import Dict, List, Any, Optional
import hashlib


@dataclass
class Message:
    offset: int
    key: str
    value: Any


class LogPartition:
    """Single append-only partition with a finite retention cap (ring-buffer style)."""

    def __init__(self, max_retained: int = 1000) -> None:
        self._messages: List[Message] = []
        self._base_offset: int = 0
        self._next_offset: int = 0
        self.max_retained = max_retained

    def append(self, key: str, value: Any) -> int:
        offset = self._next_offset
        self._messages.append(Message(offset=offset, key=key, value=value))
        self._next_offset += 1
        # Simulate deleting the oldest segment once retention is exceeded
        if len(self._messages) > self.max_retained:
            self._messages.pop(0)
            self._base_offset += 1
        return offset

    def read_from(self, offset: int, limit: int = 10) -> List[Message]:
        if offset < self._base_offset:
            # Consumer fell behind retention window -> old messages aged out
            raise IndexError(f"Offset {offset} expired (earliest={self._base_offset})")
        start = offset - self._base_offset
        return self._messages[start : start + limit]

    @property
    def latest_offset(self) -> int:
        return self._next_offset


class PartitionedTopic:
    """Topic split into N partitions; total order guaranteed only per partition."""

    def __init__(self, name: str, num_partitions: int, max_retained: int = 1000) -> None:
        self.name = name
        self.partitions = [LogPartition(max_retained) for _ in range(num_partitions)]
        self.group_offsets: Dict[str, Dict[int, int]] = {}  # group -> {partition_id: offset}

    def publish(self, key: str, value: Any) -> tuple[int, int]:
        pid = int(hashlib.md5(key.encode()).hexdigest(), 16) % len(self.partitions)
        offset = self.partitions[pid].append(key, value)
        return pid, offset

    def poll(self, group: str, partition_id: int, limit: int = 10) -> List[Message]:
        offsets = self.group_offsets.setdefault(group, {})
        current = offsets.get(partition_id, 0)
        return self.partitions[partition_id].read_from(current, limit)

    def commit(self, group: str, partition_id: int, next_offset: int) -> None:
        self.group_offsets.setdefault(group, {})[partition_id] = next_offset

    def lag(self, group: str, partition_id: int) -> int:
        current = self.group_offsets.get(group, {}).get(partition_id, 0)
        return self.partitions[partition_id].latest_offset - current
```
