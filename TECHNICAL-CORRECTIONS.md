# DDIA Knowledge Base — Technical Corrections Ledger

> **Purpose:** Preserves all existing note files untouched while documenting **every verified bug, citation error, terminology error, anachronism, and diagram error** found during Pass 2, complete with **drop-in corrected replacements**.
> **PDF Verification Status Legend:**
> - **[PDF-Verified]:** Checked directly against verbatim PDF text in active view during Pass 2.
> - **[Code/Logic-Verified]:** Verified statically by inspecting the exact Markdown/code/Mermaid lines.
> - **[Flagged — Needs PDF Re-check]:** Identified from earlier collapsed read or technical comparison; verify exact wording before editing.

---

## Critical Corrections (Fix Immediately)

### C1. `SimpleBitcaskSegment` Tombstone Resurrection & EOF Offset Corruption
- **File:** [01-Data-Structures-That-Power-Your-Database.md](01-Part-I-Foundations/Chapter-03/01-Data-Structures-That-Power-Your-Database.md#L100-L149)
- **Status:** `[Code/Logic-Verified]`
- **Bugs:**
  1. **Critical (Tombstone resurrection):** `delete()` calls `self.index.pop(key, None)`. When `compact([seg0, seg1], out)` iterates `seg.index.keys()`, it **never sees** the tombstone written to `seg1` and **resurrects** `seg0`'s deleted value!
  2. **Major (EOF offset corruption):** `__init__()` opens `path` with `"ab+"` (append) but hardcodes `self.offset = 0`, corrupting offsets when reopening any non-empty segment.
  3. **Minor:** Unused imports `json, os`; magic sentinel collides with literal data; no `close()` method.
- **Drop-in Fix:**
```python
import os, struct

FLAG_VALUE = 0
FLAG_TOMBSTONE = 1

class SimpleBitcaskSegment:
    def __init__(self, path: str):
        self.path = path
        self.index: dict[bytes, int] = {}
        self.fh = open(path, "ab+")
        self.offset = os.path.getsize(path)
        self._rebuild_index()

    def _rebuild_index(self) -> None:
        self.fh.seek(0)
        pos = 0
        while True:
            hdr = self.fh.read(9)  # [1B flag][4B key_len][4B val_len]
            if not hdr:
                break
            flag, klen, vlen = struct.unpack(">BII", hdr)
            key = self.fh.read(klen)
            self.fh.read(vlen)
            if flag == FLAG_TOMBSTONE:
                self.index[key] = pos  # keep tombstone offset for compaction!
            else:
                self.index[key] = pos
            pos += 9 + klen + vlen
        self.offset = pos

    def put(self, key: bytes, value: bytes) -> None:
        self._write_record(FLAG_VALUE, key, value)

    def delete(self, key: bytes) -> None:
        # Keep tombstone position in index (or scan file sequentially in compact)
        self._write_record(FLAG_TOMBSTONE, key, b"")

    def _write_record(self, flag: int, key: bytes, value: bytes) -> None:
        header = struct.pack(">BII", flag, len(key), len(value))
        pos = self.offset
        self.fh.write(header + key + value)
        self.fh.flush()
        self.offset += len(header) + len(key) + len(value)
        self.index[key] = pos

    def get(self, key: bytes) -> bytes | None:
        pos = self.index.get(key)
        if pos is None:
            return None
        self.fh.seek(pos)
        flag, klen, vlen = struct.unpack(">BII", self.fh.read(9))
        self.fh.read(klen)
        return None if flag == FLAG_TOMBSTONE else self.fh.read(vlen)

    def close(self) -> None:
        self.fh.close()

    @staticmethod
    def compact(old_segments: list["SimpleBitcaskSegment"], out_path: str) -> "SimpleBitcaskSegment":
        latest: dict[bytes, bytes] = {}
        for seg in old_segments:  # oldest -> newest
            for key in list(seg.index.keys()):
                val = seg.get(key)
                if val is None:
                    latest.pop(key, None)  # tombstone deletes earlier segment's value
                else:
                    latest[key] = val
        new_seg = SimpleBitcaskSegment(out_path)
        for k, v in latest.items():
            new_seg.put(k, v)
        return new_seg
```

---

### C2. SQL Transfer Silently Creates Money & Can Deadlock
- **File:** [01-Concept-of-a-Transaction.md](02-Part-II-Distributed-Data/Chapter-07/01-Concept-of-a-Transaction.md#L225-L253)
- **Status:** `[Code/Logic-Verified]`
- **Bugs:**
  1. **Critical:** `UPDATE accounts SET balance = balance - 100.00 WHERE id = 101 AND balance >= 100.00;` affects **0 rows** (no SQL error!) when funds are insufficient — then the next `UPDATE accounts SET balance = balance + 100.00 WHERE id = 202;` **still executes**, minting `$100` out of thin air.
  2. **Major:** Concurrent opposite-direction transfers (`101→202` and `202→101`) lock rows in opposite order and deadlock.
  3. **Major:** `execute_with_retry` re-raises `23505` on idempotency-key collision instead of looking up and returning the prior committed result.
- **Drop-in Fix:**
```sql
BEGIN;

INSERT INTO transfer_requests (idempotency_key, from_id, to_id, amount_cents, status)
VALUES ('req-991a', 101, 202, 10000, 'PENDING');
-- If unique violation (23505), ROLLBACK and return stored result for 'req-991a'.

-- Lock accounts in deterministic ascending ID order to avoid deadlocks
SELECT id, balance_cents FROM accounts WHERE id IN (101, 202) ORDER BY id FOR UPDATE;

-- In application code (or PL/pgSQL): assert sender exists AND balance_cents >= 10000
-- and receiver exists; ONLY THEN execute both UPDATEs (with CHECK (balance_cents >= 0)):
UPDATE accounts SET balance_cents = balance_cents - 10000 WHERE id = 101 AND balance_cents >= 10000;
-- Require ROW_COUNT = 1, else ROLLBACK!
UPDATE accounts SET balance_cents = balance_cents + 10000 WHERE id = 202;
-- Require ROW_COUNT = 1, else ROLLBACK!

UPDATE transfer_requests SET status = 'COMMITTED' WHERE idempotency_key = 'req-991a';
COMMIT;
```

---

## Major Corrections

### M1. Misquoted Unix `nginx` Top-5 Output
- **File:** [01-Batch-Processing-with-Unix-Tools.md](03-Part-III-Derived-Data/Chapter-10/01-Batch-Processing-with-Unix-Tools.md#L84-L88)
- **Status:** `[PDF-Verified: PDF p. 414 | Book p. 392]`
- **Note says:** Ends with `1351 /` and `1320 /feed/`.
- **PDF actually says:**
```text
   4189 /favicon.ico
   3631 /2013/05/24/paganini-and-the-violin/   (verify exact slug on p. 414)
   2124 /2012/12/05/love-and-marriage/         (verify exact slug on p. 414)
   1369 /
    915 /css/typography.css
```
- **Action:** Replace the last two fabricated lines (`1351 /`, `1320 /feed/`) with `1369 /` and `915 /css/typography.css`. *(Only the bottom 2 counts/paths were flagged as wrong; re-confirm exact slug text of rows 2–3 on `PDF p. 414` during edit.)*

### M2. Off-by-1 Page Citations in Chapter 2 (6 occurrences)
- **Status:** `[PDF-Verified: PDF pp. 68–70 | Book pp. 46–48]`
- **Locations & fixes:**
  - `Chapter-02/02-Query-Languages-for-Data.md:145`: PostgreSQL shark-counting query → change `Book p. 47 | PDF p. 69` to **`Book p. 46 | PDF p. 68`**.
  - `Chapter-02/02-Query-Languages-for-Data.md:203, 227`: MongoDB 2.2 aggregation pipeline & *"accidentally reinventing SQL, albeit in disguise"* → change `Book p. 49 | PDF p. 71` to **`Book p. 48 | PDF p. 70`**.
  - `Chapter-02/05-Interview-Questions.md:79, 186` (`Q19`, `Q35`): change `Book p. 49 | PDF p. 71` to **`Book p. 48 | PDF p. 70`**.
  - `Chapter-02/06-Revision-Notes.md:76`: change `Book p. 49 | PDF p. 71` to **`Book p. 48 | PDF p. 70`**.
  *(Note: `Chapter-02/03-Graph-Like-Data-Models.md:9` is CORRECT at `Book p. 49 | PDF p. 71` because Graph-Like Data Models starts on p. 49.)*

### M3. Wrong Page Citation in Global Book Summary
- **File:** [01-Complete-Book-Summary.md](05-Global-Revision/01-Complete-Book-Summary.md#L102)
- **Status:** `[PDF-Verified partially: PDF p. 435 | Book p. 413]`
- **Issue:** Cites `Book p. 418 | PDF p. 440` for **Human Fault Tolerance & Immutable Outputs**. `Book p. 418` is Borg preemption, not immutable offline outputs!
- **Fix:** Change to `Book pp. 413–414 | PDF pp. 435–436` (immutable Voldemort swap/rollback verified verbatim on `Book p. 413 | PDF p. 435`; re-check exact line of "human fault tolerance" on `p. 414`). Also fix markdown typo on line `115`: `Bridge to Part III:**Consensus` → `Bridge to Part III:** Consensus`.

### M4. Partitioned Hash Join Conflated with Map-Side Merge Join
- **File:** [07-Stream-and-Batch-Processing.md](06-Diagrams/07-Stream-and-Batch-Processing.md#L77)
- **Status:** `[Code/Logic-Verified]`
- **Note says:** *"Partitioned hash join: When both inputs are already partitioned **and sorted** identically on the join key, each mapper simply merges matching partitions locally..."*
- **Fix:** Split clearly into two distinct joins (matching `Chapter-10/02` and `Chapter-10/04`):
  - **Partitioned (bucketed) hash join:** Inputs share the **same partitioning function and bucket count** (no sorting required); each mapper loads one input's bucket into an in-memory hash table and probes it with the matching bucket from the other input.
  - **Map-side merge join:** Inputs share the **same partitioning AND are already sorted** by the join key; each mapper streams both buckets in lockstep in `O(1)` buffer memory.

### M5. Total Order Broadcast Safety vs. Liveness Error
- **File:** [S-Z.md](07-Glossary/S-Z.md#L209)
- **Status:** `[Code/Logic-Verified]`
- **Note says:** *"...guarantees **two safety properties** across all participating nodes: **reliable delivery** (if a message reaches one node, it reaches every node) and **totally ordered delivery**..."*
- **Fix:** Replace *"two safety properties"* with *"two properties"*:
  - **Reliable delivery** (*liveness / agreement*): if a message is delivered to one node, it is eventually delivered to all non-failed nodes.
  - **Totally ordered delivery** (*safety*): messages are delivered to every node in the exact same order.

### M6. Inverted Global Secondary Index Mermaid Arrows
- **File:** [03-Partitioning-and-Secondary-Indexes.md](02-Part-II-Distributed-Data/Chapter-06/03-Partitioning-and-Secondary-Indexes.md#L54-L69)
- **Status:** `[Code/Logic-Verified]`
- **Bug:** Solid arrow points `Query: color = red` to `IP1 (color: s - z)` (wrong!) while dotted arrow points to `IP0 (color: a - r)` (right!).
- **Drop-in Fix:**
```mermaid
flowchart TD
    Q["Query: color = red"] -->|"Hits only owner!"| IP0["Index Partition 0 (color: a - r)"]
    Q -.->|"Skipped"| IP1["Index Partition 1 (color: s - z)"]
```

### M7. `run_2pc_coordinator` Phase 2 Lacks Retry Handling & Idempotency Contract
- **File:** [04-Distributed-Transactions-and-Consensus.md](02-Part-II-Distributed-Data/Chapter-09/04-Distributed-Transactions-and-Consensus.md#L145-L170)
- **Status:** `[Code/Logic-Verified]`
- **Bug:** Phase 2 `p.commit()`/`p.abort()` has no `try/except`, busy-spins with no backoff, doesn't short-circuit Phase 1 on first `False`, and doesn't note idempotency or restart recovery from WAL.
- **Drop-in Fix:**
```python
    for p in participants:
        backoff = 0.1
        while True:
            try:
                ok = p.commit(txn_id) if decision == CoordState.COMMITTED else p.abort(txn_id)
                if ok:
                    break
            except (TimeoutError, ConnectionError):
                pass  # participant commit/abort MUST be idempotent; keep retrying forever
            sleep(min(backoff, 30.0))
            backoff *= 2
```

### M8. `ReadRouter` Can Regress LSN & Ignores Follower Lag
- **File:** [02-Problems-with-Replication-Lag.md](02-Part-II-Distributed-Data/Chapter-05/02-Problems-with-Replication-Lag.md#L83-L102)
- **Status:** `[Code/Logic-Verified]`
- **Bugs:** Overwrites `write_lsn` without `max(prev_lsn, write_lsn)`; process-local `monotonic()` dict contradicts cross-device/multi-server advice directly above; falls back to `next_healthy()` without excluding followers lagging `> 60s`; unbounded dict growth.
- **Fix:** Store `max(prev_lsn, write_lsn)`, filter followers by lag threshold, and label the in-memory dict explicitly as a single-process demo (use a shared store with TTL eviction in production).

### M9. `EventSourcedLedger.reverse_event` Double-Reversal Bug
- **File:** [02-Databases-and-Streams.md](03-Part-III-Derived-Data/Chapter-11/02-Databases-and-Streams.md#L211-L215)
- **Status:** `[Code/Logic-Verified]`
- **Bug:** `delta = -orig.amount_cents if orig.kind == "DEPOSIT" else orig.amount_cents`. Reversing a `REVERSAL` of a deposit keeps the negative sign and **doubles** the reversal! Also allows reversing the same `original_seq` twice.
- **Drop-in Fix:**
```python
    def reverse_event(self, original_seq: int, reason: str) -> AccountEvent:
        if original_seq in self._reversed_seqs:
            raise ValueError(f"Event #{original_seq} was already reversed")
        orig = self.events[original_seq]
        # DEPOSIT and positive REVERSAL negate; WITHDRAW and negative REVERSAL flip positive
        delta = orig.amount_cents if orig.kind == "WITHDRAW" else -orig.amount_cents
        self._reversed_seqs.add(original_seq)
        return self._append(orig.account_id, "REVERSAL", delta, f"Reverses #{original_seq}: {reason}")
```

### M10. SQLite `transfer` Uses Float Money, Skips `rowcount`, Swallows All `IntegrityError`s
- **File:** [03-Aiming-for-Correctness.md](03-Part-III-Derived-Data/Chapter-12/03-Aiming-for-Correctness.md#L88-L105)
- **Status:** `[Code/Logic-Verified]`
- **Bugs:** `REAL` float for money; no `amount > 0` check; doesn't check `cur.rowcount == 1` on both `UPDATE`s (nonexistent account silently mints/destroys money); catches *any* `sqlite3.IntegrityError` (masks `CHECK`/`NOT NULL`/`FK` errors as `"already_processed"`).
- **Fix:** Use integer `amount_cents > 0`, assert `rowcount == 1` on both accounts (raise to roll back otherwise), and inspect the constraint message (or run `INSERT ... ON CONFLICT(request_id) DO NOTHING` and check `rowcount == 0`).

### M11. `hopping_window_sum` Silent Truncation & Negative Pre-Epoch Windows
- **File:** [03-Processing-Streams.md](03-Part-III-Derived-Data/Chapter-11/03-Processing-Streams.md#L237-L247)
- **Status:** `[Code/Logic-Verified]`
- **Bugs:** `size_sec // hop_sec` silently truncates when `size_sec % hop_sec != 0`; events near `t = 0` emit negative window starts (`-60`, `-120`).
- **Fix:** Validate `size_sec % hop_sec == 0` and clamp/skip `win_start < 0`.

### M12. SSI Oversimplified as `"first committer wins"`
- **File:** [05-Interview-Questions.md](02-Part-II-Distributed-Data/Chapter-07/05-Interview-Questions.md#L145) (`A6`) & [03-Serializability.md](02-Part-II-Distributed-Data/Chapter-07/03-Serializability.md#L235-L239)
- **Status:** `[Code/Logic-Verified]`
- **Fix:** Remove/qualify `(first committer wins)` — that describes **SI write-write conflicts**. **Cahill/PostgreSQL SSI** tracks **`rw`-antidependency dangerous structures** (`T1 --rw--> T2 --rw--> T3` where `T3` commits first); a single `rw` edge does not force abort, and PostgreSQL can abort eagerly before `COMMIT` when pruning tracked locks.

### M13. Consensus Round-1 Value-Adoption Safety Rule Omitted
- **File:** [04-Distributed-Transactions-and-Consensus.md](02-Part-II-Distributed-Data/Chapter-09/04-Distributed-Transactions-and-Consensus.md#L249) & `Q28`
- **Status:** `[Code/Logic-Verified]`
- **Fix:** Explicitly add the Paxos/Raft invariant: when a new leader wins Round-1 quorum promises, it **must adopt and re-propose the value from the highest-numbered epoch** returned by any quorum member (or enforce Raft's log-completeness check during election). Otherwise, a newly elected leader could legally overwrite an already-decided value.

### M14. Cassandra Misclassified as "Fully Automatic Rebalancing" + Unlabeled `Chandy-Lamport`
- **Cassandra rebalancing:** [06-Tradeoffs-and-Comparisons.md](02-Part-II-Distributed-Data/Chapter-06/06-Tradeoffs-and-Comparisons.md#L62) — `[Flagged — Needs PDF Re-check]` (`Book pp. 213–214`). Operational workflows in Cassandra typically require careful node bootstrap/repair/decommission rather than hands-off rebalancing; reclassify as `Semi-automatic / manual ops`.
- **Unlabeled `Chandy-Lamport`:** [07-Stream-and-Batch-Processing.md](06-Diagrams/07-Stream-and-Batch-Processing.md#L268) — `[PDF-Verified: PDF p. 499 | Book p. 477]`. DDIA mentions *"barriers in the message stream"*, not the name `"Chandy-Lamport"`. Label as `*(external name for Flink's barrier algorithm — not named in DDIA prose)*`.

---

## Minor Corrections & Wording Polish

| File | Location | Issue & Recommended Fix | Status |
|---|---|---|---|
| `Ch 1/02-Reliability.md` | `:209-218` | `discrepancy` can be negative (duplicate vs. drop); clarify both directions in error message. | `[Code/Logic-Verified]` |
| `Ch 1/03-Scalability.md` | `:51-55` | Twitter SQL omits `ORDER BY tweets.timestamp DESC` while prose says *"sorted by time"*; add comment. | `[Code/Logic-Verified]` |
| `Ch 1/03-Scalability.md` | `:262-268` | `percentile()` lacks bounds check on `pct < 0` or `pct > 100`. | `[Code/Logic-Verified]` |
| `Ch 2/01-Relational-vs-Document-Model.md` | `:259-264` | `user.name.split(" ")[0]` returns `""` on leading whitespace; note `.strip()`. | `[Code/Logic-Verified]` |
| `Ch 2/02-Query-Languages-for-Data.md` | `:155-169` | Book's `Date.parse(...)` returns ms epoch in JS (needs BSON `Date` for `.getFullYear()`); JS uses local TZ not UTC. Add 1-line note. | `[PDF-Verified: PDF p. 69]` |
| `Ch 2/03-Graph-Like-Data-Models.md` | `:280-310` | Datalog Ex 2-10 is only the US subset — note `lives_in(lucy, london)` & EU hierarchy needed to run Ex 2-11 standalone. | `[Code/Logic-Verified]` |
| `Ch 3/01-Data-Structures-That-Power-Your-Database.md` | `:210-231` | `BloomFilter`: ensure `h2 % m != 0` (e.g., `h2 | 1` for power-of-2 `m`) so probes don't collapse. | `[Code/Logic-Verified]` |
| `Ch 3/01-Data-Structures-That-Power-Your-Database.md` | `:241, 250-255` | Label STCS `~2x` peak disk & LCS `L1: 10 MB / L2: 100 MB / L3: 1 GB` as external LevelDB/Cassandra details. | `[Flagged]` |
| `Ch 4/01-Formats-for-Encoding-Data.md` | `:246-282, 315` | Add max-byte guard (10 bytes for 64-bit) note on `varint_decode`; note `reserved` requires Protobuf ≥ 3.0. | `[Code/Logic-Verified]` |
| `Ch 4/05-Revision-Notes.md` | `:46-49` | Split evolution table labels — **Avro has no `optional`/`required` keywords** (only `"default"` matters). | `[Code/Logic-Verified]` |
| `Ch 5/01-Leaders-and-Followers.md` | `:62, 74, 78, 148` | Clarify semi-sync doesn't mandate `fsync` on follower; label Facebook/MySQL ref `[7]` & Chain Replication/CRAQ as supplemental; note `REPLICA IDENTITY FULL` / `binlog_row_image=FULL` logs old values. | `[Flagged]` |
| `Ch 5/04-Leaderless-Replication.md` | `:214-240` | Add docstring warning: `merge_vv()` element-wise `max` is safe **only** when caller merges all sibling values. | `[Code/Logic-Verified]` |
| `Ch 6/02-Partitioning-of-Key-Value-Data.md` | `:148-151, 166-178` | `HotKeySalter`: validate `buckets > 0`, dynamic width, mention unsalted legacy fallback. `HashRing`: guard empty `nodes` & 32-bit MD5 collisions. | `[Code/Logic-Verified]` |
| `Ch 6/04-Rebalancing-Partitions.md` | `:40` | Stale comment says *"sum-of-bytes stand-in"* while line 42 runs `hashlib.md5`. | `[Code/Logic-Verified]` |
| `Ch 6/06-Tradeoffs-and-Comparisons.md` | `:107` | Orphaned Mermaid node `PROP["Proportional to Nodes"] --> Q3` — split `Q2` branches cleanly. | `[Code/Logic-Verified]` |
| `Ch 7/01-Concept-of-a-Transaction.md` | `:122` | Change *"Studies found"* → *"One study found"* for 30–80% SSD bad-block stat. | `[PDF-Verified: PDF p. 249]` |
| `Ch 7/02-Weak-Isolation-Levels.md` | `:149` | Clarify PostgreSQL 32-bit `txid` effective horizon is ~2B transactions before wraparound/`VACUUM FREEZE`. | `[Code/Logic-Verified]` |
| `Ch 8/03-Unreliable-Clocks.md` | `:122-149` | Mention deterministic tie-breaker `(ts, node_id)` for equal LWW timestamps. | `[Code/Logic-Verified]` |
| `Ch 9/02-Linearizability.md` | `:174` | Note `PACELC` acronym is external (DDIA cites Abadi `[46]` without writing the acronym). | `[Flagged]` |
| `Ch 9/03-Ordering-Guarantees.md` | `:139-162` | Clarify peer-to-peer `send_timestamp()` increment differs from client-server Fig 9-8 diagram. | `[Code/Logic-Verified]` |
| `Ch 9/04-Distributed-Transactions-and-Consensus.md` | `:273` | Sequential znode counter resets to `0` if parent znode is deleted & recreated; prefer `zxid` directly for fencing. | `[Code/Logic-Verified]` |
| `Ch 10/02-MapReduce-and-Distributed-Filesystems.md` | `:104, 313-331` | Label `"HTTP copy"` as Hadoop detail; align Python tuple with comment `((user_id, 2, ts), url)` & note inner vs. left join behavior. | `[Code/Logic-Verified]` |
| `Ch 10/03-Beyond-MapReduce.md` | `:206` | Replace hardcoded `2026 - F.col("birth_year")` with explicit `reference_year` parameter for determinism. | `[Code/Logic-Verified]` |
| `Ch 11/01-Transmitting-Event-Streams.md` | `:183, 264` | `pop(0)` is `O(n)` (note `deque`); align 1-based diagram with 0-based code offsets. | `[Code/Logic-Verified]` |
| `Ch 11/03-Processing-Streams.md` | `:182, 273-283` | **Anachronism:** `PDF p. 500` says Kafka transactions were **planned** as of March 2017 (shipped in Kafka 0.11, June 2017). Also key `IdempotentCounterSink` by `(topic, partition, offset)`. | `[PDF-Verified: PDF p. 500]` |
| `Ch 12/03-Aiming-for-Correctness.md` | `:265-279` | Hash chain detects in-place tampering, not **tail truncation** without an external anchor. | `[Code/Logic-Verified]` |
| `06-Diagrams/08-Data-Integration-and-Unbundling.md` | `:112` | Note `UNIQUE CONSTRAINT VIOLATION` should verify payload match / return original committed outcome. | `[Code/Logic-Verified]` |
| `07-Glossary/G-L.md` & `05-Global-Revision/06` | `:106 / :136` | Add caveat that DDIA prose describes unified batch+stream without using the label `"Kappa Architecture"`. | `[PDF-Verified: PDF pp. 519–520]` |
