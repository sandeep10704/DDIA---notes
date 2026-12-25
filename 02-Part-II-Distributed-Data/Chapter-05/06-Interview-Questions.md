# 06 — Interview Questions & Answers (Chapter 5: Replication)

> Source: *Designing Data-Intensive Applications*, Chapter 5 (**Book pp. 151–197 | PDF pp. 173–219**).
> Structured into **10 Beginner**, **10 Intermediate**, **10 Advanced**, and **5 Scenario-Based System Design** questions—every answer explains the underlying reasoning and trade-offs.

---

## Beginner Questions (1–10)

### Q1. What are the main reasons to replicate data across multiple machines?
**Answer:** DDIA highlights three primary reasons in the chapter introduction (Book p. 151 | PDF p. 173) plus a fourth in multi-leader/summary discussions (Book pp. 170, 192 | PDF pp. 192, 214):
1. **Low latency:** Keeping copies geographically close to users avoids cross-continent round trips.
2. **High availability / fault tolerance:** If one machine or datacenter fails, surviving replicas continue serving traffic.
3. **Read scalability:** Adding read replicas scales out read throughput across more machines.
4. **Disconnected operation:** Replicating data locally on client devices lets apps function offline and sync later.
The hard part isn't copying static data—it's keeping replicas consistent as **writes change the data**.

### Q2. What is the difference between a leader and a follower in single-leader replication?
**Answer:** In **single-leader (active/passive, master–slave)** replication (Book pp. 152–153 | PDF pp. 174–175), **exactly one node (the leader)** accepts all writes, persists them locally, and streams the ordered changes to **followers (read replicas, secondaries, hot standbys)** via a replication log. Followers apply those writes in the **exact same order** and are **read-only** to clients. Read queries can go to either the leader or any follower. This avoids write conflicts entirely because writes are serialized at one place.

### Q3. Why is it impractical to make ALL followers synchronous in a single-leader database?
**Answer:** Under synchronous replication, the leader must wait for confirmation from every synchronous follower before acknowledging a write (Book p. 154 | PDF p. 176). If *all* followers are synchronous, **any single follower outage, reboot, or network glitch halts all writes across the entire system**. As the cluster grows, the probability that at least one node is down or slow approaches 100%, destroying write availability.

### Q4. What is semi-synchronous replication, and what does it guarantee?
**Answer:** In **semi-synchronous replication** (Book p. 154 | PDF p. 176), **one follower is synchronous** and all other followers are asynchronous. If that synchronous follower becomes slow or unavailable, an asynchronous follower is promoted to synchronous. It guarantees at least **two up-to-date copies** of the data (the leader + 1 synchronous follower), balancing durability against write availability.

### Q5. How do you add a new follower to a live leader-based database without taking downtime?
**Answer:** Copying raw data files directly fails because files change mid-copy, and locking the database violates availability. Instead, use a **4-step process** (Book pp. 155–156 | PDF pp. 177–178):
1. Take a **consistent snapshot** of the leader without locking the whole database (e.g., `innobackupex` for MySQL).
2. Copy the snapshot to the new follower.
3. Have the follower connect to the leader and request all changes **since the snapshot position** (PostgreSQL **LSN** or MySQL **binlog coordinates**).
4. Process the backlog until **caught up**, then stream live changes.

### Q6. What is "eventual consistency," and why is the word "eventually" vague?
**Answer:** In an asynchronously replicated system, reading from a lagging follower can return stale data; if writes stop and we wait, followers will *eventually* catch up and match the leader (Book p. 162 | PDF p. 184). It is deliberately vague because it provides **no upper bound on replication lag**—lag might be `< 100 ms` normally, yet spike to seconds or minutes during traffic bursts or network congestion. Notably, eventual consistency applies to *both* NoSQL stores and asynchronously replicated relational databases.

### Q7. Explain read-your-writes (read-after-write) consistency with an example.
**Answer:** **Read-after-write consistency** guarantees that if a user submits an update and reloads the page, **they always see their own update**—without promising anything about other users' updates (Book p. 163 | PDF p. 185). Example: User 1234 posts a comment (written to the leader), immediately refreshes, and hits a lagging follower that doesn't have the comment yet. Without read-after-write consistency, the user thinks their comment was lost and resubmits it.

### Q8. What is the difference between monotonic reads and eventual consistency?
**Answer:** Eventual consistency allows sequential reads from different followers to return *older* data after having seen *newer* data (time appears to go backward—e.g., seeing a comment, refreshing, and watching it vanish). **Monotonic reads** (Book pp. 164–165 | PDF pp. 186–187) prevents that regression for an individual user—once a user reads a version of data, subsequent reads will never return an earlier version. It is typically implemented by routing each user to the **same replica** (sticky hashing by user ID).

### Q9. What is a replication lag "consistent prefix" violation?
**Answer:** **Consistent prefix reads** guarantees that if a sequence of writes occurs in a certain causal order, any observer reading them sees them in that **same order** (Book pp. 165–166 | PDF pp. 187–188). Without it—especially in partitioned databases where different partitions replicate at different speeds—an observer can see the **answer before the question** (e.g., Mrs. Cake's reply arriving before Mr. Poons's question).

### Q10. What does the quorum formula `w + r > n` mean in leaderless replication?
**Answer:** With **`n`** replicas, every write must be acknowledged by **`w`** nodes, and every read must query **`r`** nodes (Book pp. 179–180 | PDF pp. 201–202). Requiring **`w + r > n`** guarantees by the pigeonhole principle that the set of nodes written to and the set of nodes read from **overlap by at least one node**, so the read expects to observe the latest version (assuming strict quorums and no edge-case failures).

---

## Intermediate Questions (11–20)

### Q11. Walk through the 3 steps of automatic failover and explain why teams often prefer manual failover.
**Answer:** Automatic failover (Book pp. 156–158 | PDF pp. 178–180) performs: (1) **Failure detection** via heartbeat timeouts (e.g., 30s), (2) **Leader election** (choosing the most up-to-date replica via majority vote or controller—a consensus problem), and (3) **Reconfiguration** (routing client writes to the new leader and making the returning old leader step down as follower). Teams often prefer **manual failover** because automation risks discarding unreplicated async writes, mismatching external stores (e.g., PK reuse), **split brain** (two leaders accepting conflicting writes), faulty **STONITH/fencing** killing both nodes, and flapping caused by too-short timeouts during transient load spikes.

### Q12. What happened in the GitHub MySQL + Redis failover incident, and what general lesson does it teach?
**Answer:** During failover (Book p. 157 | PDF p. 179, ref `[13]`), an out-of-date MySQL follower was promoted to leader. Its **auto-increment primary key counter** lagged behind the old leader, so it **reused primary keys** that had already been issued by the old leader and stored in **Redis**. Users suddenly received **private data from Redis belonging to other users**. Lesson: discarding unreplicated writes during failover is especially dangerous when **external systems (caches, queues, search indexes)** reference primary keys or state derived from the database.

### Q13. Why does WAL shipping prevent zero-downtime rolling upgrades, while logical (row-based) replication enables them?
**Answer:** **WAL shipping** streams the storage engine's **low-level byte changes to disk blocks** (Book pp. 159–160 | PDF pp. 181–182). Because different database versions often alter on-disk storage formats, followers usually cannot apply a WAL from a different version—forcing downtime during upgrades. **Logical (row-based) replication** encodes changes as row inserts/updates/deletes decoupled from storage internals (Book pp. 160–161 | PDF pp. 182–183), letting leader and followers run different versions (upgrade followers first, then fail over) and making the log easy for external **CDC** consumers to parse.

### Q14. List three ways statement-based replication can break across replicas.
**Answer:** (Book pp. 158–159 | PDF pp. 180–181):
1. **Nondeterministic functions:** `NOW()` or `RAND()` evaluate differently on each replica.
2. **Auto-increment / data-dependent queries:** `UPDATE ... WHERE <condition>` yields different results unless executed in the exact same order (restricting concurrency).
3. **Side effects:** Triggers, stored procedures, and UDFs can diverge unless strictly deterministic.
VoltDB avoids these pitfalls by requiring **all transactions to be deterministic**.

### Q15. How do you implement read-after-write consistency across a user's MULTIPLE devices (e.g., laptop + phone)?
**Answer:** Single-device techniques fail cross-device (Book p. 164 | PDF p. 186):
- Storing the "last write timestamp" inside the client app's local memory won't help when the user switches from desktop to mobile → **metadata must be centralized**.
- Desktop (broadband) and mobile (cellular) may route to **different datacenters** → requests from all of a user's devices may need to route to the **same datacenter** (specifically the one holding the leader for writes/user-owned reads).

### Q16. Why does multi-leader replication rarely make sense within a single datacenter, and what are its three real use cases?
**Answer:** Inside one datacenter, network latency is already sub-millisecond, so the complexity of write conflicts and topology management outweighs any benefit (Book p. 168 | PDF p. 190). Its three valid use cases are:
1. **Multi-datacenter operation** (lower local write latency, surviving DC outages, tolerating flaky inter-DC links).
2. **Offline-capable clients** (each device is a local leader syncing hours/days later, e.g., CouchDB).
3. **Real-time collaborative editing** (keystroke-level lock-free updates, e.g., Etherpad, Google Docs).

### Q17. Compare conflict resolution "on write" vs "on read" in multi-leader databases.
**Answer:** (Book p. 173 | PDF p. 195):
- **On write:** A background handler fires immediately when a conflict is detected in the replication log (e.g., Bucardo). It must be fast and **cannot prompt the user**, making it suitable only for deterministic automated merges.
- **On read:** All conflicting versions are saved; on the next read, the database returns all versions to the application, which can **prompt the user** or compute a domain-specific merge and write it back (e.g., CouchDB).
Crucially, both operate at the **row/document level**, not across multi-row transactions.

### Q18. Why is Last Write Wins (LWW) dangerous even when clocks seem "mostly synced"?
**Answer:** LWW forces convergence by picking the write with the highest timestamp and **silently discarding** all other writes (Book pp. 172, 186 | PDF pp. 194, 208). First, genuinely concurrent writes lose data by definition. Second, because distributed physical clocks **skew**, even a *causally later* write can carry an earlier timestamp than an older write and get **dropped**! LWW is only safe for **write-once, immutable keys** (e.g., UUID-per-write in Cassandra).

### Q19. Compare circular, star, and all-to-all multi-leader topologies on fault tolerance and message ordering.
**Answer:** (Book pp. 175–177 | PDF pp. 197–199):
- **Circular & Star:** Require loop prevention (tagging writes with visited node IDs) and suffer a **single point of failure**—one dead node breaks message flow until repaired/reconfigured.
- **All-to-All:** Better fault tolerance (multiple redundant paths, no SPOF), **but** network speed differences let dependent writes **overtake** one another (e.g., an `UPDATE` arriving before its `INSERT`—a causality ordering violation). Requires causal tracking (e.g., version vectors), not wall-clock timestamps.

### Q20. What is the difference between read repair and anti-entropy in leaderless replication?
**Answer:** Both bring stale replicas up to date (Book pp. 178–179 | PDF pp. 200–201):
- **Read repair** is **client-driven** during parallel reads: stale replicas detected by version numbers receive the latest value written back. Fast for *hot/frequently read* keys, useless for cold keys.
- **Anti-entropy** is a **background process** scanning replicas for differences and copying missing data in no particular order. Catches up *rarely read* keys, ensuring durability, though with potentially large lag.

---

## Advanced Questions (21–30)

### Q21. Explain the 6 reasons a strict quorum (`w + r > n`) can STILL return stale data.
**Answer:** (Book pp. 181–182 | PDF pp. 203–204):
1. **Sloppy quorum:** `w` writes land on non-home nodes that don't intersect the `r` home nodes read.
2. **Concurrent writes:** Undefined ordering; LWW drops updates due to clock skew.
3. **Concurrent write and read:** Write is only partially applied across replicas, so read result is indeterminate.
4. **Partially failed write (`< w` acks):** Replicas that *did* apply the write do **not** roll it back, so a "failed" write can reappear on future reads.
5. **Stale replica restore:** Rebuilding a crashed node from an outdated replica reduces the count of up-to-date copies below `w`.
6. **Unlucky timing (non-linearizability):** Even with healthy nodes, overlapping operations can violate linearizability (Ch 9).
Therefore, treat `w, r` as **probabilistic knobs**, not absolute guarantees.

### Q22. How do sloppy quorums and hinted handoff affect availability vs. consistency?
**Answer:** When a network partition cuts a client off from a key's designated `n` home nodes, a **sloppy quorum** writes to `w` reachable *non-home* nodes temporarily, and **hinted handoff** replays those writes back to the proper home nodes once connectivity returns (Book pp. 183–184 | PDF pp. 205–206). This dramatically boosts **write availability** (durably stored on `w` nodes *somewhere*), **but breaks strict quorum overlap**—a read querying the home nodes before hinted handoff completes won't see the write. (Riak enables sloppy quorums by default; Cassandra and Voldemort disable them by default.)

### Q23. Distinguish Amazon Dynamo (2007 paper) from AWS DynamoDB, and compare multi-DC strategies of Cassandra/Voldemort vs. Riak.
**Answer:** Amazon's internal **Dynamo** (`[37]`) is **leaderless**, whereas **AWS DynamoDB** is a different product using **single-leader replication** (Book p. 177 fn. vi | PDF p. 199). For multi-DC:
- **Cassandra & Voldemort** define `n` **across all datacenters** (specifying replica count per DC). Writes go to all replicas, while clients typically wait only for a **local-DC quorum** (async cross-DC replication).
- **Riak** keeps all `n` replicas **within one datacenter**, replicating asynchronously between DC clusters in the background (resembling multi-leader replication). (Book p. 184 | PDF p. 206.)

### Q24. What is the precise definition of "concurrent" in distributed systems, and why does it NOT mean "overlapping in wall-clock time"?
**Answer:** Using Lamport's **happens-before** relation (Book pp. 186–187 | PDF pp. 208–209), operation `A → B` if `B` knows about, depends on, or builds upon `A`. Two operations `A` and `B` are **concurrent (`A || B`)** if **neither happens before the other**—i.e., neither operation is aware of the other. Because network delays and partitions isolate clients, two writes issued an hour apart can still be causally unaware of each other and therefore concurrent, while two writes milliseconds apart where the second observed the first are causally ordered.

### Q25. Why did the naive union merge of concurrent shopping carts fail in Amazon's Dynamo, and how do tombstones + CRDTs fix it?
**Answer:** Unioning two concurrent cart versions preserves all *added* items, **but resurrects deleted items** (Book pp. 174, 190–191 | PDF pp. 196, 212–213): if Client 1 deletes `eggs` while Client 2 (which never saw the delete) still has `eggs` and adds `bacon`, unioning brings `eggs` back! **Tombstones** solve this by replacing a deleted item with an explicit deletion marker carrying the appropriate version number, so the merge respects the deletion. **CRDTs** (e.g., Riak datatypes) encode this semantics directly (e.g., observed-remove sets) so siblings converge automatically while preserving removals.

### Q26. Why is a single version number per key insufficient in leaderless replication, and how do version vectors fix it?
**Answer:** With a single replica (Figures 5-13 & 5-14), one monotonically increasing version number per key suffices to know which values a write supersedes vs. which are concurrent (Book pp. 187–190 | PDF pp. 209–212). With **multiple replicas accepting concurrent writes**, different replicas advance independently without seeing each other's updates. A **version vector** maintains a **version number per replica per key** (Book p. 191 | PDF p. 213): each replica increments its own entry on write and records entries seen from other replicas. Comparing two version vectors cleanly separates overwrites (one dominates the other element-wise) from concurrency (incomparable vectors → keep siblings).

### Q27. What is the difference between a version vector and a vector clock?
**Answer:** Although frequently conflated in industry literature, Kleppmann flags a subtle distinction (Book p. 191 | PDF p. 213, refs `[57, 60, 61]`): **vector clocks** track causal history across arbitrary *events/processes*, whereas **version vectors** specifically track and compare the **state of replicas** (each replica maintaining its own counter for updates it originated). When reconciling divergent replicas in a database, **version vectors** (or **dotted version vectors** as in Riak 2.0) are the right data structure.

### Q28. Give an example of a "conflict" that does NOT involve two writes colliding on the same row/key.
**Answer:** DDIA's **meeting room booking** example (Book pp. 174–175 | PDF pp. 196–197): suppose a business rule forbids overlapping bookings for the same room. Two users simultaneously book Room A from 2–3 PM on two different leaders. Each insert creates a **distinct row with a distinct ID** (no primary-key collision!), yet the combined state violates the non-overlapping invariant. Row-level conflict handlers miss this entirely—enforcing global invariants requires stronger transaction/consensus mechanisms (Chapters 7 and 9).

### Q29. Compare CRDTs, Mergeable Persistent Data Structures, and Operational Transformation (OT).
**Answer:** All three automate conflict resolution (Book p. 174 | PDF p. 196):
- **CRDTs:** Replicated sets, maps, ordered lists, and counters with **two-way merges** that mathematically guarantee convergence while preserving deletions (e.g., Riak 2.0).
- **Mergeable persistent data structures:** Track **explicit commit history** (like Git) and apply a **three-way merge** function.
- **Operational Transformation (OT):** Specifically transforms concurrent operations on **ordered lists of items** (like characters in a document); powers **Google Docs** and **Etherpad**.

### Q30. What is Chain Replication, and how does it differ from standard semi-synchronous leader-based replication?
**Answer:** **Chain replication** (Book p. 155 | PDF p. 177, refs `[8, 9]`, used in **Microsoft Azure Storage**) arranges replicas in a linear pipeline: `Head → Middle → Tail`. All **writes** go to the **head** and propagate sequentially down the chain; only the **tail** acknowledges the commit to the client. All **reads** are served by the **tail**, guaranteeing strong consistency because every acknowledged write has reached the tail. By contrast, standard semi-synchronous replication fans out from the leader to followers in parallel, waits for 1 sync follower, and lets followers lag on async reads.

---

## Scenario-Based System Design Questions (31–35)

### Q31. Scenario: Social Media App — Users complain their new posts disappear on refresh and friends' replies vanish between refreshes.
**Design & Reasoning:**
- **Diagnosis:** Async single-leader replication with lag is causing two anomalies: (1) **read-after-write violation** (user writes to leader, reloads from lagging follower) and (2) **monotonic read violation** (refresh hits fresh follower F1, next refresh hits lagging follower F2).
- **Solution:**
  1. For **read-after-write**: store each user's `last_post_lsn` (logical timestamp) in session/centralized metadata (for cross-device web + mobile!). For a short window (e.g., 60s after posting) or for reads of a user's own timeline/profile, route to the **leader** (or a follower whose `replay_lsn >= last_post_lsn`).
  2. For **monotonic reads**: switch the read load balancer from round-robin to **consistent/sticky hashing on `user_id`**, pinning each user to one healthy follower (failing over cleanly if that follower dies).
  3. **Cross-device edge case:** Route all of a user's devices to the same home DC and keep the `last_post_lsn` in a centralized session store rather than browser/app memory.
  4. **Monitoring:** Alert on `pg_wal_lsn_diff` (lag bytes/seconds) and drop lagging followers exceeding SLA from the read pool.

### Q32. Scenario: Global E-Commerce Platform — Deploying across US, EU, and APAC with strict checkout correctness AND low-latency catalog browsing.
**Design & Reasoning:**
- **Don't blindly pick multi-leader everywhere!** Checkout involves **inventory decrements, payments, and unique order IDs**—subtle cross-row conflicts (like overselling the last item, analogous to the meeting-room booking problem).
- **Hybrid architecture:**
  - **Product catalog (read-heavy, infrequent edits):** Single-leader in one region with **async read replicas** in US, EU, and APAC (or CDN caching) for ultra-low read latency.
  - **User carts:** Can tolerate temporary availability issues via **leaderless** (with **CRDT** observed-remove sets + tombstones so deletions aren't resurrected) *or* region-local **home-DC routing** (conflict avoidance).
  - **Checkout / Orders / Inventory:** **Single-leader** (with **semi-synchronous** replication within the DC for durability against leader crash) or **partitioned single-leader by merchant/product region** to avoid multi-leader conflicts. Never use LWW for inventory or payments!

### Q33. Scenario: Offline-First Field Inspection Mobile App — Inspectors edit reports underground with no connectivity for hours/days.
**Design & Reasoning:**
- **Model fit:** Classic **multi-leader replication with offline clients** (Book p. 170 | PDF p. 192), where each mobile device runs a local embedded database (e.g., CouchDB-style sync or SQLite + CRDT/version vectors) acting as a writable leader.
- **Conflict handling:** Replication lag is hours or days, so **synchronous conflict detection is impossible** and **LWW would destroy inspectors' work**. Store conflicting revisions explicitly (**on-read resolution** like CouchDB) or use **field-level CRDT maps** + **tombstones** for deleted checklist items. When an irreconcilable conflict occurs (e.g., two inspectors modify the same safety rating differently), preserve *both* versions and surface a merge UI to a supervisor.
- **Caution on IDs:** Use **UUIDs / ULIDs** instead of auto-increment integers so offline devices never allocate colliding primary keys.

### Q34. Scenario: High-Availability Telemetry / Event-Ingestion Store — Must accept writes 24/7 even during node failures and network partitions.
**Design & Reasoning:**
- **Model fit:** **Leaderless (Dynamo-style)** replication (e.g., Cassandra) with **no failover pause**.
- **Quorum tuning:** With `n = 3` per DC, if availability beats strict read freshness, `w = 1` or `w = 2` (with `r = 2` for `w + r > n` on reads when desired). Because telemetry events are **immutable and append-only** (unique event UUID + timestamp key, never overwritten), **LWW is actually safe** here (Book p. 186 | PDF p. 208)!
- **Multi-DC:** Replicate with `n` spanning DCs and acknowledge on **local-DC quorum**, avoiding cross-DC latency on the write path.
- **Durability note:** Enable **anti-entropy** (not just read repair) because historical telemetry keys are rarely read; understand that **sloppy quorums + hinted handoff** improve write availability during partitions but temporarily sacrifice strict overlap.

### Q35. Scenario: Zero-Downtime Major Version Upgrade of a 2 TB PostgreSQL Cluster Running in Production.
**Design & Reasoning:**
- **Problem:** Standard PostgreSQL physical **WAL shipping** is tightly coupled to storage-engine byte layouts (Book pp. 159–160 | PDF pp. 181–182), so leader and follower cannot run different major versions during an upgrade.
- **Solution:** Use **logical (row-based) replication** (Book pp. 160–161 | PDF pp. 182–183):
  1. Stand up new followers on the target PostgreSQL major version.
  2. Bootstrap them using a consistent snapshot + logical replication slot (exact LSN position, 4-step workflow).
  3. Let the new followers catch up and stream live row-level changes.
  4. Verify lag is near zero, briefly pause writes (or drain), verify external caches/sequence counters (avoiding the **GitHub auto-increment/Redis** pitfall!), **fence** the old leader, promote the new leader, and reroute clients.
  5. Keep the old leader as read-only fallback briefly before decommissioning. *(Bonus: the same logical stream can feed downstream CDC consumers like search indexes and data warehouses.)*

---

> **Navigation:** Previous: [05-Tradeoffs-and-Comparisons.md](05-Tradeoffs-and-Comparisons.md) · Next: [07-Revision-Notes.md](07-Revision-Notes.md)
