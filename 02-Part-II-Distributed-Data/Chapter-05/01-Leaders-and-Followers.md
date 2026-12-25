# 01 — Leaders and Followers (Single-Leader Replication)

> Source: *Designing Data-Intensive Applications*, Chapter 5 (**Book pp. 152–161 | PDF pp. 174–183**).

---

## 1. Core Architecture: Leader-Based Replication

Each node that stores a copy of the database is called a **replica** (Book p. 152 | PDF p. 174). When writes arrive, every replica must eventually process them; otherwise they drift apart. The most common solution is **leader-based replication** (also called **active/passive** or **master–slave** replication) (Book p. 152 | PDF p. 174):

1. One replica is designated the **leader** (master or primary). All **writes** go exclusively to the leader, which writes them to its local storage first.
2. All other replicas are **followers** (read replicas, slaves, secondaries, or hot standbys—PostgreSQL distinguishes *hot standby*, which accepts read queries, from *warm standby*, which does not; Book p. 152 fn. i | PDF p. 174). Whenever the leader writes data, it sends a **replication log** (or **change stream**) to every follower. Followers apply the writes in the **exact same order** as the leader.
3. **Reads** may be served by the leader *or* any follower, while followers are read-only from a client's perspective (Book p. 153 | PDF p. 175).

```mermaid
flowchart LR
    C1["Client (Write)"] -->|"1. Write request"| L["Leader (Primary)"]
    L -->|"2. Replication log / change stream"| F1["Follower 1 (Read Replica)"]
    L -->|"2. Replication log / change stream"| F2["Follower 2 (Read Replica)"]
    C2["Client (Read)"] -.->|"Read query"| L
    C2 -.->|"Read query"| F1
    C2 -.->|"Read query"| F2
```

**Diagram explanation:** Based on Figure 5-1 (Book p. 153 | PDF p. 175), clients send all mutations to the single leader, which durably records them and streams ordered changes to followers. Read queries can be routed to either the leader or any follower, keeping write ordering simple and centralized.

**Real-world systems using single-leader replication** (Book p. 153 | PDF p. 175):
- Relational databases: **PostgreSQL** (since 9.0), **MySQL**, **Oracle Data Guard**, **SQL Server AlwaysOn Availability Groups**.
- Nonrelational databases: **MongoDB**, **RethinkDB**, **Espresso** (LinkedIn).
- Message brokers & block devices: **Apache Kafka** (intra-cluster), **RabbitMQ** (highly available queues), **DRBD** (networked block device).

> *Historical note:* The principles of replication have changed little since the 1970s, but mainstream adoption in web services made eventual consistency and failover edge cases visible to far more developers (Book p. 152 | PDF p. 174).

---

## 2. Synchronous vs. Asynchronous vs. Semi-Synchronous Replication

A fundamental design knob in leader-based replication is whether the leader **waits** for followers to confirm receipt before acknowledging a write to the client (Book pp. 153–155 | PDF pp. 175–177).

```mermaid
sequenceDiagram
    participant U as Client
    participant L as Leader
    participant F1 as "Follower 1 (Sync)"
    participant F2 as "Follower 2 (Async)"

    U->>L: Write update
    L->>F1: Replicate write (sync)
    L->>F2: Replicate write (async)
    F1-->>L: OK (persisted)
    Note over L: Leader waits ONLY for F1
    L-->>U: Write OK
    Note over F2: Network delay / lag
    F2-->>L: OK (arrives later)
```

**Diagram explanation:** Adapted from Figure 5-2 (Book p. 154 | PDF p. 176), this illustrates **semi-synchronous** replication. The leader blocks until synchronous Follower 1 confirms the write, then acknowledges the client immediately. Asynchronous Follower 2 receives the change later, so the client may see `"OK"` while Follower 2 still lags behind.

### Synchronous Replication
- **Advantage:** Guaranteed up-to-date copy on the follower. If the leader suddenly dies, the data is still present on the synchronous follower (Book p. 154 | PDF p. 176).
- **Disadvantage:** If the synchronous follower is down, crashed, or unreachable over the network, **the leader cannot process any writes**—it must block until the follower recovers.
- **Why not make ALL followers synchronous?** In practice, any single node outage or network hiccup would bring the entire system to a halt (Book p. 154 | PDF p. 176).

### Semi-Synchronous Replication
- Exactly **one** follower is synchronous, and all others are asynchronous (Book p. 154 | PDF p. 176).
- If the synchronous follower becomes unavailable or slow, one of the asynchronous followers is promoted to synchronous.
- Guarantees at least **two** up-to-date copies of the data (leader + 1 synchronous follower) at all times. Used in production systems such as Facebook's MySQL deployment (ref `[7]`, Book p. 154 | PDF p. 176).

### Fully Asynchronous Replication
- The leader sends replication messages and responds `"OK"` to the client **without waiting** for any follower.
- **Advantage:** Leader continues processing writes even if *all* followers fall behind or go offline.
- **Disadvantage:** **Weakened durability.** If the leader fails and is unrecoverable, any writes not yet replicated to followers are **permanently lost**, even though clients received confirmation (Book p. 155 | PDF p. 177).
- Despite that risk, fully asynchronous replication is widely used, especially with many or geographically distributed followers.

### Research Highlight: Chain Replication
Kleppmann highlights **chain replication** (Book p. 155 | PDF p. 177, refs `[8, 9]`), a synchronous variant successfully used in **Microsoft Azure Storage** (`[10, 11]`). Replicas are arranged in a linear chain (`Head -> Middle -> Tail`): writes enter at the head and propagate sequentially to the tail, which confirms the commit, while reads are served by the tail (ensuring strong consistency; CRAQ extends it for read scaling). Replication consistency links deeply to **consensus** (covered in Chapter 9).

---

## 3. Setting Up New Followers (Zero Downtime)

Naively copying database files from leader to follower does **not** work because the database is constantly changing—different files copied at different moments yield an inconsistent state (Book p. 155 | PDF p. 177). Locking the database to freeze writes violates high availability.

Instead, setting up a new follower follows a 4-step online workflow (Book pp. 155–156 | PDF pp. 177–178):

```mermaid
flowchart LR
    S1["1. Take consistent snapshot on leader"] --> S2["2. Copy snapshot to new follower"]
    S2 --> S3["3. Request changes since snapshot position (LSN / binlog coordinates)"]
    S3 --> S4["4. Process backlog until caught up, then stream live"]
```

**Diagram explanation:** A new follower avoids locking the leader by combining a point-in-time consistent snapshot with an exact replication log offset so it can replay only the mutations that occurred during and after the copy.

1. Take a **consistent snapshot** of the leader's database at some point in time without locking the whole database (e.g., `innobackupex` / Percona Xtrabackup for MySQL, ref `[12]`).
2. Copy the snapshot to the new follower node.
3. The follower connects to the leader and requests all changes since the snapshot was taken. This requires the snapshot to be tied to an exact position in the replication log:
   - **PostgreSQL:** **log sequence number (LSN)**
   - **MySQL:** **binlog coordinates** (file name + byte offset)
4. The follower processes the backlog of changes until it is **caught up**, then seamlessly switches to streaming new writes.

*(Additional implementation example — not in book)*: In PostgreSQL, inspecting the current replication LSN and verifying replica lag typically looks like:
```sql
-- On the leader: check connected followers and replication lag in bytes
SELECT client_addr,
       state,
       pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS replay_lag_bytes
FROM pg_stat_replication;
```
*(In PostgreSQL versions prior to 10, `pg_current_xlog_location()` and `pg_xlog_location_diff()` were used instead.)*

---

## 4. Handling Node Outages

Outages occur both from **unexpected faults** (hardware failure, crash, network cut) and **planned maintenance** (e.g., rebooting a node for a kernel security patch) (Book p. 156 | PDF p. 178).

### Follower Failure: Catch-Up Recovery
Every follower maintains a local disk log of the changes it received from the leader. After a crash or network interruption, the follower knows the **last transaction processed** before the fault. Upon restarting, it reconnects to the leader and requests all subsequent changes, catching up smoothly (Book p. 156 | PDF p. 178).

### Leader Failure: Failover
Promoting a follower to become the new leader, reconfiguring clients to write to it, and configuring other followers to consume from it is called **failover** (Book p. 156 | PDF p. 178). It can be manual or automatic.

An **automatic failover** typically executes three steps (Book pp. 156–157 | PDF pp. 178–179):
1. **Determining that the leader has failed:** Because crashes, power loss, and network partitions look identical remotely, systems use a **timeout** (e.g., no response to periodic heartbeats for 30 seconds).
2. **Choosing a new leader:** Either via an **election** among remaining replicas or appointment by a previously elected **controller node**. The best candidate is the replica with the **most up-to-date data** (minimizing data loss). Getting nodes to agree on a single leader is a **consensus** problem (Chapter 9).
3. **Reconfiguring the system to use the new leader:** Clients must route writes to the new leader (request routing, Chapter 6, Book p. 214), and if the old leader returns later, it must recognize the new leader and step down as a **follower**.

### What Can Go Wrong During Failover?
Kleppmann flags four major failover hazards (Book pp. 157–158 | PDF pp. 179–180):

1. **Lost unreplicated writes (async replication):** If the new leader lagged behind the old leader and starts accepting conflicting writes, the old leader cannot keep its unreplicated writes when it rejoins. The most common solution is to **discard the old leader's unreplicated writes**, violating durability guarantees promised to clients.
2. **Dangerous mismatch with external storage systems (GitHub incident, ref `[13]`):** Discarding writes is catastrophic when other systems depend on the database's state. In a famous GitHub incident, an out-of-date MySQL follower was promoted; its **auto-increment primary key counter** lagged behind the old leader, so it **reused primary keys** that the old leader had already assigned. Because those IDs were also stored in **Redis**, private user data from Redis was exposed to the wrong users!
3. **Split brain:** In certain fault scenarios (e.g., network partition), **two nodes both believe they are the leader**. If both accept writes without conflict resolution, data is silently lost or corrupted. As a safety catch, some systems shut down one node automatically—known as **fencing** or **STONITH** (*Shoot The Other Node In The Head*, Book p. 158 fn. ii | PDF p. 180; see also fencing tokens in Ch 8, Book p. 301). However, poorly designed fencing can accidentally shut down *both* nodes (ref `[14]`).
4. **Timeout trade-off:** What is the right failure-detection timeout?
   - **Too long:** Slow recovery after a real leader crash.
   - **Too short:** Unnecessary failovers triggered by temporary load spikes or brief network glitches, which often **worsen** an already overloaded system.

Because of these subtle, real-world failure modes, many operations teams **prefer manual failover** even when automated failover software is available (Book p. 158 | PDF p. 180).

---

## 5. Implementation of Replication Logs

How does the leader actually transmit changes to followers? DDIA compares four mechanisms (Book pp. 158–161 | PDF pp. 180–183):

### 5.1 Statement-Based Replication
The leader logs every write **SQL statement** (`INSERT`, `UPDATE`, `DELETE`) and forwards the statement text to followers, which parse and execute it as if sent by a client (Book pp. 158–159 | PDF pp. 180–181).

**Where it breaks down:**
- **Nondeterministic functions:** `NOW()` returns different timestamps on each replica; `RAND()` returns different random numbers.
- **Auto-incrementing columns & data-dependent updates:** `UPDATE ... WHERE <condition>` depends on existing data, so statements must execute in the **exact same order** on every replica (limiting concurrency).
- **Side effects:** Triggers, stored procedures, and user-defined functions (UDFs) behave inconsistently unless strictly deterministic.

**Workarounds & usage:** The leader can replace nondeterministic calls with fixed values before logging, though edge cases proliferate. MySQL `< 5.1` used statement-based replication (still selectable because it is compact), falling back to row-based when nondeterminism is detected. **VoltDB** uses statement-based replication safely by requiring all transactions to be strictly deterministic (ref `[15]`).

### 5.2 Write-Ahead Log (WAL) Shipping
Storage engines already maintain an append-only log before modifying on-disk structures—for SSTables/LSM-trees it is the primary storage structure, and for B-trees it is the crash-recovery WAL (Chapter 3, Book pp. 76, 79). **WAL shipping** sends this exact log over the network to followers, which rebuild an identical copy of the byte-level data structures (Book pp. 159–160 | PDF pp. 181–182).

- **Used by:** **PostgreSQL**, **Oracle** (ref `[16]`).
- **Key weakness:** WAL encodes data at an **extremely low level** (which bytes changed in which disk blocks). This tightly couples replication to the **storage engine version and format**.
- **Operational consequence:** You typically **cannot** run different database versions on leader and followers. Thus, upgrading database software requires **downtime** instead of a rolling zero-downtime upgrade (upgrade followers first, then failover).

### 5.3 Logical (Row-Based) Log Replication
To decouple replication from storage-engine internals, a **logical log** records changes at the **row granularity** (Book pp. 160–161 | PDF pp. 182–183):
- **Insert:** new values of all columns.
- **Delete:** information uniquely identifying the deleted row (usually primary key; if no PK, old values of all columns).
- **Update:** unique row identifier + new values of all columns (or just changed columns).

A transaction modifying multiple rows generates several row records followed by a **commit record**. MySQL's **binlog** in row-based mode uses this approach (ref `[17]`).

**Key advantages:**
- **Decoupled from storage engine:** Allows leaders and followers to run **different database versions** or even different storage engines → enables **zero-downtime rolling upgrades** (Book p. 160 | PDF p. 182).
- **Easier for external applications to parse:** Powers **Change Data Capture (CDC)**—streaming database mutations to data warehouses, search indexes, or caches (e.g., Facebook Wormhole ref `[18]`; covered in depth in Chapter 11).

### 5.4 Trigger-Based Replication
The three mechanisms above are built into the database engine without application involvement. **Trigger-based replication** moves replication up to the **application layer** using database **triggers** and **stored procedures** (Book p. 161 | PDF p. 183). A trigger fires automatically on writes and inserts a change record into a separate logging table, which an external process reads and forwards.

- **Use cases:** Replicating only a subset of data, cross-database-engine replication, or custom conflict-resolution logic.
- **Examples:** **Databus** for Oracle (ref `[20]`), **Bucardo** for PostgreSQL (ref `[21]`). (**Oracle GoldenGate**, ref `[19]`, provides similar flexibility by reading database logs instead of using triggers.)
- **Trade-offs:** Higher overhead, more error-prone, and more limited than built-in replication—but maximally flexible.

> **Quick Cross-Reference:** For a side-by-side comparison matrix of sync/semi-sync/async modes and all four replication log formats, see [05-Tradeoffs-and-Comparisons.md](05-Tradeoffs-and-Comparisons.md).

---

> **Navigation:** Previous: [README.md](README.md) · Next: [02-Problems-with-Replication-Lag.md](02-Problems-with-Replication-Lag.md)
