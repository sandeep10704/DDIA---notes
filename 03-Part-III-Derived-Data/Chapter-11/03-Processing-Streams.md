# 03 — Processing Streams

> **Source:** *Designing Data-Intensive Applications*, Chapter 11, **Book pp. 464–480 | PDF pp. 486–502**.

---

## 1. Three Options for Consuming a Stream

Once you have a stream of events, a consumer can do three things (`Book p. 464 | PDF p. 486`):

1. **Write events to a database, cache, or search index** so other clients can query them (a clean way to keep derived stores in sync).
2. **Push events directly to humans** — email alerts, push notifications, or live dashboards.
3. **Process one or more input streams to produce one or more output streams** (a **stream operator** or **job**), often chained into acyclic pipelines ending in (1) or (2).

Stream processing parallels Unix pipes and MapReduce (Ch. 10): inputs are read-only and outputs are append-only. **Key difference:** because streams never end, global sorting is impossible (so sort-merge joins do not apply), and fault tolerance cannot simply restart a multi-year job from the beginning.

---

## 2. Uses of Stream Processing

Kleppmann surveys five major categories (`Book pp. 465–468 | PDF pp. 487–490`):

1. **Complex Event Processing (CEP)** (`Book p. 465 | PDF p. 487`): Emerged in the 1990s for monitoring (fraud detection, financial trading, manufacturing, intelligence). Reverses the traditional database role: **queries (patterns) are stored long-term, and events flow past them**. Declarative SQL/GUI rules compile into internal state machines matching regex-like sequences and emitting *complex events*. Systems: Esper, IBM InfoSphere Streams, Apama, TIBCO StreamBase, SQLstream.
2. **Stream Analytics** (`Book p. 466 | PDF p. 488`): Aggregations and statistics (rates, rolling averages, comparing time intervals) over **windows**. May use probabilistic structures (Bloom filters, HyperLogLog, percentile estimators) to bound memory — **approximation is a space optimization, not inherent to stream processing**. Frameworks: Apache Storm, Spark Streaming, Flink, Concord, Samza, Kafka Streams; hosted: Google Cloud Dataflow, Azure Stream Analytics.
3. **Maintaining Materialized Views** (`Book p. 467 | PDF p. 489`): Continuously updating caches, search indexes, data warehouses, or event-sourced state as underlying changes arrive. Unlike bounded analytics windows, materialized views may need **all history back to the beginning of time** (or a log-compacted changelog). Supported by Samza and Kafka Streams via Kafka log compaction.
4. **Search on Streams** (`Book p. 467 | PDF p. 489`): Matches individual incoming events against many stored full-text queries (media monitoring, real-estate alerts). Again inverts the DB model: queries are indexed, and documents stream past them. Example: **Elasticsearch percolator**.
5. **Message Passing and RPC** (`Book p. 468 | PDF p. 490`): Contrasts **actor frameworks** with **stream processing**:
   - Actors focus on concurrency and distributed execution; ephemeral one-to-one messages; arbitrary cyclic communication; crash recovery typically requires custom retries.
   - Stream processing focuses on data management; durable multi-subscriber logs; acyclic dataflow pipelines. *(Crossover: Storm's distributed RPC.)*

---

## 3. Reasoning About Time

Analytics depends heavily on time windows (e.g., "requests per minute over the last 5 minutes"). In batch processing, jobs inspect the **event timestamp** embedded in each record, so replaying a year of data takes minutes and yields identical, deterministic results (`Book p. 468 | PDF p. 490`).

### Event Time vs. Processing Time (vs. Ingestion Time)

*(Note: DDIA focuses on **event time** vs. **processing time**, and discusses server-received time in the three-timestamp trick — commonly termed **ingestion time** in stream-processing literature.)*

- **Event time:** Timestamp recorded when the event actually occurred.
- **Processing time:** Local clock of the stream processor node when it processes the event (`Book p. 469 | PDF p. 491`).
- **Ingestion time** *(additional clarification grounded in `Book p. 471 | PDF p. 493`)*: Server clock when the event first entered the broker/server.

Using processing time works only when processing lag is negligible. Network delays, queueing, processor restarts, and backfills destroy the correspondence between event time and processing time (`Book pp. 469–470 | PDF pp. 491–492`).

- **Star Wars analogy** (Kostas Kloudas, cited `Book p. 469 | PDF p. 491`): Episode IV (1977), V (1980), VI (1983), I (1999), II (2002), III (2005), VII (2015). The episode number is the event timestamp; the date you watched it is the processing time.
- **Restart spike artifact** (Figure 11-7, `Book p. 470 | PDF p. 492`): If traffic is steady at 10 req/s and the processor restarts for 1 minute, windowing by processing time shows a **fake dip to 0 followed by a fake spike** as the backlog drains.

```mermaid
flowchart LR
    subgraph Ev["Event Time (True Occurrence)"]
        E1["Min 1: 10 req"] --> E2["Min 2: 10 req"] --> E3["Min 3: 10 req"] --> E4["Min 4: 10 req"]
    end

    subgraph Pr["Processing Time (Processor Restarts in Min 2)"]
        P1["Min 1: 10 req"] --> P2["Min 2: 0 req (restarting)"] --> P3["Min 3: 15 req (backlog)"] --> P4["Min 4: 15 req (backlog)"]
    end
```

*Explanation:* Real traffic never spiked — only the processor's execution rate changed. Windowing by processing time turns operational glitches into phantom business anomalies. *(Concept adapted from DDIA Figure 11-7, Book p. 470 | PDF p. 492.)*

### Knowing When You're Ready (Straggler Events)

With event-time windowing, you can **never be 100% sure** that all events belonging to a window (e.g., minute 37) have arrived (`Book p. 470 | PDF p. 492`). A machine may have buffered events during a network outage and sent them minutes later — these are **straggler events**.

Two options when stragglers arrive after a window closes (`Book p. 470 | PDF p. 492`):
1. **Ignore them** (monitor a dropped-event metric and alert if it rises abnormally).
2. **Publish a correction** — emit an updated window aggregate, possibly retracting the prior result.

Special **watermark** messages (*"no more events with timestamp < t are expected"*) help close windows automatically, though coordinating watermarks across many dynamic producers is tricky.

### Whose Clock Are You Using? (Three-Timestamp Trick)

Offline mobile apps buffer events locally and upload hours or days later. The **device clock** can be badly skewed, while the **server clock** is accurate but does not reflect when the user acted (`Book p. 471 | PDF p. 493`). Kleppmann gives a **three-timestamp heuristic**:

1. `t_event` — time event occurred (**device clock**)
2. `t_sent` — time batch was sent to server (**device clock**)
3. `t_recv` — time server received the batch (**server clock**)

Assuming negligible network transit time and constant clock offset:

$$\text{clock offset} \approx t_{\text{recv}} - t_{\text{sent}}$$
$$\text{adjusted event time} \approx t_{\text{event}} + \text{clock offset}$$

### Four Types of Windows (`Book p. 472 | PDF p. 494`)

| Window Type | Behavior | Typical Implementation |
| :--- | :--- | :--- |
| **Tumbling window** | Fixed length, **non-overlapping**. Every event belongs to **exactly one** window (e.g., `10:03:00–10:03:59`, `10:04:00–10:04:59`). | Round event timestamp down to boundary |
| **Hopping window** | Fixed length, **overlapping** for smoothing (e.g., 5-min length, 1-min hop: `10:03–10:07:59`, `10:04–10:08:59`). | Aggregate adjacent tumbling sub-windows |
| **Sliding window** | Contains all events within a fixed interval **of each other** (no grid alignment — e.g., `10:03:39` and `10:08:12` share a 5-min sliding window). | Time-sorted buffer expiring old events |
| **Session window** | **No fixed duration**. Groups events for the same user until an **inactivity timeout** (e.g., 30 min) expires. | Per-user timer / state reset on activity |

```mermaid
flowchart TD
    subgraph T["Tumbling (fixed 1 min, no overlap)"]
        T1["10:03-10:04"]
        T2["10:04-10:05"]
        T3["10:05-10:06"]
    end

    subgraph H["Hopping (fixed 5 min, 1 min hop)"]
        H1["10:03-10:08"]
        H2["10:04-10:09"]
        H3["10:05-10:10"]
    end

    subgraph S["Sliding (all events within 5 min of each other)"]
        S1["Anchored on event timestamps: 10:03:39 .. 10:08:12"]
    end

    subgraph SE["Session (variable length, ends on inactivity gap)"]
        SE1["User A active 10:03..10:11 (gap > 30m) | 10:50..10:54"]
    end
```

*Explanation:* Tumbling and hopping windows align to fixed clock boundaries; sliding windows align to event timestamps; session windows dynamically expand and contract per user based on inactivity gaps. *(Concept grounded in `Book p. 472 | PDF p. 494`.)*

---

## 4. Stream Joins

Stream joins maintain **state** inside the stream processor (`Book pp. 472–476 | PDF pp. 494–498`). DDIA distinguishes three types:

### 1. Stream–Stream Join (Window Join) (`Book p. 473 | PDF p. 495`)

*Example:* Joining **search query events** with **click events** by `session_id` to compute click-through rate (CTR). A click may arrive seconds later, hours later, never, or *before* the search event due to network delay. (Embedding the query inside the click would miss unclicked searches.)

**How it works:** The processor maintains an indexed buffer of recent events (e.g., the last 1 hour) for **each** stream. When a search arrives, it indexes it and checks the click buffer; when a click arrives, it indexes it and checks the search buffer. Matches are emitted immediately; unclicked searches are emitted when they expire from the window.

### 2. Stream–Table Join (Stream Enrichment) (`Book pp. 473–474 | PDF pp. 495–496`)

*Example:* Enriching **user activity events** with **user profile details** (age, country). Querying the remote profile database per event is slow and overloads OLTP.

**How it works:** Keep a **local read-only copy** of the profiles table inside the stream processor (in-memory hash table or embedded disk index — analogous to a map-side hash join in Ch. 10). Keep it fresh by subscribing to the **CDC changelog stream** of the profiles table. Conceptually, this is a stream-stream join where the table changelog has an **infinite window** (newest value overwrites old per key) and the activity stream has **no window**.

### 3. Table–Table Join (Materialized View Maintenance) (`Book pp. 474–475 | PDF pp. 496–497`)

*Example:* Maintaining Twitter's per-user **home timeline** cache from two changelog streams: **tweets** (send/delete) and **follows** (follow/unfollow):
- New tweet → append to all followers' timelines.
- Delete tweet → remove from all followers' timelines.
- `u1` follows `u2` → add `u2`'s recent tweets to `u1`'s timeline.
- `u1` unfollows `u2` → remove `u2`'s tweets from `u1`'s timeline.

Kleppmann compares this to the **product rule of calculus** (Footnote iii, `Book p. 475 | PDF p. 497`):

$$(u \cdot v)' = u'v + uv'$$

That is, changes in the materialized join equal `(tweet changes ⋈ current followers) + (follow changes ⋈ current tweets)`.

### Time-Dependence of Joins & Slowly Changing Dimensions (`Book pp. 475–476 | PDF pp. 497–498`)

All three joins store state from one input and query it on events from the other. Ordering is guaranteed **within a single partition**, **not across different streams or partitions** — so interleaving across streams is **nondeterministic** on replay!

*Tax-rate example:* An invoice must join with the tax rate in effect **at the time of sale**, not today's rate when replaying history. In data warehousing this is called a **Slowly Changing Dimension (SCD)**.

- **Solution:** Assign a unique **version ID** to every version of the tax-rate record and store that version ID on each invoice event. Joins become completely deterministic!
- **Trade-off:** **Log compaction is no longer possible** for the dimension topic, because every historical version must be retained for future replays.

---

## 5. Fault Tolerance

In batch processing (Ch. 10), retrying a failed task is safe: inputs are immutable, output goes to a fresh HDFS file, and outputs become visible atomically upon completion — achieving **effectively-once semantics** (often called *exactly-once*) (`Book p. 476 | PDF p. 498`). Streams are unbounded, so you cannot wait until the job "finishes."

### Microbatching vs. Checkpointing (`Book p. 477 | PDF p. 499`)

| Strategy | Example System | Mechanism | Trade-off |
| :--- | :--- | :--- | :--- |
| **Microbatching** | Apache Spark Streaming | Chunks stream into small blocks (~1s) treated as mini-batch jobs | Implicit tumbling window = batch size (processing time). Smaller batch = higher scheduling overhead; larger batch = higher latency. |
| **Checkpointing** | Apache Flink | Periodically writes rolling snapshots of operator state to durable storage, triggered by **barriers** injected into the stream | Decouples fault tolerance from window size; on crash, restores latest checkpoint and discards post-checkpoint output. |

**Crucial caveat:** Both give exactly-once **only internally** within the stream framework. As soon as output leaves the processor (writes to an external DB, emails, external brokers), discarded post-checkpoint side effects **cannot** be undone!

### Atomic Commit Revisited (`Book pp. 477–478 | PDF pp. 499–500`)

True end-to-end effectively-once requires all outputs, side effects, local state updates, and consumer offset commits to succeed or fail **atomically**. Traditional XA/2PC (Ch. 9) is heavyweight across heterogeneous systems, but **restricted internal atomic commit** protocols work efficiently when managed within a single framework — e.g., **Google Cloud Dataflow** and **VoltDB**, with similar features **planned for Apache Kafka** at the time DDIA was published (March 2017; later shipped in Kafka 0.11, June 2017 — *post-publication context*). Overhead is amortized by committing multiple messages per transaction.

### Idempotence (`Book p. 478 | PDF p. 500`)

An operation is **idempotent** if running it multiple times yields the exact same result as running it once (`SET k = v` is idempotent; `INCREMENT counter` is not).

Non-idempotent operations can be made idempotent by storing **metadata** alongside the result — e.g., storing the monotonically increasing **Kafka offset** with the written record in the external DB so duplicate replays with `offset <= stored_offset` are skipped (Apache Storm's **Trident** uses a similar technique).

**Required assumptions:** (1) replay delivers the exact same messages in the exact same order (log-based broker), (2) processing is deterministic, and (3) no other node concurrently writes the same value — failover may require **fencing tokens** (Ch. 8, `Book p. 301`).

### Rebuilding State After a Failure (`Book pp. 478–479 | PDF pp. 500–501`)

Stream operators with windows, aggregations, or joins hold state that must survive crashes. Three options:
1. **Store state in a remote replicated datastore:** Simple durability, but slow per-message network lookups.
2. **Keep state locally and replicate periodically:**
   - **Flink:** snapshots local state to HDFS.
   - **Samza / Kafka Streams:** writes state changes to a **log-compacted Kafka changelog topic**.
   - **VoltDB:** redundant execution across multiple nodes.
3. **Rebuild state directly from input streams:** Replay a short window for small aggregations, or rebuild a local replica from a log-compacted CDC stream.

The optimal choice depends on local disk throughput vs. network latency and bandwidth (`Book p. 479 | PDF p. 501`).

---

## Additional Implementation Example — Not in Book

*(Additional implementation example — not in book. Python sketch demonstrating tumbling vs. hopping vs. session windows over event time, plus idempotent offset-guarded writes.)*

```python
from collections import defaultdict
from dataclasses import dataclass
from typing import Dict, List, Tuple


@dataclass
class Event:
    offset: int
    user_id: str
    event_ts: float  # seconds since epoch (event time)
    value: float


def tumbling_window_sum(events: List[Event], size_sec: float) -> Dict[float, float]:
    """Non-overlapping fixed windows aligned to size_sec boundaries."""
    buckets: Dict[float, float] = defaultdict(float)
    for ev in events:
        win_start = (ev.event_ts // size_sec) * size_sec
        buckets[win_start] += ev.value
    return dict(sorted(buckets.items()))


def hopping_window_sum(
    events: List[Event], size_sec: float, hop_sec: float
) -> Dict[float, float]:
    """Overlapping fixed windows implemented via tumbling sub-windows.
    Statically reviewed, not executed (python3 unavailable in this sandbox).
    """
    if size_sec <= 0 or hop_sec <= 0 or size_sec % hop_sec != 0:
        raise ValueError("size_sec and hop_sec must be positive and size_sec a multiple of hop_sec")
    sub = tumbling_window_sum(events, hop_sec)
    result: Dict[float, float] = defaultdict(float)
    num_hops = int(size_sec // hop_sec)
    for sub_start, val in sub.items():
        for i in range(num_hops):
            win_start = sub_start - i * hop_sec
            if win_start >= 0:  # avoid emitting negative pre-epoch windows
                result[win_start] += val
    return dict(sorted(result.items()))


def session_windows(
    events: List[Event], gap_sec: float
) -> Dict[str, List[Tuple[float, float, int]]]:
    """Per-user sessionization: closes session after gap_sec of inactivity."""
    by_user: Dict[str, List[Event]] = defaultdict(list)
    for ev in events:
        by_user[ev.user_id].append(ev)

    sessions: Dict[str, List[Tuple[float, float, int]]] = {}
    for user, u_events in by_user.items():
        u_events.sort(key=lambda e: e.event_ts)
        cur_start = cur_end = u_events[0].event_ts
        count = 1
        out: List[Tuple[float, float, int]] = []
        for ev in u_events[1:]:
            if ev.event_ts - cur_end > gap_sec:
                out.append((cur_start, cur_end, count))
                cur_start = cur_end = ev.event_ts
                count = 1
            else:
                cur_end = ev.event_ts
                count += 1
        out.append((cur_start, cur_end, count))
        sessions[user] = out
    return sessions


class IdempotentCounterSink:
    """Makes a non-idempotent increment idempotent via Kafka offset tracking."""

    def __init__(self) -> None:
        self.counts: Dict[str, int] = defaultdict(int)
        self.last_offset: Dict[str, int] = {}

    def apply(self, key: str, delta: int, offset: int) -> bool:
        if offset <= self.last_offset.get(key, -1):
            return False  # Duplicate replay skipped
        self.counts[key] += delta
        self.last_offset[key] = offset
        return True
```
