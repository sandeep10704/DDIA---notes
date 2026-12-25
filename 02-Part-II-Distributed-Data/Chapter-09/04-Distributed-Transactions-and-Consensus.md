# 04 — Distributed Transactions and Consensus

> **Source:** Book pp. 352–375 | PDF pp. 374–397

---

## 1. The Consensus Problem & FLP Impossibility

Two classic problems force distributed nodes to reach irrevocable agreement (Book pp. 352–353 | PDF pp. 374–375):
1. **Leader election:** Agreeing on a single leader during failover so two nodes don't suffer split brain.
2. **Atomic commit:** Ensuring a transaction spanning multiple nodes or partitions either **all commits** or **all aborts**.

> **Formal relationship (Book p. 353, footnote xii | PDF p. 375):** Atomic commit differs slightly from general consensus: atomic commit must **abort** if *any* participant votes abort (unanimity required to commit), whereas consensus may decide *any* value proposed by some node. Nevertheless, both problems are reducible to one another (refs. [70, 71]).

### The FLP Impossibility Result (Book p. 353 | PDF p. 375)

The famous **FLP theorem** (Fischer, Lynch, and Paterson, 1985; ref. [68]) proves that **in an asynchronous network model where nodes may crash (crash-stop), no deterministic algorithm can guarantee always reaching consensus** if even a single node can fail and the algorithm has no access to clocks or timeouts.

**How real systems bypass FLP in practice:**
- By using **timeouts** (unreliable failure detectors, ref. [67]) — breaking the pure asynchronous assumption to achieve *partial synchrony*, or
- By using **randomization** (ref. [69]) to break symmetry.

---

## 2. Atomic Commit and Two-Phase Commit (2PC)

### Why Single-Node Atomicity Doesn't Generalize Directly (Book pp. 354–355 | PDF pp. 376–377)

On a **single node**, atomic commit is straightforward: the database writes all transaction changes to the write-ahead log (WAL) and finishes with a commit record on disk. The **single atomic commit point** is the disk controller completing that commit-record write.

Across **multiple nodes**, simply sending `commit` independently to every participant fails catastrophically:
- Node 1 might commit while Node 2 hits a constraint violation or conflict and aborts.
- One `commit` message might be lost in the network.
- A node might crash right before flushing its commit record while another node already committed.

And once a node commits, **the commit is irrevocable** (you cannot un-commit a row that other clients may already have read; undoing it later requires a separate *compensating transaction*, Book p. 355 | PDF p. 377, refs. [73, 74]).

> **Don't Confuse 2PC and 2PL! (Book p. 356 | PDF p. 378)**
> - **Two-Phase Commit (2PC):** Provides **atomic commit** across multiple nodes in a distributed transaction.
> - **Two-Phase Locking (2PL, Ch 7):** Provides **serializable isolation** for concurrent transactions.
>
> Completely separate concepts that happen to share unfortunate acronyms!

### How Two-Phase Commit Works (Book pp. 356–358 | PDF pp. 378–380)

2PC introduces a new component: the **coordinator** (also called **transaction manager**, e.g., Narayana, JOTM, BTM, MSDTC), which communicates with all **participants** (database nodes).

Kleppmann likens 2PC to a traditional marriage ceremony: the minister asks each partner individually *"Do you?"* (Phase 1: prepare), and only if **both** answer *"I do"* does the minister pronounce them married (Phase 2: commit).

#### The 6-Step Protocol ("A System of Promises", Book pp. 357–358 | PDF pp. 379–380)

1. Application requests a globally unique **transaction ID** from the coordinator.
2. Application begins a single-node transaction on each participant, tagging all reads/writes with the global transaction ID. If anything goes wrong here, either coordinator or participant can abort.
3. When ready to commit, the coordinator sends a **`prepare`** request (with the txn ID) to all participants (Phase 1). If any request fails or times out, the coordinator aborts the transaction.
4. Each participant ensures it can **definitely commit** without any later error — writing all transaction data to disk (WAL) and checking all conflicts and constraints. **Voting `"yes"` surrenders the participant's right to abort** (without actually committing yet).
5. When the coordinator receives **all** prepare responses, it decides commit (if *all* voted `"yes"`) or abort (if *any* voted `"no"` or timed out), and **writes that decision to its own disk transaction log**. That write is the **commit point**.
6. The coordinator sends **`commit`** or **`abort`** to all participants (Phase 2), retrying indefinitely if a request fails or a participant crashes, until every participant acknowledges.

**Two irrevocable points of no return:**
1. A **participant** voting `"yes"` (it promises it *can* commit if told to).
2. The **coordinator** writing its decision to its disk log (once recorded, the outcome is permanent).

```mermaid
sequenceDiagram
    participant C as "Coordinator (Tx Mgr)"
    participant D1 as Database 1
    participant D2 as Database 2

    C->>D1: write data (global txn ID)
    D1-->>C: ok
    C->>D2: write data (global txn ID)
    D2-->>C: ok

    Note over C,D2: Phase 1 — Prepare (holding locks)
    C->>D1: prepare
    C->>D2: prepare
    D1-->>C: yes (data on disk; cannot abort now!)
    D2-->>C: yes (data on disk; cannot abort now!)

    Note over C: COMMIT POINT: write decision to disk log

    Note over C,D2: Phase 2 — Commit
    C->>D1: commit (retry forever until ack)
    C->>D2: commit (retry forever until ack)
    D1-->>C: ok (locks released)
    D2-->>C: ok (locks released)
```

*Explanation:* Reconstructed from Figure 9-9 (Book p. 356 | PDF p. 378). Both databases hold locks throughout data writes, Phase 1 (`prepare`), and Phase 2 (`commit`) until the coordinator's decision is received and acknowledged.

### Coordinator Failure & The In-Doubt Problem (Book pp. 358–359 | PDF pp. 380–381)

- If the coordinator crashes **before** sending `prepare`, participants can safely abort on their own.
- Once a participant has **voted `"yes"`**, it enters the **in-doubt** (or *uncertain*) state. It **cannot unilaterally commit** (another participant may have voted `"no"`) and **cannot unilaterally abort** (another participant may have already received `commit`). **Timeouts do NOT solve this.**

```mermaid
sequenceDiagram
    participant C as "Coordinator (Tx Mgr)"
    participant D1 as Database 1
    participant D2 as Database 2

    C->>D1: prepare
    C->>D2: prepare
    D1-->>C: yes
    D2-->>C: yes
    Note over C: Logs COMMIT decision, sends commit to D2...
    C->>D2: commit
    D2-->>C: ok
    Note over C: COORDINATOR CRASHES before notifying D1!
    Note over D1: STUCK in "prepared" (in-doubt) state, holding locks!
```

*Explanation:* Reconstructed from Figure 9-10 (Book p. 359 | PDF p. 381). Database 2 has committed, while Database 1 has no way to learn the outcome and must wait indefinitely (holding all locks) until the coordinator recovers and replays its transaction log. Any transaction without a commit record in the recovered coordinator's log is aborted — reducing 2PC's commit point to a regular single-node atomic commit on the coordinator.

### Three-Phase Commit (3PC) (Book p. 359 | PDF p. 381)

Because 2PC can block forever waiting for the coordinator, 2PC is called a **blocking** atomic commit protocol. **Three-Phase Commit (3PC)** was proposed as a nonblocking alternative (refs. [13, 80]).

- **Why 3PC isn't widely used in practice:** 3PC assumes a network with **bounded delay** and nodes with **bounded response times**. Under real-world unbounded delays and GC pauses (Ch 8), 3PC **cannot guarantee atomicity**.
- **Theoretical takeaway:** Nonblocking atomic commit requires a **perfect failure detector** (refs. [67, 71]) — something timeouts cannot provide in asynchronous networks.

### Additional Implementation Example — not in book

```python
# Additional implementation example — not in book
# Simplified state machine showing the two points of no return in 2PC.

from enum import Enum

class CoordState(Enum):
    INIT = "init"
    PREPARING = "preparing"
    COMMITTED = "committed"   # Logged to durable WAL -> irrevocable
    ABORTED = "aborted"       # Logged to durable WAL -> irrevocable

class PartState(Enum):
    ACTIVE = "active"
    PREPARED = "prepared"     # Voted YES (in-doubt!) -> cannot self-abort/commit
    COMMITTED = "committed"
    ABORTED = "aborted"

def run_2pc_coordinator(txn_id, participants, wal_write):
    votes = []
    for p in participants:
        try:
            votes.append(p.prepare(txn_id))
        except TimeoutError:
            votes.append(False)

    # Single atomic commit point on coordinator:
    decision = CoordState.COMMITTED if all(votes) else CoordState.ABORTED
    wal_write(txn_id, decision)  # MUST fsync before Phase 2!

    for p in participants:
        # Must retry indefinitely until acknowledged (cannot give up).
        # Participant commit(txn_id)/abort(txn_id) MUST be idempotent; on restart,
        # coordinator replays its WAL to resume unfinished Phase 2 retries.
        backoff = 0.1
        while True:
            try:
                ok = p.commit(txn_id) if decision == CoordState.COMMITTED else p.abort(txn_id)
                if ok:
                    break
            except (TimeoutError, ConnectionError):
                pass
            sleep(min(backoff, 30.0))
            backoff *= 2
    return decision
```

*(Code status: statically reviewed, not executed — `python3` unavailable in this sandbox.)*

---

## 3. Distributed Transactions in Practice

Distributed transactions — especially heterogeneous ones — carry heavy operational pain. MySQL reports distributed transactions running **over 10× slower** than single-node transactions due to extra `fsync` disk flushes and network round-trips (Book p. 360 | PDF p. 382).

### Two Categories (Book p. 360 | PDF p. 382)
1. **Database-internal distributed transactions:** Coordinated among nodes of the *same* database (e.g., VoltDB, MySQL Cluster NDB). All nodes share identical protocols and can be tightly optimized.
2. **Heterogeneous distributed transactions:** Coordinate *different* systems — e.g., two different database vendors, or a database and a message broker — aiming for **"exactly-once" message processing** (atomically committing a message acknowledgment and database writes). *(Caveat: works only if **every** side effect supports the same atomic commit protocol — sending an email does not! Book p. 361 | PDF p. 383.)*

### X/Open XA Transactions (Book pp. 361–362 | PDF pp. 383–384)

**XA (eXtended Architecture)**, introduced in 1991, is the standard **C API** (not a network protocol!) for heterogeneous 2PC.
- Supported by PostgreSQL, MySQL, DB2, SQL Server, Oracle, ActiveMQ, HornetQ, MSMQ, IBM MQ.
- In Java EE, **JTA (Java Transaction API)** wraps XA drivers for JDBC (databases) and JMS (message brokers).
- **Embedded coordinator problem:** The coordinator is typically a library inside the **application server process**. If the app server crashes or its container restarts, the coordinator dies with it; its transaction log lives on the app server's local disk; and database servers cannot reach out to the coordinator — they must passively wait for client library callbacks.

### Holding Locks While In Doubt (Book p. 362 | PDF p. 384)

While a participant sits in the `prepared` (in-doubt) state, it **cannot release locks**:
- Under read committed, it holds row-level **exclusive locks** (to prevent dirty writes).
- Under 2PL / serializable isolation, it also holds **shared locks** on everything it read.

If the coordinator crashes for 20 minutes, **those locks stay held for 20 minutes**, stalling other transactions and potentially causing a cascading application outage.

### Recovering from Coordinator Failure (Book p. 363 | PDF p. 385)

- **Orphaned in-doubt transactions:** If the coordinator's log is lost, corrupted, or has a bug, in-doubt transactions sit stuck **forever**.
- **Rebooting database servers doesn't help:** A correct 2PC implementation preserves prepared locks across restarts so atomicity isn't broken.
- **Manual intervention:** An administrator must inspect every participant and manually force the same commit/abort decision.
- **Heuristic decisions:** An emergency escape hatch allowing a participant to unilaterally commit or abort an in-doubt transaction without waiting for the coordinator. Kleppmann notes this is essentially a *euphemism for probably breaking atomicity* — meant only for catastrophic outages (Book p. 363 | PDF p. 385).

### Summary of Limitations (Book pp. 363–364 | PDF pp. 385–386)

- The coordinator **is itself a database** (storing transaction outcomes) — a non-replicated coordinator is a **single point of failure (SPOF)**.
- Embedding the coordinator in app servers turns "stateless" HTTP servers into **stateful** servers whose disk logs are critical durable state.
- XA is a **lowest common denominator**: it cannot detect distributed deadlocks across systems and cannot work with **SSI** (which would need a cross-system conflict protocol).
- Even internal distributed transactions (which can support distributed SSI) **amplify failures**: **every** participant must be up and responsive for 2PC to commit.

---

## 4. Fault-Tolerant Consensus

Unlike 2PC (which stops dead when its coordinator fails), **fault-tolerant consensus** keeps making progress as long as a **majority** of nodes remain alive (Book pp. 364–369 | PDF pp. 386–391).

### Formal Definition: Four Properties (Book p. 365 | PDF p. 387)

One or more nodes may *propose* values; the consensus algorithm *decides* one of them. A fault-tolerant (uniform) consensus algorithm must satisfy:

| Property | Type | Definition |
| :--- | :--- | :--- |
| **1. Uniform agreement** | Safety | No two nodes decide differently. |
| **2. Integrity** | Safety | No node decides twice. |
| **3. Validity** | Safety | If a node decides `v`, then `v` was proposed by some node *(rules out the trivial solution of always deciding `null`)*. |
| **4. Termination** | **Liveness** | Every node that does not crash eventually decides some value. |

*(Footnote xiii: In asynchronous systems with unreliable failure detectors, uniform consensus is equivalent to regular consensus.)*

**Key observations (Book pp. 365–366 | PDF pp. 387–388):**
- A **dictator node** (like the 2PC coordinator) satisfies properties 1–3, **but violates termination** if the dictator crashes.
- In the **crash-stop** model, a crashed node may never come back — waiting for recovery violates termination (so **2PC fails termination**).
- Termination requires a **strict majority (> 50%)** of nodes to be running and able to communicate (a **quorum**). Safety properties (1–3) usually hold even if the majority fails or partitions.
- Standard consensus assumes **non-Byzantine** faults (nodes may crash or pause, but don't actively lie/forge messages; Byzantine fault tolerance requires `< 1/3` faulty nodes).

### Consensus Algorithms & Total Order Broadcast (Book pp. 366–367 | PDF pp. 388–389)

The best-known fault-tolerant consensus algorithms are:
- **Viewstamped Replication (VSR)**
- **Paxos** (and **Multi-Paxos** optimization)
- **Raft**
- **Zab** (used in Apache ZooKeeper)

Rather than deciding just a single value, these algorithms decide a **sequence of values** — which makes them implementations of **Total Order Broadcast**!

| Consensus Property | Equivalent TOB Property |
| :--- | :--- |
| Uniform agreement | Every node delivers the **same messages in the same order**. |
| Integrity | Messages are **not duplicated**. |
| Validity | Messages are **not corrupted** and **not fabricated**. |
| Termination | Messages are **not lost** (if delivered to one live node, delivered to all live nodes). |

### Single-Leader Replication & the Chicken-and-Egg Problem (Book p. 367 | PDF p. 389)

- **Manual leader config:** Really just dictatorial consensus (fails termination — needs a human operator during failover).
- **Automatic failover:** Electing a single leader without split brain requires consensus — creating a **chicken-and-egg problem**: *to safely elect a leader, you need consensus; yet consensus algorithms internally use a leader!*

### Epoch Numbering and Quorums (Book p. 368 | PDF p. 390)

Consensus protocols break the chicken-and-egg problem by **not** guaranteeing a single leader forever — instead, they guarantee a **unique leader per epoch**:

- **Terminology across algorithms:** *epoch number* (general), *ballot number* (Paxos), *view number* (VSR), *term number* (Raft).
- Epoch numbers are **totally ordered and strictly monotonic**. Whenever the current leader is suspected dead, nodes hold an election with an **incremented epoch number**. Higher epoch always wins.
- **Two rounds of voting:**
  1. **Round 1 (Leader election):** Elect a leader for the new epoch with votes from a quorum (typically strict majority).
  2. **Round 2 (Proposal voting):** Before deciding any value, the leader **must verify no higher epoch exists** by sending the proposal to a quorum and collecting votes. A node votes `"yes"` **only if it has not already promised to ignore this leader in favor of a higher epoch**.
- **Why safety holds:** Every two majority quorums **must overlap** in at least one node — guaranteeing at least one voter knows about the highest epoch (or previously decided value). Crucially, in **Paxos/Raft**, after winning a Round-1 quorum promise, the new leader **must adopt and re-propose the previously accepted value from the highest-numbered epoch** returned by that quorum (or enforce Raft's log-completeness check during election) so it can never overwrite an already-decided value.

```mermaid
flowchart LR
    subgraph Round1["Round 1: Election (Epoch e)"]
        L["Candidate proposes Epoch e"] --> Q1["Quorum Q1 (Majority: e.g., N1, N2, N3)"]
        Q1 -->|"Promise to ignore epochs < e"| L
    end
    subgraph Round2["Round 2: Decide Value v (Epoch e)"]
        L -->|"Propose (e, v)"| Q2["Quorum Q2 (Majority: e.g., N2, N3, N4)"]
        Q2 -->|"Check: no epoch > e seen?"| D["Decided! (Majority accepted)"]
    end
    OV["Overlap Node(s) (N2, N3) bridge Q1 and Q2 → Safety Guaranteed"]
    Q1 -.-> OV
    Q2 -.-> OV
```

*Explanation:* Two majority quorums (`Q1` and `Q2`) out of 5 nodes must share at least one node (here `N2` and `N3`). That overlap prevents a stale leader from an older epoch from committing a conflicting value once a newer epoch has been voted in.

**Key differences: 2PC vs. Fault-Tolerant Consensus (Book p. 368 | PDF p. 390):**
- In 2PC, the coordinator is **not elected**.
- 2PC requires **ALL** participants to vote `"yes"`; consensus needs only a **majority**.
- Consensus defines a **recovery process** so nodes converge on a consistent state after a new leader is elected.

### Limitations of Consensus (Book p. 369 | PDF p. 391)

1. **Synchronous voting overhead:** Every decision requires synchronous replication to a quorum — slower than asynchronous replication.
2. **Strict majority required:** Tolerating 1 node failure needs **3 nodes**; tolerating 2 failures needs **5 nodes** (`2f + 1`). Minority partitions are blocked.
3. **Static membership:** Most consensus implementations assume a fixed set of voting nodes; dynamic cluster reconfiguration is much harder and less well understood.
4. **Timeout sensitivity:** Leader failure detection relies on timeouts. Under heavy load or transient network jitter, nodes trigger frequent, unnecessary leader elections — terrible for performance (though safety remains intact).
5. **Pathological network topologies:** One flaky link can cause repeated leadership bouncing/resignation (e.g., documented Raft edge case where a node repeatedly interrupts the healthy leader).

---

## 5. Membership and Coordination Services

Systems like **Apache ZooKeeper**, **etcd**, and **Google Chubby** are often described as distributed key-value stores — **but they are NOT meant for general application data** (Book p. 370 | PDF p. 392). Instead, they hold small amounts of configuration/coordination state entirely in memory (persisted to disk for durability), replicated via fault-tolerant Total Order Broadcast.

Indirectly, tools like **HBase, Hadoop YARN, OpenStack Nova, and Kafka** depend on ZooKeeper (and Kubernetes on etcd) to **outsource consensus**.

### Four Core Features (Book pp. 370–371 | PDF pp. 392–393)

| Feature | How It Works | Example Use |
| :--- | :--- | :--- |
| **1. Linearizable atomic operations** | Atomic compare-and-set (CAS) / create-if-absent. *(This is the **only** feature that strictly requires consensus!)* | Distributed locks & leases with expiry (to release if client crashes). |
| **2. Total ordering of operations** | Every operation receives a monotonically increasing transaction ID (`zxid`) and version (`cversion`). | **Fencing tokens** (Ch 8) to reject stale lock holders after GC pauses. |
| **3. Failure detection** | Clients maintain a long-lived session with periodic heartbeats. On timeout, the session closes and its **ephemeral nodes** are automatically deleted. | Automatic lock release & dead-worker detection. |
| **4. Change notifications** | Clients register **watches** on paths to be notified when state changes — avoiding wasteful polling. | Immediate notification of leader loss or new worker joining. |

### Allocating Work & "Outsourcing Consensus" (Book pp. 371–372 | PDF pp. 393–394)

- A small fixed ZooKeeper cluster (**3 or 5 nodes**) can coordinate **thousands of application clients** by running consensus only for slow-changing coordination metadata (changes on timescales of minutes/hours) — such as **leader election** and **partition assignment/rebalancing** (libraries like **Apache Curator** wrap these recipes).
- It is **not** intended for high-frequency runtime application state (if you need to replicate application state via consensus, use tools like **Apache BookKeeper**; Book p. 372 | PDF p. 394).

### Additional Implementation Example — not in book

```text
# Additional implementation example — not in book
# Classic ZooKeeper leader-election recipe sketch (avoids "herd effect"!).

1. Each candidate creates an ephemeral sequential znode:
     /election/node-   -->  ZK returns e.g. /election/node-0000000042
2. Candidate lists children of /election (sorted by sequence number).
3. If my sequence number is the SMALLEST:
     -> I am the LEADER!
     -> Use my zxid / sequence number as a fencing token when writing to shared storage.
4. Otherwise:
     -> Set a WATCH ONLY on the immediately preceding znode (node-0000000041),
        NOT on the leader (avoids waking all N nodes if leader dies).
5. When the watch fires (previous node died / session expired):
     -> Go back to step 2.
```

### Service Discovery (Book p. 372 | PDF p. 394)

ZooKeeper, etcd, and **Consul** are often used for **service discovery** (finding the IP/port of a service or leader).
- Strictly speaking, service discovery **does not require consensus** (DNS caches stale IP records happily to stay available).
- However, if a system *already* uses consensus for leader election, storing the leader address there is natural. Read-only **caching replicas** can serve non-linearizable service-discovery reads asynchronously for high read throughput.

### Membership Services (Book p. 373 | PDF p. 395)

Research into **membership services** dates back to the 1980s (safety-critical air traffic control). A membership service combines **failure detection** with **consensus** so all nodes in a cluster **agree on the exact set of currently live members** — even if a slow but alive node is temporarily (and falsely) declared dead, everyone agrees it is out of the group until it rejoins.

---

## 6. Chapter Summary: What To Do About Leader Failure (Book pp. 373–375 | PDF pp. 395–397)

Kleppmann closes Part II by noting that when a single leader fails, there are only **three options**:
1. **Wait for the leader to recover** (block in the meantime) — e.g., XA/JTA 2PC (violates termination).
2. **Manual failover** ("act of God") — operator picks a new leader (risks human error and slow recovery).
3. **Automatic consensus algorithm** (Paxos, Raft, Zab, VSR) — proven safe and fault-tolerant, even if the database still "kicks the can down the road" to a consensus module for leader election.

And crucially: **not every system needs consensus.** Leaderless and multi-leader databases typically operate **without** global consensus — trading away linearizability and uniqueness constraints to stay fast and available, and embracing branching/merging version histories instead.
