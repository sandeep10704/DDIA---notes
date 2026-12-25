# 07 — High-Yield Revision Notes

> **Chapter 9: Consistency and Consensus** | Book pp. 321–384 | PDF pp. 343–406

---

## 1. One-Line Definitions

- **Eventual consistency (convergence):** If writes stop and you wait an unspecified time, replicas eventually return the same value. *(No bound; arbitrary stale reads meanwhile.)* (p. 322)
- **Linearizability:** Recency guarantee on a single object (register) — single-copy illusion, atomic linearization point moving strictly forward in real time. (pp. 324–328)
- **Serializability:** Multi-object transaction isolation — equivalent to *some* serial order (not necessarily real-time). (p. 329)
- **Strict serializability (strong-1SR):** Linearizability + Serializability. (p. 329)
- **Causal consistency:** Partial order preserving cause-before-effect (`A → B`). Strongest model unaffected by network delays and available under partitions. (pp. 340–341)
- **Sequential (timeline) consistency:** Total order consistent across nodes, *without* real-time recency guarantee (e.g., async TOB log). (p. 350)
- **Lamport timestamp:** `(counter, node_id)` with `counter = max(local, incoming) + 1`, tie-broken by `node_id`. Compact total order consistent with causality. (pp. 345–346)
- **Total Order Broadcast (TOB):** Reliable delivery + totally ordered delivery across all nodes, finalized at delivery time. (p. 348)
- **Two-Phase Commit (2PC):** Blocking atomic commit protocol (Phase 1 `prepare`, Phase 2 `commit`/`abort`). (pp. 356–359)
- **Consensus:** Getting nodes to agree despite faults; satisfies **uniform agreement**, **integrity**, **validity**, **termination**. (p. 365)

---

## 2. Key Theorems & Results

| Theorem / Result | Core Statement | Page |
| :--- | :--- | :--- |
| **CAP Theorem** (Brewer / Gilbert–Lynch) | **"Consistent (linearizable) or Available when Partitioned."** *Not* "pick 2 of 3." Narrow scope; ignores delays & weaker models. | pp. 336–337 \| PDF pp. 358–359 |
| **Attiya & Welch Bound** | Response time of linearizable reads/writes ≥ network delay uncertainty. Main reason DBs drop linearizability is **performance**. | p. 338 \| PDF p. 360 |
| **Causal Consistency Optimality** | Strongest consistency model that stays **available under partitions** and **doesn't slow down due to network delays**. | p. 341 \| PDF p. 363 |
| **FLP Impossibility** | No deterministic algorithm guarantees consensus in a pure async crash-stop model without clocks/timeouts. Bypassed with timeouts (partial synchrony) or randomization. | p. 353 \| PDF p. 375 |
| **Equivalence of Primitives** | Linearizable **CAS** (`increment-and-get`) ⇔ **Total Order Broadcast** ⇔ **Consensus** (plain R/W register is strictly easier!). | pp. 350–352 \| PDF pp. 372–374 |
| **Nonblocking Atomic Commit** | Requires a **perfect failure detector**; 3PC fails atomicity under unbounded delays/pauses. | p. 359 \| PDF p. 381 |

---

## 3. Must-Remember Mental Checks & Traps

- **Never say "consistent" unqualified** — specify ACID invariant, eventual, causal, linearizable, or serializable.
- **2PC ≠ 2PL:** 2PC = distributed *atomic commit*; 2PL = *serializable isolation*.
- **Strict Dynamo quorums (`w + r > n`) ≠ linearizable:** `n=3, w=3, r=2` can read `1` then `0`! Needs sync read repair + read-before-write (and still no linearizable CAS). (p. 334)
- **SSI is NOT linearizable:** Reads from consistent snapshot to avoid blocking writers. (p. 329)
- **Lamport timestamps ≠ Version vectors:** Version vectors detect concurrency (`A ∥ B`); Lamport timestamps collapse everything to a total order (`ts(A) < ts(B)` doesn't imply `A → B`). Neither solves username uniqueness without TOB/consensus! (pp. 347–348)
- **ZooKeeper/etcd default reads:** Writes are linearizable; default reads can be stale! Use `sync()` (ZK) or quorum read (etcd) for linearizability. (p. 330 fn. iii)
- **Two points of no return in 2PC:** (1) Participant votes `"yes"`; (2) Coordinator logs decision to disk. (pp. 357–358)
- **Heuristic decisions in 2PC:** Polite phrase for *breaking atomicity* in emergencies. (p. 363)
- **Even CPU RAM isn't linearizable:** Store buffers + async L1/L2 caches require memory barriers/fences. (p. 338)
- **Sharding & linearizability:** Partitioning a DB doesn't break single-object linearizability. (p. 333 fn. iv)
- **Consensus quorum sizing:** Tolerate `f` crashes → need `2f + 1` nodes (`f=1 → 3`, `f=2 → 5`). (p. 369)

---

## 4. Core Algorithms at a Glance

### Lamport Clock Rule
```text
On send/local:  counter += 1; attach counter
On receive(c):  counter = max(counter, c) + 1; emit (counter, node_id)
Compare:        counter first, break ties with node_id
```

### Linearizable CAS Over TOB (3 Steps)
```text
1. Append tentative claim to TOB log
2. Wait until YOUR message is delivered back
3. First claim for key in log wins; all later claims abort
```

### Making TOB Reads Linearizable (3 Ways)
1. Sequence the read through the log (etcd quorum read style).
2. Linearizably fetch latest log index, wait until caught up, then read (ZooKeeper `sync()`).
3. Read from a synchronously updated replica (chain replication).

### Consensus Safety Mechanism (Epoch + Quorums)
- Monotonic epoch / ballot / view / term number — higher epoch wins.
- **2 rounds of voting:** (1) elect leader, (2) vote on proposal (only if no higher epoch promised).
- Overlapping majority quorums guarantee safety across epoch transitions.
- Algorithms: **VSR**, **Paxos** (Multi-Paxos), **Raft**, **Zab**.

### ZooKeeper / etcd / Chubby (4 Core Features)
1. **Linearizable atomic ops** (CAS → locks/leases) — *only feature strictly requiring consensus!*
2. **Total ordering** (`zxid`, `cversion` → fencing tokens).
3. **Failure detection** (sessions, heartbeats, ephemeral nodes).
4. **Change notifications** (watches — no polling).

---

## 5. Three Ways to Handle Leader Failure (Chapter Finale, pp. 374–375)

1. **Wait for leader to recover (block)** — e.g., XA/JTA 2PC *(violates termination)*.
2. **Manual failover ("act of God")** — human picks new leader *(slow, error-prone)*.
3. **Automatic consensus algorithm** — Raft/Paxos/Zab/VSR *(safe & fault-tolerant, though synchronous)*.

*(Not every system needs consensus — leaderless/multi-leader systems trade it away for latency/availability and embrace version branching & merging.)*
