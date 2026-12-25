# 07 — Revision Notes (Chapter 5: Replication)

> Source: *Designing Data-Intensive Applications*, Chapter 5 (**Book pp. 151–197 | PDF pp. 173–219**).
> Designed for rapid 5-minute pre-interview or exam review.

---

## 1. Core Cheat Sheet

- **4 Reasons to Replicate:** Latency (geo-proximity), High availability (survive faults), Read scalability (throughput), Disconnected operation (offline). *(Book pp. 151, 170, 192 | PDF pp. 173, 192, 214)*
- **3 Replication Algorithms:** **Single-leader**, **Multi-leader**, **Leaderless** (Dynamo-style). *(Book p. 152 | PDF p. 174)*
- **Sync vs Semi-Sync vs Async:**
  - All-sync = any 1 outage halts writes (impractical).
  - **Semi-sync** = 1 sync follower + rest async (≥ 2 up-to-date copies).
  - **Async** = fast & scalable, **can lose acknowledged writes on leader crash**.
  - **Chain replication** = `Head → Middle → Tail`; writes to head, reads/acks from tail (Azure Storage).
- **New Follower Setup (4 Steps, Zero Downtime):** (1) Consistent snapshot → (2) Copy to follower → (3) Request log changes since exact **LSN / binlog coords** → (4) Replay backlog until caught up.
- **Failover Hazards:**
  - Discarded unreplicated async writes (durability broken).
  - External storage mismatch (**GitHub MySQL + Redis** reused auto-increment PKs!).
  - **Split brain** (2 leaders) → mitigated by **fencing / STONITH** (bad design can kill *both* nodes).
  - Timeout dilemma (too long = slow recovery; too short = flapping/cascade).
- **4 Replication Log Types:**
  - **Statement:** compact, breaks on `NOW()`/`RAND()`/order/side effects (VoltDB forces determinism).
  - **WAL shipping:** byte-level, tight coupling → **no rolling upgrades** (Postgres/Oracle physical).
  - **Logical (row-based):** decoupled → **rolling upgrades + CDC** (MySQL binlog row mode).
  - **Trigger-based:** app-layer, flexible, slow & bug-prone (Databus, Bucardo).
- **3 Replication Lag Guarantees (Eventual Consistency Is Vague!):**
  - **Read-your-writes (read-after-write):** see own updates (route own data/window/LSN to leader; centralize metadata for cross-device).
  - **Monotonic reads:** never see time go backward (sticky hash `user_id` → same replica).
  - **Consistent prefix reads:** answer never before question (co-locate causally related writes or track causal deps).
- **Multi-Leader Use Cases:** (1) Multi-DC, (2) Offline clients (CouchDB), (3) Collaborative editing (Google Docs, Etherpad). Rarely sensible in 1 DC!
- **Conflict Handling:**
  - Sync detection defeats multi-leader purpose.
  - Avoidance (home DC) fails on DC outage / user move.
  - **Convergence mandatory:** LWW loses data (+ clock skew!). Custom handlers (on write vs on read) are **row-level, not transactional**.
  - Auto-resolution: **CRDTs** (2-way merge, Riak 2.0), **Mergeable persistent data structures** (3-way merge, Git-like), **OT** (Google Docs/Etherpad).
  - **Semantic conflict trap:** Meeting room booking (different rows, same room/time!).
- **Topologies:**
  - **Circular & Star:** loop prevention via node-ID tag list; **1 failed node breaks flow** (MySQL default = circular).
  - **All-to-all:** no SPOF, **but writes can overtake** (`UPDATE` before `INSERT`) → needs **version vectors**, not timestamps.
- **Leaderless / Dynamo-Style:**
  - **No failover!** (*Dynamo ≠ AWS DynamoDB*, which is single-leader.)
  - Catch-up: **read repair** (hot keys) + **anti-entropy** (background, cold keys).
  - **Strict quorum:** **`w + r > n`** (overlap ≥ 1). Balanced: `n` odd, `w = r = (n+1)/2`.
  - **6 Quorum Failures:** sloppy quorum, concurrent writes/LWW, concurrent read+write, partial failed write (no rollback!), stale replica restore, non-linearizable timing.
  - **Sloppy quorum + hinted handoff:** high write availability, **breaks overlap** until handoff completes. (Default ON in Riak; OFF in Cassandra/Voldemort.)
- **Concurrency & Version Vectors:**
  - **`A → B` (happens-before):** B knows about A. **`A || B` (concurrent):** neither knows about the other (*NOT* physical wall-clock overlap!).
  - **Siblings:** concurrent values kept on server. Naive union resurrects deletions → use **tombstones** + CRDTs.
  - **Version vector:** version number **per replica, per key** (Riak 2.0 uses **dotted version vectors**, encoded as *causal context*). **Version vectors ≠ vector clocks** (version vectors compare *replica states*).

---

## 2. Essential Formulas & Rules of Thumb

| Formula / Rule | Meaning |
|---|---|
| `PDF page = Book page + 22` | Page offset for DDIA 1st Edition |
| `w + r > n` | Strict quorum overlap condition (≥ 1 overlapping node) |
| `w = r = (n + 1) / 2` (odd `n`) | Balanced majority quorum (tolerates `< n / 2` failures: 1 for `n=3`, 2 for `n=5`) |
| `w = n, r = 1` | Fast reads, zero write-failure tolerance |
| `w + r <= n` | High availability / low latency, probabilistic stale reads |
| `A → B`, `B → A`, or `A || B` | Trichotomy of causal ordering (happens-before vs concurrent) |

---

## 3. Common Pitfalls Checklist

- [ ] **Never assume async replication is sync** — always test behavior when lag hits minutes or hours.
- [ ] **Never use LWW for mutable business data** — silent data loss from concurrency *and* clock skew; safe only for write-once immutable keys (UUID per write).
- [ ] **Never confuse Dynamo with DynamoDB** — Dynamo (2007) = leaderless; DynamoDB = single-leader.
- [ ] **Never forget external caches/queues during failover** — auto-increment ID reuse can leak private data (GitHub MySQL + Redis).
- [ ] **Never expect `w + r > n` to guarantee linearizability** — treat `w, r` as probabilistic knobs.
- [ ] **Never ignore deletions when merging siblings** — add-only set union resurrects deleted items; use **tombstones**.
- [ ] **Never rely on wall-clock timestamps to fix all-to-all causal ordering** — use **version vectors**.
- [ ] **Never confuse star topology with Ch 3's star schema** — completely unrelated concepts.

---

## 4. Real-World Systems Map

| System | Replication Model | Key DDIA Detail |
|---|---|---|
| **PostgreSQL** | Single-leader (WAL) / BDR (multi-leader) | LSN, hot vs warm standby; BDR lacked causal ordering `[27]` |
| **MySQL** | Single-leader / Tungsten (multi-leader) | Binlog coords, row vs statement mode; circular default; semi-sync at Facebook |
| **Oracle Data Guard / GoldenGate** | Single / Multi-leader | Physical logs vs log-reading CDC; Databus uses triggers/logs |
| **SQL Server AlwaysOn / Azure Storage** | Single-leader / Chain replication | Azure Storage uses chain replication `[10, 11]` |
| **MongoDB, RethinkDB, Espresso, Kafka, RabbitMQ HA, DynamoDB** | Single-leader | Leader-based despite NoSQL/broker category |
| **VoltDB** | Single-leader (statement log) | Safe statement replication via deterministic transactions |
| **CouchDB** | Multi-leader | Built for offline sync; on-read conflict resolution |
| **Google Docs / Etherpad** | Multi-leader | Keystroke-level OT |
| **Riak (2.0)** | Leaderless (Dynamo-style) | Dotted version vectors (*causal context*), CRDTs, sloppy quorum ON by default, `n` within 1 DC |
| **Cassandra** | Leaderless (Dynamo-style) | LWW only, sloppy quorum OFF by default, `n` across DCs |
| **Voldemort** | Leaderless (Dynamo-style) | Sloppy quorum OFF by default, lacked anti-entropy `[p. 179]`, `n` across DCs |

---

## 5. Page-Indexed Glossary

| Term | Short Definition | Book / PDF Page |
|---|---|---|
| **Anti-entropy process** | Background job comparing replicas and copying missing data | p. 179 \| PDF p. 201 |
| **Binlog coordinates** | MySQL's exact position marker in the replication log | p. 156 \| PDF p. 178 |
| **Causal context** | Riak's encoded string representation of a version vector | p. 191 \| PDF p. 213 |
| **Chain replication** | Linear pipeline of replicas (head accepts writes, tail acks/reads) | p. 155 \| PDF p. 177 |
| **Concurrent (`A \|\| B`)** | Neither operation happens before the other (causally unaware) | p. 186 \| PDF p. 208 |
| **Consistent prefix reads** | Causally ordered writes appear in the same order when read | p. 165 \| PDF p. 187 |
| **Convergence** | All replicas reach the same final value after replication | p. 172 \| PDF p. 194 |
| **CRDT** | Conflict-free replicated datatype with safe automatic 2-way merge | p. 174 \| PDF p. 196 |
| **Dotted version vector** | Enhanced version vector used in Riak 2.0 | p. 191 \| PDF p. 213 |
| **Eventual consistency** | Replicas converge eventually once writes stop (unbounded lag) | p. 162 \| PDF p. 184 |
| **Failover** | Promoting a follower to leader and reconfiguring clients/followers | p. 156 \| PDF p. 178 |
| **Fencing / STONITH** | Shutting down a suspected-dead leader to stop split brain | p. 158 \| PDF p. 180 |
| **Happens-before (`A → B`)** | Causal dependency: B knows about or builds on A | p. 186 \| PDF p. 208 |
| **Hinted handoff** | Forwarding temporary sloppy-quorum writes back to home nodes | p. 183 \| PDF p. 205 |
| **Last Write Wins (LWW)** | Picking highest timestamp write and discarding others (loses data) | pp. 172, 186 \| PDF pp. 194, 208 |
| **Logical (row-based) log** | Engine-agnostic row-level replication log (enables upgrades & CDC) | p. 160 \| PDF p. 182 |
| **LSN** | Log sequence number (PostgreSQL replication log position) | p. 156 \| PDF p. 178 |
| **Monotonic reads** | User never sees older data after reading newer data | p. 164 \| PDF p. 186 |
| **OT** | Operational transformation for concurrent ordered-list editing | p. 174 \| PDF p. 196 |
| **PBS** | Probabilistically Bounded Staleness (modeling stale read rates) | p. 183 \| PDF p. 205 |
| **Read-after-write / Read-your-writes** | User always sees their own writes immediately | p. 163 \| PDF p. 185 |
| **Read repair** | Client writes newest version back to stale replicas during read | p. 178 \| PDF p. 200 |
| **Semi-synchronous** | 1 synchronous follower + remaining asynchronous followers | p. 154 \| PDF p. 176 |
| **Siblings** | Multiple concurrent conflicting values retained on a replica | p. 190 \| PDF p. 212 |
| **Sloppy quorum** | Accepting writes/reads on non-home nodes during network partition | p. 183 \| PDF p. 205 |
| **Split brain** | Two nodes both act as leader simultaneously | p. 158 \| PDF p. 180 |
| **Strict quorum** | `w + r > n` across the designated `n` home nodes | p. 179 \| PDF p. 201 |
| **Tombstone** | Deletion marker preserving removal intent during sibling merges | p. 191 \| PDF p. 213 |
| **Version vector** | Per-replica, per-key version numbers comparing replica states | p. 191 \| PDF p. 213 |
| **WAL shipping** | Sending storage engine's byte-level append-only log to followers | p. 159 \| PDF p. 181 |

---

> **Navigation:** Previous: [06-Interview-Questions.md](06-Interview-Questions.md) · Back to: [README.md](README.md)
