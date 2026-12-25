# 06 — Distributed System Communication

> Visual reference for RPC vs. REST vs. message brokers, asynchronous network fault scenarios, clock drift & LWW loss, GC pause + fencing token defense, linearizability vs. non-linearizable reads, Lamport timestamps, 2PC happy path & coordinator crash, and Total Order Broadcast / consensus epoch election.
> Source convention: **`Book p. X | PDF p. Y`** (`PDF page = Book page + 22`).

---

## 1. RPC vs. REST vs. Message Broker Dataflow

**Reference:** `Book pp. 131–139 | PDF pp. 153–161` (Ch. 4, Modes of Dataflow)

```mermaid
flowchart TB
    subgraph REST["REST over HTTP (Resource-Oriented)"]
        direction LR
        RC["Client"] -->|"JSON / HTTP\nGET, POST, PUT"| RS["Server / API"]
        RS -->|"200 OK / 4xx / 5xx"| RC
    end

    subgraph RPC["Binary RPC (e.g., gRPC / Thrift)"]
        direction LR
        PC["Client Stub"] -->|"Compact Binary\n(Protobuf / Thrift)"| PS["Server Skeleton"]
        PS -->|"Typed Response"| PC
    end

    subgraph MB["Asynchronous Message Broker"]
        direction LR
        PR["Producer"] -->|"Fire & Forget\nPublish Message"| BR["Message Broker\n(Kafka / RabbitMQ)"]
        BR -->|"Deliver Async\n(Buffers if Down)"| CO["Consumer"]
    end
```

### Step-by-Step Explanation
1. **REST over HTTP:** Embraces URLs, HTTP verbs, and caches/proxies. Human-debuggable (`curl`), great for public APIs and cross-organization integrations.
2. **Binary RPC:** Encodes typed service calls compactly with Protobuf/Thrift. Faster over the wire inside internal microservices, though **must not pretend** a network call is identical to a local function call (timeouts, retries, duplicate delivery).
3. **Message broker:** Decouples sender and receiver in time—producers write to a broker topic without waiting for consumers to respond, smoothing spikes and surviving temporary consumer outages.

**Key Takeaway:** REST favors *interoperability and HTTP tooling*, RPC favors *low-overhead internal calls*, and message brokers favor *temporal decoupling and resilience*.
- Chapter link: [Chapter 4 — Modes of Dataflow](../01-Part-I-Foundations/Chapter-04/02-Modes-of-Dataflow.md)

---

## 2. Asynchronous Network Fault Scenarios

**Reference:** `Book pp. 277–279 | PDF pp. 299–301` (Ch. 8, Fig. 8-1)

```mermaid
flowchart LR
    A["Node A\n(Sends Request)"] -->|"1. Request Lost"| X1["Dropped in Network"]
    A -->|"2. Request Delayed"| Q1["Queued / Slow Link"]
    Q1 --> B["Node B"]
    B -->|"3. Node B Down /\nStopped / Crashing"| X2["No Execution"]
    B -->|"4. Processed, Response Lost"| X3["Dropped Return Packet"]
    B -->|"5. Response Delayed"| Q2["Slow Return Queue"]
    Q2 -->|"6. Arrives After Timeout"| A
```

### Step-by-Step Explanation
1. When `Node A` sends a request and gets **no response**, six distinct failures are possible (request lost, request delayed, `Node B` dead, `Node B` temporarily stopped, response lost, response delayed).
2. From `Node A`'s perspective, **all six look identical**: silence followed by a timeout.
3. Consequently, retrying a timed-out request risks executing a non-idempotent operation twice.

**Key Takeaway:** Asynchronous networks offer *no upper bound on packet delay* and *no delivery confirmation* without an application-level reply. Design timeouts and retries for ambiguity.
- Chapter link: [Chapter 8 — Unreliable Networks](../02-Part-II-Distributed-Data/Chapter-08/02-Unreliable-Networks.md)

---

## 3. Clock Drift & LWW Silent Data Loss

**Reference:** `Book pp. 287–293 | PDF pp. 309–315` (Ch. 8, Fig. 8-3)

```mermaid
sequenceDiagram
    participant C1 as Client A
    participant N1 as Node 1 (Clock: 42.004)
    participant N2 as Node 2 (Replica)
    participant N3 as Node 3 (Clock: 42.003)
    participant C2 as Client B

    C1->>N1: WRITE x = 1
    N1->>N1: Stamp ts = 42.004
    N1-->>C1: OK
    Note over C1,C2: Causal chain: C1 notifies C2 AFTER x=1!
    C2->>N3: INCREMENT x = 2 (Happens AFTER x=1!)
    N3->>N3: Stamp ts = 42.003 (Clock 3 ms behind N1!)
    N1->>N2: Replicate (x=1, ts=42.004)
    N3->>N2: Replicate (x=2, ts=42.003)
    Note over N2: LWW picks higher ts (42.004) -> x = 1!\nClient B's causal write (x=2) is SILENTLY LOST!
```

### Step-by-Step Explanation
1. Even with NTP synchronization, clocks on different servers drift by milliseconds (or jump backward on NTP slew/step).
2. Client B's write (`x = 2`) happens *causally after* Client A's write (`x = 1`), yet Node 3's clock is slightly behind Node 1's clock—stamping `42.003 < 42.004`.
3. Under **Last Write Wins (LWW)**, Node 2 keeps the higher timestamp (`42.004`) and silently drops Client B's update.
4. **Fix:** Use **logical clocks** (Lamport timestamps or version vectors) to capture causality, never physical time-of-day clocks.

**Key Takeaway:** Time-of-day clocks are unsafe for ordering concurrent or causal events across machines; **monotonic clocks** measure elapsed durations locally, while **logical clocks** order distributed events.
- Chapter link: [Chapter 8 — Unreliable Clocks](../02-Part-II-Distributed-Data/Chapter-08/03-Unreliable-Clocks.md)

---

## 4. GC Pause, Expired Lease & Fencing Token Defense

**Reference:** `Book pp. 301–304 | PDF pp. 323–326` (Ch. 8, Fig. 8-4 & Fig. 8-5)

```mermaid
sequenceDiagram
    participant C1 as Client 1 (Slow)
    participant LS as Lock Service (Issues Monotonic Token)
    participant C2 as Client 2
    participant ST as Storage Service (Checks max Token)

    C1->>LS: Acquire Lease
    LS-->>C1: Lease OK, Token = 33
    Note over C1: STOP-THE-WORLD GC PAUSE!\nLease expires while paused!
    C2->>LS: Acquire Lease
    LS-->>C2: Lease OK, Token = 34
    C2->>ST: Write file (Token = 34)
    ST->>ST: Accept! max_token = 34
    Note over C1: C1 wakes up, unaware lease expired!
    C1->>ST: Write file (Token = 33)
    ST-->>C1: REJECTED! (33 less than max_token 34)
```

### Step-by-Step Explanation
1. Client 1 acquires a lock lease with monotonically increasing **fencing token `33`**.
2. Client 1 hits a long stop-the-world GC pause (or OS scheduling delay) longer than the lease timeout. Unaware of the pause, Client 1 later wakes up still believing it holds the lock.
3. Meanwhile, the lock service expired Client 1's lease and granted a new lease to Client 2 with **token `34`**.
4. Without fencing (Fig. 8-4), both clients overwrite the file and corrupt state. **With fencing (Fig. 8-5)**, the storage server tracks the highest token seen (`34`) and actively rejects Client 1's stale write carrying `33`.

**Key Takeaway:** Never trust a client's own clock or lease-check alone—enforce monotonically increasing **fencing tokens** at the *shared resource* (storage server).
- Chapter link: [Chapter 8 — Knowledge, Truth, and Lies](../02-Part-II-Distributed-Data/Chapter-08/04-Knowledge-Truth-and-Lies.md)

---

## 5. Linearizability vs. Non-Linearizable Read (Recency Guarantee)

**Reference:** `Book pp. 324–335 | PDF pp. 346–357` (Ch. 9, Fig. 9-1, Fig. 9-4, Fig. 9-5, Fig. 9-6)

```mermaid
sequenceDiagram
    participant C1 as Writer (Client A)
    participant S as Storage System (Replicas)
    participant C2 as Reader (Client B)
    participant C3 as Reader (Client C)

    C1->>S: write(x = 1)
    Note over S: Linearization point inside write
    S-->>C1: ACK (write finished)
    C2->>S: read(x) -> Replica 1 (Updated)
    S-->>C2: Returns 1
    C3->>S: read(x) -> Lagging Replica 2
    S-->>C3: Returns 0 (VIOLATES LINEARIZABILITY!)
    Note over C2,C3: Once ANY read returns 1, NO later read\nmay return stale 0!
```

### Step-by-Step Explanation
1. **Linearizability** (also called *atomic consistency* or *strong consistency*) makes a distributed system appear as if there is only **one single copy** of the data, and every operation takes effect atomically at one point between its invocation and response.
2. Here, `Client B` already observed the new value `1`. Under linearizability, `Client C`'s subsequent read (or any concurrent read starting after `Client B` finished) **must** return `1`, never reverting to stale `0`.
3. Non-linearizable reads arise from reading lagging async followers, cross-channel races (Fig. 9-5: message queue outpaces DB replication), or Dynamo quorums without synchronous read repair (Fig. 9-6).

**Key Takeaway:** Linearizability is a *recency guarantee on individual objects* (distinct from *serializability*, which isolates multi-object transactions). It costs latency and sacrifices availability under network partitions (CAP).
- Chapter link: [Chapter 9 — Linearizability](../02-Part-II-Distributed-Data/Chapter-09/02-Linearizability.md)

---

## 6. Lamport Timestamps (Causal Ordering)

**Reference:** `Book pp. 345–347 | PDF pp. 367–369` (Ch. 9, Fig. 9-8)

```mermaid
sequenceDiagram
    participant CA as Client A
    participant N1 as Node 1 (id=1)
    participant N2 as Node 2 (id=2)
    participant CB as Client B

    Note over N1,N2: Pair format: (counter, node_id)
    CA->>N2: Write 1 (Client max = 0)
    N2->>N2: counter leaps to 5 -> stamp (5, 2)
    N2-->>CA: OK, returned max = 5
    CA->>N1: Write 2 (forwards max = 5)
    N1->>N1: N1 was at 1 -> leaps to max(1,5)+1 = 6 -> (6, 1)
    CB->>N2: Concurrent Write 3 (Client max = 0)
    N2->>N2: counter = 5+1 = 6 -> (6, 2)
    Note over N1,N2: Total order: (5,2) before (6,1) before (6,2)
```

### Step-by-Step Explanation
1. Each node and client tracks a single integer counter. On every event, the node sets `counter = max(local_counter, incoming_max) + 1`.
2. Every operation receives a globally unique pair **`(counter, node_id)`**. Comparing counter first (and breaking ties with `node_id`) yields a **total order** consistent with causality.
3. Because Client A forwarded `max = 5` from Node 2 to Node 1, Node 1 leaped from `1` directly to `6`—guaranteeing `(6, 1) > (5, 2)`.
4. **Limitation:** Lamport timestamps only establish order *after* collecting all events. They cannot enforce uniqueness constraints (like claiming a username) in real time—that requires **Total Order Broadcast / Consensus**.

**Key Takeaway:** Lamport timestamps capture causal ordering cheaply without synchronized clocks, but cannot decide real-time uniqueness without synchronous consensus.
- Chapter link: [Chapter 9 — Ordering Guarantees](../02-Part-II-Distributed-Data/Chapter-09/03-Ordering-Guarantees.md)

---

## 7. Two-Phase Commit (2PC): Happy Path & Coordinator Crash

**Reference:** `Book pp. 355–360 | PDF pp. 377–382` (Ch. 9, Fig. 9-9 & Fig. 9-10)

```mermaid
sequenceDiagram
    participant App as Application
    participant C as Coordinator (Tx Manager)
    participant DB1 as Participant DB 1
    participant DB2 as Participant DB 2

    Note over App,DB2: Phase 1 — Prepare (Voting)
    App->>C: Begin Tx / Write data
    C->>DB1: PREPARE (txid)
    C->>DB2: PREPARE (txid)
    DB1-->>C: YES (Locks held, durable!)
    DB2-->>C: YES (Locks held, durable!)

    Note over App,DB2: Commit Point (Write to Coordinator WAL)
    C->>C: Write COMMIT to Coordinator Log
    Note over App,DB2: Phase 2 — Commit (Or Coordinator Crash!)
    C->>DB2: COMMIT
    DB2-->>C: ACK (Committed)
    Note over C,DB1: If C crashes before messaging DB1:\nDB1 is IN DOUBT — holds locks indefinitely!
```

### Step-by-Step Explanation
1. **Phase 1 (Prepare):** The coordinator asks every participant if it can safely commit. Answering **YES** is a binding promise: the participant writes undo/redo logs to disk and keeps all locks, relinquishing its right to abort.
2. **Commit point:** Once all vote YES, the coordinator durably writes `COMMIT` (or `ABORT` if any voted NO) to its local transaction log.
3. **Phase 2 (Commit):** Coordinator sends the decision to every participant, retrying forever until acknowledged.
4. **Coordinator crash (Fig. 9-10):** If the coordinator crashes *after* participants voted YES and *before* DB1 receives the decision, DB1 is stuck **in doubt**—it cannot abort or commit safely, holding row locks indefinitely until the coordinator recovers!

**Key Takeaway:** 2PC is a **blocking atomic commit protocol** whose single point of failure is the coordinator log. Prefer single-node transactions or asynchronous log-based workflows where possible.
- Chapter link: [Chapter 9 — Distributed Transactions and Consensus](../02-Part-II-Distributed-Data/Chapter-09/04-Distributed-Transactions-and-Consensus.md)

---

## 8. Total Order Broadcast & Consensus Epoch Election

**Reference:** `Book pp. 348–351, 364–370 | PDF pp. 370–373, 386–392` (Ch. 9, Total Order Broadcast & Fault-Tolerant Consensus)

```mermaid
flowchart TB
    subgraph TOB["Total Order Broadcast Guarantees"]
        direction LR
        P1["1. Reliable Delivery\n(No messages lost)"]
        P2["2. Totally Ordered\n(All nodes see exact\nsame sequence)"]
        P1 --- P2
    end

    subgraph EPOCH["Consensus Leader Election (Raft / Paxos / Zab)"]
        direction LR
        E1["Epoch 1 Leader Crashes"] --> V["Nodes Vote on Candidate\n(Requires Majority Quorum\n> N/2 Nodes)"]
        V --> E2["Epoch 2 Leader Elected\n(Strictly Higher Epoch #)"]
        E2 -->|"Dual Quorum Check\n(Election + Commit Overlap)"| LOG["Append to Replicated Log\n(Exact Same Order!)"]
    end

    TOB <-->|"Equivalent Problems"| EPOCH
```

### Step-by-Step Explanation
1. **Total Order Broadcast (Atomic Broadcast):** Guarantees that every message is delivered reliably to all nodes in the **exact same order**. It is provably equivalent to single-value **consensus** and to linearizable compare-and-set.
2. **Epoch numbering:** Fault-tolerant consensus algorithms (Raft, Paxos, Viewstamped Replication, Zab) internally elect a single leader per monotonically increasing **epoch (term) number**.
3. **Majority quorum overlap:** Before a leader decides any proposal, it collects votes from a **quorum (majority)** of nodes. Because any two majorities overlap by at least one node, a newly elected leader always sees the highest epoch and every previously committed decision.

**Key Takeaway:** Consensus algorithms provide the rock-solid foundation used by **ZooKeeper, etcd, Raft, and Paxos** for leader election, locks, and total-order replicated logs—even when individual nodes crash or networks partition.
- Chapter link: [Chapter 9 — Distributed Transactions and Consensus](../02-Part-II-Distributed-Data/Chapter-09/04-Distributed-Transactions-and-Consensus.md)
