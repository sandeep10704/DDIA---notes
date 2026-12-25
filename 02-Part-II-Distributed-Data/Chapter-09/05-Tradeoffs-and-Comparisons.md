# 05 — Tradeoffs and Comparisons

> **Synthesis across Chapter 9 (Book pp. 321–375 | PDF pp. 343–397)**

This file distills every major comparison and architectural tradeoff in Chapter 9 into side-by-side reference matrices and a practical decision guide.

---

## 1. Consistency Models: Linearizability vs. Serializability vs. Causal vs. Eventual

| Dimension | Eventual Consistency | Causal Consistency | Serializability | Linearizability |
| :--- | :--- | :--- | :--- | :--- |
| **Core guarantee** | Replicas eventually converge if writes stop (p. 322) | Preserves cause-before-effect (`A → B`) order (p. 340) | Multi-object transactions execute equivalently to *some* serial order (p. 329) | Single-copy illusion; real-time recency on single object (p. 324) |
| **Order type** | None (before convergence) | **Partial order** (concurrent ops incomparable) | Total order over transactions (may ignore real-time) | **Total order** obeying real-time |
| **Scope** | Single or multi-object | Multi-object (causal deps) | **Multi-object transactions** | **Single object (register)** |
| **Prevents write skew?** | No | No | **Yes** | No *(unless combined with txns)* |
| **Prevents stale reads across channels?** | No | Only for causally linked ops | No *(e.g., SSI isn't linearizable)* | **Yes** |
| **Survives network partition (`P`)?** | **Yes** (available) | **Yes** (available!) | Depends on impl | **No** (minority blocks) |
| **Latency cost (no partition)** | Lowest (local read/write) | **Low** (strongest model unaffected by network delays, p. 341) | Medium–high (locks / aborts) | **High** (≥ network delay uncertainty, Attiya–Welch p. 338) |
| **Typical systems** | Dynamo-style, async followers, DNS | Version-vector DBs, Git-like systems | SSI, 2PL, actual serial execution | ZooKeeper/etcd (quorum read), Raft/Paxos |

> **Combined strongest model:** **Strict Serializability** (Strong-1SR) = **Linearizability + Serializability** (e.g., 2PL or actual serial execution over a linearizable leader, Google Spanner; Book p. 329 | PDF p. 351).

---

## 2. Logical & Physical Clocks: Lamport Timestamps vs. Version Vectors vs. TrueTime

| Feature | Physical Time-of-Day Clocks (LWW) | Lamport Timestamps | Version Vectors | Google Spanner TrueTime |
| :--- | :--- | :--- | :--- | :--- |
| **Representation** | Wall-clock timestamp `(t)` | Pair `(counter, node_id)` (p. 345) | Vector/map `{node_id: counter}` (Ch 5, p. 342) | Uncertainty interval `[earliest, latest]` (p. 345 fn. viii) |
| **Consistent with causality?** | **No** (clock skew, Ch 8 Fig. 8-3) | **Yes** (`A → B ⇒ ts(A) < ts(B)`) | **Yes** | **Yes** *(by waiting out uncertainty window before commit)* |
| **Creates total order?** | Yes (with tie-breaker) | **Yes** (tie-break by `node_id`) | **No** (partial order) | **Yes** (with commit-wait) |
| **Distinguishes concurrency (`A ∥ B`) from causality?** | No | **No** (`ts(A) < ts(B)` doesn't imply `A → B`) | **Yes!** | Orders linearly in real time |
| **Metadata size** | Tiny (`O(1)`) | Tiny (`O(1)`) | Larger (`O(N)` nodes/clients) | Tiny (`O(1)`) + GPS/atomic clocks |
| **Solves uniqueness constraints alone?** | No (silent data loss) | **No** (order not finalized on the fly, p. 347) | No (detects conflicts only) | Used with 2PL + Paxos consensus |
| **Hardware requirement** | Commodity NTP (unreliable) | None | None | Atomic clocks + GPS in every DC |

---

## 3. Two-Phase Commit (2PC) vs. Fault-Tolerant Consensus

| Dimension | Two-Phase Commit (2PC / XA) | Fault-Tolerant Consensus (Paxos, Raft, Zab, VSR) |
| :--- | :--- | :--- |
| **Primary goal** | Atomic commit across heterogeneous systems/partitions (p. 356) | Agree on a sequence of values / leader across replicas (p. 366) |
| **Coordinator / Leader** | Fixed / un-elected coordinator (often embedded in app server) | Dynamically elected leader with monotonic **epoch/term/ballot** (p. 368) |
| **Votes required to proceed** | **ALL** participants (`100%`) must vote `"yes"` | **Majority quorum** (`> 50%`, e.g., 2 of 3 or 3 of 5) |
| **Blocking on coordinator crash?** | **Yes** (participants stuck *in doubt*, holding locks, p. 358) | **No** (new leader elected, recovery reconciles state) |
| **Satisfies FLP/Uniform properties?** | Satisfies safety (agreement/integrity/validity); **fails termination** (p. 365) | Satisfies all 4 properties under partial synchrony & majority alive |
| **Failure amplification** | **High** (1 dead node stalls commit) | **Low** (tolerates `f` crashes with `2f + 1` nodes) |
| **Cross-system / heterogeneous?** | Yes (XA across DBs & message brokers) | Typically homogeneous replica group |
| **Performance overhead** | Very high (`>10×` slower in MySQL, p. 360) | Moderate (sync quorum replication, slower than async) |

---

## 4. CAP Theorem Matrix (and PACELC Extension)

Remember Kleppmann's precise phrasing: **“Consistent or Available when Partitioned”** — not *"pick 2 of 3"* (Book p. 336 | PDF p. 358).

| Scenario | Linearizable ("CP") System (e.g., Raft/ZooKeeper) | Available ("AP") System (e.g., Multi-leader / Dynamo LWW) |
| :--- | :--- | :--- |
| **Healthy network (no partition)** | Consistent **and** available — *but pays latency cost* (`EL` = Consistency over Latency in PACELC). | Available and fast — *but may serve stale/divergent reads* (`EL` = Latency over Consistency in PACELC). |
| **Network partition (`P`)** | Minority side **rejects** writes (and linearizable reads) to protect single-copy guarantee (`PC`). | Both sides **accept** reads and writes; conflicts resolved later upon heal (`PA`). |
| **Kleppmann's verdict** | "CP vs. AP" is overly simplistic and ignores delays, dead nodes, and causal consistency (p. 337). | Choose based on concrete business requirements (uniqueness/locking vs. low-latency offline tolerance). |

### Why Formal Availability Differs from Practical Uptime (Book p. 337 | PDF p. 359)
- Under Gilbert & Lynch's formal CAP definition, a system is "available" only if **every** non-crashed node returns a response to every request — regardless of partition.
- A system that delays/blocks briefly during failover fails formal **A**, even if users perceive 99.999% uptime.

---

## 5. Total Order Broadcast vs. Consensus

| Dimension | Total Order Broadcast (TOB) | Single-Decree Consensus |
| :--- | :--- | :--- |
| **What it decides** | An infinite **ordered sequence** of messages (p. 348) | A **single value** (p. 365) |
| **Core properties** | 1. Reliable delivery<br>2. Totally ordered delivery | 1. Uniform agreement<br>2. Integrity<br>3. Validity<br>4. Termination |
| **Equivalence** | TOB = repeated rounds of consensus (p. 366) | Consensus = single-message TOB; Multi-Paxos/Raft/Zab/VSR implement TOB directly |
| **Linearizable reads?** | Not automatically (async delivery = sequential consistency); needs log-sequenced read, `sync()`, or sync replica (p. 351) | Yes, via quorum read / leader lease verification |
| **Gap-free sequence?** | Yes (enforced at delivery time) | N/A (single value) |
| **Common uses** | State Machine Replication, WAL replication, Calvin deterministic txns, Kafka-style ordered logs | Leader election, atomic commit, locking, config metadata |

---

## 6. Architectural Decision Guide

```mermaid
flowchart TD
    Q1{"Need hard uniqueness, leader election, or distributed locks?"}
    Q1 -->|"Yes"| CONS["Use Linearizable CAS / Consensus (ZooKeeper, etcd, Raft/Paxos)"]
    Q1 -->|"No"| Q2{"Need multi-object invariants (e.g., bank balance across rows)?"}
    Q2 -->|"Yes"| Q3{"Must reads be real-time fresh across channels?"}
    Q3 -->|"Yes"| SS["Strict Serializability (2PL / Serial Exec / Spanner-style)"]
    Q3 -->|"No"| SSI["Serializable Snapshot Isolation (SSI)"]
    Q2 -->|"No"| Q4{"Need cause-before-effect order (e.g., replies after posts)?"}
    Q4 -->|"Yes"| CAUSAL["Causal Consistency (Version vectors / single-leader prefix reads)"]
    Q4 -->|"No"| EVENT["Eventual Consistency (Multi-leader / Leaderless for max latency & availability)"]
```

*Explanation:* Work down from the strongest requirement to the weakest. Use consensus/linearizability only where the problem genuinely demands it (locks, leader election, hard uniqueness, cross-channel timing); prefer causal or eventual consistency elsewhere to avoid Attiya–Welch latency penalties and partition unavailability.
