# Patch Report — Second-Pass Audit Corrections Applied

**Date:** 2026-12-25
**Target Directory:** `DDIA-Complete-Notes/`
**Backups Location:** `DDIA-Complete-Notes/.backups/pre-patch/` (`52` pre-patch snapshots saved; **`45` files modified**, verified byte-for-byte with `cmp -s`)
**Original PDF Status:** Untouched (`Designing Data Intensive Applications.pdf`, `24,975,901` bytes, original timestamp `25 Dec 06:41`)

---

## 1. Critical Bugs — Before vs. After

### C1. `SimpleBitcaskSegment` Tombstone Resurrection & EOF Offset Corruption
- **File:** [01-Data-Structures-That-Power-Your-Database.md](01-Part-I-Foundations/Chapter-03/01-Data-Structures-That-Power-Your-Database.md#L100-L173)
- **Before:**
  - `delete(key)` wrote a magic byte sentinel `TOMBSTONE = b"\x00__TOMBSTONE__\x00"` and then executed `self.index.pop(key, None)`, erasing the tombstone's offset from the in-memory index. During `compact([seg0, seg1], out)`, iterating `seg.index.keys()` never saw the tombstone in `seg1`, so the deleted value from `seg0` was **silently resurrected**.
  - `__init__()` opened files with `"ab+"` (append) while resetting `self.offset = 0`, corrupting byte offsets whenever reopening a non-empty segment.
  - Unused `json` import; magic sentinel could collide with real data; missing `close()`.
- **After:**
  - Replaced magic sentinel with explicit 1-byte header flag (`FLAG_VALUE = 0`, `FLAG_TOMBSTONE = 1`).
  - Kept tombstone offsets inside `self.index` so `compact()` sees `val is None` and deletes older segment values instead of resurrecting them.
  - Initialized `self.offset = os.path.getsize(path)` and added `_rebuild_index()` to replay existing segment records on reopen, plus `close()`.
- **Verification:** **Statically reviewed, not executed** (`python3` unavailable in this sandbox).

### C2. SQL Transfer Silently Creates Money, Deadlocks & Mis-Handles `23505`
- **File:** [01-Concept-of-a-Transaction.md](02-Part-II-Distributed-Data/Chapter-07/01-Concept-of-a-Transaction.md#L219-L258)
- **Before:**
  - `UPDATE accounts SET balance = balance - 100.00 WHERE id = 101 AND balance >= 100.00;` silently affects `0` rows (no SQL error!) when funds are insufficient — then the subsequent `UPDATE accounts SET balance = balance + 100.00 WHERE id = 202;` **still credited account 202**, creating `$100` out of thin air.
  - Opposite-direction concurrent transfers (`101→202`, `202→101`) locked rows in opposite order (deadlock risk).
  - Python `execute_with_retry()` re-raised `23505` instead of returning the prior committed idempotency outcome.
- **After:**
  - Switched to integer cents (`amount_cents` / `balance_cents`), deterministic ascending row lock ordering (`ORDER BY id FOR UPDATE`), explicit `ROW_COUNT = 1` requirements before crediting/committing, and `transfer_requests_pkey` lookup on `23505` in `execute_with_retry()`.
- **Verification:** SQLite-equivalent schema/debit/credit/conflict invariants **executed and passed** via `/usr/bin/sqlite3` (see Section 4); PostgreSQL `FOR UPDATE` and Python retry wrapper **statically reviewed, not executed**.

---

## 2. All Major & Minor Corrections Applied (45 Modified Files)

### A. Accuracy, Citations, Diagrams & Glossary

| ID | File(s) Modified | Change Summary | PDF Evidence Verified Verbatim |
|---|---|---|---|
| **M1** | [Ch 10/01-Batch-Processing-with-Unix-Tools.md](03-Part-III-Derived-Data/Chapter-10/01-Batch-Processing-with-Unix-Tools.md) | Replaced fabricated nginx top-5 tail (`1351 /`, `1320 /feed/`) with exact book output (`1369 /`, `915 /css/typography.css`); exact slugs for rows 2–3 confirmed verbatim | `Book p. 392 \| PDF p. 414` |
| **M2** | [Ch 2/02](01-Part-I-Foundations/Chapter-02/02-Query-Languages-for-Data.md), [Ch 2/05](01-Part-I-Foundations/Chapter-02/05-Interview-Questions.md), [Ch 2/06](01-Part-I-Foundations/Chapter-02/06-Revision-Notes.md) | Fixed 6 off-by-1 citations: PG shark query (`p. 47`→`p. 46 \| PDF p. 68`); MongoDB 2.2 aggregation pipeline & *"reinventing SQL"* quote (`p. 49`→`p. 48 \| PDF p. 70`) | `Book pp. 46–48 \| PDF pp. 68–70` |
| **M3** | [05-Global-Revision/01-Complete-Book-Summary.md](05-Global-Revision/01-Complete-Book-Summary.md) | Fixed Human Fault Tolerance / immutable outputs citation (`p. 418`→`pp. 413–414 \| PDF pp. 435–436`) + missing space typo `**Consensus` | `Book pp. 413–414 \| PDF pp. 435–436` |
| **M4** | [06-Diagrams/07-Stream-and-Batch-Processing.md](06-Diagrams/07-Stream-and-Batch-Processing.md) | Split conflated **partitioned (bucketed) hash join** (partitioned only, no sort) vs. **map-side merge join** (partitioned + sorted) | Consistent with `Ch 10/02` |
| **M5** | [07-Glossary/S-Z.md](07-Glossary/S-Z.md) | Corrected **Total Order Broadcast**: reliable delivery = *liveness/agreement*, totally ordered delivery = *safety* (not "two safety properties") | Distributed systems theory |
| **M6** | [Ch 6/03-Partitioning-and-Secondary-Indexes.md](02-Part-II-Distributed-Data/Chapter-06/03-Partitioning-and-Secondary-Indexes.md) | Fixed inverted global index Mermaid arrows (solid arrow now points `color = red` → `IP0 (a–r)`; dotted `Skipped` → `IP1 (s–z)`) | Consistent with `Book p. 208 \| PDF p. 230` |
| **M7** | [Ch 9/04-Distributed-Transactions-and-Consensus.md](02-Part-II-Distributed-Data/Chapter-09/04-Distributed-Transactions-and-Consensus.md) | Hardened `run_2pc_coordinator` Phase 2 with `try/except (TimeoutError, ConnectionError)`, exponential backoff cap, idempotency & WAL-recovery comments *(statically reviewed)* | Consistent with 2PC contract |
| **M8** | [Ch 5/02-Problems-with-Replication-Lag.md](02-Part-II-Distributed-Data/Chapter-05/02-Problems-with-Replication-Lag.md) | Fixed `ReadRouter` to use `max(prev_lsn, write_lsn)`, filter followers by `max_follower_lag_sec = 60`, and label in-memory dict as single-process demo *(statically reviewed)* | Consistent with RYW design |
| **M9** | [Ch 11/02-Databases-and-Streams.md](03-Part-III-Derived-Data/Chapter-11/02-Databases-and-Streams.md) | Fixed `EventSourcedLedger.reverse_event` double-reversal bug on `REVERSAL` events + added duplicate-reversal guard *(statically reviewed)* | Static logic verification |
| **M10** | [Ch 12/03-Aiming-for-Correctness.md](03-Part-III-Derived-Data/Chapter-12/03-Aiming-for-Correctness.md) | Replaced `REAL` money, ignored `rowcount`, and broad `IntegrityError` catch with integer cents, `CHECK` constraints, `ON CONFLICT DO NOTHING`, and `rowcount == 1` checks + tail-truncation note on hash chain | **SQLite logic executed & passed** |
| **M11** | [Ch 11/03-Processing-Streams.md](03-Part-III-Derived-Data/Chapter-11/03-Processing-Streams.md) | Validated `size_sec % hop_sec == 0` and prevented negative pre-epoch windows in `hopping_window_sum` *(statically reviewed)*; fixed Kafka tx anachronism (planned Mar 2017, shipped Jun 2017) | `Book p. 478 \| PDF p. 500` |
| **M12** | [Ch 7/03](02-Part-II-Distributed-Data/Chapter-07/03-Serializability.md), [Ch 7/05](02-Part-II-Distributed-Data/Chapter-07/05-Interview-Questions.md) | Clarified SSI `rw`-antidependency dangerous structures (vs. SI "first committer wins") + added hot-SKU sharding/queue caveat to `S3` | Consistent with `Ch 7/03` |
| **M13** | [Ch 9/04](02-Part-II-Distributed-Data/Chapter-09/04-Distributed-Transactions-and-Consensus.md), [Ch 9/06](02-Part-II-Distributed-Data/Chapter-09/06-Interview-Questions.md) | Added Paxos/Raft Round-1 **highest-epoch value-adoption** safety invariant + sequential znode counter reset caveat (`Q35`) | Consensus safety invariant |
| **M14** | [Ch 6/06](02-Part-II-Distributed-Data/Chapter-06/06-Tradeoffs-and-Comparisons.md), [06-Diagrams/07](06-Diagrams/07-Stream-and-Batch-Processing.md) | Reclassified Cassandra rebalancing (not listed as fully automatic in DDIA); fixed orphaned `PROP` Mermaid node; labeled **Chandy-Lamport** as external name for Flink barrier algorithm | `Book pp. 213–214 \| PDF pp. 235–236`; `Book p. 477 \| PDF p. 499` |
| **Minor** | [Ch 1/03](01-Part-I-Foundations/Chapter-01/03-Scalability.md), [Ch 2/03](01-Part-I-Foundations/Chapter-02/03-Graph-Like-Data-Models.md), [Ch 4/05](01-Part-I-Foundations/Chapter-04/05-Revision-Notes.md), [Ch 6/04](02-Part-II-Distributed-Data/Chapter-06/04-Rebalancing-Partitions.md), [Ch 7/01](02-Part-II-Distributed-Data/Chapter-07/01-Concept-of-a-Transaction.md), [Ch 10/03](03-Part-III-Derived-Data/Chapter-10/03-Beyond-MapReduce.md), [Ch 11/04](03-Part-III-Derived-Data/Chapter-11/04-Tradeoffs-and-Comparisons.md), [Ch 11/06](03-Part-III-Derived-Data/Chapter-11/06-Revision-Notes.md), [06-Diagrams/08](06-Diagrams/08-Data-Integration-and-Unbundling.md), [07-Glossary/A-F](07-Glossary/A-F.md), [07-Glossary/G-L](07-Glossary/G-L.md) | Twitter SQL `ORDER BY` note & `percentile()` bounds check; Datalog Ex 2-10 US-subset note; Avro has no `optional`/`required` keywords; stale `sum-of-bytes` comment fixed; `"One study found"` SSD stat; `reference_year = 2026` param in PySpark; Kafka tx Mar 2017 note in `11/04` & `11/06`; `UNIQUE` payload verification note in `06-Diagrams/08`; `batch process` link to `03-Beyond-MapReduce.md`; `"Kappa Architecture"` not named in DDIA prose caveat | `Book pp. 497–498 \| PDF pp. 519–520` (Kappa); `Book p. 478 \| PDF p. 500` (Kafka); `Ch 7/01` SSD wording previously verified in Pass 2 |

### B. All 4 Stale `05-Global-Revision/` Files Updated for Chapter 12.4
- [01-Complete-Book-Summary.md](05-Global-Revision/01-Complete-Book-Summary.md) — expanded `12.4` summary (predictive bias/proxies, feedback loops, surveillance/consent, toxic asset, Industrial Revolution, regulation, purging vs. immutability).
- [06-Stream-and-Batch-Processing-Reference.md](05-Global-Revision/06-Stream-and-Batch-Processing-Reference.md) — updated header to `12.1–12.4`, fixed Kafka tx anachronism & Kappa caveat, added Section 7 covering `12.3` correctness and `12.4` immutability vs. erasure/crypto-shredding.
- [07-System-Design-Tradeoffs.md](05-Global-Revision/07-System-Design-Tradeoffs.md) — updated header to `12.1–12.4`, added Section 8 ethics/privacy/governance trade-off table.
- [09-Interview-Preparation-Handbook.md](05-Global-Revision/09-Interview-Preparation-Handbook.md) — expanded rapid-fire Q&As from `20` to `22` (adding `Ch 12.4` Q21–Q22) and updated pre-interview checklist.

### C. Duplicate & Recall-Heavy Interview Questions Resolved
- **Exact duplicate removed:** Replaced [Ch 12 `Q3`](03-Part-III-Derived-Data/Chapter-12/06-Interview-Questions.md#L16) (duplicate of `Ch 10 B1`) with a Ch 12-specific reasoning question comparing single ordered event logs vs. synchronous dual writes.
- **9 recall-heavy Advanced questions upgraded to reasoning/debugging/migration prompts:**
  - [Ch 1/06](01-Part-I-Foundations/Chapter-01/06-Interview-Questions.md): `Q25`, `Q27`, `Q30`
  - [Ch 2/05](01-Part-I-Foundations/Chapter-02/05-Interview-Questions.md): `27`, `29` *(plus `19`, `35` citation fixes)*
  - [Ch 3/05](01-Part-I-Foundations/Chapter-03/05-Interview-Questions.md): `Q24` *(memtable + 4 SSTables range-lock trace)* + `Q34` Bitcask HA/RAM caveat
  - [Ch 4/04](01-Part-I-Foundations/Chapter-04/04-Interview-Questions.md): `A6`, `A8`, `A10`

### D. Cross-Chapter Clickable Links Added (9 / 9 Previously Unlinked Chapters)
Added verified clickable Markdown cross-chapter links to `README.md` in **Ch 1, 2, 3, 5, 7, 8, 10, 11, and 12** — raising outgoing cross-chapter link coverage from **`3 / 12`** chapters to **`12 / 12`**.

---

## 3. Tests Executed & Results

### Executed Runtime Test: `/usr/bin/sqlite3 :memory:` (`C2` & `M10` SQL Invariants)
| Test Case | Expected | Observed | Result |
|---|---|---|---|
| Test A: Valid transfer (`req-1`, `101 → 202`, `2000` cents) | `req=1, debit=1, credit=1` | `1, 1, 1` | **PASS** |
| Test B: Duplicate retry (`req-1` again) | `dup_req_changes=0` (no double charge) | `0` | **PASS** |
| Test C: Insufficient funds (`9000 > 3000`) | `debit_changes=0`, rolled back | `0` | **PASS** |
| Test D: Missing destination account (`999`) | `credit_changes=0`, rolled back | `0` | **PASS** |
| Test E: Negative transfer (`-100`) | `CHECK` constraint failure | `CHECK constraint failed: amount_cents > 0` | **PASS** |
| Final invariants | `101=3000, 202=3000, SUM=6000, requests=1` | `101=3000, 202=3000, SUM=6000, requests=1` | **PASS** |

### Statically Reviewed (NOT Executed)
- Python runtime (`/usr/bin/python3`) fails in this sandbox with an `xcode-select` error. Therefore, **all Python code patches** (`SimpleBitcaskSegment`, `execute_with_retry`, `ReadRouter`, `run_2pc_coordinator`, `EventSourcedLedger.reverse_event`, `hopping_window_sum`, `transfer` Python wrapper, `percentile`, PySpark snippet) are **statically reviewed line-by-line, NOT executed at runtime**.

---

## 4. Updated Repository Integrity Checks (Excluding `.backups/`)

| Check | Pre-Patch | Post-Patch | Status |
|---|---:|---:|---|
| Total Markdown files (excl. backups) | `125` | `125` *(+ this `PATCH-REPORT.md` = `126`)* | **PASS** |
| Total words | `~238,894` (before audit docs) | `248,097` *(before this report)* | **PASS** |
| Total Mermaid diagrams | `219` | `220` | **PASS** |
| Bad Mermaid headers | `0` | `0` | **PASS** |
| HTML tags inside Mermaid blocks | `0` | `0` | **PASS** |
| Unclosed code fences | `0` | `0` | **PASS** |
| Relative Markdown links valid | `1,007 / 1,007` | **`1,130 / 1,130`** (`0` broken) | **PASS** |
| Chapter interview questions | `420` | **`420`** | **PASS** |
| Exact normalized duplicate questions | `1` | **`0`** | **PASS** |
| Chapters with clickable cross-chapter links | `3 / 12` | **`12 / 12`** | **PASS** |
| Original PDF unmodified | Yes | Yes (`24,975,901` bytes, `25 Dec 06:41`) | **PASS** |

---

## 5. Remaining Unresolved / Deferred Items (Honest Disclosure)

These lower-severity items from [TECHNICAL-CORRECTIONS.md](TECHNICAL-CORRECTIONS.md) and [MISSING-TOPICS.md](MISSING-TOPICS.md) were **not** applied in this patch and remain tracked for future polish:
1. **PDF wording items not re-read verbatim in this patch session:**
   - `PDF p. 493` (`Book p. 471`): whether DDIA prose uses the exact term `"watermark"`.
   - `PDF p. 447` (`Book p. 425`): whether DDIA prose uses `"supersteps"` / `"vote to halt"` for Pregel.
   - `PDF p. 176` (`Book p. 154`) & Ch 5 Ref `[7]`: whether Facebook's MySQL deployment is named in ref `[7]`.
   - `Ch 1/02` (`discrepancy` sign note), `Ch 2/01` (`split(" ")` strip note), `Ch 2/02` (`Date.parse`/UTC footnote), `Ch 3/01` (`BloomFilter` `h2` & external LCS size labels), `Ch 4/01` (`varint_decode` 10-byte guard & `proto2` `reserved` version note), `Ch 5/01` (semi-sync `fsync` & `REPLICA IDENTITY FULL` notes), `Ch 5/04` (`merge_vv` docstring warning), `Ch 6/02` (`HotKeySalter`/`HashRing` guards), `Ch 7/02` (`txid` ~2B freeze horizon), `Ch 8/03` (LWW tie-breaker note), `Ch 9/02` (`PACELC` external acronym label), `Ch 9/03` (`LamportClock` p2p vs. client-server note), `Ch 10/02` (`HTTP copy` & Python tuple alignment), `Ch 11/01` (`deque` & 0/1-based offset alignment), `Ch 11/03` (`IdempotentCounterSink` `(topic, partition, offset)` key).
2. **Structural/depth backlog (non-erroneous additions):**
   - Expanding 7-point coverage for minor subtopics (R-trees, Levenshtein automaton, anti-caching, dotted version vectors, chain replication recovery, Paxos/Raft/Zab/VSR table, Ch 12.4 ethics checklist).
   - Adding ~11 missing Part III glossary terms (`CQRS`, `dataflow engine`, `shuffle`, `watermark`, `log compaction`, etc.).
   - De-duplicating `05-Global-Revision/08` #10–11 vs. `06-Diagrams/07` and adding Ch 10 / Ch 12.4 diagrams to `08`.
   - Standardizing question ID prefixes across all 12 chapters (`B/I/A/S` vs. `Q1..Q35` vs. `1..35`).
   - Running Python unit tests once a working `python3` runtime is available outside this sandbox.
