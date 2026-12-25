# 03 — Serializability

> Source: *Designing Data-Intensive Applications*, Chapter 7 (`Book pp. 251–267 | PDF pp. 273–289`).

---

## 1. Why Serializability?

Chapter 7's tour of weak isolation levels leaves an uncomfortable truth (`Book pp. 251–252 | PDF pp. 273–274`):

- Weak isolation levels are **hard to reason about** and **inconsistently implemented** across vendors.
- Concurrency bugs are **nondeterministic** — hard to inspect in code review and hard to reproduce in tests (static analysis tools remain impractical for general applications).

**Serializability** is the strongest isolation level. It guarantees that even though transactions may execute in parallel, the final database state is identical to executing them **serially, one after another, with zero concurrency**. Therefore, it prevents **all possible race conditions** — dirty reads, dirty writes, read skew, lost updates, write skew, and phantoms (`Book p. 252 | PDF p. 274`).

Almost every database implementing serializability uses one of **three techniques**:

1. **Actual Serial Execution** (literally run one transaction at a time on a single thread).
2. **Two-Phase Locking (2PL)** (pessimistic locking — the dominant algorithm for ~30 years).
3. **Serializable Snapshot Isolation (SSI)** (optimistic concurrency control built on MVCC).

*(Distributed transactions spanning multiple nodes are covered in Chapter 9.)*

---

## 2. Actual Serial Execution (`Book pp. 252–256 | PDF pp. 274–278`)

The simplest way to eliminate concurrency bugs is to **eliminate concurrency**: execute one transaction at a time on a **single CPU thread** (`Book p. 252 | PDF p. 274`).

Historically considered hopelessly slow, researchers and engineers **rethought single-threaded execution around 2007** because of two shifts:

1. **RAM became cheap enough** for many applications' entire active datasets to live in memory (Chapter 3, `Book p. 88 | PDF p. 110`) — eliminating disk-seek stalls inside the thread.
2. **OLTP transactions are short** with only a handful of reads and writes (Chapter 3, `Book p. 90 | PDF p. 112`). Long-running read-only analytic queries can run separately against a Snapshot Isolation snapshot outside the serial loop.

**Notable implementations:** **VoltDB / H-Store**, **Redis**, and **Datomic** (`Book p. 252 | PDF p. 274`).

### 2.1 Encapsulating Transactions in Stored Procedures (`Book pp. 253–255 | PDF pp. 275–277`)

If a single-threaded database allowed **interactive multi-statement transactions** (`BEGIN` → client query → wait over network → client logic → second query → `COMMIT`), the thread would sit **idle** waiting on network round-trips — crippling throughput! Worse, human "think time" between statements is completely unacceptable.

Instead, the application submits the **entire transaction upfront as a stored procedure**, executing entirely inside the database without network pauses (DDIA Figure 7-9):

```mermaid
flowchart TB
    subgraph Interactive["Interactive Transaction (Bad for Single Thread)"]
        I1["Client: SELECT"] -->|"Network RTT"| I2["DB executes & waits IDLE"]
        I2 -->|"Network RTT"| I3["Client computes"]
        I3 -->|"Network RTT"| I4["DB executes UPDATE & COMMIT"]
    end
    subgraph StoredProc["Stored Procedure (Good for Single Thread)"]
        S1["Client sends procedure + params"] -->|"1 Network RTT"| S2["DB executes ALL steps in RAM & commits"]
        S2 -->|"1 Network RTT"| S3["Client receives final result"]
    end
```

**Diagram Explanation:** Interactive transactions bounce back and forth across the network, leaving a single-threaded executor idle most of the time. Stored procedures send all logic and parameters in one shot, letting the database run the entire transaction in memory without waiting on I/O or clients.

#### Pros & Cons of Stored Procedures (`Book pp. 254–255 | PDF pp. 276–277`)

- **Historical downsides of SQL/PSM (1999)**:
  - Archaic vendor-specific languages (`PL/SQL`, `T-SQL`, `PL/pgSQL`) lacking modern ecosystems.
  - Difficult to manage: awkward version control, deployment, testing, debugging, and monitoring compared to application code.
  - Shared-database blast radius: poorly written procedure code degrades performance for every client sharing the database.
- **Modern stored-procedure languages**: **VoltDB** uses Java or Groovy; **Datomic** uses Java or Clojure; **Redis** uses Lua.
- **Determinism requirement for replication**: Because VoltDB replicates by executing the **same stored procedure** on every replica (rather than shipping row changes), procedures must be **deterministic** — for instance, using special deterministic database APIs instead of reading the local system clock (`Book p. 255 | PDF p. 277`).

### 2.2 Partitioning (`Book pp. 255–256 | PDF pp. 277–278`)

A single CPU core bounds write throughput. To scale across multiple CPU cores and machines, **partition the dataset** so each partition runs its own single-threaded execution loop:

- **Single-partition transactions**: Scale linearly with CPU cores and nodes!
- **Cross-partition transactions**: Must execute in **lock-step coordination** across all touched partitions, creating huge overhead. **VoltDB reports roughly ~1,000 cross-partition writes per second** — orders of magnitude slower than single-partition throughput, and adding more machines does *not* make cross-partition writes scale (`Book p. 256 | PDF p. 278`).
- **Secondary indexes** often span partitions (Chapter 6, `Book p. 206 | PDF p. 228`), forcing frequent cross-partition coordination.

### 2.3 Summary of Constraints (`Book p. 256 | PDF p. 278`)

Actual serial execution works well **only when ALL of the following hold**:

1. Every transaction is **small and fast** (one slow query stalls the whole partition).
2. The **active dataset fits in memory** *(Footnote x: **anti-caching** aborts a txn that touches disk-resident data, fetches it asynchronously into RAM, and restarts the txn)*.
3. Write throughput fits on **one CPU core**, *or* the workload cleanly **partitions** by transaction key.
4. **Cross-partition transactions are rare.**

---

## 3. Two-Phase Locking (2PL) (`Book pp. 257–261 | PDF pp. 279–283`)

> **Terminology warning (`Book p. 257 | PDF p. 279`):**
> - **2PL is NOT 2PC!** Two-Phase **Locking (2PL)** is a concurrency-control algorithm for serializability. Two-Phase **Commit (2PC)** is an atomic commit protocol for distributed transactions (Chapter 9).
> - *Footnote xi:* The strict variant described in DDIA (holding all locks until commit/abort) is formally **strong strict two-phase locking (SS2PL)**.

Unlike Snapshot Isolation (*"readers never block writers, writers never block readers"*), **2PL enforces much stronger blocking**:

- **Writers block writers.**
- **Writers block readers.**
- **Readers block writers.**

2PL is the default serializability implementation in **MySQL (InnoDB) `serializable`**, **SQL Server `serializable`**, and **IBM DB2 `repeatable read`** (`Book p. 257 | PDF p. 279`).

### 3.1 Shared Locks, Exclusive Locks, and Deadlocks (`Book p. 258 | PDF p. 280`)

Each object has a lock that operates in two modes:

| Lock Mode | Acquired By | Compatible With | Incompatible With |
|---|---|---|---|
| **Shared Lock (`S`)** | Readers | Other shared locks (`S`) | Exclusive locks (`X`) |
| **Exclusive Lock (`X`)** | Writers | None | Both `S` and `X` locks |

- If a transaction **reads** an object and later **writes** it, it must **upgrade** its shared lock to an exclusive lock.
- **Why "two-phase"?**
  1. **Growing phase**: Acquire locks as needed while executing.
  2. **Shrinking phase**: Release all locks together at **commit or abort** (SS2PL).

#### Deadlock Detection (`Book p. 258 | PDF p. 280`)

Because transactions wait for each other's locks, cycles easily form (for example, `T1` holds lock A waiting for B, while `T2` holds lock B waiting for A — or two transactions both hold `S` locks on the same row and both try to upgrade to `X`).

```mermaid
flowchart LR
    T1["Transaction T1 (holds S/X lock on Row A)"] -->|"waits for Row B"| T2["Transaction T2 (holds S/X lock on Row B)"]
    T2 -->|"waits for Row A"| T1
    T1 -.->|"Cycle detected: DB aborts one txn"| Abort["Application must retry aborted txn"]
```

**Diagram Explanation:** Cyclic lock waits halt both transactions indefinitely unless resolved. The database automatically detects the deadlock cycle in the wait-for graph and aborts one transaction so the other can complete; the application must retry the aborted transaction.

### 3.2 Performance of Two-Phase Locking (`Book pp. 258–259 | PDF pp. 280–281`)

2PL achieves correctness, but its **throughput and latency are dramatically worse** than weak isolation:

1. **Lock bookkeeping overhead** on every read and write.
2. **Reduced concurrency**: Reads and writes block one another aggressively.
3. **Unbounded waits**: A single interactive or slow transaction holding locks stalls an entire queue of waiting transactions behind it.
4. **Unstable high-percentile (tail) latencies**: Queueing effects mean p99/p999 latency spikes unpredictably under contention.
5. **Frequent deadlocks**: Wasted work as aborted transactions roll back and retry from scratch.

### 3.3 Predicate Locks (`Book pp. 259–260 | PDF pp. 281–282`)

Standard row locks fail on **phantoms** (Section 5 of `02-Weak-Isolation-Levels.md`) because you cannot attach a row lock to rows that *do not exist yet* (such as future meeting room bookings).

A **predicate lock** attaches to **all objects matching a search condition**, including **non-existent future rows** (`Book p. 259 | PDF p. 281`):

```sql
-- Predicate: room_id = 123 AND end_time > '2026-12-25 12:00' AND start_time < '2026-12-25 13:00'
```

- A transaction running `SELECT` acquires a **shared predicate lock** on the query condition.
- Any transaction running `INSERT`, `UPDATE`, or `DELETE` must check whether **either the old value or the new value** matches any active predicate lock, waiting if so.
- **Problem:** Checking every write against every active predicate lock across the database is **far too slow in practice** (`Book p. 260 | PDF p. 282`).

### 3.4 Index-Range Locks / Next-Key Locking (`Book pp. 260–261 | PDF pp. 282–283`)

To make phantom prevention fast, databases approximate predicate locks with **index-range locks** (also called **next-key locking**):

- Simplify the predicate to a **coarser range** attached to an existing index — for example, locking the index entry/range for `room_id = 123` (or a time-range index bucket) instead of the exact compound overlap predicate.
- Because the locked range is a **superset** of the exact predicate, it is a **safe over-approximation**: no phantom can sneak in, at the cost of slightly more false blocking.
- Much faster to maintain because locks live directly on the B-tree index nodes already traversed during the query.
- **Fallback (`Book p. 261 | PDF p. 283`):** If there is **no suitable index** for the search predicate, the database falls back to taking a **shared lock on the entire table** — catastrophically reducing concurrency!

---

## 4. Serializable Snapshot Isolation (SSI) (`Book pp. 261–266 | PDF pp. 283–288`)

Described by **Cahill et al. in 2008**, **Serializable Snapshot Isolation (SSI)** delivers **full serializability** with only a **small performance penalty** compared to regular Snapshot Isolation (`Book p. 261 | PDF p. 283`).

**Notable implementations:** **PostgreSQL `serializable`** (since version 9.1, 2011) and **FoundationDB** (a similar distributed algorithm) (`Book p. 261 | PDF p. 283`).

### 4.1 Pessimistic vs. Optimistic Concurrency Control (`Book pp. 261–262 | PDF pp. 283–284`)

| Strategy | Philosophy | Examples | Best Workload | Worst Workload |
|---|---|---|---|---|
| **Pessimistic** | Block early if something *might* go wrong | **2PL** (row/range locks); **Serial Execution** (extreme: lock entire DB/partition) | High contention where aborts would otherwise waste lots of work | Long reads / mixed OLTP+analytics / tail-latency-sensitive workloads |
| **Optimistic** | Let transactions proceed without blocking; **detect conflicts at commit** and abort/retry | **SSI** (built on MVCC snapshot reads + conflict tracking) | Low-to-moderate contention with spare CPU/IO capacity | **High contention near max throughput** (retry storms waste work!) |

*(Tip: Replacing read-modify-write logic with **commutative atomic operations** like `x = x + 1` dramatically reduces contention, helping optimistic SSI thrive.)*

### 4.2 Decisions Based on an Outdated Premise (`Book p. 262 | PDF p. 284`)

Recall how write skew works: a transaction reads a query result (its **premise**), applies business logic, and performs a write. Under Snapshot Isolation, another transaction may commit a change that invalidates that premise before the first transaction commits.

Because the database **does not know your application logic**, it must conservatively assume there is a **causal dependency** between every read and every write inside the same transaction. SSI therefore tracks **two exact cases** where a read premise can go stale:

1. **Detecting stale MVCC reads** — an uncommitted write occurred *before* the read.
2. **Detecting writes that affect prior reads** — a conflicting write occurred *after* the read.

### 4.3 Case 1: Detecting Stale MVCC Reads (DDIA Figure 7-10, `Book pp. 263–264 | PDF pp. 285–286`)

Here, **T42** modifies Alice's row (`deleted_by=42`, new `false` row `created_by=42`) **before** **T43** runs its `SELECT count(*)` query. Because T42 has not yet committed, MVCC visibility rules force T43 to **ignore** T42's uncommitted write and read `2`.

```mermaid
sequenceDiagram
    participant T42 as "Transaction 42 (Alice)"
    participant DB as "Database (Alice=true, Bob=true)"
    participant T43 as "Transaction 43 (Bob)"
    T42->>DB: "SELECT count(*) WHERE on_call=true AND shift_id=1234"
    DB-->>T42: "2"
    T42->>DB: "UPDATE Alice SET on_call=false (uncommitted)"
    Note over DB: "MVCC: Alice true (deleted_by=42), Alice false (created_by=42)"
    T43->>DB: "SELECT count(*) WHERE on_call=true AND shift_id=1234"
    DB-->>T43: "2 (ignores T42 write — DB records dependency!)"
    T42->>DB: "COMMIT"
    DB-->>T42: "OK (T42 committed!)"
    T43->>DB: "UPDATE Bob SET on_call=false"
    T43->>DB: "COMMIT"
    DB-->>T43: "ABORT! (T42's ignored write has now committed)"
    Note over T43: "Application retries T43"
```

**Diagram Explanation:** When T43 reads `2`, the database records that T43 **ignored T42's uncommitted write** under MVCC rules. Notice SSI does **not** abort T43 immediately at read time! Why wait until commit?
1. If T43 turns out to be **read-only**, there is zero risk of write skew — no abort is needed.
2. T42 might **abort** or still be **uncommitted** when T43 commits — in which case T43's read is not stale after all.

Delaying the check until commit preserves Snapshot Isolation's huge advantage for **long-running read-only queries**.

### 4.4 Case 2: Detecting Writes That Affect Prior Reads (DDIA Figure 7-11, `Book pp. 264–265 | PDF pp. 286–287`)

Here, **both** T42 and T43 run `SELECT count(*)` **first** (both see `2`), and **afterward** T42 modifies Alice's row.

To detect this, SSI attaches entries to the B-tree index (`doctors.shift_id = 1234`) just like index-range locks in 2PL — **except SSI's locks are NON-BLOCKING ("tripwires")!** (If no suitable index exists, it falls back to tracking at the table level.)

```mermaid
sequenceDiagram
    participant T42 as "Transaction 42 (Alice)"
    participant DB as "DB + Non-Blocking Index Tripwires (shift_id=1234)"
    participant T43 as "Transaction 43 (Bob)"
    T42->>DB: "SELECT count(*) WHERE on_call=true AND shift_id=1234"
    DB-->>T42: "2 (records: 1234 read by T42)"
    T43->>DB: "SELECT count(*) WHERE on_call=true AND shift_id=1234"
    DB-->>T43: "2 (records: 1234 read by T43)"
    T42->>DB: "UPDATE Alice SET on_call=false"
    Note over DB: "Tripwire fires! Notifies T43 (read affected by T42)"
    T43->>DB: "UPDATE Bob SET on_call=false"
    Note over DB: "Tripwire fires! Notifies T42 (read affected by T43)"
    T42->>DB: "COMMIT"
    DB-->>T42: "OK (T43 has NOT committed yet)"
    T43->>DB: "COMMIT"
    DB-->>T43: "ABORT! (T42 already committed conflicting write)"
    Note over T43: "Application retries T43"
```

**Diagram Explanation:** When T42 updates Alice (`shift_id=1234`), the database checks the non-blocking index-range lock on `doctors.shift_id` and sees T43 previously read that range — notifying T43 that its premise may be outdated (without blocking either transaction). T43 notifies T42 symmetrically when updating Bob. When T42 commits first, T43 has *not* yet committed, so T42 succeeds. When T43 later tries to commit, it sees a **dangerous `rw`-antidependency structure** involving committed T42 and **aborts**. *(Note: unlike SI's simple "first committer wins" rule for write-write conflicts, SSI tracks `rw`-antidependency cycles — a single `rw` edge need not abort, and PostgreSQL may occasionally abort eagerly before `COMMIT` when pruning tracked locks.)* The tripwire entries are discarded once a transaction and all concurrent transactions finish.

### 4.5 Performance of SSI (`Book pp. 265–266 | PDF pp. 287–288`)

- **Tracking granularity trade-off**:
  - *Fine-grained tracking* (per row/narrow predicate) → fewer false aborts, higher bookkeeping overhead.
  - *Coarse-grained tracking* (index range/table) → lower overhead, more false-positive aborts.
  - PostgreSQL uses serializability graph theory to prune unnecessary aborts (allowing certain harmless interleavings).
- **Predictable, low-variance latency**: Because **readers never block writers and writers never block readers** (inherited from SI), SSI avoids 2PL's lock-queue tail-latency spikes and supports lock-free long-running read-only snapshot queries.
- **Scales beyond one CPU core**: Unlike actual serial execution, SSI is not confined to a single core — **FoundationDB** distributes conflict detection across multiple machines to scale cross-partition serializable transactions.
- **Sensitivity to transaction duration**: **Abort rate dominates SSI performance.** Read-write transactions should stay relatively short (even though long *read-only* transactions are completely fine), making SSI much less sensitive to slow queries than either 2PL or serial execution.

---

## 5. Additional Implementation Example — Not in Book

> **Additional implementation example — not in book:** Observing PostgreSQL's real SSI (`SERIALIZABLE`) behavior, including `SIReadLock` tracking and `40001` retry handling.

```sql
-- Session 1 (Doctor Alice)
BEGIN ISOLATION LEVEL SERIALIZABLE;
SELECT count(*) FROM doctors WHERE on_call = true AND shift_id = 1234;  -- returns 2

-- Session 2 (Doctor Bob)
BEGIN ISOLATION LEVEL SERIALIZABLE;
SELECT count(*) FROM doctors WHERE on_call = true AND shift_id = 1234;  -- returns 2

-- Session 1 updates Alice and commits -> SUCCEEDS
UPDATE doctors SET on_call = false WHERE name = 'Alice' AND shift_id = 1234;
COMMIT;

-- Session 2 updates Bob and attempts to commit -> FAILS!
UPDATE doctors SET on_call = false WHERE name = 'Bob' AND shift_id = 1234;
COMMIT;
-- ERROR: could not serialize access due to read/write dependencies among transactions
-- SQLSTATE: 40001 (Hint: The transaction might succeed if retried.)
```

In PostgreSQL, you can even inspect SSI's non-blocking tripwires live via `SELECT * FROM pg_locks WHERE mode = 'SIReadLock';` while a `SERIALIZABLE` transaction is open! Notice that unlike `FOR UPDATE`, neither `SELECT` blocks the other — the conflict is detected purely via `SIReadLock` dependency tracking at commit time, and applications **must** wrap `SERIALIZABLE` writes in a retry loop for SQLSTATE `40001`.

---

## Key Takeaways

- **Serializability** guarantees parallel execution matches some serial order — eliminating *all* race conditions (`Book p. 252 | PDF p. 274`).
- **Actual Serial Execution** (VoltDB, Redis, Datomic) removes locks completely via single-threaded stored procedures, but requires in-memory datasets, fast transactions, and rare cross-partition ops (`Book pp. 252–256 | PDF pp. 274–278`).
- **Two-Phase Locking (SS2PL)** (NOT 2PC!) blocks aggressively (readers block writers too), handles phantoms via index-range / next-key locks, and suffers from deadlocks and poor tail latency (`Book pp. 257–261 | PDF pp. 279–283`).
- **Serializable Snapshot Isolation (SSI)** (PostgreSQL 9.1+, FoundationDB) stays non-blocking and detects outdated MVCC premises via two checks (stale MVCC reads + non-blocking index-range tripwires), thriving under low-to-moderate contention (`Book pp. 261–266 | PDF pp. 283–288`).
