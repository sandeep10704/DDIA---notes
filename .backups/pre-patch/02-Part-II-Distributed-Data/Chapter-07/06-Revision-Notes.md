# 06 — Revision Notes & Cheat Sheet (Chapter 7: Transactions)

> High-density last-minute review for *Designing Data-Intensive Applications*, Chapter 7 (`Book pp. 221–272 | PDF pp. 243–294`).

---

## 1. One-Page Mental Summary

- **Transaction** = logical group of reads + writes → either **commit** (all succeed) or **abort/rollback** (none stick) → makes retries safe (`Book p. 222 | PDF p. 244`).
- **ACID** (Härder & Reuter, 1983) is mostly a marketing term; **Isolation** varies wildly (`Book p. 223 | PDF p. 245`):
  - **A (Atomicity)** = *abortability* on faults (NOT multithreaded concurrency!).
  - **C (Consistency)** = *app-level invariants* (overloaded 4 ways: eventual, consistent hashing, linearizability, ACID invariants).
  - **I (Isolation)** = concurrent txns don't interfere (classic ideal = serializability, rarely default!).
  - **D (Durability)** = disk/WAL + replication + backups (risk reduction, never 100%).
- **BASE** = Basically Available, Soft state, Eventual consistency ≈ "not ACID."
- **Single-object** atomicity/isolation ≠ full ACID multi-object transactions (needed for FKs, denormalized docs, secondary indexes) (`Book pp. 230–231 | PDF pp. 252–253`).

---

## 2. The 6 Concurrency Anomalies — Instant Recognition

| Anomaly | One-Line Fingerprint | Classic DDIA Example | Stopped By |
|---|---|---|---|
| **Dirty Read** | Reads uncommitted write | Unread count vs. new email (Fig 7-2, 7-4) | Read Committed+ |
| **Dirty Write** | Overwrites uncommitted write | Used car: Bob in `listings`, Alice in `invoices` (Fig 7-5) | Read Uncommitted / RC+ |
| **Read Skew** | Reads half-old, half-new committed state | Alice sees $500 + $400 = $900 (Fig 7-6) | Snapshot Isolation+ |
| **Lost Update** | Two RMW cycles write *same* row; one lost | Counter `42→43` instead of `44` (Fig 7-1) | Atomic op / `FOR UPDATE` / CAS / SI auto-detect *(not MySQL!)* |
| **Write Skew** | Read shared premise, update *different* rows | Alice & Bob both go off-call → 0 doctors (Fig 7-8) | Serializability / `FOR UPDATE` (if rows exist) / DB constraints |
| **Phantom** | Write changes result of another txn's search query | Double-booked meeting room (Ex 7-2); double-spend | Serializability / constraints / materializing conflicts |

---

## 3. MVCC Visibility Cheat Sheet (`Book pp. 240–241 | PDF pp. 262–263`)

**Golden mantra:** *Readers never block writers, and writers never block readers.*

**2-Condition Visibility Rule** (equivalent to the 4 rules):
A row version is visible to reader `T` **iff**:
1. `created_by` had **already committed** when `T` started (ignore in-progress, aborted, and later `txid`), **AND**
2. `deleted_by` is empty **OR** had **not yet committed** when `T` started.

**MVCC Indexes:**
- *Pointer to all versions* (filter by `txid`, GC via `VACUUM`; PostgreSQL same-page optimization).
- *Append-only / CoW B-trees* (new root = instant snapshot, zero `txid` filtering; CouchDB, Datomic, LMDB).

---

## 4. Vendor Isolation Naming Traps (Memorize!)

| Label | Actual Behavior |
|---|---|
| **PostgreSQL `repeatable read`** | Snapshot Isolation (auto-detects lost updates; **allows write skew**) |
| **MySQL/InnoDB `repeatable read`** | Snapshot Isolation (**NO lost-update detection!** Allows write skew) |
| **Oracle 11g `serializable`** | **Snapshot Isolation** (*NOT* serializable — allows write skew!) |
| **IBM DB2 `repeatable read`** | **True Serializability** (2PL) |
| **PostgreSQL 9.1+ `serializable`** | **True Serializability** (SSI) |
| **MySQL / SQL Server `serializable`** | **True Serializability** (2PL / next-key locks) |

---

## 5. Lost Update & Write Skew Fixes

**Lost Updates** (same object):
1. **Atomic ops** (`SET x = x + 1`) — watch out for ORM RMW!
2. **Explicit locking** (`SELECT ... FOR UPDATE`) — easy to forget!
3. **Auto-detection** (SI) — PG/Oracle/SQL Server yes; **MySQL InnoDB NO**.
4. **CAS** (`WHERE val = old`) — verify it doesn't read a stale MVCC snapshot!
5. **Multi-leader / leaderless** — locks/CAS don't work → use CRDTs/commutative ops (Riak 2.0) or siblings; **LWW loses updates!**

**Write Skew & Phantoms** (different objects / missing rows):
- **3-step pattern:** (1) `SELECT` checks precondition → (2) app decides → (3) write invalidates precondition.
- Fixes: `FOR UPDATE` *(only if rows exist!)* → Declarative DB constraints (`UNIQUE`, PG `EXCLUDE USING gist`) → Materializing conflicts *(last resort!)* → **True Serializability**.

---

## 6. Three Serializability Engines Side-by-Side

| Engine | Examples | Key Mechanism | Biggest Pro | Biggest Con |
|---|---|---|---|---|
| **Actual Serial Execution** | VoltDB, Redis, Datomic | Single thread + stored procedures (deterministic!) | Zero locks, blazing in-memory speed | RAM limit; **~1,000 cross-partition writes/sec** (VoltDB) |
| **Two-Phase Locking (SS2PL)** | MySQL `serializable`, SQL Server `serializable`, DB2 `RR` | Pessimistic S/X locks + index-range/next-key locks | Handles high contention without retry storms | Deadlocks; awful tail latency; no index = **table lock**! |
| **SSI** | PostgreSQL 9.1+ `serializable`, FoundationDB | Optimistic MVCC + (1) stale-read tracking + (2) non-blocking tripwires | Non-blocking reads; predictable latency; scales past 1 core | High contention = abort/retry storms |

> **Never confuse:** **2PL** (Two-Phase *Locking*, concurrency control) ≠ **2PC** (Two-Phase *Commit*, distributed atomic commit, Ch 9).

---

## 7. The 5 Retry Pitfalls Checklist (`Book p. 232 | PDF p. 254`)

1. Lost commit ack → **duplicate execution** (fix: idempotency keys).
2. Overload → **retry storm** (fix: cap retries, exponential backoff + jitter).
3. Retrying **permanent** errors (fix: only retry deadlocks/serialization/transient).
4. Repeating **external side effects** like emails (fix: 2PC / outbox).
5. **Client crash** mid-retry loses in-flight data.

---

## 8. Key Numbers, Dates & References to Remember

- **1975**: IBM System R establishes relational transactions (`Book p. 222 | PDF p. 244`).
- **1983**: Härder & Reuter coin **ACID** (`Book p. 223 | PDF p. 245`).
- **2007**: Rethink of single-threaded in-memory serial execution (`Book p. 252 | PDF p. 274`).
- **2008**: Cahill et al. introduce **SSI** (`Book p. 261 | PDF p. 283`).
- **30–80%**: SSDs developing ≥1 bad block in first 4 years (`Book p. 227 | PDF p. 249`).
- **32-bit `txid`**: ~4 billion txns before wraparound in PostgreSQL (`Book p. 240n | PDF p. 262n`).
- **~1,000 writes/sec**: VoltDB cross-partition throughput ceiling (`Book p. 256 | PDF p. 278`).

---

## 9. 5-Minute Pre-Interview Walkthrough Diagram

```mermaid
flowchart LR
    T["Transaction = Atomic + Isolated"] --> RC["RC: No Dirty Read/Write"]
    RC --> SI["SI (MVCC): No Read Skew"]
    SI --> LU["Lost Update? (Same Row)"]
    LU --> WS["Write Skew / Phantom? (Diff Rows / Missing Rows)"]
    WS --> SER["Serializability"]
    SER --> S1["Serial Exec: RAM + 1-Partition"]
    SER --> S2["2PL (SS2PL): Pessimistic Locks"]
    SER --> S3["SSI: Optimistic MVCC + Tripwires"]
```

**Diagram Explanation:** Walk up the ladder in any system-design answer: name the **exact anomaly** threatened by concurrency (dirty read/write → read skew → lost update → write skew/phantom), note any **vendor trap** (MySQL RR, Oracle serializable), then match the fix (**constraint / atomic op / serial execution / 2PL / SSI**) to the workload's contention, latency, and partitioning profile.

---

## 10. Quick Links to Deep-Dive Files

- [README.md](README.md) — Chapter map & PDF notes
- [01-Concept-of-a-Transaction.md](01-Concept-of-a-Transaction.md) — ACID, BASE, single vs. multi-object, retry pitfalls
- [02-Weak-Isolation-Levels.md](02-Weak-Isolation-Levels.md) — RC, SI/MVCC, lost updates, write skew, phantoms
- [03-Serializability.md](03-Serializability.md) — Serial execution, 2PL/SS2PL, SSI
- [04-Tradeoffs-and-Comparisons.md](04-Tradeoffs-and-Comparisons.md) — Full matrices & selection flowchart
- [05-Interview-Questions.md](05-Interview-Questions.md) — 35 Q&As with full reasoning
