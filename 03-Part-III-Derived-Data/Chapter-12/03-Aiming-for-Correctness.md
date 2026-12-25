# 12.3 Aiming for Correctness

> **Book pp. 515–533 | PDF pp. 537–555**
> Covers *The End-to-End Argument for Databases*, *Enforcing Constraints*, *Timeliness and Integrity*, and *Trust, but Verify*.

---

## 1. Why Stateful Correctness Is Uniquely Hard

- In **stateless services**, fixing a bug and restarting restores normal operation immediately.
- In **stateful data systems**, mistakes persist **forever** until explicitly detected and repaired (`Book p. 515 | PDF p. 537`).

ACID transactions (Ch. 7) have been the default tool for 40 years, yet real-world systems often use weak isolation levels (`Book p. 233`) or leaderless models (`Book p. 177`) with subtle anomalies, and the term *"consistency"* is overloaded (`Book p. 224`, Ch. 9). Independent testing by **Jepsen** routinely exposes gaps between claimed and actual safety guarantees under faults (`Book p. 516 | PDF p. 538`). Moreover, serializability + distributed atomic commit typically restrict deployments to a single datacenter, sacrificing scale and fault tolerance.

---

## 2. The End-to-End Argument for Databases

### 2.1 Exactly-Once Execution of an Operation

When an error interrupts a request, retrying risks **double execution** — corrupting data by charging a card twice or incrementing a counter twice (`Book p. 516 | PDF p. 538`).
- **Exactly-once semantics** (effectively-once, `Book p. 476`): the final visible effect is identical to executing the operation once with no faults, even if it was retried internally.
- **Idempotence** (`Book p. 478`): requires storing metadata (processed operation IDs) plus **fencing tokens** (`Book p. 301`) on failover so a stale writer cannot sneak in duplicates.

---

### 2.2 Duplicate Suppression & Why Lower Layers Fail

TCP sequence numbers deduplicate packets **only inside a single TCP connection** (`Book p. 517 | PDF p. 539`).

Consider **Example 12-1** (`Book p. 517 | PDF p. 539`), a nonidempotent $11 transfer:
```sql
BEGIN TRANSACTION;
UPDATE accounts SET balance = balance + 11.00 WHERE account_id = 1234;
UPDATE accounts SET balance = balance - 11.00 WHERE account_id = 4321;
COMMIT;
```
- If the network drops **after `COMMIT` succeeds on the DB server but before the client receives the response**, the client sees a timeout, reconnects on a new TCP connection, and retries — **transferring $22 instead of $11**!
- **2PC** breaks the 1:1 coupling between TCP connections and transactions for DB recovery, **but still fails across the end-user hop**: on a flaky cellular connection, a browser `POST` can succeed on the server while timing out on the phone. The browser warns *"Are you sure you want to submit this form again?"* — the user clicks Yes, sending a **brand-new HTTP request and database transaction**! (The Post/Redirect/Get pattern only avoids resubmission on page reload *after* a successful response, not on a `POST` timeout; `Book p. 518 | PDF p. 540`.)

---

### 2.3 Operation Identifiers (Example 12-2)

To make an operation idempotent across **every hop**, generate a unique **operation ID** (e.g., a UUID or deterministic hash of form fields) on the **end-user client**, pass it all the way to the database, and enforce uniqueness inside the same transaction (`Book p. 518 | PDF p. 540`):

```sql
-- Example 12-2 (Book p. 518 | PDF p. 540): Suppressing duplicate requests with a unique ID
ALTER TABLE requests ADD UNIQUE (request_id);

BEGIN TRANSACTION;

INSERT INTO requests
  (request_id, from_account, to_account, amount)
  VALUES('0286FDB8-D7E1-423F-B40B-792B3608036C', 4321, 1234, 11.00);

UPDATE accounts SET balance = balance + 11.00 WHERE account_id = 1234;
UPDATE accounts SET balance = balance - 11.00 WHERE account_id = 4321;

COMMIT;
```

Key observations (`Book p. 519 | PDF p. 541`):
- `UNIQUE (request_id)` works reliably **even at weak isolation levels** (unlike application-level check-then-insert, which suffers write skew/race conditions; `Book p. 246`).
- The `requests` table doubles as an **event-sourcing log** (`Book p. 457`): balance updates don't even have to happen synchronously in the same transaction if downstream consumers process `requests` idempotently using `request_id`.

```mermaid
sequenceDiagram
    participant Client as "Client (Generates UUID)"
    participant API as "App Server"
    participant DB as "Database (UNIQUE request_id)"

    Client->>API: "POST /transfer {id: req-99, $11}"
    API->>DB: "BEGIN; INSERT requests(req-99); UPDATE balances; COMMIT"
    DB-->>API: "COMMIT OK"
    API--xClient: "Network drop! (Timeout)"
    Client->>API: "RETRY POST /transfer {id: req-99, $11}"
    API->>DB: "BEGIN; INSERT requests(req-99)..."
    DB-->>API: "ERROR: duplicate key (rolled back safely!)"
    API-->>Client: "Return original committed result (no double charge)"
```

*Explanation:* Because the unique `request_id` originates at the client and is enforced atomically at the storage layer, retries across dropped HTTP responses, new TCP connections, or server restarts never execute the $11 transfer twice.

> **Additional implementation example — not in book:** Minimal Python sketch illustrating client-generated idempotency keys across retries (*statically reviewed, not executed — `python3` unavailable; equivalent SQLite schema & transfer constraints tested directly with `/usr/bin/sqlite3` — see `PATCH-REPORT.md`*):
> ```python
> import sqlite3, uuid
>
> def init_db(conn):
>     conn.executescript("""
>         CREATE TABLE IF NOT EXISTS accounts (
>             account_id INT PRIMARY KEY,
>             balance_cents INT NOT NULL CHECK (balance_cents >= 0)
>         );
>         CREATE TABLE IF NOT EXISTS requests (
>             request_id TEXT PRIMARY KEY,
>             from_id INT NOT NULL,
>             to_id INT NOT NULL,
>             amount_cents INT NOT NULL CHECK (amount_cents > 0),
>             result TEXT NOT NULL
>         );
>     """)
>
> def transfer(conn, request_id: str, from_id: int, to_id: int, amount_cents: int) -> str:
>     if amount_cents <= 0:
>         raise ValueError("amount_cents must be positive")
>     with conn:  # single atomic transaction
>         cur = conn.execute(
>             "INSERT INTO requests (request_id, from_id, to_id, amount_cents, result) "
>             "VALUES (?, ?, ?, ?, 'committed') ON CONFLICT(request_id) DO NOTHING",
>             (request_id, from_id, to_id, amount_cents),
>         )
>         if cur.rowcount == 0:
>             return "already_processed"  # return stored original result in production
>         debit = conn.execute(
>             "UPDATE accounts SET balance_cents = balance_cents - ? "
>             "WHERE account_id = ? AND balance_cents >= ?",
>             (amount_cents, from_id, amount_cents),
>         )
>         if debit.rowcount != 1:
>             raise ValueError("missing source account or insufficient funds")  # rolls back tx
>         credit = conn.execute(
>             "UPDATE accounts SET balance_cents = balance_cents + ? WHERE account_id = ?",
>             (amount_cents, to_id),
>         )
>         if credit.rowcount != 1:
>             raise ValueError("missing destination account")  # rolls back tx
>     return "committed"
>
> # Client creates ONE id before the first attempt and reuses it on every retry
> op_id = str(uuid.uuid4())
> ```

---

### 2.4 The End-to-End Argument (Saltzer, Reed, Clark, 1984)

> A function can only be **completely and correctly implemented** with the knowledge and help of the application standing at the **endpoints** of the communication system (`Book p. 519 | PDF p. 541`).

Lower-level partial guarantees are still useful as **performance optimizations** (reducing failure probability), never as substitutes for end-to-end checks. Kleppmann compares three classic domains (`Book pp. 519–520 | PDF pp. 541–542`):
1. **Duplicate suppression:** TCP/DB dedup -> partial; **client-to-DB operation ID** -> end-to-end.
2. **Data corruption checks:** Ethernet/TCP/TLS checksums -> partial; **application-to-disk end-to-end checksums** -> end-to-end.
3. **Encryption:** Wi-Fi/TLS encrypts hops -> partial (compromised servers see plaintext); **end-to-end encryption + auth** -> end-to-end.

**Applying end-to-end thinking to databases (`Book p. 520 | PDF p. 542`):** Strong database guarantees (even serializability) do not prevent application bugs, bad user inputs, or corruption outside the DB. Avoiding heterogeneous distributed transactions pushes fault handling onto application code — making better abstractions for end-to-end correctness an open design frontier.

---

## 3. Enforcing Constraints

Common business constraints include **uniqueness** (usernames, email addresses, filenames, seat bookings) as well as non-negative balances, stock ≥ 0, and non-overlapping room bookings (`Book p. 521 | PDF p. 543`).

### 3.1 Uniqueness Constraints Require Consensus

If two clients concurrently claim the same username and must receive an immediate accept/reject answer, **one node must decide who wins** (`Book p. 521 | PDF p. 543`).
- Asynchronous multi-leader replication **cannot** guarantee immediate conflict-free uniqueness.
- Synchronous coordination (consensus / single leader) is **unavoidable** for strict uniqueness.
- **How to scale:** Partition by the unique value (e.g., hash of username or `request_id`), so each partition independently orders writes for its subset of keys.

---

### 3.2 Uniqueness in Log-Based Messaging

A partitioned log delivers **total order broadcast (= consensus, `Book p. 348`)** per partition (`Book p. 522 | PDF p. 544`):
1. Route all requests for the same unique key (e.g., username) to the **same partition**.
2. A **single-threaded stream processor** consumes that partition sequentially, holding a local set of claimed keys.
3. The first request wins (processor emits `accepted` to output stream); any subsequent request for the same key emits `rejected`.
4. The client waits for its outcome on the output stream (same pattern as Ch. 9, `Book p. 350`, and 1990s Bayou).

This scales horizontally by adding partitions and generalizes to **any** invariant where potentially conflicting writes share a partition key.

---

### 3.3 Multi-Partition Request Processing Without Atomic Commit

In Example 12-2, the transfer touches **three different partitions**: `request_id`, payer account `A`, and payee account `B` (`Book pp. 522–523 | PDF pp. 544–545`).

A traditional database uses **2PC atomic commit across all 3 partitions**, forcing cross-partition coordination that limits throughput. **A partitioned dataflow pipeline avoids atomic commit entirely:**

```mermaid
flowchart LR
    C["Client (request_id = R)"] -->|"1. Atomic Single-Message Write"| RLOG["Request Log (partitioned by R)"]
    RLOG --> SP["Stream Processor (Deterministic Fan-Out)"]
    SP -->|"2a. Debit A (carries R)"| DLOG["Debit Log (partitioned by A)"]
    SP -->|"2b. Credit B (carries R)"| CLOG["Credit Log (partitioned by B)"]
    DLOG --> PA["Account A Processor (dedup by R)"]
    CLOG --> PB["Account B Processor (dedup by R)"]
```

*Explanation:* Step 1 is a single-partition atomic append (`request_id = R`). Step 2 deterministically splits it into a debit for `A` and a credit for `B`, both tagged with `R`. If Step 2 crashes and replays, duplicate messages are emitted — and Step 3 safely deduplicates them using the end-to-end `request_id`.

- **Optional overdraft check (`Book p. 523 | PDF p. 545`):** Place a balance-validating stream processor (partitioned by payer account `A`) *before* appending to the request log in Step 1.

---

## 4. Timeliness and Integrity

Traditional ACID transactions conflate two very different properties under the single word *"consistency"* (`Book pp. 524–525 | PDF pp. 546–547`):

| Property | Definition | Violation Effect | Examples |
| :--- | :--- | :--- | :--- |
| **Timeliness** | Users observe an **up-to-date** state of the system | **Temporary** (*"eventual consistency"*) — heals when messages catch up | Linearizability (CAP's "C"), read-after-write |
| **Integrity** | **Absence of corruption** — no lost data, no contradictory/false data, derived views match source | **Permanent** (*"perpetual inconsistency"*) — requires explicit repair | ACID's "C", double-entry balance sums matching |

> **Core thesis (`Book p. 525 | PDF p. 547`):** *"Violations of timeliness are 'eventual consistency,' whereas violations of integrity are 'perpetual inconsistency.'"* For most applications, **integrity is far more important than timeliness** (a credit card statement arriving a day late is annoying; silently losing money or mis-summing a balance is catastrophic).

---

### 4.1 Correctness of Dataflow Systems

Dataflow **decouples timeliness from integrity** (`Book pp. 525–526 | PDF pp. 547–548`). It achieves strong **integrity without distributed atomic commit** using four mechanisms:
1. Represent the write operation as a **single atomic message** (event sourcing, `Book p. 457`).
2. Derive all downstream state updates using **deterministic derivation functions** (analogous to serial stored procedures, `Book p. 252`).
3. Pass an **end-to-end client-generated request ID** for duplicate suppression and idempotence.
4. Keep messages **immutable** so derived views can be reprocessed to recover from bugs (`Book p. 460`).

---

### 4.2 Loosely Interpreted Constraints & "The Cost of the Apology"

Not every uniqueness or balance constraint needs synchronous global consensus (`Book pp. 526–527 | PDF pp. 548–549`). Many real businesses accept **optimistic writes + post-hoc validation + compensating transactions**:
- Two users pick the same username -> apologize to the second and ask them to pick another.
- Warehouse stock hits zero (or a forklift crushes a box anyway!) -> apologize, backorder, or refund.
- Airlines and hotels intentionally **overbook** flights/rooms and compensate bumped passengers.
- Banks allow brief **overdrafts** (bounded by daily withdrawal limits and overdraft fees).

> **Key framing (`Book p. 527 | PDF p. 549`):** Validate *before* irreversible/expensive actions; otherwise measure the **"cost of the apology"** (trivial for a follow-up email, manageable for a card refund, hard for dispensed ATM cash). This requires **integrity**, NOT synchronous **timeliness**, on constraint checking.

---

### 4.3 Coordination-Avoiding Data Systems

Combining Section 12.3.1–12.3.4 yields **coordination-avoiding data systems** (`Book pp. 527–528 | PDF pp. 549–550`):
- Even multi-datacenter **async multi-leader replication** can preserve strong integrity (no lost/corrupted data) despite weak timeliness, allowing regions to operate independently during partitions.
- Keep serializable transactions at **small scope**; abandon heterogeneous XA transactions.
- Use synchronous coordination **only where strictly required** by business invariants.
- **The apology sweet spot (`Book p. 528 | PDF p. 550`):**
  - *Too little coordination* -> apologies from **inconsistencies** (double bookings, overdrafts).
  - *Too much coordination* -> apologies from **outages and poor performance**.
  - Zero apologies is impossible; choose the optimal balance for your business.

---

## 5. Trust, but Verify

Formal distributed-system models (Ch. 8, `Book p. 309`) pretend faults are cleanly binary (either a node works or crashes). **Physical reality is probabilistic** (`Book pp. 528–529 | PDF pp. 550–551`):
- Silent disk rot (`Book p. 227`), network errors evading TCP checksums (`Book p. 306`), cosmic-ray bit flips in memory.
- **Rowhammer:** pathological DRAM access patterns flip adjacent memory bits even on non-defective hardware (`Book p. 529 | PDF p. 551`).

### 5.1 Software Bugs Break Promises

Lower-level checksums never catch **software bugs** (`Book pp. 529–530 | PDF pp. 551–552`). Real examples cited in DDIA:
- A **MySQL** bug that broke uniqueness constraints.
- A **PostgreSQL** bug that allowed write skew under `SERIALIZABLE` isolation.
- Far more commonly: **application bugs** that misuse weak isolation levels or omit database constraints altogether.

### 5.2 Culture of Verification & Auditing

- Don't blindly trust storage guarantees — **verify them** (`Book p. 530 | PDF p. 552`).
- **Finance** assumes errors happen and invests heavily in **auditing**.
- **HDFS and Amazon S3** run continuous **data scrubbing** (re-reading files, comparing replicas, migrating off failing disks).
- Periodically **test restoring from backups** — an untested backup isn't a backup.
- ACID culture bred blind trust without audit tools; NoSQL weakened guarantees without adding audit tools either (`Book pp. 530–531 | PDF pp. 552–553`).

### 5.3 Designing for Auditable Data

- In-place mutable transactions (even with CDC) obscure *why* a row changed; transient app code isn't reproducible (`Book p. 531 | PDF p. 553`).
- **Event sourcing + deterministic derivation** provides built-in **provenance**, reproducible replay, parallel verification, and time-travel debugging.
- **End-to-end argument again (`Book pp. 531–532 | PDF pp. 553–554`):** End-to-end integrity checks implicitly verify disks, networks, services, and algorithms all at once. Like automated tests, continuous auditing gives teams **confidence to evolve systems faster**.

### 5.4 Tools for Auditable Data Systems

Tools discussed (`Book pp. 532–533 | PDF pp. 554–555`):
- **HSM-signed append-only logs:** prove logs weren't tampered with after writing (though they can't verify inputs were valid before signing).
- **Distributed ledgers / blockchains** (Bitcoin, Ethereum, Ripple, Stellar): replicas operated by mutually untrusting parties verify integrity and agree via consensus. Kleppmann is skeptical of BFT hype and wasteful Proof-of-Work, while valuing their **integrity-checking primitives**.
- **Merkle trees** (hash trees enabling efficient cryptographic membership/consistency proofs).
- **Certificate Transparency** (publicly auditable append-only logs for TLS/SSL certificates).

> **Additional implementation example — not in book:** Minimal Python sketch of a hash-chained, auditable event log verifying tamper-evidence from end to end (*note: hash chaining detects in-place tampering, **not tail truncation** — dropping the newest entries requires anchoring the latest root hash/length externally, e.g., via an HSM or Certificate Transparency-style witness*):
> ```python
> import hashlib, json
>
> def append_event(log: list, payload: dict) -> dict:
>     prev_hash = log[-1]["hash"] if log else "0" * 64
>     body = json.dumps({"seq": len(log), "prev": prev_hash, "payload": payload}, sort_keys=True)
>     entry = {"seq": len(log), "prev": prev_hash, "payload": payload, "hash": hashlib.sha256(body.encode()).hexdigest()}
>     log.append(entry)
>     return entry
>
> def verify_log(log: list) -> bool:
>     prev_hash = "0" * 64
>     for i, entry in enumerate(log):
>         body = json.dumps({"seq": entry["seq"], "prev": prev_hash, "payload": entry["payload"]}, sort_keys=True)
>         expected = hashlib.sha256(body.encode()).hexdigest()
>         if entry["seq"] != i or entry["prev"] != prev_hash or entry["hash"] != expected:
>             return False
>         prev_hash = entry["hash"]
>     return True
> ```

---

## 6. Key Takeaways from Section 12.3

- Lower-layer guarantees (TCP dedup, checksums, TLS, even DB serializability) are partial optimizations; **correctness requires end-to-end mechanisms** (client-generated operation IDs, end-to-end checks).
- **Strict uniqueness requires consensus**, which partitioned logs provide per key without global total ordering.
- **Multi-partition transfers** can avoid 2PC atomic commit via atomic single-message writes, deterministic fan-out, and end-to-end deduplication.
- **Integrity matters more than timeliness.** Decoupling them enables **coordination-avoiding systems** that trade rare, bounded apologies against far fewer outages.
- **Trust, but verify:** hardware fails (rowhammer), DBs have bugs, apps have more bugs — design for **auditability**, scrubbing, deterministic replay, and continuous verification.
