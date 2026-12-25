# 05 — Interview Questions (Chapter 7: Transactions)

> Comprehensive question bank derived from *Designing Data-Intensive Applications*, Chapter 7 (`Book pp. 221–267 | PDF pp. 243–289`). Every question includes detailed reasoning, common traps, and exact page citations.

---

## Part A — Beginner Questions (1–10)

### B1. What problem does a database transaction solve?
**Answer:** A transaction groups multiple reads and writes into a single logical unit that conceptually succeeds completely (**commit**) or fails cleanly with no lasting effect (**abort/rollback**) (`Book p. 222 | PDF p. 244`). It frees application developers from writing brittle recovery logic for partial failures — such as crashes mid-write, dropped network connections, concurrent overwrites, or readers seeing half-finished state (`Book p. 221 | PDF p. 243`). When a transaction aborts, the application can safely retry the whole unit.

### B2. How does "Atomicity" in ACID differ from "atomic" in multithreaded programming?
**Answer:** In multithreaded programming, *atomic* describes **concurrency** — ensuring no other thread observes an intermediate state of an operation. In **ACID**, that concurrency property is **Isolation**, *not* Atomicity (`Book pp. 223–224 | PDF pp. 245–246`). ACID Atomicity means **abortability**: if any step fails, the database undoes all partial writes from the transaction so it behaves as all-or-nothing.

### B3. Why is the "C" (Consistency) in ACID often criticized?
**Answer:** First, "consistency" is heavily overloaded across distributed systems — it can mean eventual/replica consistency (Ch 5), consistent hashing (Ch 6), linearizability/CAP (Ch 9), or ACID invariants (`Book pp. 224–225 | PDF pp. 246–247`). Second, ACID consistency refers to **application-specific invariants** (e.g., debits equal credits). While A, I, and D are database properties, C is fundamentally an **application** responsibility — the database can enforce only narrow checks like foreign-key or uniqueness constraints. Joe Hellerstein remarked that "C" was added mostly to make the acronym work.

### B4. Does "Durability" guarantee a committed write can never be lost?
**Answer:** No — **perfect durability does not exist** (`Book pp. 226–227 | PDF pp. 248–249`). Single-node WAL + disk fails if the disk dies; replication can lose writes on asynchronous failover or correlated faults (power outage, software bug); SSDs can violate `fsync` on sudden power loss, develop bad blocks (30–80% within 4 years in cited studies), or lose unpowered data in weeks; and silent corruption spreads to replicas and backups. Combine disk writes, replication, and backups as layered risk reduction.

### B5. What is BASE, and how does it compare to ACID?
**Answer:** BASE stands for **Basically Available, Soft state, Eventual consistency** (`Book p. 223 | PDF p. 245`). It was popularized by NoSQL systems that weakened or dropped traditional ACID guarantees for availability and scale. In practice, Kleppmann calls BASE even vaguer than ACID — essentially shorthand for *"not ACID."*

### B6. What is the difference between a dirty read and a dirty write?
**Answer:** A **dirty read** occurs when Transaction B reads uncommitted data written by Transaction A (which might later abort or still be mid-update) (`Book pp. 234–235 | PDF pp. 256–257`). A **dirty write** occurs when Transaction B overwrites uncommitted data written by Transaction A — for example, leaving Bob as buyer in `listings` while Alice receives the bill in `invoices` (`Book pp. 235–236 | PDF pp. 257–258`). **Read Committed** prevents both.

### B7. Why is Read Committed insufficient for database backups and analytic queries?
**Answer:** Read Committed permits **read skew (nonrepeatable reads)**: a single query or transaction can read row A before a concurrent commit and row B after it (`Book pp. 237–238 | PDF pp. 259–260`). For a user viewing two bank accounts ($500 + $400 = $900 instead of $1,000), refreshing fixes it. For a **backup**, mixing old and new data across a multi-hour copy makes the inconsistency **permanent** upon restore; for **analytics**, aggregates produce nonsensical figures across mismatched points in time.

### B8. If almost every NoSQL database offers single-object atomicity and isolation, why do we still need multi-object transactions?
**Answer:** Single-object guarantees protect an individual JSON document or row from half-written corruption (`Book p. 230 | PDF p. 252`), but they cannot coordinate invariants across **multiple objects** (`Book p. 231 | PDF p. 253`). You still need multi-object transactions for: (1) foreign-key / graph-edge integrity across tables, (2) keeping denormalized copies synchronized across documents, and (3) updating **secondary indexes** (which are separate data objects internally).

### B9. What are the two classic ways to implement Read Committed?
**Answer:** **Dirty writes** are prevented with **row-level write locks** held until commit/abort (`Book p. 236 | PDF p. 258`). **Dirty reads** are *usually* prevented **without read locks** (since a long write would block all readers) by keeping **two values** per modified row: the old committed value (served to concurrent readers) and the new uncommitted value (promoted on commit). *(Exceptions like IBM DB2 and SQL Server with `read_committed_snapshot = off` use locks for reads too.)*

### B10. What does "MVCC" stand for, and what is its golden performance principle?
**Answer:** **Multi-Version Concurrency Control** (`Book p. 239 | PDF p. 261`). Instead of overwriting rows in place, the database retains multiple committed versions of each object side by side so each transaction can see a consistent snapshot as of its start time. Its golden principle is: **readers never block writers, and writers never block readers.**

---

## Part B — Intermediate Questions (11–20)

### I1. Why does Read Committed NOT prevent the concurrent counter-increment lost update?
**Answer:** In the counter race (`Book p. 225, 236 | PDF pp. 247, 258`), both users read `42`. User 1 writes `43` and **commits**. Only *after* User 1 commits does User 2 write `43`. Because User 2 overwrote an *already committed* value, no dirty write occurred — and because both reads returned committed values, no dirty read occurred. Preventing lost updates requires atomic write ops, locking, CAS, or snapshot-level lost-update detection.

### I2. Walk through PostgreSQL-style MVCC visibility rules for a transaction with `txid = 12`.
**Answer:** At start, `txid 12` records all currently in-progress transactions (`Book pp. 240–241 | PDF pp. 262–263`). A row version is visible to `txid 12` **if and only if**:
1. Its `created_by` transaction had **already committed** when `txid 12` started (so ignore in-progress, aborted, and `txid > 12` creators), **AND**
2. It is **not marked deleted** (`deleted_by` is empty), or its `deleted_by` transaction had **not yet committed** when `txid 12` started.

Because an `UPDATE` is a delete + insert, `txid 13` updating Account 2 from `$500` to `$400` marks `$500` as `deleted_by = 13` and creates `$400` with `created_by = 13`. When `txid 12` reads Account 2, `$500` passes both rules and `$400` fails rule 1 — so `txid 12` sees `$500`.

### I3. How do indexes handle multiple row versions in Snapshot Isolation?
**Answer:** There are two main designs (`Book pp. 241–242 | PDF pp. 263–264`):
1. **Index points to all versions:** Index entries reference every version of a key; queries filter out versions invisible to the reader's snapshot, and GC cleans dead entries. PostgreSQL optimizes this by avoiding index updates when new row versions fit on the same heap page.
2. **Append-only / copy-on-write (CoW) B-trees:** Used by CouchDB, Datomic, and LMDB. Pages are never overwritten; each update copies modified pages up to a brand-new root. Unmodified subtrees are shared, and each root IS a consistent snapshot — needing **no `txid` visibility checks** (only background compaction/GC).

### I4. Why can't you trust the isolation level name "Repeatable Read" (or even "Serializable")?
**Answer:** The SQL standard was modeled on 1975 IBM System R *before* Snapshot Isolation existed, so its `repeatable read` definition is ambiguous and lacks SI (`Book p. 242 | PDF p. 264`). Consequently, vendors use conflicting labels:
- **PostgreSQL** and **MySQL/InnoDB** call SI **`repeatable read`** — yet **MySQL does not detect lost updates** (`Book p. 245 | PDF p. 267`).
- **Oracle 11g** calls SI **`serializable`** — it is *not* truly serializable (`Book p. 226 | PDF p. 248`).
- **IBM DB2** uses **`repeatable read`** to mean full **serializability**.

Always verify against the engine's actual docs and test suite (e.g., **Hermitage**).

### I5. Compare atomic write operations vs. explicit locking vs. CAS for preventing lost updates.
**Answer:**
- **Atomic writes** (`SET count = count + 1`) are fastest and lock-free from the app's perspective (implemented via cursor stability or single-threading), but can't express arbitrary multi-step edits like merging wiki text, and ORMs easily bypass them (`Book pp. 243–244 | PDF pp. 265–266`).
- **Explicit locking** (`SELECT ... FOR UPDATE`) handles arbitrary read-decide-write logic, but is error-prone because forgetting a lock on a single code path silently reintroduces the race (`Book p. 244 | PDF p. 266`).
- **Compare-and-set (CAS)** (`UPDATE ... WHERE content = 'old'`) works even without transactions or across HTTP think-time — **but watch out**: if a database allows the `WHERE` clause to read from an old MVCC snapshot, CAS can still lose updates (`Book p. 245 | PDF p. 267`).

### I6. Why do locks and CAS fail in multi-leader and leaderless replicated databases?
**Answer:** Both locking and CAS assume there is a **single up-to-date copy** of the data to check and mutate atomically (`Book p. 246 | PDF p. 268`). In multi-leader and leaderless topologies (Ch 5), writes arrive concurrently and asynchronously on different replicas. Instead of locks/CAS, you must use **siblings with application merge**, **commutative atomic operations / CRDTs** (like Riak 2.0 datatypes), or accept data loss under **Last Write Wins (LWW)** (unfortunately the default in many replicated DBs).

### I7. What is the difference between a lost update and write skew?
**Answer:** In a **lost update**, two transactions read the same object and both write back to **that same object**, so one overwrites the other (`Book p. 242, 247 | PDF pp. 264, 269`). In **write skew**, two transactions read an overlapping set of objects (their shared premise) and then write to **different objects**, violating a multi-object invariant — e.g., Alice sets `Alice.on_call = false` while Bob sets `Bob.on_call = false`, leaving zero doctors on call (`Book pp. 246–247 | PDF pp. 268–269`). Auto lost-update detection in SI does **not** catch write skew.

### I8. What is a phantom read, and why does `SELECT ... FOR UPDATE` fail to prevent it?
**Answer:** A **phantom** occurs when a write in one transaction changes the result set of a search query in another transaction (`Book p. 251 | PDF p. 273`). When the precondition checks for the **absence** of rows (e.g., `COUNT(*) = 0` overlapping bookings for Room 123, or checking whether a username is free), `SELECT ... FOR UPDATE` finds **zero rows** — so there is nothing to attach a row lock to! Two concurrent transactions both see zero rows and both insert conflicting rows.

### I9. What is "materializing conflicts," and why is it considered a last resort?
**Answer:** When a database lacks serializability and phantoms leave no rows to lock, you artificially create lock rows ahead of time — e.g., a table of **(room × 15-minute time slot)** rows pre-populated 6 months out — and lock them with `SELECT ... FOR UPDATE` (`Book p. 251 | PDF p. 273`). It turns a phantom into a row-lock conflict, but it is hard to get right, error-prone, and **leaks concurrency-control mechanics into the domain data model**. Prefer real serializability whenever available.

### I10. List all five retry pitfalls when an application retries an aborted transaction.
**Answer (`Book p. 232 | PDF p. 254`):**
1. **Lost commit ack → duplicate execution**: The commit succeeded, only the response dropped; retrying executes twice unless you deduplicate with idempotency keys.
2. **Overload amplification**: Retrying during database overload worsens the load (use retry caps, exponential backoff, jitter, and overload detection).
3. **Retrying permanent errors**: Constraint violations or validation errors will always fail; retry only *transient* errors (deadlocks, serialization failures, network blips).
4. **Repeating external side effects**: Emails, webhooks, or third-party charges fire twice on retry (mitigate with 2PC or transactional outbox).
5. **Client crash mid-retry**: In-flight write data held only in client memory is lost if the client crashes during retry.

---

## Part C — Advanced Questions (21–30)

### A1. Why must actual serial execution engines disallow interactive transactions and mandate stored procedures?
**Answer:** On a single-threaded executor, throughput collapses if the thread sits **idle** waiting for client network round-trips or human think time between `SELECT` and `UPDATE` (`Book pp. 253–254 | PDF pp. 275–276`). By submitting the entire transaction upfront as a **stored procedure**, the thread executes every read, decision, and write back-to-back in memory with zero network pauses. Moreover, engines like **VoltDB** replicate by re-executing the stored procedure on every replica — requiring procedures to be strictly **deterministic** (e.g., deterministic clock APIs rather than local wall time, `Book p. 255 | PDF p. 277`).

### A2. What are the fundamental scaling limits of Actual Serial Execution (e.g., VoltDB)?
**Answer:** One CPU core caps write throughput, so horizontal scaling requires **partitioning** so each partition runs its own serial thread (`Book pp. 255–256 | PDF pp. 277–278`). Single-partition transactions scale linearly, **but cross-partition transactions must run in lock-step across all involved partitions**. VoltDB reports only **~1,000 cross-partition writes/sec** — orders of magnitude slower than single-partition throughput, and adding machines does not help. Secondary indexes often span partitions (Ch 6), exacerbating this bottleneck. It also requires the active dataset to fit in RAM (or pay abort-and-reload costs under anti-caching).

### A3. Clearly distinguish 2PL from 2PC.
**Answer:** Despite nearly identical acronyms, they solve completely different problems (`Book p. 257 | PDF p. 279`):
- **2PL (Two-Phase Locking)** is a **concurrency-control** algorithm (usually SS2PL: hold locks until commit/abort) ensuring **serializability** among concurrent transactions, mostly within a single database.
- **2PC (Two-Phase Commit)** is a **distributed atomic commit** protocol (Chapter 9, `Book p. 354 | PDF p. 376`) ensuring all participating nodes either **all commit or all abort** a distributed transaction.

### A4. Why does Two-Phase Locking suffer from severe high-percentile (tail) latency spikes?
**Answer:** Under SS2PL, **readers block writers, writers block readers, and writers block writers**, and every transaction holds all locks until commit/abort (`Book pp. 257–259 | PDF pp. 279–281`). A single slow query or interactive transaction creates a **queue** of stalled transactions behind it. Add frequent **deadlocks** (forcing abort + full rollback + retry), and throughput drops sharply while p99/p999 latencies fluctuate wildly.

### A5. How do index-range locks (next-key locks) approximate predicate locks, and what happens if no index exists?
**Answer:** Exact **predicate locks** match arbitrary search conditions (including non-existent future rows), but checking every write against every active predicate lock is far too slow (`Book pp. 259–260 | PDF pp. 281–282`). **Index-range locks** attach a *coarser* lock directly to an existing index entry/range (e.g., `room_id = 123`) — a **safe over-approximation** that eliminates phantoms cheaply at the cost of slightly more blocking (`Book pp. 260–261 | PDF pp. 282–283`). **Critical trap:** if **no suitable index** exists for the query predicate, the engine falls back to taking a **shared lock on the entire table**, crushing write concurrency.

### A6. Explain the two conflict-detection cases in Serializable Snapshot Isolation (SSI).
**Answer:** SSI lets transactions execute optimistically on MVCC snapshots and conservatively assumes causal dependency between reads and writes within a transaction (`Book pp. 262–265 | PDF pp. 284–287`). It catches outdated read premises in **two exact cases**:
1. **Stale MVCC read (write happened *before* read — Fig 7-10):** When `T43` reads under MVCC rules and **ignores** an uncommitted write by `T42`, the DB records that ignored write. When `T43` tries to commit, if `T42` has now committed, `T43` **aborts**.
2. **Write affecting prior read (write happened *after* read — Fig 7-11):** Non-blocking index-range locks (**"tripwires"**) record which transactions read a range (`shift_id = 1234`). When `T42` writes into that range, it **notifies** prior reader `T43` (without blocking). When `T43` commits, SSI checks for a **dangerous `rw`-antidependency structure** (`T1 --rw--> T2 --rw--> T3` with `T3` committed first); if present, `T43` **aborts** *(unlike Snapshot Isolation's simple "first committer wins" rule for write-write conflicts, a single `rw` edge need not abort, and PostgreSQL may occasionally abort eagerly before `COMMIT` when pruning tracked locks)*.

### A7. In SSI Case 1 (stale MVCC read), why doesn't the database abort Transaction 43 immediately when it reads stale data?
**Answer (`Book p. 264 | PDF p. 286`):** Two reasons:
1. At read time, the database **does not yet know whether T43 will perform any writes**. If T43 turns out to be **read-only**, there is zero risk of write skew and aborting it would be completely unnecessary.
2. **`T42` might abort** — or might still be uncommitted — when `T43` finishes and commits. In either case, `T43`'s read is not stale!

Deferring the abort check until commit preserves Snapshot Isolation's huge win for **long-running read-only snapshot queries**.

### A8. When does SSI perform WORSE than pessimistic 2PL?
**Answer:** SSI is **optimistic** (`Book pp. 261–262, 265–266 | PDF pp. 283–284, 287–288`). Under **high contention** — especially when the database is running close to maximum throughput — many transactions touch the same hot rows, causing a high **abort rate** and **retry storms** that waste CPU and I/O doing work repeatedly. Pessimistic 2PL (or single-threaded serial execution) avoids repeated aborts by serializing hot operations up front. Replacing read-modify-write logic with **commutative atomic operations** helps reduce SSI contention.

### A9. Why does SSI's tracking granularity create an engineering trade-off?
**Answer (`Book p. 265 | PDF p. 287`):**
- **Fine-grained tracking** (individual rows or exact predicates): fewer false-positive aborts, but higher memory and bookkeeping overhead per query.
- **Coarse-grained tracking** (broad index ranges or whole tables): cheap bookkeeping, but unrelated concurrent updates trigger unnecessary **false aborts**.

PostgreSQL layers **serializability graph theory** on top to prune harmless cycles and minimize unnecessary aborts.

### A10. Compare PostgreSQL `SERIALIZABLE` (SSI) and Actual Serial Execution on long-running read-only queries and multi-core scaling.
**Answer (`Book pp. 255–256, 265–266 | PDF pp. 277–278, 287–288`):**
- **Long read-only queries:** In Actual Serial Execution, a slow read blocks the entire partition's single thread unless diverted to a separate SI snapshot. In SSI, long read-only queries read a **lock-free MVCC snapshot** concurrently with writes and are *never* aborted!
- **Multi-core / distributed scaling:** Actual Serial Execution scales only if transactions stay within **one partition** (~1,000 cross-partition writes/sec in VoltDB). SSI is **not confined to one core** — engines like **FoundationDB** even distribute conflict detection across machines to scale cross-partition serializable transactions.

---

## Part D — Scenario-Based System Design Questions (S1–S5)

### S1. Hospital On-Call Scheduling System
**Scenario:** Design the shift-leave API enforcing *"at least one doctor must remain on call per shift."* Traffic is ~50 req/sec globally, PostgreSQL backend.
**Detailed Reasoning:**
- Under default **Read Committed** or even **Snapshot Isolation (`REPEATABLE READ`)**, concurrent leave requests from Alice and Bob suffer **write skew** (Fig 7-8): both check `count >= 2`, update their own distinct rows, and leave 0 doctors on call (`Book pp. 246–247 | PDF pp. 268–269`).
- **Option 1 (Recommended for simplicity & generality):** Use PostgreSQL **`SERIALIZABLE` (SSI)** (`Book pp. 261–266 | PDF pp. 283–288`). Contention at 50 req/sec is tiny, so abort rates are negligible. Wrap the transaction in a retry loop handling SQLSTATE `40001`. Ensure an index exists on `(shift_id, on_call)` so SSI doesn't fall back to table-level tripwires.
- **Option 2 (If staying on Read Committed / SI):** Use `SELECT * FROM doctors WHERE on_call = true AND shift_id = ? FOR UPDATE;` (`Book p. 248 | PDF p. 270`). Safe here *only* because the checked rows actually exist (no phantom insertion). Risk: a future developer adds a second leave endpoint and forgets `FOR UPDATE`.
- **Bonus check:** What if a doctor tries to *swap* shifts simultaneously? SSI handles arbitrary cross-row invariants automatically without adding fragile manual lock ordering (which would invite deadlocks).

### S2. Corporate Meeting Room Booking Service
**Scenario:** Employees book rooms with arbitrary `[start_time, end_time)` intervals. Zero double bookings allowed. Backend is MySQL (InnoDB) vs. PostgreSQL.
**Detailed Reasoning:**
- This is the classic **phantom write-skew** problem (Example 7-2, `Book p. 249 | PDF p. 271`). Checking `COUNT(*) = 0` finds no rows to lock, so `SELECT ... FOR UPDATE` fails under Snapshot Isolation.
- **On PostgreSQL:** Best solution is a **declarative exclusion constraint** using `tsrange` + GiST index (`EXCLUDE USING gist (room_id WITH =, during WITH &&)`), or `SERIALIZABLE` (SSI) with retries (Footnote ix, `Book p. 249 | PDF p. 271`). The exclusion constraint works even under Read Committed with zero application retries (just handle constraint violation as "room already booked" — a *permanent* user error, NOT retried!).
- **On MySQL (InnoDB):** `REPEATABLE READ` does *not* prevent write skew (or even lost updates!). You must either use **`SERIALIZABLE`** (2PL with next-key locking — ensure a composite index on `(room_id, start_time, end_time)` exists to avoid full-table locks!) or, as a last resort, **materialize conflicts** with pre-created `(room_id, 15_min_slot)` rows (`Book p. 251 | PDF p. 273`).

### S3. High-Throughput E-Commerce Inventory Counter (Flash Sale)
**Scenario:** 10,000 concurrent buyers try to purchase the last 50 units of a limited sneaker drop. Inventory must never go negative, and payment charges must never double-bill.
**Detailed Reasoning:**
- **Do NOT use naive SSI** with a read-then-write check on one hot SKU row — extreme contention will trigger massive `40001` **retry storms** and waste throughput (`Book pp. 262, 265 | PDF pp. 284, 287`).
- **Use a single-statement atomic conditional update** (`Book pp. 243–244 | PDF pp. 265–266`):
  `UPDATE inventory SET qty = qty - 1 WHERE sku_id = 42 AND qty > 0;`
  Check `rows_affected == 1`. This executes atomically with a minimal exclusive row lock (or inside a single-threaded Redis/Lua script — **Actual Serial Execution**!), with zero round-trips and zero retry storms. *(Scale caveat: at 10,000+ concurrent buyers on a single hot SKU row, clients still serialize on that one row lock — for extreme flash-sale throughput, shard/bucket the inventory counter across `N` sub-rows or funnel orders through a single-partition queue.)*
- **Prevent double-billing across retries** (`Book p. 232 | PDF p. 254`): Require a client-generated **idempotency key** stored uniquely in the order table inside the same transaction as the inventory decrement. Never execute the external payment gateway call *inside* the DB transaction lock — write an order/outbox record inside the transaction and charge asynchronously (avoiding retry pitfall #4 and unbounded lock holds!).

### S4. Financial Double-Entry Ledger Migration (MySQL → PostgreSQL)
**Scenario:** A fintech team migrating from MySQL `REPEATABLE READ` to PostgreSQL wants to enforce `SUM(debits) - SUM(credits) >= 0` for every wallet across concurrent pending transfers.
**Detailed Reasoning:**
- Call out the **hidden bug risk** in their legacy MySQL `REPEATABLE READ`: InnoDB does **not** auto-detect lost updates *or* prevent write skew (`Book pp. 245, 248 | PDF pp. 267, 270`). Concurrent withdrawals checking balance via `SUM()` suffer the exact **double-spending phantom write skew** described in DDIA (`Book p. 250 | PDF p. 272`, citing the 2015 PostgreSQL serializability bug report!).
- **Recommended architecture on PostgreSQL:**
  - Keep a **locked/atomic balance row per account** updated conditionally (`WHERE balance >= amount`) for fast single-account checks, **OR** run ledger invariant transactions under **`SERIALIZABLE` (SSI)** with proper indexes and a bounded exponential-backoff retry loop for `40001`.
  - Add an **idempotency table** keyed by client-generated transfer UUID (addresses ambiguous TCP commit drops, Footnote iii `Book p. 229 | PDF p. 251`, and retry pitfall #1).
  - Run **reconciliation / analytics** on a read-only `REPEATABLE READ` or `SERIALIZABLE` snapshot — never blocking writers.

### S5. Collaborative Wiki With Offline Mobile Editing
**Scenario:** Users edit the same wiki article from laptops and intermittently connected phones. The team considers multi-leader replication with default settings.
**Detailed Reasoning:**
- Warn immediately: **default multi-leader conflict resolution is often Last Write Wins (LWW)**, which **silently loses updates** (`Book p. 246 | PDF p. 268`, Ch 5 `Book p. 186 | PDF p. 208`).
- **Locks (`FOR UPDATE`) and CAS do NOT work** across multi-leader nodes because there is no single up-to-date copy of the document (`Book p. 246 | PDF p. 268`).
- **Design choices:**
  1. If edits are short and online-only via a single leader: use **CAS with a `version` column** (`UPDATE pages SET body = ?, version = version + 1 WHERE id = ? AND version = ?`) — verifying the engine doesn't evaluate `WHERE` against a stale snapshot (`Book p. 245 | PDF p. 267`).
  2. If offline / multi-leader editing is required: store **edit operations / siblings** and merge them via **CRDTs / OT** or prompt users to resolve conflicting sibling versions rather than silently discarding edits (`Book pp. 243n, 246 | PDF pp. 265n, 268`).
