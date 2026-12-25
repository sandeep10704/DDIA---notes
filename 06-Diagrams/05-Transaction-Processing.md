# 05 — Transaction Processing

> Visual reference for concurrency anomalies and isolation mechanisms: dirty read, dirty write, read skew, MVCC visibility, lost update, write skew (doctor-on-call), 2PL deadlock, and SSI stale-read / write-after-read tripwires.
> Source convention: **`Book p. X | PDF p. Y`** (`PDF page = Book page + 22`).

---

## 1. Dirty Read Anomaly

**Reference:** `Book pp. 234–235 | PDF pp. 256–257` (Ch. 7, Fig. 7-4)

```mermaid
sequenceDiagram
    participant U1 as User 1 (Tx1)
    participant DB as Database (x = 2)
    participant U2 as User 2 (Tx2)

    U1->>DB: BEGIN; UPDATE x = 3 (Uncommitted)
    U2->>DB: SELECT x
    DB-->>U2: Returns 3 (DIRTY READ!)
    U1->>DB: ROLLBACK (Abort!)
    Note over DB: x reverts to 2, but U2 acted on phantom 3
```

### Step-by-Step Explanation
1. `Tx1` updates `x` from `2` to `3` but has **not committed yet**.
2. `Tx2` reads `x` and receives the uncommitted value `3`.
3. `Tx1` rolls back, leaving `x = 2` in the database—yet `Tx2` already saw (and may have acted on) a value that never officially existed.
4. **Prevention:** **Read Committed** stores both the old committed value and the new uncommitted value; readers always see the old committed value until `Tx1` commits.

**Key Takeaway:** Preventing dirty reads ensures transactions only ever see data that has been durably committed—never half-finished writes or aborted updates.
- Chapter link: [Chapter 7 — Weak Isolation Levels](../02-Part-II-Distributed-Data/Chapter-07/02-Weak-Isolation-Levels.md)

---

## 2. Dirty Write Anomaly (Used Car Sales)

**Reference:** `Book pp. 235–236 | PDF pp. 257–258` (Ch. 7, Fig. 7-5)

```mermaid
sequenceDiagram
    participant A as Alice (Tx1)
    participant DB as DB (listings + invoices)
    participant B as Bob (Tx2)

    A->>DB: UPDATE listings SET buyer = Alice
    B->>DB: UPDATE listings SET buyer = Bob (Overwrites uncommitted!)
    B->>DB: UPDATE invoices SET recipient = Bob
    B->>DB: COMMIT
    A->>DB: UPDATE invoices SET recipient = Alice
    A->>DB: COMMIT
    Note over DB: Result: listings=Bob, invoices=Alice!
```

### Step-by-Step Explanation
1. Both Alice and Bob try to buy the same car, each updating two tables: `listings` and `invoices`.
2. Without write locks, Bob overwrites Alice's *uncommitted* write on `listings`, then commits both tables.
3. Alice's later update overwrites `invoices`, leaving the database permanently inconsistent: Bob owns the car while Alice gets the invoice.
4. **Prevention:** **Read Committed** acquires **row-level write locks** held until commit/abort, serializing conflicting writes to the same row.

**Key Takeaway:** Preventing dirty writes guarantees a transaction never overwrites another transaction's uncommitted write, preserving multi-table consistency against interleaved writes.
- Chapter link: [Chapter 7 — Weak Isolation Levels](../02-Part-II-Distributed-Data/Chapter-07/02-Weak-Isolation-Levels.md)

---

## 3. Read Skew (Nonrepeatable Read)

**Reference:** `Book pp. 237–238 | PDF pp. 259–260` (Ch. 7, Fig. 7-6)

```mermaid
sequenceDiagram
    participant Alice as Alice (Tx1: Read Balance)
    participant DB as DB (Acct1=500, Acct2=500)
    participant Transfer as Tx2: Transfer $100

    Alice->>DB: SELECT balance FROM Acct1
    DB-->>Alice: $500
    Transfer->>DB: BEGIN; UPDATE Acct1 = $600; UPDATE Acct2 = $400; COMMIT
    Alice->>DB: SELECT balance FROM Acct2
    DB-->>Alice: $400 (Acct2 reflects Tx2, Acct1 did not!)
    Note over Alice: Sees $500 + $400 = $900 instead of $1,000!
```

### Step-by-Step Explanation
1. Alice starts with `$500` in `Acct1` and `$500` in `Acct2` (`$1,000` total).
2. She reads `Acct1` (`$500`), *before* the transfer commits. Meanwhile `Tx2` transfers `$100` from `Acct2` (`$400`) to `Acct1` (`$600`) and commits.
3. Alice reads `Acct2` (`$400`) *after* the commit, concluding she has `$500 + $400 = $900`—money temporarily vanished!
4. Read Committed was technically satisfied (every read saw committed data), making this dangerous for **backups** and **long-running analytics**.

**Key Takeaway:** Read Committed cannot guarantee a consistent point-in-time view across multiple reads; **Snapshot Isolation** solves read skew so every transaction reads from one consistent snapshot.
- Chapter link: [Chapter 7 — Weak Isolation Levels](../02-Part-II-Distributed-Data/Chapter-07/02-Weak-Isolation-Levels.md)

---

## 4. MVCC Row Versions & Visibility Rules

**Reference:** `Book pp. 239–241 | PDF pp. 261–263` (Ch. 7, Fig. 7-7)

```mermaid
flowchart LR
    subgraph TABLE["PostgreSQL-Style MVCC Rows (accounts, Acct 2)"]
        direction TB
        V1["Row v1: balance = $500\ncreated_by = 1 | deleted_by = 13"]
        V2["Row v2: balance = $400\ncreated_by = 13 | deleted_by = NULL"]
    end

    TX12["Reader txid = 12\n(Snapshot taken before txid 13)"]
    TX15["Reader txid = 15\n(Snapshot taken after txid 13 committed)"]

    TX12 -->|"VISIBLE: created(1) committed,\ndeleted(13) > 12"| V1
    TX12 -.->|"HIDDEN: created(13) > 12"| V2
    TX15 -.->|"HIDDEN: deleted(13) committed"| V1
    TX15 -->|"VISIBLE: created(13) committed,\nnot deleted"| V2
```

### Step-by-Step Explanation
1. Each transaction receives a monotonically increasing **`txid`**. Updates never overwrite rows in place; instead, the old row is marked with `deleted_by = txid` and a new row is appended with `created_by = txid`.
2. **Two visibility rules:** A row version is visible to reader `T` if and only if:
   - The creator (`created_by`) had already **committed** when `T` started.
   - The row is **not deleted**, or its deleter (`deleted_by`) had not committed when `T` started.
3. Readers never block writers, and writers never block readers. Background garbage collection (vacuum) removes old row versions no longer needed by any active snapshot.

**Key Takeaway:** Multi-Version Concurrency Control (MVCC) delivers Snapshot Isolation cheaply by keeping multiple timestamped versions of each object rather than locking readers.
- Chapter link: [Chapter 7 — Weak Isolation Levels](../02-Part-II-Distributed-Data/Chapter-07/02-Weak-Isolation-Levels.md)

---

## 5. Lost Update Anomaly

**Reference:** `Book pp. 225, 242–245 | PDF pp. 247, 264–267` (Ch. 7, Fig. 7-1)

```mermaid
sequenceDiagram
    participant C1 as Client 1 (Read-Modify-Write)
    participant DB as Database (counter = 42)
    participant C2 as Client 2 (Read-Modify-Write)

    C1->>DB: SELECT counter
    DB-->>C1: 42
    C2->>DB: SELECT counter
    DB-->>C2: 42
    C1->>DB: UPDATE counter = 43; COMMIT
    C2->>DB: UPDATE counter = 43; COMMIT
    Note over DB: Expected 44, got 43! C1's increment was LOST.
```

### Step-by-Step Explanation
1. Both clients execute a **read-modify-write** cycle concurrently, both reading `42`.
2. `Client 1` computes `42 + 1 = 43` and commits.
3. `Client 2` independently computes `42 + 1 = 43` and commits, silently clobbering `Client 1`'s update.
4. Note that Read Committed does **not** stop this because `Client 2`'s write happened *after* `Client 1` committed!
5. **Defenses:** Atomic writes (`UPDATE ... SET c = c + 1`), explicit locking (`SELECT ... FOR UPDATE`), Compare-and-Set (`WHERE value = 42`), or automatic lost-update detection (PostgreSQL Repeatable Read, Oracle Serializable).

**Key Takeaway:** Whenever two transactions read the same object, modify it based on what they read, and write it back, use **atomic operations**, **locks**, or **CAS** to prevent lost updates.
- Chapter link: [Chapter 7 — Weak Isolation Levels](../02-Part-II-Distributed-Data/Chapter-07/02-Weak-Isolation-Levels.md)

---

## 6. Write Skew (Doctor On-Call Example)

**Reference:** `Book pp. 246–248 | PDF pp. 268–270` (Ch. 7, Fig. 7-8)

```mermaid
sequenceDiagram
    participant Alice as Alice (Tx1)
    participant DB as DB (on_call: Alice=true, Bob=true)
    participant Bob as Bob (Tx2)

    Note over DB: Invariant: at least 1 doctor on call
    Alice->>DB: BEGIN (Snapshot); SELECT COUNT(*) WHERE on_call=true
    DB-->>Alice: 2
    Bob->>DB: BEGIN (Snapshot); SELECT COUNT(*) WHERE on_call=true
    DB-->>Bob: 2
    Alice->>DB: UPDATE doctors SET on_call=false WHERE name=Alice
    Bob->>DB: UPDATE doctors SET on_call=false WHERE name=Bob
    Alice->>DB: COMMIT
    Bob->>DB: COMMIT
    Note over DB: ZERO doctors on call! Both passed under Snapshot Isolation.
```

### Step-by-Step Explanation
1. Both Alice and Bob are on call; hospital policy requires at least one doctor on call at all times.
2. Both start Snapshot Isolation transactions concurrently, read `count = 2`, and decide it is safe to go off call.
3. Because Alice updates *Alice's row* and Bob updates *Bob's row* (two **disjoint** objects), Snapshot Isolation detects **no write-write conflict** and lets both commit—violating the invariant!
4. **Prevention:** Use `SELECT ... FOR UPDATE` on all checked rows (when rows exist), materialize conflict rows (for phantoms), or upgrade to **Serializability (2PL / SSI)**.

**Key Takeaway:** Write skew is a generalization of lost update across *different* rows: two transactions read the same premise, update disjoint objects, and jointly break an invariant.
- Chapter link: [Chapter 7 — Weak Isolation Levels](../02-Part-II-Distributed-Data/Chapter-07/02-Weak-Isolation-Levels.md)

---

## 7. Two-Phase Locking (2PL) Deadlock Cycle

**Reference:** `Book pp. 257–258 | PDF pp. 279–280` (Ch. 7, Two-Phase Locking)

```mermaid
flowchart LR
    Tx1["Transaction T1\nHolds: Lock(Row A)\nWaits for: Lock(Row B)"]
    Tx2["Transaction T2\nHolds: Lock(Row B)\nWaits for: Lock(Row A)"]

    Tx1 -->|"Blocked waiting for"| Tx2
    Tx2 -->|"Blocked waiting for"| Tx1
    DET["Deadlock Detector\n(Detects Cycle -> Aborts T2\nSo T1 Proceeds)"]
    DET -.->|"Abort + Rollback"| Tx2
```

### Step-by-Step Explanation
1. Under **2PL**, readers acquire *shared locks* and writers acquire *exclusive locks*, blocking readers and writers alike. Locks are held until the transaction finishes (**expanding** then **shrinking** phase).
2. `T1` locks Row A and then asks for Row B; simultaneously `T2` locks Row B and asks for Row A.
3. Neither transaction can ever progress—a **deadlock cycle** forms in the waits-for graph.
4. The database's deadlock detector breaks the cycle by **aborting** one victim transaction (`T2`), which must be retried by the application.

**Key Takeaway:** 2PL guarantees strong serializability but suffers from unpredictable tail latency, lower throughput (readers block writers), and frequent deadlock aborts under contention.
- Chapter link: [Chapter 7 — Serializability](../02-Part-II-Distributed-Data/Chapter-07/03-Serializability.md)

---

## 8. Serializable Snapshot Isolation (SSI) Tripwires

**Reference:** `Book pp. 261–266 | PDF pp. 283–288` (Ch. 7, Fig. 7-10 & Fig. 7-11)

```mermaid
flowchart TB
    subgraph CASE1["Case 1: Detecting Stale MVCC Reads (Fig. 7-10)"]
        direction LR
        C1_T1["T1 reads old row\n(ignoring uncommitted T2 write)"] --> C1_T2["T2 commits write\nto that row"]
        C1_T2 --> C1_C1["T1 later tries to COMMIT\n(after modifying DB)"]
        C1_C1 --> C1_X["ABORT T1!\n(Premise was stale)"]
    end

    subgraph CASE2["Case 2: Detecting Writes Affecting Prior Reads (Fig. 7-11)"]
        direction LR
        C2_T1["T1 scans range\n(on_call=true, SIREAD lock)"] --> C2_T2["T2 writes matching row\n& notifies T1"]
        C2_T2 --> C2_C2["T2 commits"]
        C2_C2 --> C2_C1["T1 tries to COMMIT"]
        C2_C1 --> C2_X["ABORT T1!\n(Write-after-read conflict)"]
    end
```

### Step-by-Step Explanation
1. **Optimistic approach:** Unlike 2PL, SSI executes transactions without blocking reads against writes, built directly atop MVCC Snapshot Isolation.
2. **Case 1 — Stale MVCC read (Fig. 7-10):** When `T1` starts, it skips an uncommitted change from `T2`. When `T1` later tries to commit a write, the DB checks whether `T2` has committed in the meantime—if so, `T1` acted on an outdated premise and **aborts**.
3. **Case 2 — Write affecting a prior read (Fig. 7-11):** When `T1` scans a query predicate (`WHERE on_call = true`), SSI leaves a lightweight non-blocking **`SIREAD` lock** (index-range lock) recording that `T1` read it. If `T2` modifies a row matching that range and commits before `T1` commits, `T1` is aborted when it tries to commit.
4. **Read-only bonus:** Pure read-only transactions that never write do not break serializability under SSI and never need to be aborted.

**Key Takeaway:** SSI achieves *full serializability* with minimal overhead by replacing blocking locks with two lightweight optimistic tripwires on top of MVCC.
- Chapter link: [Chapter 7 — Serializability](../02-Part-II-Distributed-Data/Chapter-07/03-Serializability.md)
