# 12.6 Interview Questions & Detailed Reasoning Answers

> Covers **all four pillars of Chapter 12** (`Book pp. 489–544 | PDF pp. 511–566`): Data Integration, Unbundling Databases, Aiming for Correctness, and Doing the Right Thing.
> **Structure:** 10 Beginner · 10 Intermediate · 10 Advanced · 5 Scenario-Based System Design Q&As.

---

## Part A: Beginner Questions (1–10)

### Q1. Why can't a single database efficiently serve every workload inside a company?
**Answer:** Every database storage engine and replication scheme embodies structural trade-offs (`Book p. 490 | PDF p. 512`). For example, B-trees, LSM-trees, and columnar layouts optimize very different read/write patterns (Ch. 3), and single-leader, multi-leader, and leaderless replication behave differently under latency and failures (Ch. 5). Even general-purpose databases optimize for one primary pattern. Real organizations therefore combine specialized tools — an OLTP system of record, full-text search index, cache, analytics warehouse, ML pipeline, and notification service — and derive the others from the primary source.

### Q2. What is the "dual writes" anti-pattern, and why does it break consistency?
**Answer:** In a dual-write setup, application code writes directly to two independent stores (for example, a relational database and a search index) without a single ordering authority (`Book p. 491 | PDF p. 513`). If two clients concurrently update the same record, Store A may apply write `X` then `Y`, while Store B applies `Y` then `X`, causing the two stores to **diverge permanently**. Partial failures (Store A succeeds, Store B times out) make the drift even worse. The fix is to funnel writes through **one system of record** that establishes an ordered event log, and derive all other stores asynchronously from that log.

### Q3. Why is deriving multiple indexes and caches from one ordered event log safer than coordinating them with synchronous dual writes?
**Answer:** *(Replaces an earlier question overlapping `Ch 10 B1` — see [Chapter 10 Interview Questions](../Chapter-10/05-Interview-Questions.md) for the basic system-of-record vs. derived-data definition.)* In **Chapter 12**, the core integration insight is that an append-only log provides a **single deterministic ordering** (`Book pp. 491–492 | PDF pp. 513–514`): every derived consumer (search index, cache, analytics view) applies the exact same sequence of changes idempotently and can catch up independently after crashes, deployments, or schema changes. Synchronous dual writes either diverge silently under concurrency/timeouts or require brittle distributed transactions (`2PC`/`XA`) where one slow store stalls every writer.

### Q4. What does Kleppmann mean by "unbundling databases"?
**Answer:** Traditional databases bundle storage, replication, indexing, materialized views, triggers, query optimization, and transactions inside one monolithic product (`Book pp. 499–500 | PDF pp. 521–522`). Inspired by the **Unix philosophy** of composing small tools with pipes, *unbundling* separates these capabilities into specialized, loosely coupled components connected by durable, ordered event logs (e.g., CDC feeding a search index and a cache). It does **not** eliminate databases — you still use them to store state inside processors and serve derived queries (`Book p. 502 | PDF p. 524`).

### Q5. What is the difference between the write path and the read path?
**Answer:** The **write path** eagerly precomputes and updates derived state (like updating an inverted search index when a document changes) so reads stay fast (`Book p. 509 | PDF p. 531`). The **read path** lazily executes user queries on demand against that derived state (looking up posting lists and ranking results). A cache, index, or materialized view is literally where the write path and read path meet.

### Q6. Why do traditional TCP retries and database transactions fail to prevent duplicate $11 transfers?
**Answer:** TCP sequence numbers deduplicate packets only **within a single TCP connection** (`Book p. 517 | PDF p. 539`). If a bank transfer commits on the database server but the network drops before the client receives the HTTP response, the client times out, opens a *new* connection, and retries — triggering a brand-new transaction that transfers $22 instead of $11 (Example 12-1). Even the Post/Redirect/Get web pattern only prevents accidental reloads *after* a successful response, not resubmissions after a `POST` timeout (`Book p. 518 | PDF p. 540`).

### Q7. What is an end-to-end operation ID (idempotency key), and where should it be generated?
**Answer:** It is a globally unique identifier (such as a UUID or deterministic hash of request fields) generated on the **end-user client** *before* the first attempt, passed untouched through every service hop, and enforced with a `UNIQUE` constraint inside the database transaction (Example 12-2, `Book p. 518 | PDF p. 540`). If the request is retried after a timeout or crash, the duplicate insert fails safely and rolls back, preventing double execution — even under weak isolation levels.

### Q8. In simple terms, what is the difference between timeliness and integrity?
**Answer:** **Timeliness** means seeing up-to-date data (violating it causes temporary *"eventual consistency"* that heals once updates arrive). **Integrity** means data is not corrupted, lost, duplicated, or contradictory (violating it causes permanent *"perpetual inconsistency"* that requires explicit repair) (`Book pp. 524–525 | PDF pp. 546–547`). For most apps, a slightly stale view is tolerable, whereas silently losing or duplicating money is unacceptable.

### Q9. What is an "algorithmic prison"?
**Answer:** As automated risk-scoring algorithms spread across banking, hiring, insurance, rentals, and air travel, organizations naturally default to *"when in doubt, say no"* because a bad approval costs far more than a missed customer (`Book p. 534 | PDF p. 556`). Someone flagged — accurately or falsely — faces systematic exclusion across society without proof of guilt and with little chance to appeal. Critics call that cumulative restriction of freedom an **"algorithmic prison."**

### Q10. Why does Kleppmann compare personal data to pollution from the Industrial Revolution?
**Answer:** The Industrial Revolution brought huge gains in wealth and living standards, alongside dreadful air/water pollution, unsafe factories, and child labor; regulation arrived slowly but made society far better off (`Book pp. 541–542 | PDF pp. 563–564`). Quoting Bruce Schneier, Kleppmann frames **data as the pollution problem of the information age** and **protecting privacy as the environmental challenge** — raw behavioral data lingers, leaks, and causes harm unless minimized, contained, and disposed of responsibly.

---

## Part B: Intermediate Questions (11–20)

### Q11. How do CDC and Event Sourcing both solve the dual-write problem, and what is the shared prerequisite?
**Answer:** Both route every write through a **single authority that establishes a total order** (`Book pp. 491–492 | PDF pp. 513–514`):
- **CDC** captures committed changes from a database's write-ahead log (preserving the DB's transaction order).
- **Event Sourcing** appends domain events directly to a durable ordered log first.

The shared prerequisite is that **there is only one ordering authority** and every downstream derived store consumes that log deterministically and idempotently in order.

### Q12. Compare federated databases (polystores) with unbundled databases.
**Answer:** Both view an organization's heterogeneous stores as a "meta-database" (`Book pp. 500–501 | PDF pp. 522–523`), but they unify opposite directions:
- **Federated databases** unify **reads** behind a single query layer (e.g., PostgreSQL Foreign Data Wrappers).
- **Unbundled databases** unify **writes** by synchronizing updates across specialized stores through CDC and durable event logs.

Read federation is comparatively easy; keeping writes consistent across independent stores without fragile XA transactions is the harder problem that unbundling addresses.

### Q13. Why is the Lambda Architecture often criticized, and how does a unified (Kappa-style) engine address its flaws?
**Answer:** Lambda runs a slow exact batch layer alongside a fast approximate speed layer (`Book pp. 497–498 | PDF pp. 519–520`), creating three major flaws:
1. **Duplicate logic & ops burden:** Maintaining business logic and operations across two separate distributed frameworks is costly and bug-prone.
2. **Hard query merging:** Merging batch and stream outputs is straightforward for simple counts, but very hard for joins, sessionization, or non-time-series views.
3. **Incremental batch complexity:** Recomputing all history becomes too slow, forcing hourly/incremental batches that reintroduce straggler and window-boundary bugs.

A **unified batch/stream engine** (Kappa pattern in industry literature) runs **one** streaming engine on both live events and historical replays. It requires three prerequisites: (1) a replayable durable log/object store, (2) **exactly-once** task semantics, and (3) **event-time** (not processing-time) windowing.

### Q14. Explain the "dual-gauge railway" analogy for schema migrations.
**Answer:** After England standardized railway track gauges in 1846, operators could not shut down the entire rail network overnight to rebuild tracks (`Book p. 496 | PDF p. 518`). Instead, they laid a **third rail (mixed/dual gauge)** so old and new trains operated side by side during a gradual transition. Similarly, with immutable logs and historical reprocessing, teams keep the **old view** serving live traffic, batch-derive the **new schema/view** alongside it, shift users gradually while testing, and retire the old view only once confident. Every step is reversible, dramatically lowering evolution risk.

### Q15. Explain the "currency conversion" example comparing microservices RPC vs. dataflow stream-table joins.
**Answer:** In a **microservices** design, checkout makes a **synchronous RPC** to the exchange-rate service (`Book pp. 508–509 | PDF pp. 530–531`). If the FX service is slow or down, checkout stalls or fails. In a **dataflow** design, the purchase service subscribes to an asynchronous exchange-rate update stream and keeps a local replica table. Checkout performs a fast local lookup — zero network hop and decoupled availability. *Caveat:* Because this is a **time-dependent stream-table join**, replaying historical purchases later requires the **historical exchange rate valid at the time of each purchase**.

### Q16. How does maintaining derived data differ from a standard asynchronous job queue?
**Answer:** Fire-and-forget job queues only need to eventually execute background tasks, often allowing message reordering on retry and best-effort delivery (`Book p. 507 | PDF p. 529`). Maintaining derived state imposes two stricter requirements:
1. **Stable ordering:** State changes must be processed consistently so multiple derived views do not diverge from one another.
2. **Durability / zero silent loss:** Losing even one change causes **permanent drift** between the source dataset and derived views (which is why naive in-memory actor messaging is insufficient without durable logs).

### Q17. How do Server-Sent Events (SSE) and WebSockets extend the "write path" to end-user devices?
**Answer:** Traditional HTTP page loads return a point-in-time snapshot that starts going stale immediately (`Book pp. 511–513 | PDF pp. 533–535`). Combining **offline-capable local client storage**, unidirectional UI reducers (like Elm/Redux), and push channels (**SSE / WebSockets**) turns the UI pixels into a live **materialized view** of backend state. The read path only fetches the initial snapshot; subsequent updates flow eagerly from datacenter logs to the screen within a second. On reconnect, the client resumes from its **consumer offset** so no updates are missed.

### Q18. Why does the book say *"machine learning is like money laundering for bias"*?
**Answer:** Even if protected attributes (race, gender, religion) are removed from training data, other features act as **proxies** — for instance, postal codes or IP addresses correlate strongly with race in segregated neighborhoods (`Book p. 534 | PDF p. 556`). When an opaque ML model infers rules from biased historical data, it launders systemic human bias into a veneer of "objective math," making discrimination harder to spot and challenge.

### Q19. Why is a traditional credit score conceptually different from modern ML predictive scoring?
**Answer:** A traditional credit score primarily summarizes *"How did **you** behave in the past?"* using narrow, relevant borrowing records that can at least theoretically be disputed if erroneous (`Book p. 535 | PDF p. 557`). ML predictive scoring asks *"Who is **similar to you**, and how did people like you behave?"* — stereotyping individuals via broad, opaque proxy signals. If you get placed in the wrong bucket or evaluated on inaccurate data, appeal and correction become nearly impossible.

### Q20. What does "privacy is a decision right, not secrecy" mean, and why is "consent" often flawed online?
**Answer:** Privacy does not mean hiding everything; it means **retaining control over what you share, with whom, and for what purpose** (`Book p. 539 | PDF p. 561`). Passive behavioral tracking transfers that decision right to the collector. Meanwhile, "consent" is undermined by unreadable privacy policies, tracking of **non-users**, asymmetric one-way visibility, and **network effects** that make leaving dominant platforms impractical for anyone who cannot afford the social or professional cost (`Book pp. 538–539 | PDF pp. 560–561`).

---

## Part C: Advanced Questions (21–30)

### Q21. Why does total ordering break down at scale, and how is it tied to consensus?
**Answer:** Deciding a global total order across all events is **total order broadcast**, which is theoretically equivalent to **consensus** (Ch. 9, `Book pp. 366, 493 | PDF pp. 388, 515`). It works when all traffic fits through a single leader node, but breaks down under four real-world pressures:
1. Throughput exceeds one node, forcing log partitioning (ambiguous order across partitions).
2. Multiple geographic datacenters require async multi-leader replication.
3. Independent microservices each own separate datastores.
4. Offline-capable clients mutate local state optimistically before syncing.

Because horizontally scalable, geo-distributed total ordering remains an open research problem, practical systems must order per partition/object and track cross-object causality explicitly when needed.

### Q22. Walk through the "Alice unfriends Bob and posts a rude message" causality bug and compare the three mitigation options.
**Answer:** Alice writes `unfriend(Bob)` to the friendship store/log and immediately writes `post_message` to the messages store/log (`Book p. 494 | PDF p. 516`). If the notification service consumes `post_message` first across separate logs, it reads a stale friend list and **sends Bob a push notification for the rude message**.

Three mitigation strategies noted in DDIA (`Book p. 494 | PDF p. 516`):
1. **Logical timestamps (Lamport / sequence numbers):** Establish causal/total order without synchronous coordination, at the cost of extra metadata and buffering out-of-order events.
2. **Causal event references:** Record the unique ID of the state/event the user observed before acting, linking the new event explicitly to its cause (connects to *"reads are events too"*).
3. **Conflict-resolution algorithms (CRDTs/LWW):** Converge stored state cleanly, **but fail to prevent irreversible external side effects** like sending a notification or email.

### Q23. How would you implement "reads are events too," and what unique property does it provide?
**Answer:** Route both read-query events and write events through the same stream processor, **copartitioned by key** (`Book pp. 513–514 | PDF pp. 535–536`). Each read executes as a **stream-table join** against local state:
- A **one-off read** is a transient join (emit current value once and discard query).
- A **subscription** is a persistent join (emit current value plus future updates).

The unique benefit is **durable read provenance and causal tracking**: logging read events captures *exactly what the user saw* (e.g., displayed shipping date and price) right before clicking *Buy*. The trade-off is substantial extra storage and write I/O overhead.

### Q24. Explain how the End-to-End Argument (Saltzer, Reed, Clark 1984) applies to databases beyond network packets.
**Answer:** A correctness property can only be **completely and correctly guaranteed** with the help of the application at the endpoints (`Book pp. 519–520 | PDF pp. 541–542`). Lower-layer guarantees (TCP dedup, Ethernet checksums, TLS encryption, even database serializability) are **performance/reliability optimizations**, never complete substitutes:
- **Dedup:** TCP/2PC stop short of browser retries -> need client-generated operation IDs.
- **Corruption:** Disk/network checksums miss app/RAM bugs -> need end-to-end checks.
- **Security:** TLS encrypts hops, not compromised servers -> need end-to-end encryption.
- **Databases:** Even serializable DBs cannot catch bugs in application code, stale user inputs, or non-transactional side effects.

### Q25. Why does strict immediate uniqueness require consensus, and how do you scale it using log-based messaging?
**Answer:** If two clients simultaneously try to claim `username = "alice"` and both demand an immediate accept/reject reply, **one authority must decide the winner** (`Book pp. 521–522 | PDF pp. 543–544`). Asynchronous multi-leader replication cannot prevent two leaders from both saying "yes."

To scale horizontally without global coordination:
1. **Partition the request log by the unique key** (e.g., `hash(username)`).
2. A **single-threaded stream processor** consumes each partition in total order broadcast order, keeping a local set of claimed keys.
3. The first claim emits `accepted`; later claims for the same key emit `rejected`.
4. Clients read their outcome from the output stream.

Because conflicts only occur for the *same* key, unrelated keys scale independently across partitions.

### Q26. Design a multi-partition money transfer (`A` pays `B`) **without** two-phase commit (2PC). How does it preserve integrity under crashes?
**Answer:** Split the operation into three single-partition steps linked by a client-generated `request_id = R` (`Book pp. 522–523 | PDF pp. 544–545`):
1. **Atomic single-message write:** Append `{request_id: R, from: A, to: B, amount: X}` to a request log partitioned by `R`. (If balance checking is required before accepting, run a validator processor partitioned by `A` first.)
2. **Deterministic fan-out:** A stream processor consumes `R` and emits two separate messages: `debit(A, X, R)` to a debit log partitioned by `A`, and `credit(B, X, R)` to a credit log partitioned by `B`.
3. **Idempotent application:** Processors for accounts `A` and `B` consume their respective logs and **deduplicate by `R`** (tracking applied `request_id`s locally).

If Step 2 crashes mid-way and replays `R`, duplicates are emitted to `A` and/or `B`, and Step 3 safely suppresses them — preserving **exact integrity** (no lost or doubled transfer) without cross-partition atomic commit.

### Q27. What is the "cost of the apology," and how does it determine the optimal level of coordination?
**Answer:** Many business invariants do not justify synchronous global locks (`Book pp. 526–528 | PDF pp. 548–550`). Accepting an optimistic write and validating asynchronously can fail — forcing an **apology** (email asking to pick another username, backorder refund, airline overbooking compensation). The optimal architecture balances two competing apology sources:
- **Too little coordination:** apologies from **inconsistencies** (oversold inventory, overdrafts).
- **Too much coordination:** apologies from **outages, high latency, and partition unavailability**.

Validate synchronously only when the cost of the apology is unacceptable (e.g., dispensing physical ATM cash); tolerate async checks and compensating transactions when apologies are cheap and bounded.

### Q28. Why do formal fault models fail in production, and how do you build an *auditable* data system?
**Answer:** Formal distributed models assume clean binary faults (working vs. crashed), whereas real hardware exhibits probabilistic failures: silent disk rot, errors evading TCP checksums, cosmic-ray bit flips, and **rowhammer** DRAM flips (`Book pp. 528–530 | PDF pp. 550–552`). Even worse, **software bugs** break promises (e.g., historical MySQL uniqueness bugs, PostgreSQL `SERIALIZABLE` bugs, and rampant app bugs).

Building an auditable culture means:
- **Trust, but verify:** continuous data scrubbing (like HDFS/S3), periodic backup restore drills, and end-to-end invariant checks.
- **Event sourcing + deterministic derivation:** preserves provenance, allows time-travel debugging and parallel verification.
- **Cryptographic audit tools:** HSM-signed append-only logs, **Merkle trees** (compact inclusion/consistency proofs), and **Certificate Transparency**-style public logs (`Book pp. 532–533 | PDF pp. 554–555`).

### Q29. How do you reconcile append-only immutability with the ethical/legal requirement to purge personal data?
**Answer:** Retaining personal data forever turns it into a **"toxic asset"** vulnerable to breaches, insider leaks, bankruptcies, and future authoritarian regimes (`Book pp. 541–543 | PDF pp. 563–565`). Purging conflicts directly with naive immutability, where old events stay forever for replay (Ch. 11, `Book p. 463`).

Practical reconciliation approaches *(noting book states the conflict is solvable + crypto access control, `Book p. 543 | PDF p. 565`, plus standard implementation patterns)*:
- **Crypto-shredding:** Encrypt each user's PII with a per-user key stored separately; deleting the key renders historical PII permanently unreadable without mutating log segments.
- **Pseudonymized event logs:** Keep immutable domain events keyed by opaque IDs, storing deletable PII in an erasable profile store.
- **Bounded retention / compaction + re-derivation:** Expire raw logs after TTL and rebuild derived views from compacted, scrubbed datasets.

### Q30. Explain the tension between purpose-limitation data protection laws and Big Data exploration, and why self-regulation + cryptography matter.
**Answer:** The **1995 EU Data Protection Directive** (and its successor GDPR, post-2017 context) mandates collecting personal data only for **specified, explicit, legitimate purposes** and keeping it **minimal and non-excessive** (`Book p. 542 | PDF p. 564`). Big Data flips that philosophy: hoard maximally, join unexpected datasets, and explore *unforeseen* uses. Simply passing stricter laws risks blocking genuinely beneficial breakthroughs (like improved medical diagnostics from pooled health data). Kleppmann argues we need a **cultural shift** (users as humans with dignity, not metrics; protecting privacy like a national park against a tragedy of the commons) paired with **technical enforcement** — purging unneeded data and using **cryptographic access control** instead of relying solely on internal company policy (`Book p. 543 | PDF p. 565`).

---

## Part D: Scenario-Based System Design Questions (31–35)

### Q31. Scenario: Multi-Service E-Commerce Platform with Stale Search, Double Charges, and Lost Inventory Sync
**Prompt:** An e-commerce platform uses Postgres (orders), Elasticsearch (catalog search), Redis (cart/cache), and a third-party payment API. Engineers currently write to Postgres and Elasticsearch inside the same HTTP handler (dual writes), and users occasionally get charged twice on flaky mobile connections. Redesign this using Chapter 12 principles.

**Detailed Answer:**
1. **Eliminate dual writes via single ordered input (`Book pp. 491–492 | PDF pp. 513–514`):** Make Postgres the sole system of record for catalog/order writes. Attach a **CDC pipeline** (e.g., Debezium -> Kafka) so Elasticsearch, Redis, analytics, and email/notification consumers derive updates asynchronously in exact commit order. Faults in Elasticsearch no longer block checkout.
2. **End-to-end idempotency for payments (`Book pp. 518–519 | PDF pp. 540–541`):** Have the mobile client generate a UUID `request_id` *before* submitting checkout. Enforce `UNIQUE (request_id)` inside the Postgres order transaction *and* pass the same idempotency key to the payment gateway. Retries on flaky cellular connections safely return the original outcome instead of charging twice.
3. **Separate timeliness from integrity on inventory (`Book pp. 524–528 | PDF pp. 546–550`):**
   - For high-demand flash sales, route reservation requests through a log **partitioned by `sku_id`** where a single-threaded processor decrements stock sequentially (avoiding overselling).
   - For normal SKUs, accept optimistic reservations and validate asynchronously; if physical stock turns out missing (e.g., damaged box), trigger an automated apology + refund + coupon (low cost of apology vs. locking the whole catalog).
4. **Continuous auditing (`Book pp. 530–532 | PDF pp. 552–554`):** Run a nightly reconciliation job verifying `sum(payments) == sum(captured_orders) - sum(refunds)` and comparing a sampled set of Elasticsearch documents against Postgres snapshots to catch silent CDC drift.

---

### Q32. Scenario: Global Multi-Region Seat Booking / Ticketing System
**Prompt:** You are designing a global ticketing system for concerts and flights across 3 continents (US, EU, APAC). Users expect fast responses even if a trans-oceanic link degrades, yet double-booking a seat is unacceptable. How do you design the consistency and coordination model?

**Detailed Answer:**
1. **Recognize where consensus is unavoidable (`Book p. 521 | PDF p. 543`):** Strict *"no double-sold seat"* for assigned seating is a **uniqueness constraint** with a high cost of apology (two angry fans at one concert seat). Asynchronous multi-leader replication across continents *cannot* guarantee immediate conflict-free acceptance.
2. **Contrast with airlines' looser constraint (`Book p. 527 | PDF p. 549`):** Airlines intentionally overbook unassigned cabin capacity because compensating occasional bumped passengers is cheaper than flying empty seats. Ask the business *which* invariants truly require synchronous consensus.
3. **Scoped coordination via partitioning (`Book p. 522 | PDF p. 544`):** Partition the booking log by `(event_id, section_id)` (or `event_id` pinned to its regional home leader close to the venue). Catalog browsing, seat maps, and search stay served asynchronously from local regional derived replicas (fast global reads, high availability). Only the final `hold_seat` / `confirm_seat` command routes to the owning partition for **total order broadcast**.
4. **End-to-end IDs & compensating timeouts:** Clients generate a `booking_request_id` for retries; unpaid holds expire deterministically after TTL via log events; final confirmations trigger immutable receipts for auditability.
5. **UI write-path push (`Book p. 512 | PDF p. 534`):** Push seat-availability updates via WebSockets/SSE from the owning partition's output stream so users rarely click on seats already claimed seconds earlier — reducing contention and improving UX without polling.

```mermaid
flowchart LR
    U["Global Users (US / EU / APAC)"] -->|"Fast Reads (Local Derived View)"| EDGE["Regional Read Replica and Search"]
    U -->|"hold_seat(request_id, seat)"| HOME["Owning Event Partition (Consensus / Single Leader)"]
    HOME -->|"Ordered Booking Log"| LOG["Immutable Event Log"]
    LOG --> EDGE
    LOG -->|"WebSocket / SSE Push"| U
    LOG --> PAY["Payment Processor (Idempotent by request_id)"]
    LOG --> AUDIT["Continuous Reconciliation Auditor"]
```

*Explanation:* Reads stay globally fast via local derived views, while strict uniqueness for seat claims is isolated to the single partition owning that event. Updates stream back out to users over SSE/WebSockets and feed idempotent payment and audit consumers.

---

### Q33. Scenario: Migrating a High-Traffic Analytics Stack from Lambda to Unified Streaming
**Prompt:** A social media company maintains an aging Lambda architecture (nightly Hadoop MapReduce + Apache Storm speed layer) powering user engagement metrics and session analytics. Engineers hate implementing every metric twice, and merging session boundaries between batch and speed views breaks regularly. Design the migration plan.

**Detailed Answer:**
1. **Verify the 3 prerequisites for unified batch/stream (`Book p. 498 | PDF p. 520`):**
   - **Replayable history:** Ensure raw immutable events live in long-retention Kafka topics and/or durable object storage (S3/HDFS) readable by the *same* engine.
   - **Exactly-once semantics:** Choose a unified engine (e.g., **Apache Flink** or **Google Cloud Dataflow** via **Apache Beam**) that checkpoints operator state and discards partial failed outputs.
   - **Event-time windowing:** Key session and aggregation windows by **event timestamp** (with watermarks for stragglers), *not* processing timestamp, so historical replay and live streaming compute identical outputs.
2. **Apply the dual-gauge railway migration pattern (`Book pp. 496–497 | PDF pp. 518–519`):**
   - Keep the existing Lambda views serving production traffic untouched.
   - Launch Unified Job `v1` reading historical immutable events from the beginning, catching up seamlessly to the live stream, and writing to **shadow derived views**.
   - Continuously **diff/audit** shadow view outputs against Lambda outputs (investigating discrepancies — often uncovering latent Lambda merge bugs!).
3. **Reversible gradual cutover:** Route internal dashboards first, then 1% -> 10% -> 100% of external traffic to the unified views. Keep Lambda running briefly as a rollback safety net before decommissioning.
4. **Future schema upgrades:** Upgrading metric logic from `v1` to `v2` simply spins up `v2` from the log offset, validates side-by-side, cuts over queries, and deletes `v1` — permanently eliminating the merge layer.

---

### Q34. Scenario: Offline-First Collaborative Document / Task App
**Prompt:** Build a project-management mobile and web app where users edit tasks on airplanes (offline), collaborate in real time (<1 second sync when online), and never lose edits when reconnecting after days offline. Apply Chapter 12's unbundling and correctness ideas.

**Detailed Answer:**
1. **Client-side local store as replica (`Book pp. 511–513 | PDF pp. 533–535`):** Model on-device persistent storage (e.g., IndexedDB/SQLite) as a genuine replica of backend state. The UI renders via unidirectional reducers (Elm/Redux style) — *pixels are a materialized view of local state*.
2. **End-to-end event streams:**
   - **Offline edits:** Append immutable edit events locally with **client-generated operation IDs** (`op_id`) and causal references (previous observed event ID / logical timestamp).
   - **Server push:** Maintain persistent **SSE or WebSocket** connections carrying backend log changes with monotonic **consumer offsets**. On reconnect, the client sends its last offset to catch up incrementally without missing events.
3. **Conflict resolution & causality (`Book pp. 493–494 | PDF pp. 515–516`):**
   - Use deterministic merge rules (e.g., CRDTs or operation transforms) so concurrent offline edits converge across all devices without data loss.
   - **Important distinction:** Remember conflict resolution converges *state* — it cannot undo irreversible external side effects (like emailing an assignee before observing an `unassign` event!). Trigger external notifications server-side only after causal dependencies settle or use explicit causal references.
4. **Integrity & auditability:** Retain immutable edit operations server-side (deduplicated by `op_id`) so users get full edit history, undo, and reproducible debugging.

---

### Q35. Scenario: Designing a Privacy-Preserving, Fair Automated Loan-Preapproval System
**Prompt:** A fintech startup wants to build an automated micro-loan preapproval system using transaction history, device telemetry, and location data, and keep logs forever in an append-only event store to retrain models. Review and redesign this system using Section 12.4 (*Doing the Right Thing*).

**Detailed Answer:**
1. **Eliminate unnecessary surveillance & data minimization (`Book pp. 537–543 | PDF pp. 559–565`):**
   - Drop intrusive device telemetry and unrelated location tracking. Collect only **domain-relevant borrowing/cash-flow inputs** directly tied to repayment ability (moving closer to *"How did you behave?"* rather than *"Who is like you?"*, `Book p. 535 | PDF p. 557`).
   - Treat collected personal data as a **"toxic asset / hazardous material"**, not free "data exhaust."
2. **Audit bias, proxy features, and feedback loops (`Book pp. 534–536 | PDF pp. 556–558`):**
   - Test features for **proxy correlations** with protected traits (e.g., postal code, IP range, device price) to avoid *"money laundering for bias."*
   - Apply **systems thinking**: simulate whether rejecting applicants creates a self-reinforcing **algorithmic prison** or traps vulnerable borrowers in predatory high-cost products.
   - Evaluate statistical false positives — never equate population probabilities with certainty about an individual.
3. **Accountability, explainability, and appeal (`Book p. 535 | PDF p. 557`):**
   - Choose interpretable scoring models (or provide concrete adverse-action explanations) so both applicants and regulators can understand *why* a decision occurred.
   - Provide an accessible **human appeal and error-correction workflow** with documented SLA.
4. **Reconcile immutability with purging & cryptographic access (`Book p. 543 | PDF p. 565`):**
   - Do **not** retain raw personal data forever. Enforce explicit retention TTLs and purge data once no longer needed for regulatory/audit obligations.
   - Separate opaque event IDs from PII in immutable logs (and/or use **crypto-shredding** with per-user keys) so deletion requests work cleanly without corrupting auditability of aggregate model behavior.
   - Enforce **cryptographic access control** and strict least-privilege auditing so internal staff cannot browse raw borrower profiles casually.
5. **Meaningful consent & transparency:** Explain clearly — in plain language, not dark-pattern legal walls — what data is collected, why, how long it lives, and how users can export or delete it.
