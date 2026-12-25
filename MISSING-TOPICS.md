# DDIA Knowledge Base — Missing Topics, Gaps & Enhancement Backlog

> Companion to [QUALITY-AUDIT.md](QUALITY-AUDIT.md) and [TECHNICAL-CORRECTIONS.md](TECHNICAL-CORRECTIONS.md). Lists concrete gaps in **synthesis coverage**, **conceptual depth (7-point check)**, **cross-chapter linking**, **glossary entries**, **diagrams**, and **interview preparation**. Existing notes remain untouched.

---

## 1. Stale Synthesis Coverage (`05-Global-Revision/` — High Priority)

Because `05-Global-Revision/` was generated in parallel while Chapter 12 (`04`–`07`) was still finishing, **4 synthesis files are missing Chapter 12.4 (`Doing the Right Thing`)** (and one misses `12.3`):

1. **[01-Complete-Book-Summary.md](05-Global-Revision/01-Complete-Book-Summary.md):** Header says `12.1–12.3`; `12.4` is a 1-sentence link stub. Add concise summary of predictive analytics bias/proxies, feedback loops, surveillance/consent/privacy as decision right, toxic-asset analogy, Industrial Revolution comparison, and data purging vs. immutability.
2. **[06-Stream-and-Batch-Processing-Reference.md](05-Global-Revision/06-Stream-and-Batch-Processing-Reference.md):** Header says `12.1–12.2`; add `12.3` (end-to-end idempotence, duplicate suppression, auditable pipelines) and `12.4` (immutability vs. right-to-be-forgotten / cryptographic erasure).
3. **[07-System-Design-Tradeoffs.md](05-Global-Revision/07-System-Design-Tradeoffs.md):** Header says `12.1–12.3`; add `12.4` trade-off rows (data maximization vs. minimization, immutability vs. hard deletion, policy vs. cryptographic access control, model opacity vs. appeal/recourse).
4. **[09-Interview-Preparation-Handbook.md](05-Global-Revision/09-Interview-Preparation-Handbook.md):** Header says `12.1–12.3`; add 2–3 rapid-fire Q&As + design-review checklist items covering proxy-feature bias, feedback loops, privacy/consent, and purging immutable logs.

---

## 2. Conceptual Depth Gaps (7-Point Learning Framework)

The 7-point check verifies: **(1) What**, **(2) Why**, **(3) How internally**, **(4) Step-by-step example**, **(5) What can go wrong**, **(6) Trade-offs**, **(7) When to use**.

| Chapter | Topic | Missing Elements | Recommended Addition |
|---|---|---|---|
| **Ch 1** | Operability (`04-Maintainability.md`) | (4) Example, (5) Failure case | Short incident/runbook comparison (operable vs. opaque DB during failover/disk fill). |
| **Ch 2** | MapReduce querying (`02-Query-Languages-for-Data.md`) | (5) Failure modes | Explain why `reduce()` output type must match input type for combiners / re-reduction, plus JS epoch/TZ pitfalls. |
| **Ch 2** | Triple-stores / RDF (`03-Graph-Like-Data-Models.md`) | (5) Failure modes, (7) Boundary | Edge-property verbosity (reification) vs. property graphs; blank-node merging pitfalls. |
| **Ch 3** | Bloom Filters (`01-Data-Structures...md`) | (5) Limits | **Cannot delete** (requires counting Bloom filter); **cannot accelerate range scans** (point lookups only unless prefix Bloom filters are used). |
| **Ch 3** | R-trees & Space-Filling Curves (`01-Data-Structures...md`) | (3) How, (4) Example, (5) Edge cases | Small bounding-box diagram + Z-order curve discontinuity jumps. |
| **Ch 3** | Levenshtein Automaton / Fuzzy Search (`01-Data-Structures...md`) | (4) Example, (5) Cost | Trace a 1-edit lookup (e.g., `"shakr"` → `"shark"` / `"shake"`) + cost blowup at distance ≥ 2. |
| **Ch 3** | Anti-caching & NVM (`01-Data-Structures...md`) | (3) How, (5) Failure | Expand bullet comparing OS swap thrashing vs. DB-managed cold-record eviction. |
| **Ch 3** | B-Tree deletion (`01-Data-Structures...md`) | (3) How | Brief note on underflow, sibling borrowing, and page merging vs. LSM tombstones. |
| **Ch 4** | REST / SOAP / gRPC (`02-Modes-of-Dataflow.md`) | (4) Concrete wire example | Compact 10-line gRPC `service` `.proto` + REST `Idempotency-Key` retry example. |
| **Ch 4** | Message Brokers (`02-Modes-of-Dataflow.md`) | (3) How, (5) Failure | Short preview of queue-deletion vs. log-retention, poison pills, and duplicate delivery before Ch 11. |
| **Ch 5** | Dotted Version Vectors (`04-Leaderless-Replication.md`) | (3) How, (4) Example | Walk through `(replica_id, counter)` preventing false sibling explosions across concurrent clients. |
| **Ch 5** | Chain Replication (`01-Leaders-and-Followers.md`) | (5) Failure, (6) Trade-offs | Label as supplemental; add head/middle/tail crash recovery summary. |
| **Ch 8** | Phi Accrual Failure Detector (`02-Unreliable-Networks.md`) | (3) Formula / tuning | Add intuition formula `φ = -log10(P_later(Δt))` and Cassandra default tuning context (labeled external). |
| **Ch 9** | Paxos vs. Raft vs. Zab vs. VSR (`04-Distributed-Transactions...md`) | Comparison table | Concise 4-row table contrasting leader election, log matching, and Phase-1 value adoption. |
| **Ch 10** | Dataflow non-determinism (`03-Beyond-MapReduce.md`) | (4) Example | Short trace showing one unseeded RNG record corrupting a downstream join during partial recomputation. |
| **Ch 10** | HDFS defaults (`02-MapReduce...md`) | Context | Clearly-labeled 1-line external note on typical 3× block replication & rack awareness (good for interviews). |
| **Ch 11** | Poison-pill / rebalance storms (`01-Transmitting-Event-Streams.md`) | (5) Failure | Explain head-of-line blocking when one bad record repeatedly crashes a partition consumer. |
| **Ch 12** | End-to-end idempotency (`03-Aiming-for-Correctness.md`) | (4) Return original result | Show storing serialized response/status in `requests` rather than returning generic `"already_processed"`. |
| **Ch 12** | Ethics in engineering practice (`04-Doing-the-Right-Thing.md`) | (7) Actionable checklist | Add a short **Design-Review Ethics Checklist** (proxy-feature testing, appeal SLA, TTLs, cryptographic erasure verification). |

---

## 3. Cross-Chapter Clickable Linking Gap (9 / 12 Chapters)

Automated check found **82 chapter files** referencing sibling chapters in plain text (`Chapter N`), yet only **4 files** contain clickable relative Markdown links (`Ch 4/README`, `Ch 4/05`, `Ch 6/README`, `Ch 9/README`).

High-value missing links to add in a future polish pass:
- **Ch 1** → Ch 5 (replication for HW faults), Ch 7 (transactions), Ch 8 (partial failures/leap-second), Ch 11 (CDC feedback loop from Fig 1-1), clickable `Next Chapter` link to `../Chapter-02/README.md`.
- **Ch 2** → Ch 7 (multi-doc joins), Ch 11 (derived graph projections), Ch 12 (unbundling), clickable `Next Chapter` link to `../Chapter-03/README.md`.
- **Ch 3** → Ch 5 (WAL/SSTable replication), Ch 6 (key-range partitioning & local/global indexes), clickable `Next Chapter` link to `../Chapter-04/README.md`.
- **Ch 4** → Ch 8 (RPC timeout uncertainty — referenced in DDIA `PDF p. 156`!), Ch 10 (Hadoop/Avro batch pipelines), Ch 11 (Kafka + Schema Registry).
- **Ch 5** → Ch 9 (`02-Linearizability.md` Fig 9-6 `n=3, w=3, r=2` quorum counterexample).
- **Ch 6** → Ch 7 (4 meanings of `"consistency"` vs. consistent hashing).
- **Ch 7** → Ch 9 (`04-Distributed-Transactions-and-Consensus.md` why transactional outbox beats XA).
- **Ch 8** → Ch 9 (`sync()` caveat on ZooKeeper linearizable reads).
- **Ch 10, 11, 12** → Add consistent `Previous` / `Next` chapter links in `README.md` and `Revision-Notes.md`.

---

## 4. Diagram Gaps & Duplication (`05-Global-Revision/08` vs. `06-Diagrams/`)

- **De-duplication candidates:**
  - `05-Global-Revision/08-Most-Important-Diagrams.md` #10 duplicates `06-Diagrams/07` #5 (Dual Writes vs. CDC).
  - `08` #11 overlaps `06-Diagrams/07` #6 + `06-Diagrams/08` #3.
- **Missing high-value diagrams:**
  - `05-Global-Revision/08-Most-Important-Diagrams.md`: has **0** Ch 10 (Batch Processing) diagrams and **0** Ch 12.4 (feedback loops / toxic-asset dataflow) diagrams.
  - `06-Diagrams/08-Data-Integration-and-Unbundling.md`: add **Multi-Partition Transfer Without 2PC** (currently only in Ch 12 and `08` #12), **Timeliness vs. Integrity**, and **Predictive Analytics Feedback Loop**.

---

## 5. Glossary Omissions (`07-Glossary/`)

High-value Part III / distributed terms missing compared to existing niche entries like `ZigZag encoding`:
- `CQRS` (Command Query Responsibility Segregation)
- `coordination-avoiding`
- `dataflow engine`
- `end-to-end argument`
- `event time` vs. `processing time`
- `HDFS`
- `log compaction`
- `MPP` (Massively Parallel Processing)
- `shuffle`
- `timeliness` & `integrity`
- `watermark`
- Link polish: `07-Glossary/A-F.md:109` (`batch process`) should also link `03-Beyond-MapReduce.md`.

---

## 6. Interview Question Bank Enhancements

1. **Deduplicate exact cross-chapter duplicate:** `Ch 10 B1` and `Ch 12 Q3` both ask *"What is the difference between a system of record and a derived data system?"* — replace `Ch 12 Q3` with a Ch 12-specific question (e.g., *why deriving multiple views from one log beats synchronous dual writes*).
2. **Standardize question ID format** across all 12 chapters to `B1..B10`, `I1..I10`, `A1..A10`, `S1..S5` (currently Ch 1–3, 5, 12 use `Q1..Q35` and Ch 9 uses `1..35`).
3. **Upgrade 9 recall-heavy Advanced questions into debugging/design-reasoning questions:**
   - Ch 1 `Q25, Q27, Q30` (tie rolling upgrades to schema compat/quorums; break-glass access; quantify SLO vs. cost).
   - Ch 2 `Q27, Q29` (migrate legacy CODASYL query; refactor transitive Datalog policy rule).
   - Ch 3 `Q24` (trace phantom/range lock across memtable + 4 SSTables).
   - Ch 4 `A6, A8, A10` (debug duplicate payment after HTTP 504; zero-downtime Akka Java→Protobuf migration; evolution vs. validation schemas).
4. **Add 4 high-value missing scenarios:**
   - Ch 7 `S3`: mention hot-SKU row-lock contention (bucketed/sharded inventory counters for flash sales).
   - Ch 10: downstream partitioning/ordering metadata + historical backfill/schema migration.
   - Ch 11: poison-pill message / head-of-line blocking / consumer lag nearing retention expiry.
   - Ch 12: cross-object causality with irreversible external notifications (multi-DC unfriend race).
5. **Cross-reference intentional overlaps:** Add `"See also"` pointers between `Ch 11 B8/S1/A9` ↔ `Ch 12 Q2/Q31/Q29`, `Ch 7 A3` ↔ `Ch 9 Q7`, `Ch 8 A3/S1` ↔ `Ch 9 Q35`, `Ch 5 Q21` ↔ `Ch 9 Q13`, and `Ch 7 S2` ↔ `Ch 9 Q18/Q31`.

---

## 7. Items Requiring One Quick Future PDF Re-Check

These 3 minor wording details could not be re-read verbatim in active context during Pass 2 and should be checked directly in the PDF before editing:
1. `PDF p. 493` (`Book p. 471`): whether DDIA prose uses the exact term `"watermark"`.
2. `PDF p. 447` (`Book p. 425`): whether DDIA prose uses `"supersteps"` / `"vote to halt"` for Pregel.
3. `PDF p. 436` (`Book p. 414`): exact page of the `"human fault tolerance"` bullet (Nathan Marz) to finalize `05-Global-Revision/01:102`.
4. `PDF p. 176` (`Book p. 154`) & Ch 5 Ref `[7]`: whether Facebook's MySQL deployment is named in ref `[7]`.
5. `PDF p. 414` (`Book p. 392`): exact URL slugs for rows 2 and 3 of the nginx top-5 output.
