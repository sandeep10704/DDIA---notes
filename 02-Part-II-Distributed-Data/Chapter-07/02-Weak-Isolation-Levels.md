# 02 — Weak Isolation Levels

> Source: *Designing Data-Intensive Applications*, Chapter 7 (`Book pp. 233–251 | PDF pp. 255–273`).

---

## 1. Why Weak Isolation Levels Exist (and Why They Bite)

If two transactions never touch the same data, running them concurrently is harmless. Concurrency bugs arise only when one transaction reads data modified by another, or two transactions modify the same data simultaneously (`Book p. 233 | PDF p. 255`).

These bugs are notoriously hard to catch because they are **timing-dependent**: they rarely reproduce in unit tests, and once they hit production they are difficult to reason about. Kleppmann notes real-world incidents caused by weak isolation (`Book pp. 233–234 | PDF pp. 255–256`): substantial financial theft/losses, financial audit investigations, and customer data corruption. Simply advising *"use an ACID database!"* misses the point because **most relational databases default to weak isolation levels** that allow serious race conditions.

> **Scope note:** Chapter 7 uses informal, intuitive descriptions. Rigorous formal definitions of isolation anomalies appear in Berenson et al. (1995), Adya's PhD thesis (1999), and Bailis et al.'s Highly Available Transactions (2014) (`Book p. 234 | PDF p. 256`).
>
> *Footnote v (`Book p. 234 | PDF p. 256`):* The even weaker **`Read Uncommitted`** level prevents dirty writes but still allows dirty reads.

---

## 2. Read Committed (`Book pp. 234–237 | PDF pp. 256–259`)

**Read Committed** is the most basic widely used isolation level and is the **default** in Oracle 11g, PostgreSQL, SQL Server 2012, MemSQL, and others (`Book p. 236 | PDF p. 258`). It makes exactly **two guarantees**:

1. **No dirty reads**: Reading from the database returns only data that has been **committed**.
2. **No dirty writes**: Writing to the database overwrites only data that has been **committed**.

### 2.1 No Dirty Reads (DDIA Figure 7-4, `Book p. 235 | PDF p. 257`)

Without this guarantee, a reader could see uncommitted intermediate state (like the email without the updated unread counter in Figure 7-2) or see writes from a transaction that later **aborts**.

```mermaid
sequenceDiagram
    participant U1 as "User 1"
    participant DB as "Database (x = 2)"
    participant U2 as "User 2"
    U1->>DB: "BEGIN"
    U1->>DB: "UPDATE SET x = 3 (uncommitted)"
    DB-->>U1: "OK"
    U2->>DB: "SELECT x"
    DB-->>U2: "2 (old committed value — NO dirty read)"
    U1->>DB: "COMMIT"
    U2->>DB: "SELECT x"
    DB-->>U2: "3 (new committed value)"
```

**Diagram Explanation:** While User 1's transaction is still uncommitted, the database keeps the old committed value (`2`) alongside the uncommitted new value (`3`). User 2 reads `2` before User 1 commits and sees `3` only after commit. A dirty read would have erroneously returned `3` prematurely.

### 2.2 No Dirty Writes — Used Car Sales Example (DDIA Figure 7-5, `Book p. 235–236 | PDF pp. 257–258`)

Suppose Alice and Bob simultaneously try to buy the same car on a marketplace. Each purchase executes **two writes**: updating `listings` (new buyer) and updating `invoices` (who gets billed).

```mermaid
sequenceDiagram
    participant A as "Alice"
    participant DB as "Database (listings, invoices)"
    participant B as "Bob"
    A->>DB: "UPDATE listings SET buyer = 'Alice'"
    B->>DB: "UPDATE listings SET buyer = 'Bob' (overwrites Alice!)"
    B->>DB: "UPDATE invoices SET recipient = 'Bob'"
    A->>DB: "UPDATE invoices SET recipient = 'Alice' (overwrites Bob!)"
    Note over DB: "DIRTY WRITE RESULT: listings='Bob', invoices='Alice'!"
```

**Diagram Explanation:** Without dirty-write prevention, interleaved writes across two tables leave **Bob** listed as the buyer of the car while **Alice** receives the invoice. **Read Committed** prevents this by delaying the second writer until the first writer commits or aborts.

> **Important distinction (`Book p. 236 | PDF p. 258`):** Read Committed prevents *dirty writes*, but it does **NOT** prevent the counter-increment **lost update** from Figure 7-1! In Figure 7-1, the second write happens *after* the first transaction has already committed — so it is not overwriting uncommitted data.

### 2.3 Implementing Read Committed (`Book pp. 236–237 | PDF pp. 258–259`)

- **Dirty writes**: Prevented using **row-level write locks**. When a transaction modifies a row, it acquires a lock on that row and holds it until commit or abort. Any other transaction attempting to write the same row waits.
- **Dirty reads**: Technically could use read locks, but **that destroys performance** — a single long-running write transaction would block countless read-only queries. Instead, almost all databases remember **two values** per modified row:
  - the **old committed value**, and
  - the **new uncommitted value** written by the holder of the write lock.
  - While the write is uncommitted, readers immediately receive the **old committed value**. Once committed, readers switch to the new value.

> *Footnote vi (`Book p. 237 | PDF p. 259`):* IBM DB2 and SQL Server (when `read_committed_snapshot = off`) are rare exceptions that use locks even for Read Committed reads.

---

## 3. Snapshot Isolation and Repeatable Read (`Book pp. 237–242 | PDF pp. 259–264`)

### 3.1 Read Skew / Nonrepeatable Read (DDIA Figure 7-6, `Book pp. 237–238 | PDF pp. 259–260`)

Even under Read Committed, a single transaction can observe **different points in time**. Suppose Alice has **$1,000** split across two accounts: **Account 1 = $500** and **Account 2 = $500**. A concurrent transfer moves **$100** from Account 2 to Account 1.

```mermaid
sequenceDiagram
    participant Alice as "Alice (Read-Only Txn)"
    participant DB as "Database (A1=500, A2=500)"
    participant Transfer as "Transfer Txn (-100 A2, +100 A1)"
    Alice->>DB: "SELECT balance FROM A1"
    DB-->>Alice: "$500 (before transfer)"
    Transfer->>DB: "BEGIN"
    Transfer->>DB: "UPDATE A2 = $400"
    Transfer->>DB: "UPDATE A1 = $600"
    Transfer->>DB: "COMMIT"
    Alice->>DB: "SELECT balance FROM A2"
    DB-->>Alice: "$400 (after transfer)"
    Note over Alice: "Sees $500 + $400 = $900 ($100 temporarily vanished!)"
```

**Diagram Explanation:** Both reads returned *committed* values, so Read Committed was technically satisfied. Yet Alice saw Account 1 before the transfer and Account 2 after it — concluding she had **$900** instead of **$1,000**. This anomaly is **read skew** (also called **nonrepeatable read**). *(Terminology note: "skew" here means a timing anomaly — distinct from "hot-spot skew" in Chapter 6, `Book p. 205 | PDF p. 227`.)*

If Alice simply refreshes her browser, the missing $100 reappears. However, read skew is **intolerable** for:

1. **Backups**: A multi-hour backup mixes old and new parts of the database, turning a transient inconsistency into **permanent corruption** when restored.
2. **Analytic queries & integrity checks**: Long-running aggregations across tables produce nonsensical results if they straddle mid-flight mutations.

### 3.2 Snapshot Isolation & MVCC (`Book pp. 239–241 | PDF pp. 261–263`)

**Snapshot Isolation (SI)** solves read skew cleanly: **each transaction reads from a consistent snapshot** of the database — seeing all data committed *at the moment the transaction started*, completely unaffected by subsequent commits by other transactions.

Supported by PostgreSQL, MySQL/InnoDB, Oracle, SQL Server, and others, Snapshot Isolation is built on **Multi-Version Concurrency Control (MVCC)** (`Book p. 239 | PDF p. 261`):

- **Golden performance principle**: **Readers never block writers, and writers never block readers.**
- **Write locks** still prevent dirty writes, but **reads require zero locks**.
- While Read Committed only needs **two versions** of an object (old committed + new uncommitted), Snapshot Isolation keeps **multiple committed versions** side by side. (Engines supporting SI typically reuse MVCC for Read Committed too — simply taking a *new snapshot per query* for Read Committed, versus *one snapshot for the entire transaction* for SI.)

#### PostgreSQL-Style MVCC Row Representation (DDIA Figure 7-7, `Book p. 240 | PDF p. 262`)

Each transaction gets a monotonically increasing **transaction ID (`txid`)** (in PostgreSQL, a 32-bit integer; Footnote vii notes it wraps around after ~4 billion transactions and requires `VACUUM` cleanup). Every row version carries two metadata columns:

- `created_by`: the `txid` that inserted this row version.
- `deleted_by`: initially empty; set to the `txid` that deleted it (rows are only physically removed by garbage collection once no active transaction can ever see them).
- An **`UPDATE`** is internally implemented as a **delete + insert**.

```mermaid
flowchart LR
    subgraph Before["Before txid 13"]
        R1["Row acct=2, bal=500 (created_by: 1, deleted_by: -) "]
    end
    subgraph After["After txid 13 deducts $100"]
        R2["Row acct=2, bal=500 (created_by: 1, deleted_by: 13)"]
        R3["Row acct=2, bal=400 (created_by: 13, deleted_by: -)"]
    end
    Before -->|"UPDATE = delete old + insert new"| After
```

**Diagram Explanation:** When `txid 13` transfers $100 out of Account 2, it does not overwrite the `$500` row in place. It marks the `$500` row with `deleted_by = 13` and appends a new `$400` row with `created_by = 13`. An earlier transaction `txid 12` still sees `$500` because `txid 13`'s changes are invisible to it.

### 3.3 MVCC Visibility Rules (`Book pp. 240–241 | PDF pp. 262–263`)

A transaction determines whether a row version is visible using **four rules**:

1. **In-progress exclusion**: At start time, the database records all other transactions currently in progress (neither committed nor aborted). Any writes made by those transactions are **ignored**, even if they commit later.
2. **Aborted exclusion**: Writes made by aborted transactions are **ignored**.
3. **Future exclusion**: Writes made by transactions with a **later `txid`** (started after the current transaction began) are **ignored**, regardless of whether they commit.
4. **Everything else is visible**: All remaining committed writes belong to the transaction's snapshot.

**Equivalent two-condition summary (`Book p. 241 | PDF p. 263`):** An object version is visible to a transaction if and only if:
- (a) At the moment the reader started, the transaction that **created** the object had already **committed**, **AND**
- (b) The object is **not marked for deletion**, or if it is, the transaction requesting the deletion had **not yet committed** when the reader started.

*(Trace on Figure 7-7: `txid 12` checks Account 2. The `$500` row was created by `txid 1` (committed before 12) and marked deleted by `txid 13` (later than 12 → not committed before 12), so `$500` IS visible. The `$400` row was created by `txid 13` (later than 12), so `$400` is NOT visible.)*

### 3.4 Indexes and Snapshot Isolation (`Book pp. 241–242 | PDF pp. 263–264`)

How do indexes stay consistent with multiple row versions? Two main approaches exist:

| Approach | How It Works | Trade-offs / Examples |
|---|---|---|
| **Index points to all versions** | Index entries point to every version of a key; the query engine filters out versions invisible to the reader's `txid`. GC eventually removes dead entries. | Simple; **PostgreSQL** optimizes this by avoiding index updates when multiple versions of a row fit on the same heap page (`Book p. 241 | PDF p. 263`). |
| **Append-only / copy-on-write (CoW) B-trees** | Pages are never overwritten. Updating a page creates a **new copy**, plus new copies of its parent pages all the way to the root. Unmodified subtrees remain immutable and shared. | Every write transaction (or batch) yields a new B-tree root representing a consistent snapshot — **zero `txid` visibility filtering** needed! Requires background compaction and GC. Used by **CouchDB, Datomic, and LMDB** (`Book p. 242 | PDF p. 264`). |

### 3.5 Repeatable Read and Naming Confusion (`Book p. 242 | PDF p. 264`)

Database isolation terminology is notoriously inconsistent across vendors:

- **Oracle** calls Snapshot Isolation **`serializable`**.
- **PostgreSQL** and **MySQL (InnoDB)** call Snapshot Isolation **`repeatable read`**.
- **IBM DB2** uses **`repeatable read`** to mean full **serializability**.
- **The SQL standard** does **not** even mention Snapshot Isolation because it was modeled on IBM System R (1975) *before* SI was invented. Instead, the standard defines a flawed, ambiguous, implementation-dependent `repeatable read`.

> **Quote-free summary (`Book p. 242 | PDF p. 264`):** Because vendors use the exact same label for wildly different guarantees, *"nobody really knows what repeatable read means"* without checking the specific database's manual and test suite (such as Martin Kleppmann's **Hermitage** project).

---

## 4. Preventing Lost Updates (`Book pp. 242–246 | PDF pp. 264–268`)

A **lost update** occurs during a **read-modify-write (RMW)** cycle: two transactions concurrently read a value, modify it in application memory, and write it back — causing the second write to silently clobber the first (`Book p. 242–243 | PDF pp. 264–265`). Classic examples:
- Incrementing a counter or updating an account balance (Figure 7-1).
- Modifying a complex value inside a JSON document (e.g., adding an item to an array).
- Two users concurrently editing the full text of a wiki page and saving over each other.

Chapter 7 examines **five** approaches (plus distributed conflict resolution):

### 4.1 Atomic Write Operations (`Book pp. 243–244 | PDF pp. 265–266`)

Move the read-modify-write into a single atomic database command:

```sql
UPDATE counters SET value = value + 1 WHERE key = 'foo';
```

- Also supported by MongoDB (partial JSON document updates) and Redis (atomic data-structure commands).
- Internally implemented either via an **exclusive lock** taken when reading (**cursor stability**) or by executing all atomic ops on a **single thread**.
- **ORM trap:** Object-relational mappers make it dangerously easy to accidentally fetch a record into memory, mutate it in code, and save the whole object back — turning a safe atomic op into a racy read-modify-write!
- **Limitation:** Arbitrary edits like merging two concurrent wiki page edits cannot be expressed as a simple atomic increment *(Footnote viii notes you could instead store a stream of atomic edit mutations, as in collaborative editing / Ch 5 `Book p. 174 | PDF p. 196`)*.

### 4.2 Explicit Locking (`Book p. 244 | PDF p. 266`)

If atomic operations are insufficient, the application can explicitly lock the rows it reads before modifying them — illustrated by DDIA **Example 7-1** (moving a player piece in a multiplayer game):

```sql
BEGIN TRANSACTION;

SELECT * FROM figures
  WHERE name = 'robot' AND game_id = 222
  FOR UPDATE;  -- locks matching rows against other writers

-- Application checks if move is valid, then:
UPDATE figures SET position = 'c4' WHERE id = 1234;

COMMIT;
```

- **Drawback:** Easy for developers to **forget** `FOR UPDATE` on one code path, reintroducing subtle lost-update bugs.

### 4.3 Automatically Detecting Lost Updates (`Book p. 245 | PDF p. 267`)

Rather than blocking up front, let read-modify-write cycles execute concurrently. If the transaction manager detects a lost update at write/commit time, it **aborts** one transaction and forces it to retry:

- **PostgreSQL `repeatable read`** — YES, detects and aborts lost updates.
- **Oracle `serializable`** — YES.
- **SQL Server `snapshot isolation`** — YES.
- **MySQL/InnoDB `repeatable read`** — **NO!** Does *not* detect lost updates. (Some researchers argue this means MySQL's `repeatable read` does not strictly qualify as true Snapshot Isolation.)

Auto-detection is **far less error-prone** than explicit locking because application developers cannot forget to enable it.

### 4.4 Compare-and-Set (CAS) (`Book p. 245 | PDF p. 267`)

In databases without transactions (or to guard against lost updates across HTTP think-time), update conditionally on the previously read value:

```sql
UPDATE wiki_pages SET content = 'new content'
  WHERE id = 1234 AND content = 'old content';
```

- If another writer changed `content` in the meantime, 0 rows match — the app re-reads and retries.
- **Critical caveat (`Book p. 245 | PDF p. 267`):** If the database allows the `WHERE` clause to read from an **old MVCC snapshot**, CAS may **NOT** prevent lost updates! Always verify your engine's exact CAS semantics before relying on it.

### 4.5 Conflict Resolution and Replication (`Book p. 246 | PDF p. 268`)

In **multi-leader** or **leaderless** replicated databases (Chapter 5), concurrent writes happen asynchronously on different nodes — there is **no single up-to-date copy** of the data. Therefore, **locks and CAS do not work** (revisited under Linearizability in Chapter 9, `Book p. 324 | PDF p. 346`). Alternatives:

- **Siblings + application merge** (Chapter 5, `Book p. 184 | PDF p. 206`): Store both concurrent versions and let the app or a data structure merge them.
- **Commutative atomic operations**: Incrementing a counter or adding to a set yields the same result regardless of replica apply order — used in **Riak 2.0 datatypes** (CRDTs).
- **Last Write Wins (LWW)** (Chapter 5, `Book p. 186 | PDF p. 208`): Prone to **lost updates**, yet unfortunately remains the **default** conflict-resolution policy in many replicated databases.

---

## 5. Write Skew and Phantoms (`Book pp. 246–251 | PDF pp. 268–273`)

Snapshot Isolation prevents dirty reads, dirty writes, read skew, and (in most engines) lost updates. Yet a subtler anomaly — **write skew** — still breaks invariants.

### 5.1 Doctor On-Call Example (DDIA Figure 7-8, `Book pp. 246–247 | PDF pp. 268–269`)

Hospital rule: **at least one doctor** must remain on call per shift. Currently **Alice** and **Bob** are both on call (`count = 2`). Both feel unwell and click "Request leave" at the same instant:

```mermaid
sequenceDiagram
    participant Alice as "Txn 1 (Alice)"
    participant DB as "Database (Alice=true, Bob=true)"
    participant Bob as "Txn 2 (Bob)"
    Alice->>DB: "BEGIN (Snapshot: A=true, B=true)"
    Bob->>DB: "BEGIN (Snapshot: A=true, B=true)"
    Alice->>DB: "SELECT count(*) WHERE on_call=true AND shift_id=1234"
    DB-->>Alice: "2 (>= 2, safe to leave)"
    Bob->>DB: "SELECT count(*) WHERE on_call=true AND shift_id=1234"
    DB-->>Bob: "2 (>= 2, safe to leave)"
    Alice->>DB: "UPDATE doctors SET on_call=false WHERE name='Alice'"
    Bob->>DB: "UPDATE doctors SET on_call=false WHERE name='Bob'"
    Alice->>DB: "COMMIT (OK)"
    Bob->>DB: "COMMIT (OK!)"
    Note over DB: "INVARIANT BROKEN: 0 doctors on call!"
```

**Diagram Explanation:** Both transactions check the same precondition (`count >= 2`) from the same consistent snapshot and see `2`. Alice updates **Alice's row**, while Bob updates **Bob's row**. Because they modify *different objects*, Snapshot Isolation's write-conflict and lost-update detectors both allow both commits — leaving **zero** doctors on call.

### 5.2 Characterizing Write Skew (`Book pp. 247–248 | PDF pp. 269–270`)

Write skew is a **generalization of lost updates**:
- If two transactions read the same object and update the **same** object → **dirty write** or **lost update**.
- If two transactions read the same set of objects, make a decision, and update **different** objects → **write skew**.

What does **not** help:
- Single-object atomic operations (multiple rows are involved).
- Automatic lost-update detection (**PostgreSQL `repeatable read`, MySQL `repeatable read`, Oracle `serializable`, and SQL Server `snapshot isolation` ALL allow write skew!**).
- Multi-object database constraints (rarely built-in; triggers or materialized views can sometimes enforce them, though awkwardly).

What *can* help under Snapshot Isolation:
- **Explicit locking** — *when rows exist to lock*:
  ```sql
  SELECT * FROM doctors WHERE on_call = true AND shift_id = 1234 FOR UPDATE;
  ```

### 5.3 More Real-World Write Skew Examples (`Book pp. 249–250 | PDF pp. 271–272`)

| Example | Shared Precondition Check | Conflicting Writes | Broken Invariant | Simple Fix (If Applicable) |
|---|---|---|---|---|
| **Meeting room booking** (Example 7-2) | `COUNT(*)` of overlapping bookings is `0` | Both insert new booking rows for the same room & time | Double-booked room | PostgreSQL exclusion constraint on range types (Footnote ix) |
| **Multiplayer game** | Check destination tile is empty | Move *two different* pieces to the same tile | Two pieces occupy one square | Explicit row lock or serializable txn |
| **Claiming a username** | Check username does not exist | Both insert account with same username | Duplicate usernames | **Unique constraint** on `username` |
| **Preventing double-spending** | Insert tentative spend, `SUM` items, check balance `>= 0` | Two concurrent spends both see positive balance before committing | Account overdrawn | Serializable txn (cited Postgres bug ref [44]) |

### 5.4 Phantoms Causing Write Skew (`Book pp. 250–251 | PDF pp. 272–273`)

All write-skew scenarios share a **three-step pattern**:

1. A **`SELECT`** query checks whether a requirement/precondition holds (e.g., 2+ doctors on call, 0 overlapping bookings, positive balance).
2. Depending on the result, **application code** decides whether to continue or abort.
3. If continuing, the transaction executes a **write** (`INSERT`, `UPDATE`, or `DELETE`) and commits — **changing the precondition of step 2** for any concurrent transaction. *(Steps can even be reordered, e.g., double-spending inserts first, sums second, then commits or aborts.)*

A **phantom** occurs when a write in one transaction **changes the result of a search query** in another transaction (`Book p. 251 | PDF p. 273`).

- In the **doctor-on-call** example, the rows returned in step 1 actually exist, so `SELECT ... FOR UPDATE` can lock them.
- In the **meeting-room** or **username** example, step 1 checks for the **absence of rows** — there are **no existing rows to attach a lock to**!
- Snapshot Isolation prevents phantoms in **read-only** queries, **not** in **read-write** transactions (which is how phantoms produce write skew).

### 5.5 Materializing Conflicts (`Book p. 251 | PDF p. 273`)

If a database lacks serializability and there are no rows to lock, you can artificially **materialize conflicts** by pre-creating concrete lock rows.

For meeting rooms, create a table with one row per **(room × 15-minute time slot)** pre-populated for the next 6 months. A booking transaction locks the corresponding slot rows with `SELECT ... FOR UPDATE` before checking and inserting the booking. This converts a **phantom** into an ordinary **row-lock conflict**.

> **Warning (`Book p. 251 | PDF p. 273`):** Materializing conflicts is hard to get right, error-prone, and **leaks concurrency control into the application data model**. Treat it strictly as a **last resort** — prefer a genuinely **serializable** isolation level whenever possible.

---

## 6. Additional Implementation Examples — Not in Book

> **Additional implementation examples — not in book:** Concrete PostgreSQL SQL snippets illustrating lost-update and write-skew mitigations beyond DDIA's brief pseudocode.

```sql
-- 1. Optimistic CAS with an explicit version column (avoids comparing huge text blobs)
UPDATE wiki_pages
   SET content = 'updated markdown body',
       version = version + 1
 WHERE id = 1234 AND version = 7;
-- Check affected row count: 0 rows means concurrent modification -> re-read & retry

-- 2. Preventing meeting-room double bookings declaratively in PostgreSQL (no write skew!)
-- Requires: CREATE EXTENSION btree_gist;
CREATE TABLE bookings (
    room_id    INT NOT NULL,
    during     TSRANGE NOT NULL,
    EXCLUDE USING gist (room_id WITH =, during WITH &&)
);

-- 3. Preventing duplicate usernames declaratively via UNIQUE constraint
ALTER TABLE users ADD CONSTRAINT users_username_unique UNIQUE (username);
```

These declarative constraints offload specific single-invariant checks directly to the database's indexing/locking layer — effective even under Read Committed — whereas general multi-row business invariants require **Serializability** ([03-Serializability.md](03-Serializability.md)).

---

## Key Takeaways

- **Read Committed** prevents dirty reads and dirty writes (write locks + old/new values), **not** read skew or lost updates (`Book pp. 234–237 | PDF pp. 256–259`).
- **Snapshot Isolation (MVCC)** prevents read skew using consistent snapshots where *readers never block writers and writers never block readers* (`Book pp. 237–241 | PDF pp. 259–263`).
- Vendor labels lie: **PostgreSQL/MySQL `"repeatable read"`** and **Oracle `"serializable"`** mean Snapshot Isolation — and **MySQL InnoDB doesn't even detect lost updates** (`Book pp. 242, 245 | PDF pp. 264, 267`).
- **Write skew** breaks multi-row invariants when concurrent transactions read overlapping state and write *different* objects; **phantoms** happen when step 1 checks for the *absence* of rows (`Book pp. 246–251 | PDF pp. 268–273`).
