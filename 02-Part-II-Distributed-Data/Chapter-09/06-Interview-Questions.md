# 06 — Interview Questions & Detailed Answers

> **Chapter 9: Consistency and Consensus** — 10 Beginner, 10 Intermediate, 10 Advanced, and 5 Scenario-Based System Design Q&As.

---

## Beginner Questions (1–10)

### 1. How does the word "consistency" mean different things in ACID, CAP/linearizability, and eventual consistency?
**Answer:**
- **ACID `C` (Consistency):** Application-defined invariants hold (e.g., debits equal credits, foreign keys valid). It is largely the *application's* responsibility rather than a replication property (Ch 7; Ch 9 context).
- **Eventual consistency:** A weak replication guarantee stating that if writes stop and you wait an unspecified time, all replicas will eventually converge to the same value — with no bound on how long it takes (Book p. 322 | PDF p. 344).
- **Linearizability (CAP `C`):** A strong single-object recency guarantee: the system acts as if there were only **one copy** of the data and every read sees the latest completed write (Book p. 324 | PDF p. 346).

In interviews, always clarify *which* consistency model you mean.

### 2. What is eventual consistency, and why is it hard to test in practice?
**Answer:** Eventual consistency promises only **convergence** — once writes stop, replicas eventually agree. Before convergence, reads can return stale values or nothing at all (Book p. 322 | PDF p. 344). It is hard to test because on a fast local network with low load, replication lag is often sub-millisecond so the system *appears* strongly consistent. Bugs only surface in production under high concurrency, GC pauses, or network faults.

### 3. Give a real-world example of violating linearizability.
**Answer:** In Kleppmann's **2014 FIFA World Cup final** example (Fig. 9-1, Book p. 324 | PDF p. 346), Alice refreshes the sports website and sees the final score. She tells Bob verbally. Bob immediately refreshes the page on his phone, hits a lagging follower replica, and sees "Game still ongoing." Because Bob's read began *after* Alice observed the newer write yet returned an older state, linearizability is violated.

### 4. What is the difference between linearizability and serializability?
**Answer:**
- **Serializability** is a **transaction isolation** property over **multi-object transactions**: concurrent transactions produce the same result as *some* serial order (not necessarily real-time order).
- **Linearizability** is a **recency** guarantee on reads/writes of a **single object** (register): operations must respect real-time order.

Linearizability does *not* prevent write skew on its own because it doesn't group operations into transactions. Combining both gives **strict serializability** (strong-1SR) (Book p. 329 | PDF p. 351).

### 5. What is a compare-and-set (`cas`) operation, and why is it useful?
**Answer:** `cas(x, v_old, v_new)` atomically checks if register `x` currently equals `v_old`; if so, it sets `x` to `v_new` and returns `ok`, otherwise leaves `x` unchanged and returns an error (Book p. 328 | PDF p. 350). It lets you build **optimistic concurrency**, **uniqueness constraints** (`cas(username, null, user_id)`), and **distributed locks/leases** without holding multi-step locks.

### 6. Name three practical features that genuinely require linearizability.
**Answer:**
1. **Locking and leader election** — preventing split brain by ensuring every node agrees on the one current leader (Book p. 330 | PDF p. 352).
2. **Hard constraints and uniqueness guarantees** — usernames, emails, filenames, last airline seat (Book pp. 330–331 | PDF pp. 352–353).
3. **Cross-channel timing dependencies** — e.g., web server writes a photo to storage and puts a resize job on a message queue; without linearizability, the resizer may hit a lagging replica and fail (Fig. 9-5, Book p. 332 | PDF p. 354).

### 7. What is the difference between 2PC (Two-Phase Commit) and 2PL (Two-Phase Locking)?
**Answer:** Despite the confusingly similar names, they solve completely different problems (Book p. 356 | PDF p. 378):
- **2PC** provides **atomic commit** across multiple nodes in a distributed transaction (either all commit or all abort).
- **2PL** provides **serializable isolation** by acquiring shared/exclusive locks for concurrent transactions (Ch 7).

### 8. What are the two phases of Two-Phase Commit (2PC)?
**Answer:**
- **Phase 1 (`prepare`):** The coordinator asks every participant if it is able to commit. Each participant writes transaction data to disk, checks conflicts/constraints, and votes `"yes"` (surrendering its right to abort) or `"no"`.
- **Phase 2 (`commit`/`abort`):** The coordinator logs the definitive decision to disk (the **commit point**) and sends `commit` (only if *all* voted `"yes"`) or `abort` (if *any* voted `"no"` or timed out), retrying forever until acknowledged (Book pp. 356–358 | PDF pp. 378–380).

### 9. Name four well-known fault-tolerant consensus algorithms.
**Answer:** **Viewstamped Replication (VSR)**, **Paxos** (and Multi-Paxos), **Raft**, and **Zab** (used by Apache ZooKeeper) (Book p. 366 | PDF p. 388).

### 10. Why shouldn't you use ZooKeeper or etcd as your primary application database?
**Answer:** ZooKeeper and etcd hold small amounts of data entirely in memory (persisted to disk for durability) replicated via synchronous fault-tolerant consensus (Book p. 370 | PDF p. 392). They are optimized for **slow-changing coordination metadata** (leader election, cluster membership, locks, config — changing every minutes/hours), not high-throughput runtime data. You typically run a fixed 3- or 5-node cluster to "outsource consensus" for thousands of clients (Book p. 372 | PDF p. 394).

---

## Intermediate Questions (11–20)

### 11. What is a "regular" register versus a "linearizable" (atomic) register?
**Answer:** During a write `0 → 1`, a **regular** register allows a concurrent read to see `1`, followed by a subsequent read (still overlapping the write) returning `0` ("new-old inversion"). A **linearizable** (atomic) register forbids flipping backward: once *any* read returns `1`, **all** subsequent reads by any client must return `1` (or a newer value), even before the write finishes responding (Book pp. 325–327, Fig. 9-3, footnote ii | PDF pp. 347–349).

### 12. Is Serializable Snapshot Isolation (SSI) linearizable? Why or why not?
**Answer:** **No.** By design, SSI reads from a **consistent snapshot** to avoid blocking writers (Ch 7). Therefore, a read transaction can legitimately observe data slightly older than a write that has already committed — violating linearizability's real-time recency requirement, even though the resulting schedule is still serializable. By contrast, 2PL and actual serial execution are typically linearizable (Book p. 329 | PDF p. 351).

### 13. Why does `w + r > n` (strict quorums) in Dynamo-style databases NOT guarantee linearizability?
**Answer:** Consider `n = 3, w = 3, r = 2` while a writer updates `x` from `0` to `1` (Fig. 9-6, Book p. 334 | PDF p. 356). `n1` gets `1`, while `n2` and `n3` still have `0`. Client A reads `{n1, n2}`, sees `1`, and returns `1`. Immediately *after* A finishes, Client B reads `{n2, n3}`, sees `0` from both, and returns `0`! Linearizability is broken because `1 → 0` went backward in time. Fixing it for simple read/write requires **synchronous read repair before returning** *and* **writers reading a quorum first** — and even then, **linearizable CAS is impossible** without consensus.

### 14. Why does Kleppmann call the phrase "pick 2 of 3" for the CAP theorem misleading?
**Answer:** Because network partitions (`P`) are **faults that happen**, not a design option you can turn off! The accurate phrasing is **"Consistent or Available when Partitioned"** (Book p. 336 | PDF p. 358): when the network is healthy, a system can provide both; when a partition hits, you must choose linearizability (reject requests on the minority side) or availability (serve potentially stale/divergent data). Moreover, Kleppmann criticizes CAP for ignoring network delays, dead nodes, causal consistency, and using a confusing formal definition of "availability" (Book p. 337 | PDF p. 359).

### 15. Distinguish between a partial order and a total order using causality and linearizability.
**Answer:**
- In a **total order**, every pair of elements is comparable (e.g., natural numbers, or **linearizability**, where every op sits on a single timeline with no concurrency).
- In a **partial order**, some elements are incomparable (e.g., sets `{a,b}` vs. `{b,c}`, or **causality**, where concurrent operations `A ∥ B` have no causal order — like Git branches).

Linearizability **implies** causality, because any total order consistent with real time automatically puts cause before effect (Book pp. 340–341 | PDF pp. 362–363).

### 16. Why do independent odd/even counters and preallocated sequence blocks fail to capture causality?
**Answer:** If Node A generates odd numbers (`1, 3, 5...`) and Node B generates even numbers (`2, 4, 6...`), or A owns `1–1,000` and B owns `1,001–2,000`, their counters diverge based on write volume or arbitrary allocation. A user can perform write `X` on Node B (getting `1001`) and then perform a causally dependent write `Y` on Node A (getting `5`) — so `seq(Y) < seq(X)`, inverting causality (Book pp. 344–345 | PDF pp. 366–367).

### 17. How do Lamport timestamps work, and how do they compare to version vectors?
**Answer:** Every node keeps a counter and unique `node_id`; clients carry the max counter seen so far. On receiving a message with counter `c_in`, a node sets `counter = max(counter, c_in) + 1` and emits `(counter, node_id)`. Ties are broken by `node_id`, creating a compact **total order consistent with causality** (Book pp. 345–347 | PDF pp. 367–369). Unlike **version vectors**, Lamport timestamps are `O(1)` in size — **but cannot distinguish whether two operations were concurrent or causally ordered**.

### 18. Why can't you enforce unique usernames using Lamport timestamps alone?
**Answer:** Lamport timestamps let you decide *after the fact* which of two claims had the lower timestamp (e.g., `(1, 1)` beats `(1, 2)`). But when Node 2 receives a signup request for `"alice"` **right now**, it doesn't know if Node 1 is concurrently accepting `"alice"` with a smaller timestamp. Checking every other node would block if any node is down or partitioned. What's missing is knowing **when the order is finalized** — which requires Total Order Broadcast (Book pp. 347–348 | PDF pp. 369–370).

### 19. What are the two safety properties of Total Order Broadcast, and how do you make reads linearizable over it?
**Answer:**
1. **Reliable delivery:** No messages lost; if delivered to one node, delivered to all nodes.
2. **Totally ordered delivery:** Messages are delivered to every node in the exact same order (Book p. 348 | PDF p. 370).

Because delivery is asynchronous, reading directly from the log gives only **sequential consistency**. To make reads **linearizable**, you can: (a) sequence the read through the log (etcd-style), (b) fetch the latest log position linearizably and wait until caught up before reading (ZooKeeper `sync()`), or (c) read from a synchronously updated replica (chain replication) (Book p. 351 | PDF p. 373).

### 20. What happens to a 2PC participant that has voted `"yes"` when the coordinator crashes?
**Answer:** The participant is **in doubt** (uncertain). By voting `"yes"`, it surrendered the right to abort (another participant may have committed), yet it cannot unilaterally commit (another participant may have voted `"no"`). Timeouts cannot break the deadlock. It must hold its locks and block indefinitely until the coordinator recovers and reads its disk transaction log (Fig. 9-10, Book pp. 358–359 | PDF pp. 380–381).

---

## Advanced Questions (21–30)

### 21. Explain the Attiya & Welch lower bound and why most systems drop linearizability even when partitions are rare.
**Answer:** Attiya & Welch proved that on an asynchronous network, the response time of linearizable reads and writes is **at least proportional to the uncertainty of network delays** (Book p. 338 | PDF p. 360, ref. [47]). Whenever latency spikes, linearizable operations unavoidably slow down — no algorithm can beat this bound. Even single-machine multi-core CPU RAM drops linearizability (using store buffers + async L1/L2 caches) unless you insert memory fences. Thus, distributed databases primarily drop linearizability for **performance**, not just rare network partitions (cf. Abadi's PACELC).

### 22. Why is causal consistency considered a theoretical "sweet spot"?
**Answer:** As shown in distributed-systems research cited by Kleppmann (Book p. 341 | PDF p. 363, refs. [2, 42]), **causal consistency is the strongest possible consistency model that does not slow down due to network delays and remains available during network partitions**. Any strictly stronger model (like linearizability) must pay coordination latency and sacrifice availability under partitions.

### 23. Explain the two-way reduction between Linearizable CAS/`increment-and-get` and Total Order Broadcast.
**Answer:**
- **TOB → Linearizable CAS:** To claim a unique username, append a tentative claim message to the TOB log, **wait until it is delivered back to you**, and check if it is the *first* claim for that username. Every node sees the same log order, so all agree on the winner (Book p. 350 | PDF p. 372).
- **Linearizable `increment-and-get` → TOB:** Tag each outgoing message with `seq = increment_and_get()` and deliver messages in strict `1, 2, 3, ...` order. Because there are **no gaps** (unlike Lamport timestamps), if a node receives `6` after `4`, it knows to wait for `5` (Book pp. 351–352 | PDF pp. 373–374).
- *Subtlety (footnote x, p. 350):* Plain linearizable **read/write** registers are strictly easier than consensus; it is **CAS / `increment-and-get`** that is equivalent to TOB and consensus.

### 24. What does the FLP impossibility result state, and how do Paxos/Raft work around it in practice?
**Answer:** Fischer, Lynch, and Paterson (1985) proved that in a purely asynchronous network with crash-stop nodes, **no deterministic algorithm can guarantee always reaching consensus** even if only one node may crash (Book p. 353 | PDF p. 375). Real algorithms (Paxos, Raft, Zab, VSR) sidestep FLP by assuming **partial synchrony** via **timeouts / unreliable failure detectors** (or randomization) — guaranteeing *safety* always, and guaranteeing *liveness/termination* whenever the network stabilizes long enough for a leader to complete voting rounds.

### 25. Why does Three-Phase Commit (3PC) fail to solve 2PC's blocking problem in real networks?
**Answer:** 3PC tries to be nonblocking by adding a phase so participants can decide without waiting for a crashed coordinator — **but it assumes bounded network delays and bounded node response times**. In real systems with unbounded network delays, packet loss, and long GC pauses (Ch 8), a timeout cannot distinguish a crashed node from a slow one, so 3PC can violate **atomicity** (two nodes making opposite decisions). Nonblocking atomic commit requires a **perfect failure detector** (Book p. 359 | PDF p. 381).

### 26. Why are XA transactions problematic in modern microservices / stateless web architectures?
**Answer:**
1. The coordinator is often an **embedded library** inside the app process — turning stateless HTTP servers into **stateful** servers whose local disk logs are critical durable state (Book pp. 361–363 | PDF pp. 383–385).
2. Database servers cannot contact the coordinator directly; if the app crashes, locks stay held until the app process recovers.
3. A non-replicated coordinator is a **SPOF**.
4. XA is a lowest common denominator: no cross-system deadlock detection, no distributed SSI.
5. **Failure amplification:** every single participant must be healthy to commit.
6. **Heuristic decisions** (manual escape hatches) routinely break atomicity.

### 27. State the four formal properties of uniform fault-tolerant consensus and explain why 2PC violates one of them.
**Answer:**
1. **Uniform agreement** (safety): No two nodes decide differently.
2. **Integrity** (safety): No node decides twice.
3. **Validity** (safety): Any decided value must have been proposed by some node.
4. **Termination** (liveness): Every non-crashed node eventually decides.

**2PC violates Termination** in the crash-stop model because if the coordinator (or any participant before voting) crashes permanently, surviving nodes cannot decide and wait forever (Book pp. 365–366 | PDF pp. 387–388).

### 28. How do epoch/ballot/view/term numbers and overlapping quorums break the "chicken-and-egg" problem of leader election?
**Answer:** Instead of guaranteeing one leader for all time, consensus guarantees **at most one leader per epoch** (strictly increasing total order: epoch/ballot/view/term). Before a leader can decide a value, it runs **two rounds of majority quorum voting**: (1) electing the leader for epoch `e`, and (2) proposing a value under epoch `e` where voters only accept if they haven't promised to a higher epoch. Because any two majority quorums **must overlap in at least one node**, no stale leader can ever commit a conflicting value after a newer epoch has been formed — **provided** that after winning Round 1, the new leader **adopts and re-proposes the previously accepted value from the highest-numbered epoch** returned by the quorum (or enforces Raft's log-completeness check during election) so it can never overwrite an already-decided value (Book p. 368 | PDF p. 390).

### 29. What are the five main limitations of fault-tolerant consensus algorithms like Raft and Paxos?
**Answer:** (Book p. 369 | PDF p. 391)
1. **Synchronous voting latency** (slower than async replication).
2. **Strict majority requirement** (`2f + 1` nodes for `f` failures; minority partition stalls).
3. **Static membership** (dynamic reconfiguration is subtle and less standardized).
4. **Timeout sensitivity** (load spikes or transient delays trigger constant leader elections, hurting availability/performance while preserving safety).
5. **Pathological network failures** (one unreliable link can cause leadership bouncing/resignation).

### 30. Of ZooKeeper's four core features, which one actually requires consensus — and why does `zxid` matter beyond locks?
**Answer:** The four features are: (1) linearizable atomic ops (CAS/locks), (2) total ordering (`zxid`/`cversion`), (3) failure detection (ephemeral nodes + heartbeats), and (4) change notifications (watches). **Only linearizable atomic operations strictly require consensus** (Book p. 370 | PDF p. 392). The monotonic `zxid` is crucial beyond locks because it acts as a **fencing token** (Ch 8): if a lock holder experiences a long GC pause, loses its lease, and later tries to write to shared storage, the storage rejects the write because a newer owner already wrote with a higher `zxid`.

---

## Scenario-Based System Design Questions (31–35)

### 31. Scenario: Globally Unique Username Service Across 3 Regions
*Design a user signup system deployed in US, EU, and APAC that must guarantee no two users ever register the same username, even during cross-region partitions.*

**Reasoning & Answer:**
- Uniqueness is a **hard constraint** equivalent to linearizable CAS / consensus (Book pp. 330–331, 350 | PDF pp. 352–353, 372). Eventual consistency or Lamport timestamps alone **cannot** prevent duplicate signups during concurrent requests.
- **Why multi-leader/Dynamo fails:** Two regions separated by a partition could both accept `"alice"`, forcing an ugly rename later (violating hard uniqueness).
- **Recommended architecture:**
  - **Option A (Strong global uniqueness via consensus):** Run a single Raft/Paxos group (e.g., 5 nodes across regions, 3 regions for quorum) or partitioned consensus (CockroachDB/Spanner-style range groups hashed by username). Writes pay cross-region quorum RTT (unavoidable by Attiya–Welch), and a minority partitioned region **rejects signups** (`PC` under CAP).
  - **Option B (If availability during partition is non-negotiable):** Relax the *hard* constraint (e.g., email confirmation + temporary reservation, or namespaced handles like `@alice.eu`).
  - **Read path:** Profile lookups after signup can usually read from local async replicas unless immediate read-your-writes is required (route creator to leader/quorum or pass causal token).

### 32. Scenario: Photo Upload + Async Thumbnail Pipeline Randomly Fails
*Users upload photos to a multi-replica object store, then the API server pushes a `resize(photo_id)` job onto Kafka. About 0.5% of jobs fail with `404 Not Found` or resize an old version after overwrite.*

**Reasoning & Answer:**
- This is a textbook **cross-channel timing dependency** (Fig. 9-5, Book p. 332 | PDF p. 354): the Kafka queue races ahead of asynchronous replication inside the object store!
- **Solutions (tradeoff order):**
  1. **Eliminate the race via causality/content:** Make photos **immutable** (content-addressed / new versioned key on overwrite) and include the storage replica/version or write-timestamp token in the Kafka message. The worker either retries on `404` or asks for a version `>= v`.
  2. **Linearizable storage read/write:** Force the resizer to perform a quorum/leader read (adds latency per Attiya–Welch, closes the race completely).
  3. **Write-ahead / outbox pattern:** Don't publish the Kafka event until storage replication confirms the write is durable on the serving quorum.

### 33. Scenario: Replacing Brittle XA Distributed Transactions Between Postgres and a Message Broker
*An order service currently uses JTA/XA across Postgres and ActiveMQ for "exactly-once" order creation + event publishing. During deploys or DB hiccups, prepared transactions get stuck holding locks and cause outages.*

**Reasoning & Answer:**
- XA suffers from **embedded coordinator crashes**, **in-doubt lock holding**, **10× slower latency**, and **SPOF/orphan transactions** (Book pp. 360–363 | PDF pp. 382–385).
- **Recommended architecture (Transactional Outbox + Idempotency):**
  1. Write the `order` row **and** an `outbox` event row inside a **single local Postgres ACID transaction** (fast, single-node atomic commit — no 2PC!).
  2. A separate relay process (polling or CDC via WAL log tailing, preview of Ch 11) publishes outbox rows to the broker with **at-least-once** delivery.
  3. Downstream consumers stay safe by being **idempotent** (deduplicating by unique `event_id`).
- This trades away brittle synchronous 2PC for fault-tolerant, non-blocking decoupling while maintaining end-to-end correctness.

### 34. Scenario: Multi-Leader Collaborative Notes App vs. Seat-Booking System
*Compare the consistency architecture you would pick for (a) a Google-Keep-style offline notes app, and (b) a Taylor Swift concert seat-booking system.*

**Reasoning & Answer:**
- **(a) Offline Notes App:** Users must edit offline and sync seamlessly with near-zero latency. Linearizability would make offline editing impossible. Choose **eventual / causal consistency** with multi-leader/client-side replicas, **version vectors** to detect concurrent edits, and **CRDTs / merge UI** instead of silent LWW overwrites.
- **(b) Concert Seat Booking:** Double-selling seat `A12` is an expensive, hard uniqueness violation. Choose **linearizable CAS / strict serializable transactions** (e.g., partition by `event_id` into a single-leader or Raft/Paxos group — sharding doesn't hurt per-event linearizability; footnote iv, Book p. 333). For high read traffic ("is seat available?"), serve cached **stale** read replicas for browsing, and execute the actual **hold/reserve** with a **lease/expiry** on the linearizable leader!

### 35. Scenario: ZooKeeper-Based Worker Pool Suffers Split-Brain Writes After a GC Pause
*Worker 1 acquires a `/jobs/leader` ephemeral lock in ZooKeeper, hits a 30-second JVM stop-the-world GC pause, wakes up, and overwrites files in S3/HDFS — clobbering Worker 2, which rightfully took over the lock 20 seconds ago.*

**Reasoning & Answer:**
- Classic **fencing token** failure (Ch 8 + Ch 9, Book p. 371 | PDF p. 393). Having a linearizable lock in ZooKeeper alone is **insufficient** if the downstream storage doesn't verify lock ownership!
- **Fix:**
  1. Use ZooKeeper's **monotonic `zxid`** (preferred) as a **fencing token** returned when acquiring the lock. *(Caveat: avoid relying on a sequential znode counter if the parent znode `/jobs` could ever be deleted and recreated, because sequential counters reset to `0`.)*
  2. Attach the fencing token to **every write request** sent to the shared storage system.
  3. The storage system tracks the highest token seen so far and **rejects any write with a lower token**. Worker 1's delayed post-GC write carries token `33`; since Worker 2 already wrote with token `34`, Worker 1's write is safely rejected.
  4. *(Additional operational detail:)* Also ensure ZooKeeper reads that gate leadership check use `sync()` if linearizability is required, and watch only the predecessor sequential znode to prevent herd effects.
