# 02 — Linearizability

> **Source:** Book pp. 324–338 | PDF pp. 346–360

---

## 1. What Makes a System Linearizable?

**Linearizability** — also known as **atomic consistency**, **strong consistency**, **immediate consistency**, or **external consistency** — is a **recency guarantee** on reads and writes of a single object (called a *register* in distributed-systems literature) (Book pp. 324–325 | PDF pp. 346–347).

The core intuition: **make a distributed system behave as if there were only a single copy of the data, and every operation on it is atomic.** Once any write completes, **every** subsequent read (by any client, anywhere) must return that new value — or the value of an even later write.

### The World Cup Final Example (Book p. 324 | PDF p. 346, Fig. 9-1)

Alice and Bob are checking the result of the 2014 FIFA World Cup final on a sports website backed by replication. Alice refreshes and sees the final score announced. She excitedly tells Bob verbally ("Germany won!"). Bob immediately refreshes the page on his phone, hits a lagging follower replica, and sees "Game still ongoing."

Even though Bob clicked refresh *after* Alice saw the final result, he observed an older state — a **violation of linearizability**.

### Formal Register Semantics & Linearization Points (Book pp. 325–329 | PDF pp. 347–351)

To visualize linearizability, we draw each operation as a horizontal bar spanning from the moment the client sends the request (invocation) to the moment the client receives the response (completion) along a theoretical global time axis. *(Note: the global clock axis is purely an analytical tool for us as outside observers — the distributed algorithm itself has no access to an accurate global clock; Book p. 325, footnote i | PDF p. 347.)*

Three operations are used in the book's register model (Book pp. 325–328 | PDF pp. 347–350):
- `read(x) => v` — returns the current value `v` of register `x`.
- `write(x, v) => ok` — sets register `x` to `v`.
- `cas(x, v_old, v_new) => r` — atomic **compare-and-set**: if `x == v_old`, sets `x` to `v_new` and returns `ok`; otherwise leaves `x` unchanged and returns an error.

Key rules demonstrated by **Figures 9-2, 9-3, and 9-4** (Book pp. 325–328 | PDF pp. 347–350):

1. **Before a write begins:** Any read that completes before `write(x, 1)` starts must return `0` (the old value).
2. **After a write completes:** Any read that starts after `write(x, 1)` finishes must return `1` (the new value).
3. **During a concurrent write:** Reads overlapping with `write(x, 1)` may return either `0` or `1` — **however**, once *any* read returns the new value `1`, **all** subsequent reads (on the same client or any other client) must also return `1`, even if the write hasn't responded to its caller yet (Fig. 9-3, Book p. 327 | PDF p. 349). Allowing reads to flip from `0 -> 1 -> 0` satisfies only a *regular* register (safe/new-old inversion), NOT a linearizable (atomic) register (Book p. 325, footnote ii | PDF p. 347).
4. **Linearization point:** Every operation must appear to take effect **atomically at a single instant** (the vertical marker inside its execution bar in Fig. 9-4, Book p. 328 | PDF p. 350). If you connect those points in the order the values transitioned, **the line must always move forward in time (left to right), never backward.**

```mermaid
sequenceDiagram
    participant A as Client A
    participant R as "Linearizable Register x (init 0)"
    participant B as Client B
    participant C as Client C

    Note over A,C: Timeline progresses top-to-bottom (valid linearization points)
    A->>R: write(x, 1) begins
    B->>R: read(x) [concurrent]
    R-->>B: returns 1 (write already took effect!)
    Note right of R: From this instant forward, NO read may return 0!
    C->>R: read(x) [concurrent with A's delayed ack]
    R-->>C: returns 1 (MUST return >= 1, NOT 0)
    R-->>A: ok (delayed response)
    Note over A,C: If C had returned 0 after B already returned 1, linearizability is VIOLATED.
```

*Explanation:* This sequence mirrors the core rule of Figures 9-3 and 9-4 (Book pp. 327–328 | PDF pp. 349–350). Because Client B observed `x = 1`, the write's linearization point must have occurred at or before B's read. Even though Client A has not yet received `ok`, Client C's later read must see `1` (or a newer value) so the linearization order never goes backward in time.

> **Testing Linearizability:** Verifying whether an observed execution history is linearizable requires recording exact invocation/response timestamps and searching for a valid sequential ordering of operations — which is computationally expensive (Book p. 328 | PDF p. 350, citing Wing & Gong [11]).

---

## 2. Linearizability vs. Serializability

These two terms are frequently confused because both imply "something runs one at a time." Kleppmann draws a razor-sharp distinction (Book p. 329 | PDF p. 351):

| Dimension | Serializability (Ch 7) | Linearizability (Ch 9) |
| :--- | :--- | :--- |
| **Type of property** | Transaction **isolation** property | **Recency** guarantee on reads/writes |
| **Scope** | Multi-object transactions (arbitrary reads & writes across many keys/rows) | Single object / register (does not group operations into transactions) |
| **Ordering constraint** | Equivalent to **some** serial order — may differ from real-time execution order | Must obey **real-time** order (if op A finishes before op B starts, A precedes B) |
| **Prevents write skew?** | Yes (it's a multi-object isolation guarantee) | **No** (unless you materialize conflicts or combine with transactions) |
| **Combined** | Together they form **strict serializability** (also called **strong one-copy serializability / strong-1SR**). | |

How real concurrency-control algorithms line up (Book p. 329 | PDF p. 351):
- **Two-Phase Locking (2PL):** Typically **linearizable** (strict serializability).
- **Actual Serial Execution:** Typically **linearizable** (strict serializability).
- **Serializable Snapshot Isolation (SSI):** **NOT linearizable!** By design, SSI reads from a consistent snapshot to avoid blocking writers, so it can return data older than a just-committed concurrent write.

---

## 3. Where Systems Actually Rely on Linearizability

When is eventual consistency genuinely unacceptable? Kleppmann identifies **three concrete scenarios** (Book pp. 330–332 | PDF pp. 352–354):

### A. Locking and Leader Election
In single-leader replication, **there must be exactly one leader** to prevent split brain. One common way to elect a leader is via a **lock** or **lease**: every node tries to acquire the lock on startup; whichever succeeds becomes leader (Book p. 330 | PDF p. 352).
- The lock **must be linearizable**: every node must agree on which single node currently holds it.
- Coordination services like **Apache ZooKeeper**, **etcd**, and **Google Chubby** use consensus algorithms to implement linearizable locks and leader election.
  - *Subtlety (Book p. 330, footnote iii | PDF p. 352):* ZooKeeper and etcd guarantee linearizable **writes**, whereas **default reads** may be served from a lagging replica (stale). Use `sync()` in ZooKeeper or quorum reads in etcd when linearizable reads are required.
- Storage systems like **Oracle Real Application Clusters (RAC)** use linearizable locks per disk page over a dedicated cluster interconnect so multiple nodes can safely share a disk (Book p. 330 | PDF p. 352).

### B. Constraints and Uniqueness Guarantees
Hard uniqueness constraints — usernames, email addresses, filenames, avoiding double-selling the last airline seat or negative bank balances — are structurally identical to acquiring a lock (Book pp. 330–331 | PDF pp. 352–353):
- To enforce a single owner for username `"alice"`, all nodes must agree on the single winning registration at the moment of signup.
- In contrast, *soft* business constraints that can tolerate temporary violation and later reconciliation (e.g., airline overbooking, compensating fees) do **not** strictly require linearizability.
- Some constraints like foreign key or attribute checks can also be enforced without linearizability (Book p. 331 | PDF p. 353, citing Bailis et al. [19]).

### C. Cross-Channel Timing Dependencies
Recall Alice and Bob talking face-to-face outside the database (Fig. 9-1). In real systems, the "second channel" is often a **message queue**, **cache**, or **RPC** (Fig. 9-5, Book p. 332 | PDF p. 354):

```mermaid
sequenceDiagram
    participant W as Web Server
    participant S as "File Storage (Non-Linearizable)"
    participant MQ as Message Queue
    participant R as Image Resizer

    W->>S: 1. Write full-size photo (to leader)
    W->>MQ: 2. Enqueue resize instruction
    MQ->>R: 3. Deliver resize message (FAST!)
    R->>S: 4. Read photo (hits lagging replica!)
    S-->>R: Missing or OLD photo!
    Note over S,R: Async replication lag loses race against MQ → permanently wrong thumbnail!
```

*Explanation:* Adapted from Figure 9-5 (Book p. 332 | PDF p. 354). Because the resize instruction travels through a faster secondary channel (the message queue) than the storage system's replication channel, the image resizer can read stale data or fail to find the photo altogether — producing a corrupted or missing thumbnail permanently. Making the storage linearizable (or passing the needed data / causal version through the queue) closes this race condition.

---

## 4. Implementing Linearizable Systems

A single non-replicated node is trivially linearizable — but provides **no fault tolerance**. Once you replicate data for availability, whether the system is linearizable depends on the replication architecture (Book pp. 332–335 | PDF pp. 354–357):

| Architecture | Linearizable? | Why / Key Caveats |
| :--- | :--- | :--- |
| **Single-leader replication** | *Potentially* | Possible if you read from the **leader** or **synchronously updated followers**. Breaks due to snapshot isolation, concurrency bugs, delusional leaders (split brain), or async failover losing committed writes. *(Sharding/partitioning does not affect single-object linearizability; footnote iv, Book p. 333.)* |
| **Consensus algorithms** (Raft, Paxos, Zab, VSR) | **Yes** | Specifically designed to prevent split brain and stale replicas (e.g., ZooKeeper, etcd) via quorum voting. |
| **Multi-leader replication** | **No** | Multiple nodes accept concurrent writes and replicate asynchronously, producing conflicts that cannot reflect a single atomic timeline. |
| **Leaderless replication** (Dynamo-style) | *Probably not* | LWW with physical time-of-day clocks (e.g., Cassandra) fails under clock skew. Sloppy quorums ruin linearizability. Even **strict quorums** can violate linearizability (see Fig. 9-6 below)! |

### Why Strict Dynamo Quorums (`w + r > n`) Are Not Automatically Linearizable (Book pp. 334–335 | PDF pp. 356–357, Fig. 9-6)

Many engineers assume `w + r > n` guarantees linearizability. **It does not.** Consider `n = 3, w = 3, r = 2` while a writer updates `x` from `0` to `1`:

1. Writer writes `1` to `n1` (succeeds), while writes to `n2` and `n3` are still in flight.
2. **Client A** reads quorum `{n1, n2}` → sees `1` from `n1` and `0` from `n2` → picks the newer value **`1`** and returns `1`.
3. **After Client A completes**, **Client B** reads quorum `{n2, n3}` → sees `0` from `n2` and `0` from `n3` → returns **`0`**!

Linearizability is **violated** even with strict quorums!

**How to fix it (for simple reads/writes only):**
- **Synchronous read repair** *before* returning the result to the reader (so Client A writes `1` to `n2` before returning `1`), **AND**
- **Writer must read the latest state from a quorum** before issuing its write (to avoid overwriting a newer value seen by a reader).
- *Note:* Riak skips synchronous read repair; Cassandra performs synchronous read repair on quorum reads, yet loses linearizability for concurrent writes because it uses LWW with physical timestamps (Book p. 335 | PDF p. 357).
- **Even with these fixes, linearizable compare-and-set (CAS) cannot be built on Dynamo quorums** — it requires a consensus algorithm (Book p. 335 | PDF p. 357).

---

## 5. The Cost of Linearizability

### Network Partitions & Multi-Datacenter Behavior (Book p. 335 | PDF p. 357, Fig. 9-7)

If a network link between Datacenter 1 (holding the leader) and Datacenter 2 is severed:
- A **multi-leader** database lets both datacenters keep accepting reads and writes (queuing changes for later sync) — **available**, not linearizable.
- A **single-leader** (linearizable) database must refuse writes (and linearizable reads) in Datacenter 2 until the partition heals — **linearizable**, not available in DC2.

### The CAP Theorem — Precise Meaning and Critiques (Book pp. 336–337 | PDF pp. 358–359)

Originally proposed informally by Eric Brewer (2000) and formalized by Seth Gilbert and Nancy Lynch (2002), the **CAP theorem** is commonly misquoted as *"pick 2 of 3: Consistency, Availability, Partition tolerance."*

**Why that slogan is misleading:** You cannot "choose" not to have network partitions — **partitions are faults that happen whether you like it or not.** Kleppmann gives the accurate phrasing (Book p. 336 | PDF p. 358):

> **“Consistent or Available when Partitioned.”**
> - When the network is working normally, a system can be **both** consistent (linearizable) and available.
> - When a network partition occurs (`P`), you must choose between **linearizability (`C`)** (rejecting requests that can't reach the majority/leader) and **availability (`A`)** (serving potentially stale/divergent responses on isolated nodes).

*(Note: "Partition" in CAP means a **network partition**, NOT database sharding/partitioning from Chapter 6 — Book p. 337, footnote vi | PDF p. 359.)*

#### Kleppmann's Critique: "The Unhelpful CAP Theorem" (Book p. 337 | PDF p. 359)
- **Narrow scope:** CAP considers *only* one consistency model (linearizability) and *only* one fault model (network partitions). It says nothing about network delays, dead nodes, hardware corruption, or weaker consistency models like causal consistency.
- **Confusing "Availability" definition:** Gilbert & Lynch's formal definition requires every request received by a non-crashed node to return a response — meaning a system that waits even briefly or relies on a healthy leader can fail formal "availability" even if it has 99.999% uptime in practice.
- **Unsuitable taxonomy:** Classifying databases simply as "CP" or "AP" hides crucial design details (Book p. 336, footnote v | PDF p. 358). CAP is largely of historical interest today and has been superseded by more nuanced results (e.g., PACELC and causal-consistency optimality bounds).

### Linearizability and Network Delays (Book p. 338 | PDF p. 360)

Wait — if network partitions are rare, why do **so few** real systems guarantee linearizability?

**The primary reason is performance, not fault tolerance.**

- **Even single-machine multi-core CPU RAM is NOT linearizable!** Modern CPUs give each core its own store buffer and L1/L2 caches that flush asynchronously to main memory. Unless you explicitly issue a **memory barrier / fence**, one CPU core may not immediately see another core's write (Book p. 338 | PDF p. 360).
- **PACELC** (Abadi, ref. [46]): *If there is a Partition (`P`), trade off Availability (`A`) vs. Consistency (`C`); Else (`E`), trade off Latency (`L`) vs. Consistency (`C`).*
- **Attiya & Welch Theorem (ref. [47], Book p. 338 | PDF p. 360):** It is mathematically **impossible** to build a fast linearizable read/write register on an asynchronous network. The response time of linearizable reads and writes is **at least proportional to the uncertainty of delays in the network**. When network latency spikes, linearizable operations unavoidably slow down — no cleverer algorithm can escape this lower bound.

---

## Summary Takeaways

- **Linearizability** = single-copy illusion + real-time recency on a single object (linearization points move strictly forward in time).
- **Linearizability ≠ Serializability:** Linearizability is single-object real-time recency; Serializability is multi-object transaction isolation; together they yield **strict serializability**.
- Real uses: **locking/leader election**, **uniqueness constraints**, and **cross-channel timing dependencies**.
- Dynamo strict quorums (`w + r > n`) do **not** guarantee linearizability without synchronous read repair + reader-before-writer, and **never** support linearizable CAS.
- Systems drop linearizability mainly for **latency/performance** (Attiya–Welch bound), not just rare network partitions (CAP).
