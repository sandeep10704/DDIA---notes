# 03 — Ordering Guarantees

> **Source:** Book pp. 339–352 | PDF pp. 361–374

---

## 1. Ordering and Causality

Ordering shows up everywhere in distributed data systems: replication logs (Ch 5), serializable transactions (Ch 7), and timestamps/clocks (Ch 8) are all about establishing order (Book p. 339 | PDF p. 361).

### Why Ordering Matters: Causality
**Causality** imposes an ordering on events: *cause must come before effect* (Book p. 339 | PDF p. 361):
- A question must appear before its answer (consistent prefix reads, Ch 5 Fig. 5-5).
- Updating a row must follow inserting that row (multi-leader writes overtaking each other, Ch 5 Fig. 5-9).
- If operation B *depends on*, *knows about*, or *builds on* operation A, then **A happened before B** (`A → B`).
- If neither happened before the other, A and B are **concurrent** (`A ∥ B`).
- In Chapter 7, snapshot isolation gives a **consistent snapshot** (preventing read skew that violates causality), and SSI explicitly tracks causal read/write dependencies to prevent write skew (Book p. 340 | PDF p. 362).
- Cross-channel anomalies (World Cup Fig. 9-1, photo resizer Fig. 9-5) are also **violations of causality**.

A system that always obeys causal order is called **causally consistent** (Book p. 340 | PDF p. 362).

### Total Order vs. Partial Order (Book pp. 340–341 | PDF pp. 362–363)

| Property | Total Order | Partial Order |
| :--- | :--- | :--- |
| **Comparability** | Any two elements can **always** be compared (one is strictly before the other). | Some elements are **incomparable** (concurrent). |
| **Example** | Natural numbers (`5 < 12`), **Linearizability** (single timeline of operations). | Sets (`{a, b}` vs. `{b, c}` — neither is a subset), **Causality** (concurrent ops like Git branches/merges). |
| **Implication** | Linearizability has **no concurrent operations** — everything is placed in one total order. | Linearizability **implies causality** — any linearizable system is automatically causally consistent. |

### The Sweet Spot of Causal Consistency (Book p. 341 | PDF p. 363)

One of the most important theoretical results cited by Kleppmann (refs. [2, 42]):

> **Causal consistency is the strongest possible consistency model that does NOT slow down due to network delays and remains available in the face of network partitions.**

In other words, if you need to stay available and fast under partitions/latency (where CAP and Attiya–Welch rule out linearizability), causal consistency is the ceiling of what you can achieve.

### Capturing Causal Dependencies (Book pp. 342–343 | PDF pp. 364–365)

To preserve causality, a system must know *which operations had already happened* when a new operation began — analogous to a fraud investigation tracking what each node knew at each moment. In practice, systems track causal dependencies via:
- **Version vectors** (Ch 5), generalized across the entire database (not just per key) (Book p. 342 | PDF p. 364, ref. [54]).
- Passing the client's previously observed version number on subsequent requests (Ch 5 Fig. 5-13).
- Conflict-tracking graphs (e.g., SSI).

---

## 2. Sequence Number Ordering

Tracking full causal history across every key in a database is expensive (metadata grows large). A much simpler, compact approach is to assign **sequence numbers** or **timestamps** to events (Book p. 343 | PDF p. 365).

The crucial property we want is a **total order consistent with causality**:
> If event A causally happened before event B (`A → B`), then A's sequence number is strictly less than B's (`seq(A) < seq(B)`).

*(Concurrent events may be ordered arbitrarily. Note that a total order that is **inconsistent** with causality — like sorting by random UUIDs — is mathematically valid but useless for preserving cause-and-effect; Book p. 343, footnote vii | PDF p. 365.)*

- In **single-leader replication**, the leader's replication log naturally produces a total order consistent with causality (simply increment a counter per operation).

### Noncausal Sequence Number Generators (Book pp. 343–345 | PDF pp. 365–367)

When there is **no single leader** (multi-leader or leaderless), databases often try shortcuts to generate sequence numbers:
1. **Independent node counters with disjoint subsets:** e.g., Node A emits odd numbers (`1, 3, 5...`), Node B emits even numbers (`2, 4, 6...`), or embed the node ID in low bits.
2. **Physical time-of-day clock timestamps:** e.g., Last-Write-Wins (LWW).
3. **Preallocated blocks:** e.g., Node A allocates `1–1,000`, Node B allocates `1,001–2,000`.

**Why all three fail causality (Book pp. 344–345 | PDF pp. 366–367):**
- **Odd/even / node-ID bits:** If Node A processes fewer writes than Node B, B's counter races ahead. A causally later write on A gets a *lower* number than an earlier write on B.
- **Physical clocks:** Clock skew means a causally later write on a lagging clock receives an earlier timestamp (Ch 8, Fig. 8-3). *(Exception: Google Spanner's **TrueTime** API exposes clock uncertainty intervals and deliberately waits out the uncertainty window before committing, ensuring physical timestamps align with causality; Book p. 345, footnote viii | PDF p. 367.)*
- **Preallocated blocks:** Node B might emit `1001`, and a causally later write on Node A gets `5`.

---

## 3. Lamport Timestamps (Leslie Lamport, 1978)

**Lamport timestamps** are a brilliantly simple algorithm that generates a **total order consistent with causality** without requiring a single leader or synchronized physical clocks (Book pp. 345–347 | PDF pp. 367–369, ref. [56]).

### The Algorithm

1. Every node has a unique **`node_id`** and maintains a local integer **`counter`** (initially `0`).
2. Every client tracks **`max_counter`**, the maximum counter value it has seen in any response so far.
3. On every request (client → node) or message (node → node), the sender attaches its current counter value.
4. When a node receives a request with incoming counter `c_in`:
   - It immediately jumps its local counter up to **`max(local_counter, c_in)`**.
   - It then **increments** its local counter by `1` (`counter += 1`) and assigns the timestamp **`(counter, node_id)`**.
5. **Ordering rule:** Compare `counter` first; if two timestamps have the same counter, **break ties using `node_id`** (e.g., `(6, 1) < (6, 2)`). Because `node_id` is unique, every operation gets a globally unique timestamp → **total order**.

### Walkthrough: Figure 9-8 (Book p. 346 | PDF p. 368)

```mermaid
sequenceDiagram
    participant CA as "Client A (max=0)"
    participant N1 as "Node 1 (c=0)"
    participant N2 as "Node 2 (c=0)"
    participant CB as "Client B (max=0)"

    CA->>N1: req (max=0)
    Note over N1: max(0,0)+1 = 1 → (1,1)
    N1-->>CA: resp (1,1) [A sets max=1]

    CB->>N2: 4 sequential reqs
    Note over N2: Emits (1,2), (2,2), (3,2), (4,2)
    N2-->>CB: resp (4,2) [B sets max=4]

    CA->>N2: req (max=1)
    Note over N2: max(4,1)+1 = 5 → (5,2)
    N2-->>CA: resp (5,2) [A sets max=5]

    CA->>N1: req (max=5)
    Note over N1: Jumps! max(1,5)+1 = 6 → (6,1)
    N1-->>CA: resp (6,1) [A sets max=6]

    CB->>N2: req (max=4)
    Note over N2: max(5,4)+1 = 6 → (6,2)
    N2-->>CB: resp (6,2) [B sets max=6]
```

*Explanation:* Exact reconstruction of Figure 9-8 (Book p. 346 | PDF p. 368). Notice how Node 1's counter leaps directly from `1` to `6` when Client A forwards `max = 5` obtained from Node 2 — guaranteeing that Client A's causally later write on Node 1 (`(6, 1)`) is strictly greater than its earlier write on Node 2 (`(5, 2)`). Meanwhile, Node 2's concurrent write for Client B yields `(6, 2)`, which is tied on counter `6` and deterministically ordered after `(6, 1)` by `node_id`.

### Additional Implementation Example — not in book

```python
# Additional implementation example — not in book
# Minimal Lamport logical clock with deterministic (counter, node_id) tie-breaking.

from dataclasses import dataclass
from typing import Tuple

LamportTS = Tuple[int, int]  # (counter, node_id)


@dataclass
class LamportClock:
    node_id: int
    counter: int = 0

    def local_event(self) -> LamportTS:
        self.counter += 1
        return (self.counter, self.node_id)

    def send_timestamp(self) -> int:
        # Advance before sending so the message carries a fresh logical tick.
        self.counter += 1
        return self.counter

    def receive(self, incoming_counter: int) -> LamportTS:
        # Jump to max(local, incoming), then increment.
        self.counter = max(self.counter, incoming_counter) + 1
        return (self.counter, self.node_id)


def happens_after(ts_a: LamportTS, ts_b: LamportTS) -> bool:
    """True iff ts_a > ts_b in the Lamport total order (tie-broken by node_id)."""
    return ts_a > ts_b
```

*Note:* If `A → B` causally, then `ts(A) < ts(B)`. The **converse is NOT true**: seeing `ts(A) < ts(B)` does **not** prove A caused B — they might have been concurrent!

### Lamport Timestamps vs. Version Vectors (Book p. 347 | PDF p. 369)

- **Version vectors** can distinguish whether two operations are **concurrent** (`A ∥ B`) or **causally ordered** (`A → B`).
- **Lamport timestamps** **cannot** distinguish concurrency from causality — they always collapse everything into a single total order. Their advantage is **compactness**: just a single `(counter, node_id)` pair instead of a vector proportional to the number of nodes/clients.

---

## 4. Why Timestamp Ordering Is Not Sufficient

Even though Lamport timestamps produce a globally unique total order consistent with causality, **they are NOT enough to solve distributed coordination problems like uniqueness constraints** (Book pp. 347–348 | PDF pp. 369–370).

**The Username Example:**
Suppose two users concurrently try to register `"alice"` on two different nodes.
- Node 1 assigns Lamport timestamp `(1, 1)`.
- Node 2 assigns Lamport timestamp `(1, 2)`.
- If we collect **all** events later and replay them in timestamp order, we can agree *after the fact* that `(1, 1)` won.
- **Problem:** When Node 2 receives `"alice"` *right now*, it has **no way of knowing** whether Node 1 is simultaneously accepting `"alice"` with a smaller timestamp `(1, 1)` — or whether Node 1 will send one in 500 ms.
- To be sure, Node 2 would have to ask **every other node** whether it has a competing claim with a lower timestamp — and if even one node is crashed or unreachable, Node 2 **blocks forever** (not fault-tolerant).

**The missing ingredient:** Knowing **when the order is finalized** (no older event can ever arrive retroactively). That guarantee is **Total Order Broadcast**.

---

## 5. Total Order Broadcast (Atomic Broadcast)

**Total Order Broadcast** — also called **atomic broadcast** *(unrelated to ACID atomicity; Book p. 348, footnote ix | PDF p. 370)*, **total order multicast**, or **consensus log** — is a protocol for exchanging messages among nodes (Book pp. 348–350 | PDF pp. 370–372).

### Two Core Safety Properties

1. **Reliable delivery:** No messages are lost — if a message is delivered to **one** node, it is delivered to **all** nodes.
2. **Totally ordered delivery:** Messages are delivered to every node in the **exact same order**.

*(Scope note: In a partitioned database with one leader per partition, total order typically holds **within each partition**; cross-partition ordering requires additional coordination; Book p. 348 | PDF p. 370, ref. [59].)*

### Why It Beats Timestamp Ordering
Crucially, **the order is fixed at the time of delivery**. A node is not allowed to retroactively insert an earlier message before an already-delivered message. That single guarantee turns a fragile timestamp into a rock-solid foundation for distributed systems!

### Key Applications (Book pp. 349–350 | PDF pp. 371–372)
- **State Machine Replication (SMR):** If every replica starts in the same state and executes the same deterministic messages from a total order broadcast log, all replicas stay in identical states (see also Ch 11).
- **Serializable deterministic transactions:** If every message represents a deterministic stored procedure executed in log order (e.g., **Calvin**, ref. [61]), transactions are serializable without locking across nodes.
- **Database replication / WAL logs:** Append-only log of writes delivered in order.
- **Fencing tokens:** ZooKeeper's monotonic transaction ID `zxid` acts as a globally ordered fencing token (Ch 8).

---

## 6. Linearizable Storage ↔ Total Order Broadcast (Equivalence)

Kleppmann demonstrates a two-way reduction proving that **linearizable compare-and-set**, **total order broadcast**, and **consensus** are closely equivalent (Book pp. 350–352 | PDF pp. 372–374).

> **Formal subtlety (Book p. 350, footnote x | PDF p. 372):** A plain linearizable **read/write** register is actually strictly *easier* than consensus (solvable in an async crash-stop model, refs. [23–25]). It is linearizable **compare-and-set (CAS)** or **atomic increment-and-get** that is equivalent to Total Order Broadcast and consensus (FLP impossibility applies).

### Direction 1: Implementing Linearizable CAS Using Total Order Broadcast (Book pp. 350–351 | PDF pp. 372–373)

Total order broadcast is **asynchronous** (no guarantee on *when* a message arrives), so by itself it provides **sequential consistency** (also called *timeline consistency*), NOT linearizability. To build a **linearizable username claim (CAS)** on top of it:

```mermaid
flowchart LR
    S1["1. Append tentative claim message ('claim alice') to TOB log"]
    S2["2. Read log & WAIT until YOUR claim message is delivered back"]
    S3{"3. Is YOUR message the FIRST claim for 'alice'?"}
    OK["Commit / return OK (You win!)"]
    ABORT["Abort / return Error ('username taken')"]

    S1 --> S2 --> S3
    S3 -->|"Yes"| OK
    S3 -->|"No"| ABORT
```

*Explanation:* Because every node sees the same totally ordered log, every node independently reaches the exact same winner/loser decision for `"alice"` (Book p. 350 | PDF p. 372). Skipping step 2 (not waiting for delivery) produces a weak model like x86's memory model, which is neither linearizable nor sequentially consistent (footnote xi).

**How to make *reads* linearizable over a TOB log (Book p. 351 | PDF p. 373):**
1. **Sequence the read through the log:** Append a read message, wait for delivery, then execute the read (etcd quorum reads use a similar idea, ref. [16]).
2. **Linearizable fetch of latest log position:** Query the latest delivered log index linearizably, wait until your local node has applied up to that index, then read locally (ZooKeeper's `sync()` works this way, ref. [15]).
3. **Read from a synchronously updated replica:** Always guaranteed to hold the latest committed state (e.g., **chain replication**, ref. [63]).

### Direction 2: Implementing Total Order Broadcast Using Linearizable Storage (Book pp. 351–352 | PDF pp. 373–374)

Assume you have a linearizable integer register supporting atomic **`increment-and-get`** (or CAS):
1. For every message you want to broadcast, call `seq = increment_and_get()`.
2. Tag the message with `seq` and send it to all nodes (retrying if lost).
3. Each node delivers messages strictly in sequence order `1, 2, 3, ...`.

**Why this works (unlike Lamport timestamps):** The sequence numbers have **no gaps**! If a node has delivered `4` and receives message `6`, it *knows for certain* that message `5` exists and waits to receive it before delivering `6`.

---

## Summary Takeaways

- **Causality** is a **partial order** (concurrent events are incomparable); **linearizability** is a **total order** (linearizability ⇒ causality).
- **Causal consistency** is the strongest model that doesn't suffer from network delay slowdowns or sacrifice availability during partitions.
- **Lamport timestamps** `(counter, node_id)` provide a compact total order consistent with causality — but **cannot** detect concurrency (unlike version vectors) and **cannot** finalize order on the fly (useless alone for uniqueness).
- **Total Order Broadcast** guarantees **reliable delivery** + **same order everywhere**, finalized at delivery time.
- **Linearizable CAS / `increment-and-get`**, **Total Order Broadcast**, and **Consensus** are all mutually reducible (equivalent in power).
