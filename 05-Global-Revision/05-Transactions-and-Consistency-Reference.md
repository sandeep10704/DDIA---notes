# 05 — Transactions and Consistency Reference

> **Primary Sources:** [Chapter 7](../02-Part-II-Distributed-Data/Chapter-07/README.md) (`Book pp. 221–272 | PDF pp. 243–294`), [Chapter 9](../02-Part-II-Distributed-Data/Chapter-09/README.md) (`Book pp. 321–384 | PDF pp. 343–406`), and [Chapter 12.3](../03-Part-III-Derived-Data/Chapter-12/03-Aiming-for-Correctness.md) (`Book pp. 515–533 | PDF pp. 537–555`).

---

## 1. ACID, BASE & Single- vs. Multi-Object (`Book pp. 222–233 | PDF pp. 244–255`)

- **Transaction:** Logical bundle of reads and writes that either **commits** (all apply) or **aborts/rolls back** (none apply), making retries safe (`Book p. 222 | PDF p. 244`).
- **ACID (Härder & Reuter, 1983):**
  - **A — Atomicity:** *Abortability* on faults (NOT multithreaded concurrency!).
  - **C — Consistency:** Application-level invariants. *(Overloaded 4 ways: eventual consistency, consistent hashing, linearizability, ACID invariants — never say it unqualified!)*
  - **I — Isolation:** Concurrent transactions don't interfere (ideal = serializability, rarely default!).
  - **D — Durability:** Risk reduction via WAL + replication + backups (never 100%; 30–80% of SSDs develop ≥1 bad block in 4 years, `Book p. 227 | PDF p. 249`).
- **BASE:** Basically Available, Soft state, Eventual consistency ≈ "not ACID."
- **Single-object vs. Multi-object:** Single-object atomicity/isolation (atomic CAS, increment) does NOT cover foreign keys, denormalized documents, or secondary indexes — those require **multi-object transactions** (`Book pp. 230–231 | PDF pp. 252–253`).
- **Five retry pitfalls (`Book p. 232 | PDF p. 254`):** (1) lost commit ack → duplicate effect (fix: client `request_id`), (2) retry storm on overload (cap + exponential backoff + jitter), (3) retrying permanent errors, (4) repeating external side effects (emails/payments), (5) client crash mid-retry.

---

## 2. Isolation Level × Anomaly Matrix (`Book pp. 233–266 | PDF pp. 255–288`)

| Isolation Level | Dirty Read | Dirty Write | Read Skew (Non-Repeatable) | Lost Update (Same Row) | Write Skew (Diff Rows) | Phantom Read |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Read Uncommitted** | ❌ Allowed | ✅ Prevented* | ❌ Allowed | ❌ Allowed | ❌ Allowed | ❌ Allowed |
| **Read Committed** | ✅ Prevented | ✅ Prevented | ❌ Allowed | ❌ Allowed | ❌ Allowed | ❌ Allowed |
| **Snapshot Isolation (MVCC)** | ✅ Prevented | ✅ Prevented | ✅ Prevented | ⚠️ Engine-dependent** | ❌ Allowed | ❌ Allowed |
| **Serializability (Serial / 2PL / SSI)** | ✅ Prevented | ✅ Prevented | ✅ Prevented | ✅ Prevented | ✅ Prevented | ✅ Prevented |

*\*Read Committed and above prevent dirty writes via row-level write locks. **PostgreSQL/Oracle/SQL Server auto-detect lost updates under SI; **MySQL/InnoDB `REPEATABLE READ` does NOT.***

### 2.1 Vendor Naming Traps (Memorize!)

| Vendor SQL Setting | Actual Guarantee |
| :--- | :--- |
| **PostgreSQL `REPEATABLE READ`** | Snapshot Isolation (detects lost updates; **allows write skew**) |
| **MySQL / InnoDB `REPEATABLE READ`** | Snapshot Isolation (**NO lost-update detection**; allows write skew) |
| **Oracle 11g `SERIALIZABLE`** | **Snapshot Isolation** (*NOT* serializable — allows write skew!) |
| **IBM DB2 `REPEATABLE READ`** | **True Serializability** (2PL) |
| **PostgreSQL 9.1+ `SERIALIZABLE`** | **True Serializability** (SSI) |
| **MySQL / SQL Server `SERIALIZABLE`** | **True Serializability** (2PL / next-key locks) |

---

## 3. Core Isolation Mechanics (`Book pp. 234–262 | PDF pp. 256–284`)

- **Read Committed:** Row-level write locks stop dirty writes; reads see the latest committed snapshot (stops dirty reads without blocking writers).
- **Snapshot Isolation (MVCC):** *"Readers never block writers, writers never block readers."* Each txn reads a consistent snapshot as of its start `txid` (`Book pp. 240–241 | PDF pp. 262–263`).
  - **2-Condition Visibility Rule:** Row version is visible to `T` iff (1) `created_by` had **already committed** when `T` started, AND (2) `deleted_by` is empty OR had **not yet committed** when `T` started.
  - **MVCC Indexes:** Pointer to all versions + GC (`VACUUM`, Postgres) vs. append-only / copy-on-write B-trees (CouchDB, Datomic, LMDB). Note: 32-bit `txid` wraps after ~4B txns in Postgres.
- **Lost Updates (same object, e.g., counter `42→43` instead of `44`):**
  1. Atomic ops (`SET x = x + 1` — beware ORM RMW cycles!).
  2. Explicit locking (`SELECT ... FOR UPDATE`).
  3. SI auto-detection (PG/Oracle/SQL Server; **not MySQL**).
  4. Compare-and-set (`WHERE val = old` — verify it doesn't read a stale snapshot!).
  5. Multi-leader/leaderless: use **CRDTs** / commutative ops / siblings (**never LWW**).
- **Write Skew & Phantoms (different/missing rows — e.g., two doctors go off-call; double-booked room):**
  - 3-step pattern: `SELECT` checks precondition → app decides → write invalidates precondition.
  - Fixes: `FOR UPDATE` (*only if rows already exist!*), declarative DB constraints (`UNIQUE`, PG `EXCLUDE USING gist`), materializing conflicts (*last resort*), or **true serializability**.

### 3.1 Three Serializability Implementations

| Engine | Mechanism | Strengths | Weaknesses | Examples |
| :--- | :--- | :--- | :--- | :--- |
| **Actual Serial Execution** | 1 thread + deterministic stored procedures | Zero lock overhead; ultra-fast in RAM | RAM-bound; **~1,000 cross-partition writes/s** ceiling (VoltDB) | VoltDB, Redis, Datomic |
| **Two-Phase Locking (SS2PL)** | Pessimistic S/X locks + index-range / next-key locks | Handles high contention without abort storms | Deadlocks; poor p99 latency; **missing index = table lock!** | MySQL / SQL Server `SERIALIZABLE`, DB2 `RR` |
| **SSI** (Cahill et al., 2008) | Optimistic MVCC + (1) stale-read tracking + (2) non-blocking lock tripwires | Readers never block writers; predictable latency; multi-core | High contention triggers abort/retry storms | PostgreSQL 9.1+ `SERIALIZABLE`, FoundationDB |

> **Never confuse:** **2PL** (Two-Phase *Locking*, isolation) ≠ **2PC** (Two-Phase *Commit*, distributed atomic commit).

---

## 4. Distributed Consistency Hierarchy (`Book pp. 322–352 | PDF pp. 344–374`)

| Model | Scope | Guarantee | Partition-Tolerant & Delay-Free? | Key Note |
| :--- | :--- | :--- | :---: | :--- |
| **Eventual** | Multi-replica | Replicas converge once writes stop (unbounded lag) | ✅ Yes | Weakest; allows arbitrary stale reads |
| **Causal** | Partial order | Cause-before-effect (`A → B`) preserved everywhere | ✅ **Strongest!** (`Book p. 341`) | Concurrent ops (`A \|\| B`) may diverge/order arbitrarily |
| **Sequential (Timeline)** | Total order | All nodes see same total order; *no* real-time recency | ❌ Needs TOB | E.g., async TOB log |
| **Linearizability** | **Single object** | Single-copy illusion; atomic linearization point moving forward in real time | ❌ CAP & Attiya–Welch | **NOT** multi-object! (Even CPU RAM needs memory fences) |
| **Serializability** | **Multi-object tx** | Equivalent to *some* serial order (not necessarily real-time) | ❌ Single-node / coord | **SSI is NOT linearizable!** |
| **Strict Serializability** | **Multi-object tx** | **Linearizability + Serializability** (`strong-1SR`) | ❌ Highest latency | E.g., Spanner (TrueTime + commit wait) |

- **Sharding & linearizability:** Partitioning a DB does *not* break single-object linearizability (`Book p. 333 fn. iv | PDF p. 355`).
- **ZooKeeper / etcd default reads:** Writes are linearizable; default reads can be stale! Use `sync()` (ZK) or quorum read (etcd) (`Book p. 330 fn. iii | PDF p. 352`).

---

## 5. Lamport Timestamps & Total Order Broadcast (`Book pp. 345–352 | PDF pp. 367–374`)

- **Lamport Timestamp rule:**
  - Local/send: `counter += 1`; attach `counter`.
  - Receive `c`: `counter = max(counter, c) + 1`; tag `(counter, node_id)`.
  - Total order: compare `counter` first, break ties by `node_id`.
- **Lamport vs. Version Vectors:** Version vectors detect concurrency (`A || B`); Lamport timestamps flatten everything into a total order (`ts(A) < ts(B)` does *not* imply `A → B`). **Neither solves immediate username uniqueness** without knowing whether another node already issued a lower timestamp!
- **Total Order Broadcast (TOB):** Reliable delivery + identical delivery order at every node, finalized at delivery time (`Book p. 348 | PDF p. 370`).
  - **Linearizable CAS over TOB (3 steps):** (1) append tentative claim to log → (2) wait until *your* message is delivered back → (3) first claim for key wins, later claims abort (`Book p. 350 | PDF p. 372`).
  - **Making TOB reads linearizable (3 ways):** (1) sequence the read through the log (etcd quorum read), (2) linearizably fetch latest index & wait until caught up (ZK `sync()`), or (3) read from a synchronously updated replica (chain replication).

---

## 6. Two-Phase Commit (2PC) vs. Consensus (`Book pp. 354–375 | PDF pp. 376–397`)

### 6.1 2PC / XA / JTA (`Book pp. 356–363 | PDF pp. 378–385`)
- **Two phases:** Phase 1 (`prepare` — participants lock & reply `yes`/`no`) → Phase 2 (`commit`/`abort` decision).
- **Two points of no return:** (1) participant votes **`yes`** (cannot unilaterally abort), (2) coordinator logs decision to disk.
- **Fatal flaw:** **Blocking protocol!** If coordinator crashes after `prepare` and before Phase 2, participants stay **in-doubt holding locks indefinitely**.
- **"Heuristic decisions":** Polite industry euphemism for *breaking atomicity* during coordinator outages (`Book p. 363 | PDF p. 385`).

### 6.2 Consensus Algorithms (`Book pp. 365–375 | PDF pp. 387–397`)
- **Four formal properties:** **uniform agreement**, **integrity**, **validity**, **termination** (`Book p. 365 | PDF p. 387`).
- **Safety mechanism:** Strictly increasing **epoch / ballot / view / term** + **2 rounds of voting** (elect leader → vote on proposal) over overlapping majority quorums (**`2f + 1`** nodes tolerate `f` crashes).
- **Main algorithms:** **VSR** (Viewstamped Replication), **Paxos** (Multi-Paxos), **Raft**, **Zab** (ZooKeeper).
- **ZooKeeper / etcd / Chubby (4 core services):**
  1. Linearizable atomic ops (CAS → locks/leases) — *only feature strictly requiring consensus!*
  2. Total ordering (`zxid`, `cversion` → fencing tokens).
  3. Failure detection (sessions, heartbeats, ephemeral nodes).
  4. Change notifications (watches — no polling).

### 6.3 Three Ways to Handle Leader Failure (`Book pp. 374–375 | PDF pp. 396–397`)
1. **Wait for leader recovery (block):** e.g., XA/JTA 2PC (violates termination).
2. **Manual failover ("act of God"):** Human promotes new leader (slow, error-prone).
3. **Automatic consensus:** Raft/Paxos/Zab/VSR (safe & fault-tolerant, but synchronous).

---

## 7. End-to-End Correctness Without Global Transactions (`Book pp. 515–533 | PDF pp. 537–555`)

- **End-to-end argument (Saltzer, Reed, Clark, 1984):** Neither TCP sequence numbers nor 2PC stop a user retrying a timed-out HTTP `POST` (`Book pp. 517–519 | PDF pp. 539–541`). Pass a **client-generated `request_id`** enforced with `UNIQUE (request_id)` inside the write transaction (**Example 12-2**).
- **Timeliness vs. Integrity (`Book pp. 524–525 | PDF pp. 546–547`):**
  - *Timeliness* = seeing up-to-date data (violations = *"eventual consistency"*, temporary).
  - *Integrity* = no corruption or lost/contradictory data (violations = *"perpetual inconsistency"*, permanent).
  - **Integrity matters far more!** Dataflow systems decouple them using atomic single-message writes + deterministic derivation + end-to-end `request_id` + immutability.
- **Multi-partition transfers without 2PC:** Atomically append `request_id = R` to request log → deterministically fan out Debit `A` (with `R`) and Credit `B` (with `R`) → per-account processors deduplicate by `R` (`Book pp. 522–523 | PDF pp. 544–545`).
- **Trust, but verify:** Hardware flips bits (rowhammer), DBs have bugs, apps have more bugs. Invest in **data scrubbing**, tested backup restores, **auditable event logs**, deterministic replay, and Merkle trees (`Book pp. 528–533 | PDF pp. 550–555`).
