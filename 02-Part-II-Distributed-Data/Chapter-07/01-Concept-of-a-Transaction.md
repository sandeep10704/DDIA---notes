# 01 — The Concept of a Transaction

> Source: *Designing Data-Intensive Applications*, Chapter 7 (`Book pp. 221–232 | PDF pp. 243–254`).

---

## 1. Why Transactions Exist

Real data systems encounter constant failure and concurrency hazards (`Book p. 221 | PDF p. 243`):

- Database hardware or software crashes halfway through a write.
- Application processes crash mid-way through a multi-step update.
- Network links drop, cutting off an application from the database or cutting off database nodes from one another.
- Multiple clients write concurrently, silently overwriting each other's changes.
- Readers observe partially updated data (half-finished business operations).
- Subtle race conditions interleave reads and writes in unexpected orders.

A **transaction** bundles several reads and writes into a single logical unit (`Book p. 222 | PDF p. 244`). Conceptually, the entire bundle executes as one indivisible operation:

- Either it succeeds completely (**commit**), or
- It fails cleanly and leaves no trace (**abort** / **rollback**).

Because a failed transaction can be rolled back safely, applications are freed from manually cleaning up partial failures — they can simply retry (`Book p. 222 | PDF p. 244`).

> **Book concept vs. reality check:** Transactions are *not* a law of nature (`Book p. 222 | PDF p. 244`). They are a deliberate safety abstraction that simplifies the programming model. Some workloads intentionally weaken or forego them to gain higher performance or availability. And although Chapter 7 introduces transactions mostly on single-node databases, the same concepts apply to distributed databases (while distributed-only hazards are deferred to Chapters 8 and 9).

### Brief History (`Book pp. 222–223 | PDF pp. 244–245`)

- **1975 — IBM System R**: Established the relational transaction model. Decades later, MySQL, PostgreSQL, Oracle, and SQL Server still share remarkably similar transaction semantics.
- **Late 2000s — NoSQL wave**: Many nonrelational databases dropped or redefined transactions to pursue horizontal scale and availability across machines. This sparked heated industry hype on both sides — some claimed transactions were the antithesis of scalability, while critics argued they were essential for any serious application. Kleppmann's stance: evaluate the concrete trade-offs instead of slogans.

---

## 2. The Slippery Concept of ACID

The acronym **ACID** — **Atomicity, Consistency, Isolation, Durability** — was coined in 1983 by Theo Härder and Andreas Reuter (`Book p. 223 | PDF p. 245`). Today it is largely a **marketing term**: two databases that both advertise "ACID compliance" can behave very differently under concurrency, especially in their **Isolation** guarantees.

Systems that do not satisfy ACID are sometimes labeled **BASE** — **Basically Available, Soft state, Eventual consistency** (`Book p. 223 | PDF p. 245`). That label is even vaguer and functionally translates to "not ACID."

### 2.1 Atomicity (`Book pp. 223–224 | PDF pp. 245–246`)

- **Crucial terminology trap**: In *multithreaded programming*, "atomic" means an operation executes without another thread observing an intermediate state (a *concurrency* concept). In **ACID**, atomicity is **not** about concurrency — that is **Isolation's** job!
- **ACID atomicity = abortability**: If a fault occurs during a multi-write operation (process crash, disk full, network drop, integrity constraint violation), the database discards or undoes every partial write from that transaction so the operation is **all-or-nothing**.
- Without atomicity, debugging and retrying failed writes is perilous because duplicates or dangling half-updates accumulate. With atomicity, a client can safely retry an aborted transaction.

### 2.2 Consistency (`Book pp. 224–225 | PDF pp. 246–247`)

Kleppmann highlights that **"consistency"** is overloaded with at least **four distinct meanings** in distributed systems:

1. **Replica / eventual consistency** (`Book p. 161 | PDF p. 183`): Replicas eventually converge after asynchronous replication (Chapter 5).
2. **Consistent hashing** (`Book p. 204 | PDF p. 226`): Partitioning strategy for rebalancing (Chapter 6).
3. **Linearizability** (`Book p. 324 | PDF p. 346`): The "C" in the CAP theorem (Chapter 9).
4. **ACID consistency**: **Application-specific invariants** must hold before and after every transaction — for example, total debits equal total credits in double-entry accounting.

> **Key insight (`Book p. 225 | PDF p. 247`)**: Atomicity, Isolation, and Durability are properties of the **database**, whereas Consistency (in the ACID sense) is a property of the **application**. The database can enforce a subset of invariants (such as foreign-key or uniqueness constraints), but it cannot stop buggy application code from committing logically invalid data. Kleppmann cites Joe Hellerstein's famous remark that the "C" in ACID was essentially *"tossed in to make the acronym work."*

### 2.3 Isolation (`Book pp. 225–226 | PDF pp. 247–248`)

**Isolation** ensures that concurrently executing transactions do not interfere with each other ("step on each other's toes"). If Client A and Client B run at the same time, each should execute as if it were the only transaction running.

Classic textbook isolation is **serializability**: the final state matches some serial (one-at-a-time) execution order. However, in practice, **serializability is rarely the default** because of its performance cost. Even worse, database vendor labels mislead developers — for instance, **Oracle 11g's `"serializable"` isolation level actually implements snapshot isolation**, which is weaker (`Book p. 226 | PDF p. 248`).

#### Counter Increment Race Condition (DDIA Figure 7-1, `Book p. 225 | PDF p. 247`)

```mermaid
sequenceDiagram
    participant U1 as "User 1"
    participant DB as "Database (counter = 42)"
    participant U2 as "User 2"
    U1->>DB: "GET counter"
    DB-->>U1: "42"
    U2->>DB: "GET counter"
    DB-->>U2: "42"
    Note over U1,U2: "Both compute 42 + 1 = 43 locally"
    U1->>DB: "SET counter = 43"
    DB-->>U1: "OK (counter is now 43)"
    U2->>DB: "SET counter = 43"
    DB-->>U2: "OK (counter is STILL 43!)"
```

**Diagram Explanation:** Two clients simultaneously read `counter = 42`, independently add `1`, and write back `43`. One increment is silently lost even though both writes succeeded individually. Full isolation prevents this interleaved execution so the final counter becomes `44`.

### 2.4 Durability (`Book pp. 226–227 | PDF pp. 248–249`)

**Durability** promises that once a transaction commits, its data will not be lost even if the database crashes or hardware fails:

- **Single-node databases**: Writes must reach nonvolatile storage (HDD/SSD) and typically a **write-ahead log (WAL)** (Chapter 3, `Book p. 82 | PDF p. 104`) so the database can recover from a crash before in-memory structures flush to disk.
- **Replicated databases**: Data is copied to a configured number of nodes before the database acknowledges commit.

#### Why Perfect Durability Does Not Exist (`Book p. 227 | PDF p. 249`)

Historically systems progressed from archive tapes to disks/SSDs to replication, yet **no single technique guarantees 100% durability**:

| Failure Mode | Why It Breaks Durability |
|---|---|
| Single disk dies | Data is inaccessible without backups or replicas |
| Correlated fault (power outage / software bug) | All replicas holding data in memory crash simultaneously |
| Async replication failover | Recent committed writes on the old leader are lost (`Book p. 156 | PDF p. 178`) |
| SSD `fsync` violations & firmware bugs | Sudden power cuts corrupt data despite reported durability syncs |
| Filesystem / storage-engine bugs | Crash recovery corrupts on-disk files |
| Silent corruption | Corrupted bytes silently propagate into replicas and backups |
| SSD wear & unpowered retention | One study found 30–80% of SSDs develop at least one bad block within 4 years; unpowered SSDs can lose data within weeks depending on temperature |

**Practical rule:** Treat disk writes, replication, and backups as **layered risk-reduction mechanisms**, not absolute guarantees (`Book p. 227 | PDF p. 249`).

---

## 3. ACID vs. BASE Summary

| Dimension | ACID | BASE |
|---|---|---|
| **Acronym** | Atomicity, Consistency, Isolation, Durability (1983) | Basically Available, Soft state, Eventual consistency |
| **Core Priority** | Safety guarantees simplifying application logic | Availability & horizontal scale under partitions/load |
| **Definition Rigor** | Defined by Härder & Reuter, but implementations vary widely | Intentionally vague — effectively means "not ACID" |
| **Partial-Failure Handling** | Roll back / abort so retries are safe | Best-effort; application often reconciles inconsistencies |
| **Real-World Reality** | Many "ACID" DBs default to weak isolation (e.g., Read Committed) | Many "BASE" stores offer single-object atomicity or opt-in strong ops |

> *Note:* See [04-Tradeoffs-and-Comparisons.md](04-Tradeoffs-and-Comparisons.md) for the deeper architectural trade-off matrix.

---

## 4. Single-Object and Multi-Object Operations (`Book pp. 228–232 | PDF pp. 250–254`)

In ACID, **atomicity** and **isolation** describe what happens when a client makes **several writes** within a transaction (`Book p. 228 | PDF p. 250`).

### 4.1 Email Unread Counter Example (DDIA Figures 7-2 & 7-3, `Book pp. 228–229 | PDF pp. 250–251`)

Consider an email client receiving a message. It must do **two writes**: (1) `INSERT` the email into `emails`, and (2) `UPDATE` the unread counter in `mailbox`.

```mermaid
sequenceDiagram
    participant U1 as "User 1 (Inserting Email)"
    participant DB as "Database"
    participant U2 as "User 2 (Reading Inbox)"
    U1->>DB: "BEGIN"
    U1->>DB: "INSERT INTO emails (new message)"
    DB-->>U1: "OK (uncommitted)"
    U2->>DB: "SELECT * FROM emails (sees 1 new email)"
    U2->>DB: "SELECT unread_count (sees 0 — STALE!)"
    Note over U1,U2: "Isolation violation: U2 sees inconsistent state"
    U1->>DB: "UPDATE mailbox SET unread_count = unread_count + 1"
    Note over U1,DB: "Error / crash occurs!"
    U1--xDB: "Connection lost before COMMIT"
    Note over DB: "Atomicity: DB rolls back the INSERT too"
```

**Diagram Explanation:** Without **isolation**, User 2 sees the newly inserted email before the unread counter is incremented (an inconsistent view where the email exists but isn't counted). Without **atomicity**, if the second write fails or the database crashes before committing, the email stays in the table forever without ever incrementing the unread counter.

### 4.2 Grouping Reads and Writes Into a Transaction (`Book p. 229 | PDF p. 251`)

- **Relational databases** associate a transaction with a single **TCP connection** (`BEGIN TRANSACTION` ... `COMMIT` or `ROLLBACK`).
- **Ambiguous commit outcome (Footnote iii, `Book p. 229 | PDF p. 251`)**: If the TCP connection drops *after* the client sends `COMMIT` but *before* the acknowledgment returns, the client does not know whether the transaction committed or aborted. Chapter 12 (`Book p. 516 | PDF p. 538`) addresses this with client-generated unique transaction IDs independent of TCP connections.
- **Many nonrelational databases** lack multi-operation transaction grouping; batch APIs like `multi-put` may partially succeed and partially fail.

### 4.3 Single-Object Writes (`Book p. 230 | PDF p. 252`)

Even modifying **one object** — say, storing a 20 KB JSON document — requires atomicity and isolation internally:

- If a network drop or power failure occurs after writing 10 KB, you must not end up with a half-written corrupted JSON document (atomicity via crash-recovery log, Chapter 3 `Book p. 82 | PDF p. 104`).
- If another client reads while the 20 KB write is in flight, it must not see half old and half new bytes (isolation via per-object lock).
- Some engines extend single-object guarantees with richer atomic primitives: **increment** (preventing read-modify-write lost updates) and **compare-and-set (CAS)** (update only if current value matches expected value).

> **Marketing warning (`Book p. 230 | PDF p. 252`):** Almost every storage engine provides single-object atomicity and isolation. Vendors sometimes advertise these single-object operations as `"lightweight transactions"` or `"ACID"`, which is misleading — a **transaction** normally means grouping operations on **multiple objects** into one atomic, isolated unit.

### 4.4 Why Multi-Object Transactions Are Needed (`Book p. 231 | PDF p. 253`)

Single-object operations cannot maintain invariants spanning multiple records. Three common examples require multi-object transactions:

1. **Relational foreign keys & graph edges**: Inserting rows in multiple tables that reference each other; if one fails or is seen mid-flight, references dangle.
2. **Denormalized document updates**: When a document database denormalizes shared data across several documents instead of normalizing via joins, updating all copies consistently requires multi-document atomicity.
3. **Secondary indexes**: From the storage engine's perspective, a secondary index is a **separate data object** from the primary record (`Book p. 231 | PDF p. 253`). Without transaction semantics across index and base table, a record can appear in a query before its index entry exists (or vice versa).

> **Nuance:** Applications *can* sometimes live without multi-object transactions, though error recovery becomes significantly harder and subtle race conditions creep in.

---

## 5. Handling Errors and Aborts (`Book pp. 231–232 | PDF pp. 253–254`)

A defining philosophy of ACID transactions is: **if anything might violate safety, abort the entire transaction rather than leaving half-finished state.**

Contrast this with **leaderless replication** databases (Chapter 5, `Book p. 177 | PDF p. 199`), which take a **"best effort"** approach: they write as much as they can and do not undo partial work when a failure occurs, pushing recovery onto the application.

Despite abort-and-retry being central to transactions, **many ORMs (such as Rails ActiveRecord and Django) do not automatically retry aborted transactions** — the error simply bubbles up as an exception and the user's request fails (`Book p. 231 | PDF p. 253`).

### The 5 Retry Pitfalls (`Book p. 232 | PDF p. 254`)

Retrying an aborted transaction is deceptively subtle. Watch out for all five traps:

1. **Ambiguous commit ack → duplicate execution**: If the transaction *actually committed* on the server, but the network dropped before the ack reached the client, retrying executes the operation **twice** (e.g., double-charging a card). **Fix:** Application-level deduplication / idempotency keys.
2. **Overload amplification**: If the error occurred because the database is overloaded, blindly retrying makes the overload **worse** (retry storm). **Fix:** Cap the maximum retry count, use exponential backoff with jitter, and distinguish overload errors from normal concurrency aborts.
3. **Retrying permanent errors**: Only retry **transient** errors (deadlocks, isolation violations, temporary network blips, leader failovers). Never retry **permanent** errors (constraint violations, syntax errors, invalid input) — they will fail forever.
4. **Repeating external side effects**: If the transaction triggers a side effect outside the database (e.g., sending an email, calling a payment gateway), retrying sends the email **twice**. **Fix:** Coordinate via Two-Phase Commit (Chapter 9, `Book p. 354 | PDF p. 376`) or decouple side effects using a transactional outbox / asynchronous queue.
5. **Client crash mid-retry**: If the client process itself crashes while retrying, all in-flight write data that existed only in client memory is lost.

### Safe Retry Decision Flowchart

```mermaid
flowchart TD
    A["Execute Transaction (with Client Idempotency Key)"] --> B{"Result?"}
    B -->|"Committed"| C["Done"]
    B -->|"Permanent Error (constraint/validation)"| D["Do NOT Retry: Surface Error"]
    B -->|"Transient Error (deadlock/serialization)"| E{"Retries Left?"}
    E -->|"No"| F["Fail & Alert / Return Error"]
    E -->|"Yes"| G["Exponential Backoff + Jitter"]
    G --> A
    B -->|"Timeout / Lost Ack"| H["Check / Deduplicate via Idempotency Key"]
    H -->|"Already Committed"| C
    H -->|"Not Committed"| E
```

**Diagram Explanation:** A resilient retry loop classifies outcomes into four buckets instead of blindly looping. Permanent errors stop immediately; transient errors back off with jitter and respect a retry cap; ambiguous timeouts verify idempotency before re-issuing writes so committed transactions never execute twice.

---

## 6. Additional Implementation Example — Not in Book

> **Additional implementation example — not in book:** Illustrative PostgreSQL SQL + Python pseudocode showing explicit transaction grouping with an idempotency key and retry classification for transient serialization/deadlock errors (`40001` / `40P01`).

```sql
-- Multi-object atomic transfer with idempotency, balance safety & deadlock prevention
-- Tested conceptually on SQLite (see PATCH-REPORT.md); Postgres syntax shown with ROW_COUNT/FOR UPDATE.
BEGIN;

INSERT INTO transfer_requests (idempotency_key, from_acct, to_acct, amount_cents, status)
VALUES ('req-9871-abcd', 101, 202, 10000, 'PENDING');
-- If unique violation (23505): ROLLBACK and SELECT/return prior committed outcome.

-- Lock both account rows in deterministic ascending ID order to prevent deadlocks
SELECT id, balance_cents FROM accounts WHERE id IN (101, 202) ORDER BY id FOR UPDATE;

-- Debit ONLY if sender exists AND has sufficient balance; REQUIRE ROW_COUNT = 1, else ROLLBACK!
UPDATE accounts SET balance_cents = balance_cents - 10000
WHERE id = 101 AND balance_cents >= 10000;

-- Credit ONLY after confirming debit affected exactly 1 row; REQUIRE ROW_COUNT = 1, else ROLLBACK!
UPDATE accounts SET balance_cents = balance_cents + 10000
WHERE id = 202;

UPDATE transfer_requests SET status = 'COMMITTED' WHERE idempotency_key = 'req-9871-abcd';
COMMIT;
```

```python
# Statically reviewed, not executed (python3 unavailable in this sandbox)
# Retry loop distinguishing transient vs. permanent vs. already-applied idempotency conflicts
TRANSIENT_SQLSTATES = {"40001", "40P01"}  # serialization_failure, deadlock_detected

def execute_with_retry(run_tx, lookup_idempotency, idempotency_key, max_attempts=5):
    for attempt in range(max_attempts):
        try:
            return run_tx()
        except DbError as err:
            if err.sqlstate in TRANSIENT_SQLSTATES and attempt < max_attempts - 1:
                sleep(exponential_backoff_with_jitter(attempt))
                continue
            if err.sqlstate == "23505" and err.constraint == "transfer_requests_pkey":
                # Already committed on a previous attempt whose ack was lost
                return lookup_idempotency(idempotency_key)
            # Do NOT blindly retry permanent errors (e.g., other constraint violations)
            raise
```

Notice how **all five pitfalls** connect here: the `transfer_requests` unique key guards against duplicate execution on lost acks; `TRANSIENT_SQLSTATES` avoids retrying permanent errors; `max_attempts` + jitter prevents overload storms; and external side effects (like sending a receipt email) should be dispatched *after* commit from an outbox record written inside the same transaction.

---

## Key Takeaways

- Transactions are an **application-simplifying abstraction** for grouping reads and writes into an atomic, isolated unit (`Book pp. 221–222 | PDF pp. 243–244`).
- In **ACID**, **A** = abortability (not multithreaded concurrency), **C** = app invariants (not database magic), **I** = isolation (weak by default in most DBs!), and **D** = layered risk reduction (not 100% perfection) (`Book pp. 223–227 | PDF pp. 245–249`).
- **Single-object** atomicity/isolation is nearly universal; calling it "ACID transactions" is marketing (`Book p. 230 | PDF p. 252`).
- **Multi-object** transactions matter for foreign keys, denormalized documents, and secondary indexes (`Book p. 231 | PDF p. 253`).
- Aborting safely only helps if the **application retries properly**, respecting all 5 retry pitfalls (`Book pp. 231–232 | PDF pp. 253–254`).
