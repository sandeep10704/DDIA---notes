# 04 — Trade-offs and Comparisons

> Source: Synthesis of *Designing Data-Intensive Applications*, Chapter 7 (`Book pp. 221–267 | PDF pp. 243–289`).

---

## 1. Full Isolation Level × Concurrency Anomaly Matrix

| Isolation Level | Dirty Reads | Dirty Writes | Read Skew (Nonrepeatable Read) | Lost Updates | Write Skew | Phantom Reads (R/W Txn) |
|---|---|---|---|---|---|---|
| **Read Uncommitted** (`Book p. 234n | PDF p. 256n`) | Possible | Prevented | Possible | Possible | Possible | Possible |
| **Read Committed** (`Book pp. 234–237 | PDF pp. 256–259`) | Prevented | Prevented | Possible | Possible | Possible | Possible |
| **Snapshot Isolation** (PG `repeatable read`, Oracle `serializable`, SQL Server `snapshot`) (`Book pp. 237–248 | PDF pp. 259–270`) | Prevented | Prevented | Prevented | **Prevented** (auto-detect) | Possible | Possible |
| **MySQL / InnoDB `repeatable read`** (`Book pp. 245, 248 | PDF pp. 267, 270`) | Prevented | Prevented | Prevented | **Possible!** *(no auto-detect)* | Possible | Possible |
| **2PL / SS2PL** (MySQL `serializable`, SQL Server `serializable`, DB2 `repeatable read`) (`Book pp. 257–261 | PDF pp. 279–283`) | Prevented | Prevented | Prevented | Prevented | Prevented | Prevented *(via predicate / index-range locks)* |
| **Actual Serial Execution** (VoltDB, Redis, Datomic) (`Book pp. 252–256 | PDF pp. 274–278`) | Prevented | Prevented | Prevented | Prevented | Prevented | Prevented *(no concurrency)* |
| **SSI** (PostgreSQL 9.1+ `serializable`, FoundationDB) (`Book pp. 261–266 | PDF pp. 283–288`) | Prevented | Prevented | Prevented | Prevented | Prevented | Prevented *(via stale-read check + tripwires)* |

> **Remember (`Book p. 242 | PDF p. 264`):** The **SQL standard** does not define Snapshot Isolation; its `repeatable read` specification is ambiguous and inconsistent across engines. Always check actual vendor behavior (e.g., Kleppmann's **Hermitage** tests) rather than trusting the isolation-level label.

---

## 2. Database Vendor Naming Confusion Matrix

| Vendor / Standard | Label `"repeatable read"` Means | Label `"serializable"` Means | Default Isolation Level |
|---|---|---|---|
| **PostgreSQL (9.1+)** | Snapshot Isolation (detects lost updates) | **True Serializability (SSI)** | Read Committed |
| **MySQL / InnoDB** | Snapshot Isolation (**NO** lost-update detection!) | **True Serializability (2PL / next-key locks)** | Repeatable Read |
| **Oracle (11g)** | Not supported | **Snapshot Isolation** *(NOT serializable!)* | Read Committed |
| **SQL Server** | Locking-based RR (separate `snapshot` level = SI) | **True Serializability (2PL)** | Read Committed *(locking or RCSI)* |
| **IBM DB2** | **True Serializability (2PL)** | — (RR already = serializable) | Cursor Stability / RC |

*(Sources: `Book pp. 226, 236–237, 242, 245, 248, 257, 261 | PDF pp. 248, 258–259, 264, 267, 270, 279, 283`.)*

---

## 3. Comparing the Three Serializability Implementations

| Dimension | Actual Serial Execution | Two-Phase Locking (SS2PL) | Serializable Snapshot Isolation (SSI) |
|---|---|---|---|
| **Core Mechanism** | Single thread runs 1 txn at a time | Pessimistic shared/exclusive + index-range locks | Optimistic MVCC + stale-read & tripwire checks |
| **Control Style** | Extreme pessimistic (locks whole DB/partition) | Pessimistic (blocks preemptively) | Optimistic (detects & aborts at commit) |
| **Readers vs. Writers** | Strictly sequential | Readers **block** writers; writers **block** readers | **Non-blocking**: readers never block writers & vice versa |
| **Interactive Txns** | Disallowed (requires stored procedures) | Allowed (but dangerous — stalls queues!) | Allowed (keep R/W txns short to limit aborts) |
| **Long Read-Only Queries** | Run separately on SI snapshot | Terrible — blocks concurrent writes | Great — lock-free consistent snapshot |
| **Deadlocks** | Impossible | Frequent (requires cycle detection + abort) | Impossible (conflicts cause serialization aborts, not waits) |
| **Latency Profile** | Very fast if in-memory & single-partition | High variance; poor p99/p999 tail latency | Predictable, low-variance latency |
| **Throughput Under High Contention** | High (no lock/abort overhead) | Moderate (blocking overhead) | Degrades (retry storms waste work) |
| **Horizontal / Multi-Core Scaling** | Needs clean partitioning; cross-partition ~1,000 writes/sec (VoltDB) | Hard (lock coordination across nodes) | Possible (e.g., FoundationDB distributed conflict detection) |
| **Memory Requirement** | Active dataset must fit in RAM (or anti-caching) | Disk-backed fine | Disk-backed fine (needs MVCC GC) |
| **Index Requirement** | Optional for correctness | Crucial — missing index falls back to **table lock** | Crucial — missing index falls back to **table-level tripwire** |
| **Examples** | VoltDB / H-Store, Redis, Datomic | MySQL InnoDB `serializable`, SQL Server `serializable`, DB2 `RR` | PostgreSQL 9.1+ `serializable`, FoundationDB |

*(Sources: `Book pp. 252–266 | PDF pp. 274–288`.)*

---

## 4. Single-Object vs. Multi-Object Operations

| Aspect | Single-Object Operations | Multi-Object Transactions |
|---|---|---|
| **Atomicity** | Crash recovery log ensures all bytes written or none (`Book p. 230 | PDF p. 252`) | Undo/WAL rolls back *all* objects in the bundle on abort/crash |
| **Isolation** | Per-object lock (or single-threaded op) | Isolation level governs interleaving across multiple rows/tables |
| **Examples** | Single JSON doc write, `INCR`, CAS | Foreign keys, denormalized doc copies, secondary index updates (`Book p. 231 | PDF p. 253`) |
| **Support Across DBs** | Nearly universal (even NoSQL) | Universal in RDBMS; limited/absent in many NoSQL stores |
| **Marketing Caveat** | Often misleadingly branded `"lightweight transactions"` or `"ACID"` | True ACID transaction semantics |
| **Failure Recovery** | Client usually retries safely | Must handle aborts and all 5 retry pitfalls (`Book p. 232 | PDF p. 254`) |

---

## 5. Lost Update Prevention Techniques Compared

| Technique | How It Works | Strengths | Weaknesses / Traps | Works Without Single Leader? |
|---|---|---|---|---|
| **Atomic Write Ops** (`Book pp. 243–244 | PDF pp. 265–266`) | DB executes RMW atomically (`SET x = x + 1`, Redis, MongoDB) | Zero lock round-trips; fastest; immune to forgotten locks | Limited expressiveness (can't merge arbitrary wiki text); ORMs accidentally bypass them | **Only if commutative** (CRDTs) |
| **Explicit Locking** (`SELECT ... FOR UPDATE`) (`Book p. 244 | PDF p. 266`) | App locks row before reading/deciding | Works for arbitrary multi-step logic | Error-prone (easy to forget a lock on one code path); hurts concurrency | **No** (no single copy) |
| **Auto-Detection (SI)** (`Book p. 245 | PDF p. 267`) | Engine aborts & retries on concurrent write | Automatic — devs can't forget; non-blocking reads | **MySQL InnoDB `repeatable read` does NOT do this!**; app must retry | **No** |
| **Compare-and-Set (CAS)** (`Book p. 245 | PDF p. 267`) | `UPDATE ... WHERE val = old_val` | Works without transactions & across HTTP think-time | **Fails if DB checks `WHERE` against an old MVCC snapshot!** | **No** |
| **Siblings / CRDTs** (`Book p. 246 | PDF p. 268`) | Merge concurrent values or apply commutative ops (Riak 2.0) | Works across multi-leader & leaderless replicas | Requires commutative semantics or custom merge logic | **Yes** |
| **Last Write Wins (LWW)** (`Book p. 246 | PDF p. 268`) | Highest timestamp wins | Simple; default in many replicated DBs | **Silently loses updates!** (Clock skew makes it worse — Ch 8) | Yes (unsafe!) |

---

## 6. Write Skew & Phantom Prevention Techniques Compared

| Technique | Stops Existing-Row Write Skew? (e.g., doctors) | Stops Phantom Write Skew? (e.g., room booking) | Complexity / Cost |
|---|---|---|---|
| **Atomic Single-Object Ops** | No | No | N/A |
| **Auto Lost-Update Detection (SI)** | No | No | N/A |
| **`SELECT ... FOR UPDATE`** | **Yes** | **No** (no rows to lock!) | Easy to forget; blocks concurrent readers/writers |
| **Unique / Exclusion DB Constraints** | Sometimes (limited invariants) | **Yes** (e.g., unique username, PG range `EXCLUDE`) | Clean & fast, but only covers specific declarative invariants |
| **Materializing Conflicts** (`Book p. 251 | PDF p. 273`) | Yes | Yes (pre-populate lock rows) | **Last resort** — ugly, error-prone, leaks locking into data model |
| **Full Serializability (Serial / 2PL / SSI)** | **Yes** | **Yes** | General & clean; pay the respective engine's perf/retry trade-off |

---

## 7. ACID vs. BASE Trade-offs

| Dimension | ACID | BASE |
|---|---|---|
| **Primary Goal** | Strong correctness & simple app programming | High availability, partition tolerance, horizontal scale |
| **Consistency Model** | Immediate invariant preservation (app-defined) | Eventual convergence (no cross-object guarantees) |
| **Error Handling** | Abort / rollback on failure → safe retry | Best-effort writes; partial updates left for app to repair |
| **Operational Reality** | Check actual isolation level (defaults are often weak!) | Good when occasional staleness/merge is acceptable; complex for invariants |

*(Sources: `Book pp. 223–227, 231 | PDF pp. 245–249, 253`.)*

---

## 8. Decision Flowchart: Choosing Isolation & Concurrency Control

```mermaid
flowchart TD
    A["Need Multi-Object Atomicity & Invariants?"] -->|"No (single object / independent logs)"| B["Single-Object Atomicity + Atomic Ops / CAS (Check MVCC!)"]
    A -->|"Yes"| C{"Multi-Leader / Leaderless Replication?"}
    C -->|"Yes"| D["Cannot use locks/CAS: Use CRDTs / Commutative Ops or App Merge"]
    C -->|"No (Single Leader / Single Node)"| E{"Risk of Write Skew or Phantoms?"}
    E -->|"No (only simple RMW or reads)"| F["Snapshot Isolation + Auto Lost-Update Detection (Verify Engine!)"]
    E -->|"Yes"| G{"Can a DB Constraint Fix It (UNIQUE / EXCLUDE)?"}
    G -->|"Yes"| H["Use Declarative Constraint + Read Committed or SI"]
    G -->|"No (General Invariants)"| I{"Workload Profile for Serializability?"}
    I -->|"Fits in RAM, short, single-partition"| J["Actual Serial Execution (VoltDB / Redis / Datomic)"]
    I -->|"Low/moderate contention, mixed reads/writes"| K["SSI (PostgreSQL SERIALIZABLE / FoundationDB)"]
    I -->|"Extreme contention, disk-backed, abort-averse"| L["2PL / SS2PL (Ensure Indexes Exist!)"]
```

**Diagram Explanation:** Start by checking whether invariants span multiple objects and whether the topology has a single leader. Declarative constraints solve targeted write-skew cases cheaply (usernames, non-overlapping ranges). When general multi-row invariants are required, pick **Actual Serial Execution** for fast, partitionable, in-memory OLTP; **SSI** for general-purpose workloads with moderate contention and mixed read-only queries; or **2PL** when extreme contention makes optimistic retry storms too costly.

---

## Key Takeaways

- Never assume `"ACID"`, `"repeatable read"`, or `"serializable"` means the same thing across two databases — consult the vendor matrix.
- **No single serializability engine dominates all workloads**: Serial Execution wins on tiny in-memory partitionable OLTP; **SSI** wins on balanced read/write workloads with low-to-moderate contention; **2PL** avoids retry storms under heavy contention at the cost of blocking and tail latency.
- Prefer **declarative constraints** or **true serializability** over manual `FOR UPDATE` locking or **materializing conflicts**.
