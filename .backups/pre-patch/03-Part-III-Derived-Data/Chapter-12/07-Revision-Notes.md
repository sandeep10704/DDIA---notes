# 12.7 Quick Revision Notes & Cheat Sheet

> **High-yield revision sheet for Chapter 12: The Future of Data Systems** (`Book pp. 489–552 | PDF pp. 511–574`).
> **Author's tone:** First-person synthesis of *how data systems should evolve* around reliability, scalability, maintainability, correctness, and human dignity (`Book p. 489 | PDF p. 511`).

---

## 1. Core Definitions at a Glance

| Term | Concise Definition | Reference |
| :--- | :--- | :--- |
| **System of record** | Primary store where writes enter first and write ordering is decided | `Book p. 491 \| PDF p. 513` |
| **Derived data** | Indexes, caches, materialized views, ML models, or summaries computed from a source | `Book p. 490 \| PDF p. 512` |
| **Dual writes** | Anti-pattern: writing directly to two stores with no shared ordering authority -> permanent divergence | `Book p. 491 \| PDF p. 513` |
| **Total order broadcast** | Delivering messages to all nodes in identical order (equivalent to consensus; Ch. 9) | `Book p. 493 \| PDF p. 515` |
| **Lambda Architecture** | Dual pipeline: slow exact batch layer + fast approximate speed layer + query merge | `Book p. 497 \| PDF p. 519` |
| **Unified / Kappa pattern** | Single stream engine handling both live events and historical replay (*event-time + exactly-once*) | `Book p. 498 \| PDF p. 520` |
| **Federated vs. Unbundled** | Federated = unify **reads** across DBs; Unbundled = unify **writes** via event logs (Unix pipes) | `Book p. 500 \| PDF p. 522` |
| **Database inside-out** | App code as deterministic derivation reacting to event logs, deployed outside DBs (e.g., K8s) | `Book p. 504 \| PDF p. 526` |
| **Write path vs. Read path** | Write path = eager precomputation; Read path = lazy query serving (they meet at derived state) | `Book p. 509 \| PDF p. 531` |
| **Reads as events** | Routing read queries into copartitioned stream processors; enables subscriptions & provenance | `Book p. 513 \| PDF p. 535` |
| **End-to-end argument** | Full correctness requires endpoint participation; lower-layer checks are only optimizations | `Book p. 519 \| PDF p. 541` |
| **Operation ID** | Client-generated unique ID (`UNIQUE (request_id)`) suppressing retries across all hops | `Book p. 518 \| PDF p. 540` |
| **Timeliness** | Observing up-to-date state; violations = temporary *"eventual consistency"* | `Book p. 525 \| PDF p. 547` |
| **Integrity** | Absence of corruption/loss/contradiction; violations = permanent *"perpetual inconsistency"* | `Book p. 525 \| PDF p. 547` |
| **Cost of the apology** | Business cost of fixing a post-hoc constraint violation vs. blocking via coordination | `Book p. 527 \| PDF p. 549` |
| **Coordination-avoiding** | Using async derivation + end-to-end integrity + selective consensus only where needed | `Book p. 527 \| PDF p. 549` |
| **Rowhammer** | Hardware DRAM flaw where repeated accesses flip adjacent bits without defective chips | `Book p. 529 \| PDF p. 551` |
| **Certificate Transparency** | Publicly auditable append-only logs (Merkle trees) for TLS/SSL certificate integrity | `Book p. 532 \| PDF p. 554` |
| **Algorithmic prison** | Systematic societal exclusion from repeated automated *"no"* decisions with no appeal | `Book p. 534 \| PDF p. 556` |
| **Systems thinking** | Analyzing the whole socio-technical loop (software + affected humans) to spot feedback loops | `Book p. 536 \| PDF p. 558` |
| **Privacy (decision right)** | Control over what personal data is shared, with whom, and for what purpose (not mere secrecy) | `Book p. 539 \| PDF p. 561` |
| **Toxic asset** | Personal data framed as hazardous liability (breaches, brokers, bankruptcies, future regimes) | `Book p. 541 \| PDF p. 563` |

---

## 2. High-Yield Comparisons

| Pair | Key Contrast |
| :--- | :--- |
| **Dual writes vs. Ordered log** | Dual writes race and diverge permanently; ordered log + deterministic consumers converge reliably |
| **2PC/XA vs. Derived data** | XA locks/aborts across tools (poor perf & fault tolerance); logs isolate faults + achieve integrity via IDs |
| **Lambda vs. Unified/Kappa** | Lambda duplicates logic & merges views painfully; unified replays history with one codebase (needs event-time + exactly-once) |
| **Integrated DB vs. Unbundled** | Integrated = **depth** (best for one workload); Unbundled = **breadth** (composing diverse tools) |
| **Microservice RPC vs. Dataflow** | RPC = bidirectional, synchronous, failure-coupled; Dataflow = unidirectional, async, local stream-table join |
| **Timeliness vs. Integrity** | Stale reads heal automatically; corrupted/lost data persists forever unless repaired |
| **Credit score vs. ML scoring** | Credit score = *"How did YOU behave?"*; ML = *"Who is SIMILAR to you?"* (stereotyping, hard recourse) |
| **Policy vs. Crypto access** | Policy = *"We promise not to look"*; Crypto = mathematically enforced inability to read plaintext |

---

## 3. Memorable Metaphors & Quotes

- **Ship in port (Aquinas epigraph, `Book p. 489 | PDF p. 511`):** Systems exist to serve a purpose (navigation), not merely to preserve themselves.
- **Dual-gauge railways (1846 England, `Book p. 496 | PDF p. 518`):** Lay the new rail beside the old; migrate gradually; every step stays reversible.
- **Unix pipes (`Book p. 499 | PDF p. 521`):** Unbundle monolithic databases so small tools compose cleanly (`mysql | elasticsearch`).
- **VisiCalc spreadsheet (`Book p. 504 | PDF p. 526`):** Reactive dataflow — change a cell and every dependent formula recalculates automatically.
- **"Separation of Church and state" (`Book p. 506 | PDF p. 528`):** Stateless compute (Alonzo Church's lambda calculus) separated from mutable database state.
- **"Fastest network request is no network request" (`Book p. 508 | PDF p. 530`):** Local subscribed FX-rate table beats synchronous cross-service RPC.
- **Pixels as a materialized view (`Book p. 512 | PDF p. 534`):** Extend the write path via SSE/WebSockets + offline stores straight to the user's screen.
- **Eventual vs. perpetual inconsistency (`Book p. 525 | PDF p. 547`):** Violations of timeliness heal; violations of integrity corrupt forever.
- **The apology sweet spot (`Book p. 528 | PDF p. 550`):** Too little coordination -> conflict apologies; too much -> outage apologies.
- **"Machine learning is like money laundering for bias" (`Book p. 534 | PDF p. 556`):** Biased inputs + opaque models launder discrimination into "objective math."
- **Data as pollution (`Book p. 542 | PDF p. 564`, Bruce Schneier):** Privacy is the environmental challenge of the information age.
- **National park / tragedy of the commons (`Book p. 543 | PDF p. 565`):** Without deliberate protection, individual control over data erodes for everyone.

---

## 4. Common Misconceptions ("Myth vs. Reality")

| Misconception | Reality (`Chapter 12`) |
| :--- | :--- |
| *"One database can cover 99% of every company's needs."* | Org-wide workloads span OLTP, search, caches, warehouses, ML, and notifications — requiring integration (`Book p. 491`). |
| *"Unbundling means throwing away databases."* | Databases stay essential inside stream processors and for serving derived views; use one DB when it suffices (`Book p. 503`). |
| *"TCP / 2PC / Post-Redirect-Get guarantee exactly-once."* | None stop user-initiated retries after a `POST` timeout; only client-generated end-to-end operation IDs do (`Book p. 518`). |
| *"Serializable ACID eliminates the need for audits."* | Disk rot, rowhammer, DB bugs, and app bugs still corrupt state — *trust, but verify* (`Book pp. 528–531`). |
| *"Eventual consistency means giving up correctness."* | Dataflow preserves **integrity** without synchronous **timeliness**; only timeliness is relaxed (`Book p. 525`). |
| *"Removing race/gender columns makes ML fair."* | Proxy features (postal code, IP address) correlate strongly with protected traits (`Book p. 534`). |
| *"Privacy is dead; users consented via ToS."* | People still value decision rights; network effects and opaque policies defeat genuine consent (`Book pp. 538–539`). |
| *"CRDTs solve all out-of-order event bugs."* | They converge *state*, **not** irreversible external side effects like pushing a notification (`Book p. 494`). |

---

## 5. Chapter 12 One-Look Synthesis Diagram

```mermaid
flowchart LR
    S1["12.1 Integration: Ordered Log + Replay"] --> S2["12.2 Unbundling: Dataflow + End-to-End Write Path"]
    S2 --> S3["12.3 Correctness: End-to-End IDs + Integrity + Audits"]
    S3 --> S4["12.4 Ethics: Fairness + Privacy + Minimization"]
    S4 -.->|"Guides What Data to Collect and Retain"| S1
```

*Explanation:* Data flows cleanly from log-based integration (12.1), through composable reactive applications reaching the UI (12.2), into end-to-end integrity and continuous verification (12.3) — all governed by ethical judgment about which data should even exist and how it affects human lives (12.4).

---

## 6. Quick Revision Checklist

### Architecture & Dataflow
- [ ] Explain why dual writes fail and how CDC/event sourcing enforce a single write order (`Book p. 491`).
- [ ] List 4 limits of total ordering (single-node throughput, multi-DC, microservices, offline clients) (`Book p. 493`).
- [ ] Recall the Alice/Bob unfriend causality race + 3 mitigations (logical clocks, causal refs, CRDT limits) (`Book p. 494`).
- [ ] List 3 flaws of Lambda and 3 prerequisites for unified batch/stream (replayable log, exactly-once, event-time) (`Book pp. 497–498`).
- [ ] Distinguish federated (read) vs. unbundled (write) meta-databases (`Book p. 500`).
- [ ] Draw Fig. 12-1 (write path -> search index <- read path) and explain Twitter fan-out tie-in (`Book pp. 509–511`).
- [ ] Describe extending write paths via SSE/WebSockets + offsets + offline-capable stores (`Book pp. 512–513`).

### Correctness & Auditing
- [ ] Contrast Example 12-1 (nonidempotent $11 transfer) vs. Example 12-2 (`UNIQUE (request_id)`) (`Book pp. 517–518`).
- [ ] State Saltzer-Reed-Clark's end-to-end argument across dedup, checksums, encryption, and DBs (`Book pp. 519–520`).
- [ ] Explain uniqueness enforcement via a partitioned log + single-threaded consumer (`Book p. 522`).
- [ ] Trace the 3-step multi-partition transfer (`A -> B`) without 2PC (`Book p. 523`).
- [ ] Define timeliness vs. integrity and the "apology sweet spot" (`Book pp. 525–528`).
- [ ] Cite why formal models aren't enough (rowhammer, DB bugs, app bugs) + auditing tools (scrubbing, Merkle trees, CT) (`Book pp. 529–533`).

### Ethics, Privacy & Society
- [ ] Explain "algorithmic prison," proxy features, and credit score vs. ML stereotyping (`Book pp. 534–535`).
- [ ] Diagram the credit-score hiring feedback loop and define systems thinking (`Book p. 536`).
- [ ] Critique "nothing to hide," "privacy is dead," and illusory consent under network effects (`Book pp. 537–539`).
- [ ] Frame data as a "toxic asset" + Industrial Revolution pollution analogy (`Book pp. 541–542`).
- [ ] Explain 1995 EU Directive purpose limitation vs. Big Data exploration, data purging vs. immutability, and cryptographic access control (`Book pp. 542–543`).

---

## 7. Cross-Chapter Link Map

| Chapter | Concept Reused in Chapter 12 |
| :--- | :--- |
| Ch. 1 (`Book p. 11`) | Twitter home timeline fan-out (write path vs. read path boundary) |
| Ch. 3 (`Book pp. 69–110`) | B-trees, LSM-trees, columnar storage trade-offs; secondary & full-text indexes |
| Ch. 5 (`Book pp. 155–177`) | Bootstrapping followers, read-after-write, async multi-leader, offline sync, conflict resolution |
| Ch. 6 (`Book pp. 199–220`) | Secondary index partitioning (document vs. term); copartitioned joins |
| Ch. 7 (`Book pp. 221–272`) | Weak isolation anomalies, write skew, 2PL, serial stored procedures, ACID "C" |
| Ch. 8 (`Book pp. 273–318`) | Network timeouts, fencing tokens, silent corruption, partial fault models |
| Ch. 9 (`Book pp. 321–370`) | Linearizability (CAP "C"), Lamport clocks, total order broadcast = consensus, 2PC/XA |
| Ch. 10 (`Book pp. 389–438`) | Functional batch processing, immutable inputs, reprocessing, MPP warehouses |
| Ch. 11 (`Book pp. 439–488`) | Log-based brokers, consumer offsets, CDC, event sourcing, stream-table joins, exactly-once, immutability limits |

---

## 8. File Index for Chapter 12

- [README.md](README.md) — Chapter overview, mental map, metadata
- [01-Data-Integration.md](01-Data-Integration.md) — Data integration, causality, reprocessing, Lambda vs. unified
- [02-Unbundling-Databases.md](02-Unbundling-Databases.md) — Unix/RDBMS, database inside-out, write/read path, offline clients, reads as events
- [03-Aiming-for-Correctness.md](03-Aiming-for-Correctness.md) — End-to-end argument, operation IDs, timeliness vs. integrity, auditing
- [04-Doing-the-Right-Thing.md](04-Doing-the-Right-Thing.md) — Predictive analytics, bias, feedback loops, surveillance, privacy, regulation
- [05-Tradeoffs-and-Summary.md](05-Tradeoffs-and-Summary.md) — Structured trade-off matrices, decision flowchart, chapter summary
- [06-Interview-Questions.md](06-Interview-Questions.md) — 35 Q&As (10 beginner, 10 intermediate, 10 advanced, 5 system design)
- [07-Revision-Notes.md](07-Revision-Notes.md) — This cheat sheet
