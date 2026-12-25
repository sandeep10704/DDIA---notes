# 05 — Trade-offs and Comparisons

> Source: *Designing Data-Intensive Applications*, Chapter 5 (**Book pp. 151–193 | PDF pp. 173–215**).

This reference consolidates every major trade-off matrix and decision rule from Chapter 5 into one side-by-side guide.

---

## 1. Replication Architectures: Single-Leader vs. Multi-Leader vs. Leaderless

| Dimension | Single-Leader | Multi-Leader | Leaderless (Dynamo-Style) |
|---|---|---|---|
| **Writable nodes** | Exactly 1 (leader) | Multiple (one per DC/device) | Any reachable replica (`n`) |
| **Write ordering** | Globally ordered by leader | No global order across leaders | No global order; version vectors track causality |
| **Write conflicts** | None (serialized at leader) | Yes — requires resolution | Yes — requires resolution (LWW, siblings, CRDTs) |
| **Failover required?** | Yes (complex, split-brain risk) | Only within a DC (cross-DC survives) | **No failover** |
| **Multi-DC write latency** | High (must reach single leader) | Low (local leader write) | Low (local DC quorum ack) |
| **Network partition tolerance** | Limited (minority side blocked from writes) | High (each leader accepts writes) | High (especially with sloppy quorums) |
| **Offline client support** | Poor | **Excellent** (e.g., CouchDB) | Possible via client-side sync |
| **Consistency guarantees** | Strongest (easy transactions, sync option) | Weak cross-DC (eventual unless constrained) | Probabilistic quorums (`w + r > n`) |
| **Operational complexity** | Lowest | High (conflicts, topology, auto-increment) | Moderate-High (app-level sibling merges, tuning) |
| **Representative systems** | PostgreSQL, MySQL, MongoDB, Oracle Data Guard, SQL Server AlwaysOn, Kafka, AWS DynamoDB | MySQL + Tungsten, Postgres BDR, Oracle GoldenGate, CouchDB, Google Docs, Etherpad | Amazon Dynamo, Riak, Cassandra, Voldemort |
| **Book reference** | pp. 152–161 \| PDF pp. 174–183 | pp. 168–177 \| PDF pp. 190–199 | pp. 177–191 \| PDF pp. 199–213 |

---

## 2. Synchronous vs. Semi-Synchronous vs. Asynchronous Replication

| Dimension | Synchronous (All Followers) | Semi-Synchronous (1 Sync + Rest Async) | Fully Asynchronous |
|---|---|---|---|
| **Leader waits before OK?** | Yes — for **all** followers | Yes — for **1** sync follower | No — responds immediately |
| **Data loss on leader crash** | None | None (at least 2 copies exist) | **Possible** (unreplicated writes lost) |
| **Write availability** | Very poor (any 1 outage halts writes) | Good (promotes async follower if sync dies) | Highest (writes proceed even if all followers down) |
| **Write latency** | Slowest (bound by slowest follower) | Moderate (bound by 1 sync follower) | Lowest |
| **Read scaling with many followers** | Impractical | Good (extra followers are async) | **Best** (dozens/hundreds of followers) |
| **Typical usage** | Rarely used for all followers | Common high-durability setups (e.g., Facebook MySQL) | Default for most read-scaling & geo-distributed setups |
| **Book reference** | p. 154 \| PDF p. 176 | p. 154 \| PDF p. 176 | pp. 154–155 \| PDF pp. 176–177 |

---

## 3. Replication Log Implementations

| Dimension | Statement-Based | WAL Shipping | Logical (Row-Based) | Trigger-Based |
|---|---|---|---|---|
| **What is logged?** | SQL statements (`INSERT`/`UPDATE`/`DELETE`) | Low-level byte changes to disk blocks | Row-level diffs (insert/update/delete + commit) | App-layer records written by triggers to a log table |
| **Compactness** | High (e.g., bulk `UPDATE`) | Moderate | Lower (logs every touched row) | Lowest (extra table + overhead) |
| **Nondeterminism (`NOW()`, `RAND()`)** | **Problematic** (needs replacement) | Safe (result bytes logged) | Safe (final row values logged) | Safe (if trigger logs final values) |
| **Storage-engine coupling** | Low | **Very tight** (byte-level) | Decoupled | Decoupled |
| **Zero-downtime rolling upgrades?** | Mostly (if SQL compatible) | **No** (leader & follower need matching version) | **Yes** | **Yes** |
| **External parsing / CDC friendly?** | Poor | Very poor | **Excellent** (CDC, warehouses, caches) | Good (customizable) |
| **Performance overhead** | Low | Lowest | Low–Moderate | **Highest** |
| **Cross-database replication?** | Rare | No | Possible with adapters | **Yes** (primary strength) |
| **Examples** | MySQL `< 5.1`, VoltDB (deterministic) | PostgreSQL, Oracle | MySQL binlog (row mode) | Databus (Oracle), Bucardo (Postgres) |
| **Book reference** | pp. 158–159 \| PDF pp. 180–181 | pp. 159–160 \| PDF pp. 181–182 | pp. 160–161 \| PDF pp. 182–183 | p. 161 \| PDF p. 183 |

---

## 4. Multi-Leader Replication Topologies

| Dimension | Circular | Star (Tree) | All-to-All |
|---|---|---|---|
| **Propagation path** | Ring: `L1 → L2 → L3 → L1` | Central root forwards to leaf leaders | Every leader sends directly to every other |
| **Loop prevention needed?** | Yes (node ID list tag on write) | Yes (node ID list tag on write) | No (direct hops) |
| **Single point of failure?** | **Yes** (1 failed node breaks ring) | **Yes** (1 failed node disconnects branch/root) | **No** (multiple paths) |
| **Propagation hops** | Highest (`O(n)`) | Low (`O(depth)`) | Lowest (`1` hop) |
| **Causality ordering issue?** | Less prone (serialized along path) | Less prone | **High risk** (writes overtake on fast vs slow links) |
| **Example / Default** | MySQL default multi-master | Hierarchical DC layouts | Postgres BDR, general mesh |
| **Book reference** | pp. 175–176 \| PDF pp. 197–198 | pp. 175–176 \| PDF pp. 197–198 | pp. 176–177 \| PDF pp. 198–199 |

---

## 5. Conflict Resolution Strategies

| Strategy | Convergence? | Data Loss Risk | Prompts User? | Best Fit |
|---|---|---|---|---|
| **Conflict avoidance (home DC)** | Yes (avoids conflict) | None (until DC fails) | No | Single-region users with rare DC moves |
| **LWW (timestamp)** | Yes | **High** (silently drops writes; clock skew!) | No | Immutable/write-once keys (UUID per write) |
| **Highest replica ID wins** | Yes | **High** (silently drops writes) | No | Almost never preferred for user data |
| **Simple merge / concat (`"B/C"`)** | Yes | Low (may look messy) | No | Tags, simple text notices |
| **Record conflict + resolve on write** | Yes | Depends on handler | No (runs in background) | Fast automated domain merges (e.g., Bucardo) |
| **Record conflict + resolve on read** | Yes | Lowest | Yes (app can prompt user) | Collaborative / offline apps (e.g., CouchDB) |
| **CRDTs / OT** | Yes (mathematically) | None (preserves intent & deletions) | No | Counters, sets, shopping carts, text editors (Riak 2.0, Google Docs) |

---

## 6. Consistency Models for Replication Lag (Summary)

| Model | Guarantee | Anomaly Prevented | Typical Implementation | Strength |
|---|---|---|---|---|
| **Eventual consistency** | If writes stop, replicas *eventually* converge | None during active lag | Default async replication | Weakest |
| **Read-your-writes (read-after-write)** | User always sees *their own* writes immediately | Missing own comment/edit after refresh | User-owned reads → leader; time window; client logical timestamp (LSN) | Stronger |
| **Monotonic reads** | Same user never sees time go *backward* across reads | Seeing a comment, refreshing, and seeing it vanish | Sticky routing (hash user ID → same replica) | Stronger |
| **Consistent prefix reads** | Causally ordered writes appear in the *same order* | Seeing the answer before the question | Co-locate causally related writes in same partition; track causal deps | Stronger |
| **Transactions / Linearizability** | Atomic, isolated, or globally real-time-consistent views | Lost updates, constraint violations, stale quorum reads | Covered in **Ch 7** & **Ch 9** | Strongest |

---

## 7. Architecture Decision Flowchart

```mermaid
flowchart TD
    Q1{"Need multi-DC local writes or offline clients?"}
    Q1 -- "No" --> SL["Use Single-Leader Replication"]
    SL --> Q2{"Can you tolerate data loss on leader crash?"}
    Q2 -- "No" --> SEMI["Semi-Synchronous (1 sync + async followers)"]
    Q2 -- "Yes" --> ASYNC["Asynchronous (fast writes, easy read scaling)"]

    Q1 -- "Yes" --> Q3{"Are you fine managing conflict resolution + no SQL joins?"}
    Q3 -- "Offline/SQL/Custom merge" --> ML["Use Multi-Leader Replication (prefer all-to-all + causal tracking)"]
    Q3 -- "High availability KV / tolerate eventual" --> LL["Use Leaderless / Dynamo-Style (tune n, w, r + version vectors)"]
```

**Diagram explanation:** This flowchart distills Chapter 5's core selection trade-off. Start with the simplest model—**single-leader**—unless you genuinely need low-latency writes across multiple datacenters, disconnected offline clients, or failover-free write availability. Only accept the complexity of multi-leader or leaderless conflict resolution when those requirements demand it.

---

> **Navigation:** Previous: [04-Leaderless-Replication.md](04-Leaderless-Replication.md) · Next: [06-Interview-Questions.md](06-Interview-Questions.md)
