# 03 — Multi-Leader Replication

> Source: *Designing Data-Intensive Applications*, Chapter 5 (**Book pp. 168–177 | PDF pp. 190–199**).

---

## 1. Beyond a Single Leader

A major drawback of single-leader replication is that **all writes must pass through one node**; if you cannot reach that leader, you cannot write to the database (Book p. 168 | PDF p. 190). A natural extension is **multi-leader replication** (also called **master–master** or **active/active** replication), where **more than one node accepts writes**. Each leader simultaneously acts as a **follower** to the other leaders, forwarding its writes and applying theirs.

*(Note: Book p. 168 fn. iv clarifies that in a partitioned database, each partition has a leader and different partitions can have leaders on different nodes—that is still single-leader per partition, not multi-leader.)*

Inside a **single datacenter**, multi-leader replication rarely makes sense—the added complexity outweighs the benefits (Book p. 168 | PDF p. 190). It shines primarily in three scenarios.

---

## 2. Use Cases for Multi-Leader Replication

### 2.1 Multi-Datacenter Operation
Place **one leader in each datacenter**. Within each datacenter, ordinary single-leader replication runs between the local leader and local followers. Across datacenters, each datacenter's leader replicates its changes **asynchronously** to the leaders in other datacenters (Book pp. 168–169 | PDF pp. 190–191).

```mermaid
flowchart TB
    subgraph DC1["Datacenter 1 (e.g. US)"]
        L1["Leader 1"]
        F1A["Follower 1A"]
        F1B["Follower 1B"]
        L1 --> F1A
        L1 --> F1B
    end

    subgraph DC2["Datacenter 2 (e.g. EU)"]
        L2["Leader 2"]
        F2A["Follower 2A"]
        F2B["Follower 2B"]
        L2 --> F2A
        L2 --> F2B
    end

    L1 <-->|"Async leader-to-leader replication"| L2
```

**Diagram explanation:** Based on Figure 5-6 (Book p. 169 | PDF p. 191), each datacenter houses its own writable leader with local followers, while leaders exchange change streams asynchronously across the wide-area network.

**Comparison against single-leader across datacenters** (Book p. 169 | PDF p. 191):
- **Performance:** Every write is processed in the local datacenter and replicated asynchronously → inter-DC latency is hidden from users.
- **Tolerance of datacenter outages:** If one DC goes down, other DCs keep accepting writes and catch up once it returns (no failover needed).
- **Tolerance of network problems:** Asynchronous cross-DC replication tolerates temporary network glitches over the unreliable public internet much better than synchronous single-leader writes.

**Common tools:** **Tungsten Replicator** for MySQL (`[26]`), **BDR** for PostgreSQL (`[27]`), **Oracle GoldenGate** (`[19]`).

> **Warning — "Dangerous Territory":** Because multi-leader replication is often bolted onto databases built for single-leader operation, subtle interactions arise with **auto-incrementing keys**, **triggers**, and **integrity constraints** (Book p. 170 | PDF p. 192; citing Robert Hodges `[28]`). Avoid multi-leader replication if a simpler architecture suffices.

### 2.2 Clients with Offline Operation
Consider a **calendar app** on a phone, laptop, and desktop. Users must read and write meetings **without an internet connection**, syncing changes later when online (Book p. 170 | PDF p. 192).
- Every device holds a **local database** acting as a **leader** that accepts offline writes.
- Synchronization between devices is an **asynchronous multi-leader replication** process—with replication lag of **hours or days**.
- **CouchDB** (`[29]`) is explicitly designed for this mode of operation.

### 2.3 Collaborative Editing
Real-time collaborative apps like **Etherpad** (`[30]`) and **Google Docs** (`[31]`) allow multiple users to edit a document simultaneously (Book pp. 170–171 | PDF pp. 192–193).
- When a user edits a document, changes apply immediately to their local replica (the browser/client) and replicate asynchronously to the server and other users.
- **Locking** a document before editing would reduce it to single-leader semantics (no conflicts, poor UX).
- For **keystroke-level, lock-free editing**, the unit of change is tiny and concurrent edits inevitably collide → requires **conflict resolution** (ref `[32]`).

---

## 3. Handling Write Conflicts

The biggest problem with multi-leader replication is **write conflicts**—concurrent modifications to the same record on different leaders (Book p. 171 | PDF p. 193).

```mermaid
sequenceDiagram
    participant U1 as "User 1"
    participant L1 as "Leader 1"
    participant L2 as "Leader 2"
    participant U2 as "User 2"

    Note over L1,L2: Initial wiki title: "A"
    U1->>L1: SET title = "B"
    L1-->>U1: OK
    U2->>L2: SET title = "C"
    L2-->>U2: OK
    L1->>L2: Replicate title = "B" (CONFLICT!)
    L2->>L1: Replicate title = "C" (CONFLICT!)
```

**Diagram explanation:** Based on Figure 5-7 (Book p. 171 | PDF p. 193), User 1 updates a wiki page title from `A` to `B` on Leader 1 while User 2 concurrently updates it from `A` to `C` on Leader 2. Each write succeeds locally; the conflict is only discovered later during asynchronous replication.

### 3.1 Synchronous vs. Asynchronous Conflict Detection
In single-leader replication, the second write blocks or aborts. In multi-leader replication, **both writes already succeeded locally** (Book p. 172 | PDF p. 194). You *could* make conflict detection synchronous (waiting for replication before replying OK), but that **defeats the entire advantage of multi-leader replication**—you might as well use single-leader replication.

### 3.2 Conflict Avoidance
The simplest strategy is to **avoid conflicts altogether** by ensuring all writes for a particular record route to the **same leader** (e.g., assigning each user a "home datacenter") (Book p. 172 | PDF p. 194).
- **Where it breaks down:** If the user's home datacenter fails, or the user travels/relocates to another region and changes home datacenter, concurrent writes still happen across leaders and conflict handling is required again.

### 3.3 Converging Toward a Consistent State
If Leader 1 applies `B` then `C` (ending at `C`), while Leader 2 applies `C` then `B` (ending at `B`), the replicas **permanently diverge**! Every replication scheme must guarantee **convergence**: once all changes are replicated, all replicas must arrive at the **exact same final value** (Book pp. 172–173 | PDF pp. 194–195).

Four ways to achieve convergence:
1. **Unique write ID (e.g., Last Write Wins / LWW):** Assign each write a timestamp, random number, UUID, or hash; keep the write with the **highest ID** and discard the others. Timestamp-based **LWW** is popular but **dangerously prone to data loss** (ref `[35]`; clocks skew—see Chapter 8).
2. **Unique replica ID:** Always let writes originating from a higher-numbered replica win. Also **silently loses data**.
3. **Merge values:** Combine both values in a deterministic way (e.g., alphabetical concatenation: `"B/C"`).
4. **Record the conflict explicitly:** Store all conflicting values in a special data structure that preserves all information; let application code resolve the conflict later (e.g., by prompting the user).

### 3.4 Custom Conflict Resolution Logic
Because the best resolution depends on application semantics, many multi-leader databases allow **custom application-supplied conflict handlers** (Book p. 173 | PDF p. 195):

- **On write:** As soon as the database detects a conflict in the replication log, it invokes a background conflict handler (e.g., a Perl handler in **Bucardo**). Because it runs asynchronously in the background, it **cannot prompt a user** and must run quickly.
- **On read:** Conflicting versions are stored in the database. The next time the data is read, **all conflicting versions are returned to the application**, which may prompt the user or auto-resolve and write the merged result back (e.g., **CouchDB**).

> **Important scope limitation:** Conflict resolution applies at the level of an **individual row or document**, **not an entire transaction** (`[36]`). If a transaction updates multiple rows atomically, each row's conflict is resolved separately (Book p. 173 | PDF p. 195).

### 3.5 Automatic Conflict Resolution
Writing custom conflict-resolution code is notoriously tricky—Kleppmann cites **Amazon's shopping cart** (`[37]`), where naive merging preserved added items **but unexpectedly resurrected deleted items!** (Book p. 174 | PDF p. 196).

Active research aims to automate safe conflict resolution via three approaches:
1. **CRDTs (Conflict-free Replicated Datatypes)** (refs `[32, 38]`): Families of data structures for **sets, maps, ordered lists, and counters** that can be concurrently edited by multiple users and automatically merged in a sensible way (preserving deletions, avoiding duplicates). Implemented via **two-way merges** (e.g., **Riak 2.0**, refs `[39, 40]`).
2. **Mergeable persistent data structures** (ref `[41]`): Track history explicitly (similar to **Git** version control) and use a **three-way merge** function.
3. **Operational Transformation (OT)** (ref `[42]`): Designed for concurrent editing of **ordered lists of items** (such as characters in a text document); used by **Etherpad** (`[30]`) and **Google Docs** (`[31]`).

> **Callout — "What is a conflict?"** (Book pp. 174–175 | PDF pp. 196–197): Conflicts are not always obvious! Consider a **meeting room booking system** that forbids overlapping bookings. Two users simultaneously book the same room for the same time slot on two different leaders. Even if each booking is inserted as a *separate row* (no key collision!), a business constraint is violated—representing a subtle semantic conflict. (Checking invariants like non-overlapping reservations requires stronger mechanisms covered in Chapters 7 and 9.)

---

## 4. Multi-Leader Replication Topologies

A **replication topology** defines the communication paths along which writes propagate between leaders (Book pp. 175–177 | PDF pp. 197–199).

```mermaid
flowchart LR
    subgraph Circular["(a) Circular Topology"]
        C1["Leader 1"] --> C2["Leader 2"]
        C2 --> C3["Leader 3"]
        C3 --> C1
    end

    subgraph Star["(b) Star (Tree) Topology"]
        S1["Root Leader 1"] --> S2["Leader 2"]
        S1 --> S3["Leader 3"]
        S1 --> S4["Leader 4"]
    end

    subgraph AllToAll["(c) All-to-All Topology"]
        A1["Leader 1"] <--> A2["Leader 2"]
        A2 <--> A3["Leader 3"]
        A1 <--> A3
    end
```

**Diagram explanation:** Based on Figure 5-8 (Book p. 175 | PDF p. 197), the three common multi-leader topologies are circular (each node forwards to one neighbor), star/tree (one root forwards to all others; note fn. v: unrelated to the data-warehousing *star schema* from Ch 3 p. 93), and all-to-all (every leader sends directly to every other leader).

### Loop Prevention
In **circular** and **star** topologies, a write may travel through multiple nodes. To stop infinite replication loops (`[43]`):
- Every node has a **unique identifier**.
- Each write is tagged with the **list of identifiers** of all nodes it has already passed through.
- If a node receives a change already tagged with **its own identifier**, it ignores the write.

### Fault Tolerance Differences
- **Circular and star topologies:** **Single point of failure.** If just **one node fails**, it interrupts the flow of replication messages between other nodes until repaired or manually reconfigured (Book p. 176 | PDF p. 198). *(Note: MySQL by default supports only circular topology, ref `[34]`.)*
- **All-to-all topology:** More fault-tolerant because messages can travel along multiple independent paths, avoiding a single point of failure.

### The All-to-All Problem: Causality Ordering Violations
Because network links have different speeds (e.g., congestion), replication messages in an all-to-all topology can **overtake one another** (Book p. 176 | PDF p. 198):

```mermaid
sequenceDiagram
    participant CA as "Client A"
    participant L1 as "Leader 1"
    participant L2 as "Leader 2"
    participant L3 as "Leader 3"
    participant CB as "Client B"

    CA->>L1: INSERT ('x', 1)
    L1-->>CA: OK
    L1->>L3: INSERT ('x', 1) [fast]
    L1->>L2: INSERT ('x', 1) [SLOW!]
    CB->>L3: UPDATE 'x' SET value = value + 1
    L3-->>CB: OK
    L3->>L2: UPDATE 'x' SET value = 2 [fast]
    Note over L2: UPDATE arrives at L2 BEFORE INSERT!
    L2-->>L2: Error or missing row!
```

**Diagram explanation:** Based on Figure 5-9 (Book p. 176 | PDF p. 198), Client A inserts key `'x'` on Leader 1, and Client B subsequently updates `'x'` on Leader 3. Because the link `L1 → L2` is slower than `L1 → L3 → L2`, Leader 2 receives the dependent `UPDATE` **before** the `INSERT`—the exact same **causality ordering** issue seen in consistent prefix reads (Book p. 165 | PDF p. 187).

- **Why timestamps fail:** Simply attaching wall-clock timestamps to writes is unreliable because clocks across nodes are **not synchronized accurately enough** to order events correctly (Chapter 8; Book p. 177 | PDF p. 199).
- **Correct solution:** Track causal dependencies using **version vectors** (covered in [04-Leaderless-Replication.md](04-Leaderless-Replication.md); Book pp. 177, 191 | PDF pp. 199, 213).

> **Practical reality check:** Kleppmann warns that many multi-leader systems have subtle gaps—at the time of writing, **PostgreSQL BDR** did not provide causal ordering of writes (`[27]`), and **Tungsten Replicator** for MySQL did not even detect conflicts (`[34]`). Always read the documentation carefully and test your failure scenarios (Book p. 177 | PDF p. 199).

---

> **Navigation:** Previous: [02-Problems-with-Replication-Lag.md](02-Problems-with-Replication-Lag.md) · Next: [04-Leaderless-Replication.md](04-Leaderless-Replication.md)
