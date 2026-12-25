# 02 — Databases and Streams

> **Source:** *Designing Data-Intensive Applications*, Chapter 11, **Book pp. 451–464 | PDF pp. 473–486**.

---

## 1. Bridging Databases and Streams

Earlier sections treated streams as user or sensor events. Kleppmann expands the lens (`Book p. 451 | PDF p. 473`): **a database write is itself an event**. A database's **replication log** (Ch. 5, `Book p. 158`) is literally a stream of write events produced by the leader and applied in order by followers. Applying the same events in the same order deterministically reproduces the same final state — the principle of **state machine replication** / **total order broadcast** (Ch. 9, `Book p. 348`).

---

## 2. Keeping Systems in Sync and the Dual-Write Problem

No single datastore satisfies every query pattern. Real architectures routinely combine an OLTP database, a cache, a full-text search index, and a data warehouse (`Book p. 452 | PDF p. 474`). Historically, ETL batch jobs kept them roughly synchronized by periodically dumping the entire database.

When teams want low latency, they often turn to **dual writes**: application code explicitly writes to the database *and* to the search index *and* to the cache. Dual writes suffer from **two severe problems** (`Book pp. 452–453 | PDF pp. 474–475`):

### Pitfall 1: Race Conditions (Silent Permanent Divergence)

Suppose Client 1 sets `X = A` and Client 2 sets `X = B`. Both write to the database first and then the search index (`Book p. 453 | PDF p. 475`, Figure 11-4):

```mermaid
sequenceDiagram
    participant C1 as "Client 1 (set X=A)"
    participant DB as "Database"
    participant SI as "Search Index"
    participant C2 as "Client 2 (set X=B)"

    C1->>DB: "set X = A"
    C2->>DB: "set X = B"
    Note over DB: "Final value: X = B"
    C2->>SI: "set X = B"
    C1->>SI: "set X = A"
    Note over SI: "Final value: X = A (INCONSISTENT!)"
```

*Explanation:* Network timing interleaves the writes in opposite orders across the two systems. Neither system raises an error, yet the database and search index are **permanently inconsistent**. Without concurrency detection such as version vectors (Ch. 5, `Book p. 184`), one write silently overwrites the other. *(Concept adapted from DDIA Figure 11-4, Book p. 453 | PDF p. 475.)*

### Pitfall 2: Partial Failure

One write may succeed while the other fails (network error, process crash). Guaranteeing both succeed or both roll back requires **atomic commit / two-phase commit (2PC)** (Ch. 9, `Book p. 354`), which is expensive and often unsupported across heterogeneous stores (e.g., PostgreSQL + Elasticsearch).

**Root cause:** There is **no single leader** defining write order across the database and the search index — the same conflict problem seen in multi-leader replication (Ch. 5, `Book p. 168`).

---

## 3. Change Data Capture (CDC)

**Change Data Capture (CDC)** solves dual writes by observing every change committed to a database and extracting those changes as an ordered stream that downstream systems consume (`Book pp. 454–455 | PDF pp. 476–477`, Figure 11-5). The source database becomes the **single leader**; search indexes, caches, and warehouses become **followers**. Using a **log-based message broker** preserves write order and avoids the reordering hazard of traditional brokers (Figure 11-2).

```mermaid
flowchart LR
    App["Application"] -->|"single write"| DB["Source OLTP Database (Leader)"]
    DB -->|"WAL / Binlog / Oplog"| CDC["CDC Connector"]
    CDC -->|"ordered stream"| Log["Log-Based Broker (e.g. Kafka)"]
    Log --> SI["Search Index (Follower)"]
    Log --> Cache["Cache (Follower)"]
    Log --> DW["Data Warehouse (Follower)"]
```

*Explanation:* The application writes only once to the source database. CDC reads the database's replication log and publishes committed changes in order to a durable log; each derived system consumes the stream asynchronously at its own pace. *(Concept adapted from DDIA Figure 11-5, Book p. 454 | PDF p. 476.)*

### Implementation Approaches & Tools

- **Database triggers (Ch. 5, `Book p. 161`):** Fragile and impose significant write overhead on the primary database.
- **Parsing the replication log:** Far more robust and lower overhead, though schema evolution requires care.
- **Systems cited in DDIA (`Book p. 454 | PDF p. 476`):** LinkedIn **Databus**, Facebook **Wormhole**, Yahoo! **Sherpa**, **Bottled Water** (PostgreSQL WAL), **Maxwell** and **Debezium** (MySQL binlog), **Mongoriver** (MongoDB oplog), and **Oracle GoldenGate**. **Kafka Connect** provides standardized integration into Kafka (`Book p. 456 | PDF p. 478`).

CDC is typically **asynchronous**, so a slow consumer never stalls the source database — at the cost of replication lag anomalies (Ch. 5, `Book p. 161`).

### Initial Snapshot

Because log retention is finite (and replaying years of history is slow), bootstrapping a brand-new derived system (e.g., a new search index) requires taking a **consistent snapshot** (Ch. 5, `Book p. 155`) corresponding to a known log offset, loading that snapshot, and then streaming all subsequent changes starting from that exact offset (`Book p. 455 | PDF p. 477`).

### Log Compaction

**Log compaction** works just like hash-index compaction in Bitcask (Ch. 3, `Book p. 72`, Figure 3-2) (`Book p. 456 | PDF p. 478`):

- The broker periodically scans the log in the background and discards older records that share the same key, retaining **only the latest value for each key**.
- Deleting a key appends a special record with a `null` value (a **tombstone**). During compaction, the tombstone signals that the key should be completely removed after consumers have had time to observe the deletion.
- Storage required depends only on the **current dataset size**, not the total number of historical writes.
- A new consumer can read a compacted topic from **offset 0** to rebuild the entire database state without ever querying the source database for a snapshot.
- Supported in **Apache Kafka**, effectively turning the broker into durable key-value storage.

### API Support for Change Streams

Some databases expose change streams directly as first-class APIs (`Book p. 456 | PDF p. 478`): **RethinkDB** (subscribe to live query updates), **Firebase** and **CouchDB** (change feeds), **Meteor** (exposes MongoDB oplog), and **VoltDB** (continuous export via insert-only stream tables of committed tuples).

---

## 4. Event Sourcing

Originating in the Domain-Driven Design (DDD) community, **event sourcing** stores every state change as an **immutable, append-only log of application-level events** (`Book pp. 457–458 | PDF pp. 479–480`). Updating or deleting prior events is discouraged or forbidden.

### CDC vs. Event Sourcing

| Dimension | Change Data Capture (CDC) | Event Sourcing |
| :--- | :--- | :--- |
| **Application awareness** | App uses database mutably as usual; unaware of CDC | App is explicitly designed around emitting immutable events |
| **Event granularity** | Low-level row/record mutations (new state after write) | High-level domain facts expressing **intent** |
| **Example** | `DELETE FROM enrollments` + `INSERT INTO feedback` | `StudentCancelledEnrollment(student, course, reason)` |
| **Log compaction** | Possible (latest row overrides old row per PK) | Generally **not** possible (every event adds meaning) |
| **Evolvability** | Consumers only see resulting DB changes | Easier to add new reactions later (e.g., notify waitlist) |

*(Concept grounded in `Book pp. 457–458 | PDF pp. 479–480`.)*

Event sourcing resembles the **chronicle data model** and a data warehouse's **star schema fact table** (Ch. 3, `Book p. 93`). It can be implemented with specialized tools such as **Event Store** or on top of conventional databases and log-based brokers.

### Deriving Current State from the Event Log

Users rarely want to read the entire history — they want the **current state** (e.g., what is currently in the shopping cart) (`Book p. 458 | PDF p. 480`). Applications apply a deterministic transformation from the write-optimized **event log** to the read-optimized **current state**.

Snapshots of derived state are strictly a **performance optimization** (to avoid replaying millions of events after a restart); the authoritative record remains the full immutable event log.

### Commands and Events

An incoming user request begins as a **command** (`Book p. 459 | PDF p. 481`). Unlike an event, a command **can be rejected** if validation fails (e.g., seat already sold, username already taken). Once validated and accepted, it becomes an immutable **event** — a recorded fact. Consumers of the event log **cannot reject events**, because other consumers may already have observed them.

Validation therefore must happen **before** publishing the event:
- Either synchronously within a **serializable transaction** that checks the constraint and atomically appends the event, or
- By splitting into two events: a tentative reservation event followed by a confirmation/rejection event after validation (mirroring linearizable storage built on total order broadcast, Ch. 9, `Book p. 350`).

---

## 5. State, Streams, and Immutability

Mutable application state and an append-only event log are **two sides of the same coin** (`Book pp. 459–460 | PDF pp. 481–482`, Figure 11-6). Kleppmann uses a calculus analogy:

$$\text{state}(t) = \int_{0}^{t} \text{events}(\tau)\,d\tau \qquad\qquad \text{change stream}(t) = \frac{d}{dt}\,\text{state}(t)$$

Integrating (replaying) the event stream produces current state; differentiating (taking changes of) mutable state yields the change stream. *(The second derivative has no useful meaning here, so the analogy stops at one level.)*

```mermaid
flowchart LR
    Log["Immutable Append-Only Event Log (Source of Truth)"]
    State["Current Mutable State (Cache / Materialized View)"]
    Log -->|"Integrate: replay / fold events"| State
    State -->|"Differentiate: CDC / replication log"| Log
```

*Explanation:* Any event log can be folded forward to materialize current state, and any stream of mutations to state can be captured as a changelog. Log compaction bridges the two by retaining only the latest state per key inside the log itself. *(Concept adapted from DDIA Figure 11-6, Book p. 460 | PDF p. 482.)*

> *"The truth is the log. The database is a cache of a subset of the log."* — Pat Helland (quoted in `Book p. 460 | PDF p. 482`).

### Advantages of Immutable Events (`Book pp. 460–461 | PDF pp. 482–483`)

1. **Accounting ledger auditability:** Like double-entry bookkeeping, errors are fixed with **compensating transactions** rather than erasing history.
2. **Recovery from buggy code:** A bug that writes bad data does not destructively overwrite good historical facts. Once fixed, derived views can be cleanly rebuilt.
3. **Richer analytical information:** Current state discards behavioral context. Knowing a user added item X to their cart and later removed it is valuable for recommendations — lost completely in a mutable table that only stores the final cart.

### Deriving Several Views & CQRS (`Book pp. 461–462 | PDF pp. 483–484`)

Separating the immutable write log from read views lets multiple downstream systems build tailored projections from the same truth — e.g., **Druid** (analytics ingesting from Kafka), **Pistachio** (KV store backed by a Kafka commit log), and **Kafka Connect** sinks.

This directly embodies **CQRS (Command Query Responsibility Segregation)**: the traditional assumption that data must be written in the exact schema used to query it is false. Normalization vs. denormalization debates dissolve when write logs stay simple and clean while each read view is denormalized for its exact query pattern (like Twitter's home timeline cache, Ch. 1, `Book p. 11`). Evolution becomes safer: build a new read view alongside the old one, verify it, switch traffic over, and decommission the old view — no risky in-place schema migrations.

### Concurrency Control (`Book pp. 462–463 | PDF pp. 484–485`)

- **Main downside:** Because derived views are usually updated asynchronously, a user who writes data and immediately reads a view may not see their own write (**read-your-writes** violation, Ch. 5, `Book p. 162`). Solutions: update the view synchronously in the same atomic transaction, or use linearizable storage via total order broadcast (Ch. 9, `Book p. 350`).
- **Main upside:** Self-contained events require only a **single atomic append**. When the event log and derived state share the same partitioning key, a **single-threaded consumer** updates state sequentially with **no locking or concurrency control** (mirroring Actual Serial Execution, Ch. 7, `Book p. 252`). Multi-partition atomic events are revisited in Chapter 12.

### Limitations of Immutability (`Book pp. 463–464 | PDF pp. 485–486`)

1. **High churn:** Small datasets with constant updates/deletes generate massive immutable logs, making compaction and garbage-collection performance critical.
2. **Administrative deletion:** Privacy laws (e.g., right to erasure), accidental secret leaks, or erroneous data require genuinely removing old data — appending a `"deleted"` event is insufficient. Tools attempt history rewriting (e.g., Datomic *excision*, Fossil *shunning*), but copy-on-write filesystems, SSD wear-leveling, and immutable backups mean data is often made *harder to retrieve* rather than physically erased everywhere.

---

## Additional Implementation Example — Not in Book

*(Additional implementation example — not in book. Minimal Python event-sourcing ledger with command validation, immutable events, compensating reversals, and a derived CQRS read view.)*

```python
from dataclasses import dataclass
from typing import Dict, List, Literal
import time


@dataclass(frozen=True)
class AccountEvent:
    seq: int
    account_id: str
    kind: Literal["DEPOSIT", "WITHDRAW", "REVERSAL"]
    amount_cents: int
    ts: float
    note: str = ""


class EventSourcedLedger:
    """Append-only event log + derived read view for current balances."""

    def __init__(self) -> None:
        self.events: List[AccountEvent] = []
        self._balances: Dict[str, int] = {}  # Derived read-optimized view

    # --- Write side (commands validated before becoming immutable events) ---
    def deposit(self, account_id: str, amount_cents: int, note: str = "") -> AccountEvent:
        if amount_cents <= 0:
            raise ValueError("Deposit must be positive")
        return self._append(account_id, "DEPOSIT", amount_cents, note)

    def withdraw(self, account_id: str, amount_cents: int, note: str = "") -> AccountEvent:
        if amount_cents <= 0:
            raise ValueError("Withdrawal must be positive")
        if self._balances.get(account_id, 0) < amount_cents:
            # Command rejected — NO event is appended
            raise ValueError("Insufficient funds")
        return self._append(account_id, "WITHDRAW", amount_cents, note)

    def reverse_event(self, original_seq: int, reason: str) -> AccountEvent:
        """Compensating event instead of mutating or deleting history.
        Statically reviewed, not executed (python3 unavailable in this sandbox).
        """
        if not hasattr(self, "_reversed_seqs"):
            self._reversed_seqs = set()
        if original_seq in self._reversed_seqs:
            raise ValueError(f"Event #{original_seq} was already reversed")
        orig = self.events[original_seq]
        # WITHDRAW subtracts balance, so its reversal adds +amount_cents.
        # DEPOSIT adds balance (and a REVERSAL already stores signed delta), so negate it.
        delta = orig.amount_cents if orig.kind == "WITHDRAW" else -orig.amount_cents
        self._reversed_seqs.add(original_seq)
        return self._append(orig.account_id, "REVERSAL", delta, f"Reverses #{original_seq}: {reason}")

    def _append(self, account_id: str, kind: str, amount_cents: int, note: str) -> AccountEvent:
        ev = AccountEvent(
            seq=len(self.events),
            account_id=account_id,
            kind=kind,  # type: ignore[arg-type]
            amount_cents=amount_cents,
            ts=time.time(),
            note=note,
        )
        self.events.append(ev)
        self._apply(ev)
        return ev

    # --- Read side (deterministic fold / projection) ---
    def _apply(self, ev: AccountEvent) -> None:
        cur = self._balances.get(ev.account_id, 0)
        if ev.kind == "DEPOSIT":
            self._balances[ev.account_id] = cur + ev.amount_cents
        elif ev.kind == "WITHDRAW":
            self._balances[ev.account_id] = cur - ev.amount_cents
        elif ev.kind == "REVERSAL":
            self._balances[ev.account_id] = cur + ev.amount_cents

    def rebuild_balances(self) -> Dict[str, int]:
        """Rebuild the entire materialized view from offset 0."""
        self._balances = {}
        for ev in self.events:
            self._apply(ev)
        return dict(self._balances)
```
