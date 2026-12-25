# 01 — Data Structures That Power Your Database

> **Source Range:** Book pp. 69–90 | PDF pp. 91–112  
> **Key Figures Referenced in Book:** Figure 3-1 (in-memory hash map index, p. 72), Figure 3-2 (compaction, p. 73), Figure 3-3 (segment merging, p. 74), Figure 3-4 (merging SSTable segments, p. 76), Figure 3-5 (sparse SSTable index, p. 77), Figure 3-6 (B-tree lookup, p. 80), Figure 3-7 (B-tree page split, p. 81).

---

## 1. The World's Simplest Database (Append-Only Log)

At its absolute core, a database must do two things: store data you give it, and return that data when you ask for it later (Book p. 69 | PDF p. 91). Kleppmann opens with a two-function Bash key-value store to reveal the essence of log-structured storage (Book p. 70 | PDF p. 92):

```bash
db_set () {
    echo "$1,$2" >> database
}

db_get () {
    grep "^$1," database | sed -e "s/^$1,//" | tail -n 1
}
```

### How It Works
- Every `db_set key value` call **appends** a new line to the end of `database` rather than searching for and overwriting the previous line (Book p. 70 | PDF p. 92).
- Updating a key simply appends a newer entry. When `db_get` searches for a key, it scans every matching line and takes the last one (`tail -n 1`) — e.g., updating key `42` for San Francisco from a Golden Gate Bridge entry to an Exploratorium entry leaves both lines in the file, and reads return the newer line (Book p. 70 | PDF p. 92).
- **What is a "log"?** In database terminology, a *log* is simply an **append-only sequence of records** — usually binary and not intended to be human-readable, unlike application debug logs (Book p. 71 | PDF p. 93).

### Performance & The Fundamental Index Trade-off
- **Writes (`db_set`):** Very fast — `O(1)` amortized append to the end of a file. In fact, many real databases use append-only logs internally because appending is one of the fastest operations a storage medium can perform (Book p. 71 | PDF p. 93). *(Of course, the toy script omits concurrency control, space reclamation, escaping, and crash handling for partial writes — Book pp. 70–71 | PDF pp. 92–93.)*
- **Reads (`db_get`):** Terrible — `O(n)` full-file scan. Doubling the number of records doubles lookup time (Book p. 71 | PDF p. 93).

To make reads fast, databases maintain an **index**: an additional data structure derived from the primary data that acts as a signpost telling you where to look (Book p. 71 | PDF p. 93). Adding or removing an index does **not** change the logical contents of the database; it only changes query performance.

> **Core Trade-off of All Storage Systems (Book p. 71 | PDF p. 93):**  
> Well-chosen indexes speed up reads, **but every index slows down writes**, because the database must update the index whenever data changes. No single index speeds up every possible query, so developers and DBAs select indexes manually based on known query patterns.

---

## 2. Hash Indexes and Bitcask

The simplest index structure keeps an **in-memory hash map** mapping every key to the **byte offset** of its most recent value inside the append-only data file (Book p. 72 | PDF p. 94, Figure 3-1).

- **Write path:** Append the new `(key, value)` record to the data file, then update the in-memory hash map entry for `key` to point to the new byte offset.
- **Read path:** Look up `key` in the in-memory hash map (`O(1)`), seek directly to that byte offset in the file, and read the value.
- **OS Page Cache bonus:** If the value is still hot in the operating system's filesystem cache, the read requires **zero disk I/O**; otherwise, it takes a single disk seek (Book pp. 72–73 | PDF pp. 94–95).

**Real-world system:** **Bitcask**, the default storage engine in **Riak**, uses this exact architecture (Book p. 72 | PDF p. 94). It shines when **keys fit in RAM** and values are updated frequently (high write volume, relatively few distinct keys — e.g., tracking play counts keyed by cat video URL) (Book pp. 72–73 | PDF pp. 94–95).

```mermaid
flowchart LR
    subgraph RAM["In-Memory Hash Map"]
        K1["key: 123456 -> offset 0"]
        K2["key: 42 -> offset 128"]
    end

    subgraph Disk["Append-Only Log Segment (Disk)"]
        R0["offset 0: 123456, London JSON"]
        R1["offset 64: 42, old SF JSON (superseded)"]
        R2["offset 128: 42, new SF JSON (latest)"]
    end

    K1 --> R0
    K2 --> R2
```

*Diagram explanation:* Every key resides in RAM mapped to the byte offset of its newest entry on disk. Superseded values (like offset 64 for key `42`) remain in the append-only file until background compaction discards them.

### Preventing Disk Exhaustion: Segments, Compaction, and Merging

An append-only file grows forever unless old entries are reclaimed. The solution has two steps (Book pp. 73–74 | PDF pp. 95–96, Figures 3-2 and 3-3):

1. **Segmentation:** Split the log into fixed-size **segment files**. When a segment reaches a threshold size, close it (making it immutable) and direct subsequent writes to a new active segment.
2. **Compaction:** Scan a closed segment and throw away duplicate keys, retaining only the latest update for each key.
3. **Merging:** Because compacted segments are often much smaller, merge several frozen segments together while compacting them into a single new segment file in a **background thread**. While merging runs, live reads and writes continue using the old segments. Once the new merged segment is complete, incoming reads atomically switch to the new segment and the old files are deleted.

Each segment keeps its **own** in-memory hash table (key -> offset). To look up a key, the engine checks the newest segment's hash map first, then the second-newest, and so on until found (Book p. 74 | PDF p. 96). Merging keeps the total number of segments small so lookups rarely check many maps.

### Production Engineering Details for Hash Indexes (Book pp. 74–75 | PDF pp. 96–97)

| Concern | Problem | Solution in Log-Structured Hash Stores |
|---------|---------|----------------------------------------|
| **File format** | CSV requires escaping delimiters and slow text parsing | Use a compact **binary format** that encodes string/value length in bytes followed by raw bytes |
| **Deleting records** | Cannot simply erase bytes in the middle of an immutable log | Append a special deletion marker called a **tombstone**. During merging, the tombstone instructs the merger to drop all earlier values for that key |
| **Crash recovery** | In-memory hash maps vanish on process restart; rescanning multi-GB segments is slow | Bitcask periodically writes a **snapshot of each segment's hash map to disk** so it reloads quickly after a restart |
| **Partially written records** | A crash mid-append leaves a truncated/corrupted trailing record | Include **checksums** on log records so recovery detects and ignores corrupted portions |
| **Concurrency control** | Multiple threads overwriting files risks corruption | Append strictly sequentially with a **single writer thread**. Because closed segments are immutable (and the active segment is append-only), **multiple reader threads** can read safely in parallel |

### Why Append-Only Beats In-Place Overwrites (Book p. 75 | PDF p. 97)
1. **Sequential vs. random writes:** Appending sequentially is dramatically faster than random writes on spinning HDDs — and still advantageous to some extent on SSDs.
2. **Simpler concurrency and crash recovery:** You never worry about a crash leaving a record half-overwritten (part old value, part new value).
3. **Avoids fragmentation:** Periodically merging segments reclaims holes left by updates/deletes without letting data files fragment over time.

### Limitations of Hash Table Indexes (Book p. 75 | PDF p. 97)
1. **RAM ceiling:** The entire hash table of keys must fit in memory. On-disk hash maps perform poorly because random I/O is expensive, resizing a full hash table is costly, and collision handling becomes fiddly.
2. **No efficient range queries:** Keys are unordered in a hash map. Scanning `kitty00000` through `kitty99999` forces an individual point lookup for every single key.

### Additional Implementation Example — Not in Book

> *The following minimal Python implementation illustrates segment rotation, tombstones, compaction, and in-memory hash offsets. It omits disk snapshots, checksums, and thread locking for clarity.*

```python
# Statically reviewed, not executed (python3 unavailable in this sandbox)
import os, struct

FLAG_VALUE = 0
FLAG_TOMBSTONE = 1

class SimpleBitcaskSegment:
    def __init__(self, path: str):
        self.path = path
        self.index: dict[bytes, int] = {}
        self.fh = open(path, "ab+")
        self.offset = os.path.getsize(path)
        if self.offset > 0:
            self._rebuild_index()

    def _rebuild_index(self) -> None:
        self.fh.seek(0)
        pos = 0
        while True:
            # Format: [1B flag][4B key_len][4B val_len][key][value]
            hdr = self.fh.read(9)
            if not hdr:
                break
            flag, klen, vlen = struct.unpack(">BII", hdr)
            key = self.fh.read(klen)
            self.fh.read(vlen)
            # Keep tombstone offset in index so compaction sees deletions
            self.index[key] = pos
            pos += 9 + klen + vlen
        self.offset = pos

    def _write_record(self, flag: int, key: bytes, value: bytes) -> None:
        header = struct.pack(">BII", flag, len(key), len(value))
        pos = self.offset
        self.fh.write(header + key + value)
        self.fh.flush()
        self.offset += len(header) + len(key) + len(value)
        self.index[key] = pos

    def put(self, key: bytes, value: bytes) -> None:
        self._write_record(FLAG_VALUE, key, value)

    def delete(self, key: bytes) -> None:
        # Preserve tombstone offset in index so compact() deletes older values
        self._write_record(FLAG_TOMBSTONE, key, b"")

    def get(self, key: bytes) -> bytes | None:
        pos = self.index.get(key)
        if pos is None:
            return None
        self.fh.seek(pos)
        flag, klen, vlen = struct.unpack(">BII", self.fh.read(9))
        self.fh.read(klen)  # skip key bytes
        return None if flag == FLAG_TOMBSTONE else self.fh.read(vlen)

    def close(self) -> None:
        self.fh.close()

    @staticmethod
    def compact(old_segments: list["SimpleBitcaskSegment"], out_path: str) -> "SimpleBitcaskSegment":
        # Merge oldest -> newest so newer values and tombstones win
        latest: dict[bytes, bytes] = {}
        for seg in old_segments:
            for key in list(seg.index.keys()):
                val = seg.get(key)
                if val is None:
                    latest.pop(key, None)
                else:
                    latest[key] = val
        new_seg = SimpleBitcaskSegment(out_path)
        for k, v in latest.items():
            new_seg.put(k, v)
        return new_seg
```

---

## 3. SSTables and LSM-Trees

A **Sorted String Table (SSTable)** makes one decisive change to the log-structured segment format: **key-value pairs are sorted by key**, and each key appears **at most once** within each merged segment file (compaction already guarantees uniqueness) (Book p. 76 | PDF p. 98).

### Three Major Advantages Over Unsorted Log Segments (Book pp. 76–77 | PDF pp. 98–99)

1. **Simple, memory-bounded merging (mergesort):** Even when segment files are far larger than RAM, merging works like the merge step of **mergesort** (Book p. 76 | PDF p. 98, Figure 3-4). Read the input segments side by side in sorted order, inspect the lowest current key across them, and append it to the output segment. If the same key appears in multiple segments, keep the value from the **most recent** segment and discard older copies (Book p. 77 | PDF p. 99).
2. **Sparse in-memory index:** You no longer need *every* key in RAM (Book p. 77 | PDF p. 99, Figure 3-5). Storing the byte offset of **one key per few kilobytes** is sufficient. To find `handiwork` when the sparse index knows offsets for `handbag` and `handsome`, simply jump to `handbag`'s offset and scan forward linearly until you find `handiwork` (or pass where it would be).
3. **Block compression:** Because lookups already scan a small range between sparse index entries, records in that range can be grouped into a **block** and **compressed** before writing to disk. Each sparse index entry points to the start of a compressed block, saving both disk space and I/O bandwidth (Book p. 77 | PDF p. 99).

*(Note: Fixed-size keys and values would allow direct binary search on disk without an index, whereas variable-length entries benefit from the sparse index — Book p. 77 n. i | PDF p. 99.)*

### Constructing and Maintaining SSTables: The Memtable & LSM-Tree

Because client writes arrive in arbitrary key order, maintaining sorted order directly on disk is awkward. The solution combines an in-memory balanced tree with immutable on-disk SSTables (Book p. 78 | PDF p. 100):

1. **Write:** Insert incoming `(key, value)` pairs into an in-memory balanced search tree (such as a **red-black tree** or **AVL tree**), known as the **memtable**.
2. **Flush:** When the memtable grows past a size threshold (typically a few MB), freeze it and flush it sequentially to disk as a new **SSTable** file. Because the memtable is already sorted, writing the SSTable is efficient sequential I/O. New writes immediately go to a fresh memtable instance.
3. **Read:** Check the active **memtable** first; if not found, check the **most recent SSTable** on disk, then the next-oldest, and so on until found (or exhausted).
4. **Background compaction & merging:** Periodically merge and compact SSTables in the background, dropping overwritten values and applying tombstones to discard deleted keys.
5. **Crash durability (WAL):** Because an un-flushed memtable lives in volatile RAM, every incoming write is also appended immediately to a separate **unsorted append-only log on disk** (a write-ahead log). On crash recovery, replay this log to rebuild the memtable. Once the memtable is safely flushed to an SSTable, its corresponding log can be discarded (Book p. 78 | PDF p. 100).

```mermaid
flowchart TD
    W["Client Write (put / delete)"] --> WAL["Append-Only Recovery Log (Disk, unsorted)"]
    W --> MT["Active Memtable (RAM, Red-Black or AVL Tree)"]

    MT -->|"Threshold reached (few MB)"| IMM["Immutable Memtable (RAM)"]
    IMM -->|"Sequential flush"| L0["SSTable Level 0 (Disk, sorted)"]
    L0 -->|"Background merge-sort compaction"| L1["SSTable Level 1 (Disk, compacted)"]
    L1 -->|"Background compaction"| L2["SSTable Level 2 (Disk, older data)"]

    R["Client Read (get key)"] --> MT
    MT -.->|"miss"| BF["Bloom Filter Check (RAM)"]
    BF -.->|"maybe present"| L0
    L0 -.->|"miss"| L1
    L1 -.->|"miss"| L2
```

*Diagram explanation:* Writes hit the unsorted durability log on disk and the sorted in-memory memtable. Once full, the memtable flushes sequentially as an SSTable, and background compaction merges SSTables across tiers/levels. Reads check the memtable first and then walk SSTables from newest to oldest, using Bloom filters to skip segments that definitely do not contain the key.

**Origin and real-world systems:** This architecture — originally proposed by **Patrick O'Neil et al. (1996)** as the **Log-Structured Merge-Tree (LSM-Tree)** building on log-structured filesystems — powers **LevelDB**, **RocksDB**, **Apache Cassandra**, and **Apache HBase** (inspired by Google's **Bigtable**, which coined the terms *SSTable* and *memtable*) (Book p. 78 | PDF p. 100). **Apache Lucene** (backing **Elasticsearch** and **Solr**) also uses a closely related design: its term dictionary maps each indexed word to its postings list of document IDs inside sorted SSTable-like files merged in the background (Book p. 79 | PDF p. 101).

### Performance Optimizations for LSM-Trees (Book p. 79 | PDF p. 101)

#### 1. Bloom Filters
Looking up a **nonexistent key** is a worst-case path in an LSM-tree: the engine must check the memtable and every single SSTable down to the oldest one before concluding the key does not exist.

A **Bloom filter** (Burton Bloom, 1970) is a compact, probabilistic bit-array structure kept in memory per SSTable.
- **If the Bloom filter says "NO":** the key is **definitely not** in that SSTable (0% false negatives) — skip disk I/O completely.
- **If the Bloom filter says "MAYBE":** the key might be present (small tunable false-positive rate) — read the SSTable's sparse index and block.

#### Additional Implementation Example — Not in Book

> *Minimal Python sketch of a Bloom filter showing multiple hash probes and why false positives occur while false negatives never do.*

```python
import hashlib

class BloomFilter:
    def __init__(self, m_bits: int = 1024, k_hashes: int = 4):
        self.m = m_bits
        self.k = k_hashes
        self.bits = bytearray((m_bits + 7) // 8)

    def _positions(self, key: bytes):
        h1 = int.from_bytes(hashlib.blake2b(key, digest_size=8).digest(), "big")
        h2 = int.from_bytes(hashlib.sha256(key).digest()[:8], "big")
        for i in range(self.k):
            yield (h1 + i * h2) % self.m  # double hashing

    def add(self, key: bytes) -> None:
        for pos in self._positions(key):
            self.bits[pos >> 3] |= 1 << (pos & 7)

    def might_contain(self, key: bytes) -> bool:
        return all((self.bits[pos >> 3] >> (pos & 7)) & 1 for pos in self._positions(key))
```

*Complexity & math (Additional explanation):* With `m` bits, `n` inserted keys, and optimal `k = (m/n) ln 2` hash functions, the false-positive probability is approximately `p ≈ (1 - e^(-kn/m))^k`. For ~10 bits per key (`m/n = 10`, `k ≈ 7`), `p ≈ 0.82%` — under 1% false positives using just 1.25 bytes per key!

#### 2. Compaction Strategies: Size-Tiered (STCS) vs. Leveled (LCS) (Book p. 79 | PDF p. 101)

| Strategy | How Compaction Works | Disk Space Overhead | Examples |
|----------|----------------------|---------------------|----------|
| **Size-Tiered Compaction (STCS)** | Newer, smaller SSTables are successively merged into older, larger SSTables of similar size tiers | Higher temporary peak disk usage (up to ~2x during compaction of largest tier) | **HBase**, **Cassandra** (option) |
| **Leveled Compaction (LCS)** | Key range is split into smaller fixed-size SSTables; older data is pushed down into separate "levels" with **non-overlapping key ranges** per level (`L1+`). Compaction is more incremental | Lower disk space overhead (less duplicate data across levels; tighter space amplification) | **LevelDB**, **RocksDB**, **Cassandra** (option) |

```mermaid
flowchart LR
    subgraph STCS["Size-Tiered Compaction (STCS)"]
        T0["Tier 0: Small SSTables (overlapping keys)"] -->|"merge when N ready"| T1["Tier 1: Medium SSTables (overlapping keys)"]
        T1 -->|"merge when N ready"| T2["Tier 2: Large SSTables"]
    end

    subgraph LCS["Leveled Compaction (LCS)"]
        L0["L0: Flushed SSTables (overlapping keys)"] --> L1["L1: Partitioned Non-Overlapping Ranges (10 MB)"]
        L1 -->|"pick overlapping file"| L2["L2: Non-Overlapping Ranges (100 MB)"]
        L2 --> L3["L3: Non-Overlapping Ranges (1 GB)"]
    end
```

*Diagram explanation:* STCS groups SSTables by similar size and merges them in big bursts, favoring write throughput at the cost of extra disk space and potentially checking multiple overlapping SSTables on reads. LCS organizes levels in exponentially larger capacity tiers where files within `L1+` cover disjoint key ranges, cutting space usage and bounding read fan-out at the cost of higher compaction write amplification.

---

## 4. B-Trees

Introduced by **Rudolf Bayer and Edward McCreight in 1970** and famously dubbed *"ubiquitous"* by Douglas Comer less than a decade later, **B-trees** remain the standard indexing structure in almost all relational databases and many nonrelational databases (Book p. 80 | PDF p. 102).

### Page-Oriented Design vs. Log-Structured Design
Like SSTables, B-trees store key-value pairs **sorted by key**, supporting fast point lookups and range queries. However, their physical design philosophy is fundamentally different (Book p. 80 | PDF p. 102):

- **Log-structured engines:** Divide data into variable-size multi-MB segments written **sequentially** and never overwritten.
- **B-trees:** Divide the database into **fixed-size blocks or pages** (traditionally **4 KB**, sometimes larger) and read or write **one page at a time** — aligning directly with the fixed-size block architecture of underlying disks.

### Structure, Lookup, Update, and Page Splits (Book pp. 80–81 | PDF pp. 102–103)

Each page has a numeric address/location on disk, allowing one page to point to another like a tree of pages (Figure 3-6):
- **Root page:** Starting point for every lookup. Contains sorted boundary keys interleaved with references (pointers) to child pages defining continuous key ranges.
  - *Book example (p. 80 | PDF p. 102):* Looking up key `251` in the root page sees it falls between boundary keys `200` and `300`, follows that child pointer, narrows down to `250..270`, and eventually reaches the leaf page.
- **Leaf pages:** Hold either the individual keys with their **values inline**, or references to pages holding the values.
- **Branching factor:** The number of child page references per page (Figure 3-6 draws a branching factor of 6; real databases typically have **several hundred**).

```mermaid
flowchart TD
    Root["Root Page: ... | 200 | ptr | 300 | ..."]
    C1["Child Page (keys 200 to 299): 200 | 250 | 270"]
    Leaf["Leaf Page (keys 250 to 269): 251 -> value, 255 -> value, ..."]
    Sib["Next Leaf Page (keys 270 to 299)"]

    Root -->|"200 <= key < 300"| C1
    C1 -->|"250 <= key < 270"| Leaf
    Leaf -.->|"sibling pointer (range scan)"| Sib
```

*Diagram explanation:* A B-tree routes lookups from a single root page through internal range-boundary pages down to leaf pages. Optional sibling pointers connect adjacent leaf pages so range scans traverse linearly without bouncing back up to parent nodes.

- **Updating an existing key:** Search for the leaf page containing the key, modify the value inside that page, and write the page back to the **same disk location** (all parent pointers remain valid).
- **Inserting a new key:** Find the leaf page whose range encompasses the new key. If there is space, insert and write the page back. If the page is **full**, **split it into two half-full pages** and update the parent page to reference the new key boundary (Figure 3-7; splits may propagate upward, potentially creating a new root and increasing tree height by 1). *(Deletion while preserving balance is more involved — Book p. 81 n. ii | PDF p. 103.)*

### B-Tree Depth Math (`O(log_b N)`)

A B-tree with `N` keys always stays **balanced** at depth `O(log N)` (Book p. 81 | PDF p. 103):
- For a tree with branching factor `b` and page size `P`, the maximum capacity at `L` levels (treating root as level 0 or counting levels as Kleppmann does: 4 levels of pages holding `b` children each) grows exponentially as `b^L`.
- **Book calculation (Book p. 81 | PDF p. 103):** A **4-level tree** of **4 KB pages** with **branching factor 500** can store up to:
  - `500^4` leaf pages = `62,500,000,000` (62.5 billion) leaf pages
  - `62,500,000,000 × 4,096 bytes = 2.56 × 10^14 bytes = 256 TB` (decimal TB; `~232.8 TiB` binary)
- **Takeaway:** Most real-world databases fit in **3 or 4 levels**, so you rarely traverse more than a handful of page pointers (and upper levels usually stay hot in memory!).

### Making B-Trees Reliable: WAL and Latches (Book p. 82 | PDF p. 104)

Overwriting fixed-size pages in place introduces two serious hazards:
1. **Crash mid-split (multi-page atomicity):** Splitting a full page writes *two* new half-full child pages plus an updated *parent* page. If power fails after writing only some of those pages, the index becomes corrupted — leaving an **orphan page** that no parent references.
   - **Solution — Write-Ahead Log (WAL / redo log):** An append-only file on disk to which every B-tree modification is written **before** being applied to the tree pages themselves. On restart after a crash, the database replays the WAL to restore the B-tree to a consistent state.
2. **Concurrent threads:** Multiple threads reading/writing the same tree pages in place risk seeing inconsistent half-updated pointers.
   - **Solution — Latches:** Lightweight locks protecting internal tree page structures during reads/updates (distinct from long-lived transactional row locks). By contrast, log-structured engines merge in the background and swap immutable segments atomically, making concurrency control simpler.

*(Storage hardware note: On HDDs, in-place overwrite requires moving the mechanical head and waiting for the platter to rotate. On SSDs, the flash controller must erase and rewrite relatively large blocks even when only a small part changed — Book p. 82 | PDF p. 104.)*

### B-Tree Optimizations (Book pp. 82–83 | PDF pp. 104–105)

1. **Copy-on-write (CoW):** Instead of overwriting pages in place and maintaining a WAL, write every modified page to a **new disk location** and create new versions of its parent pages pointing to the new location (used by **LMDB**). Also naturally supports concurrency control and snapshot isolation (Chapter 7, Book p. 237).
2. **Key abbreviation:** Save space in pages — especially **interior pages**, which only need enough prefix characters to separate adjacent child key ranges. Shorter keys raise the **branching factor**, keeping the tree shallower. *(Variant where only leaves carry full keys/values is commonly known as a **B+ tree** — Book p. 83 n. iii | PDF p. 105.)*
3. **Sequential leaf page layout:** Attempt to lay out leaf pages sequentially on disk for faster range scans (hard to maintain as a tree grows via random splits; LSM-trees achieve this naturally during merging).
4. **Sibling pointers:** Add left/right pointers between adjacent leaf pages so sequential range scans move straight across leaves without jumping back up to parent pages.
5. **Fractal trees:** Variants borrowing log-structured buffering ideas to batch updates and reduce random disk seeks (unrelated to mathematical fractals).

---

## 5. Comparing B-Trees and LSM-Trees

> **Empirical Rule of Thumb (Book p. 83 | PDF p. 105):**  
> **LSM-trees are typically faster for writes**, whereas **B-trees are typically faster for reads**.  
> Reads in LSM-trees can be slower because they must check multiple data structures and SSTables at different stages of compaction (though Bloom filters mitigate misses). However, benchmarks are highly workload-sensitive — always test your own access pattern.

### Detailed Comparison & Amplification Analysis (Book pp. 83–85 | PDF pp. 105–107)

*Note: **Write amplification** is defined in the book (Book p. 84 | PDF p. 106) as one database write triggering multiple writes to disk over the database's lifetime.*  
*(Additional explanation: Systems engineers also measure **Read Amplification** — bytes/pages read per logical lookup — and **Space Amplification** — total disk size divided by live logical data size. This triad is formalized by the RUM Conjecture cited in Book Ref [23], p. 105 | PDF p. 127.)*

#### Advantages of LSM-Trees
- **Often lower write amplification & higher write throughput:** A B-tree must write every piece of data **at least twice** — once to the WAL and once to the tree page itself (plus page splits, writing an entire 4 KB page even when only a few bytes changed, and double-write buffers used by engines like InnoDB to survive partial-page power failures). While LSM-trees also amplify writes via repeated background compaction, they frequently achieve lower overall write amplification and **much higher sequential write throughput** (crucial on HDDs, and gentler on SSDs with limited erase/program cycles).
- **Better compression & smaller disk footprint:** B-trees suffer **internal fragmentation** — pages left partially unused after splits or when rows do not fit neatly. LSM-trees rewrite compacted SSTables densely without fixed page alignment, producing smaller files on disk (especially with leveled compaction).
- **On SSDs:** SSD firmware internally runs log-structured flash translation layers (FTLs), narrowing the gap between sequential and random writes. Still, lower write amplification and reduced fragmentation give LSM-trees an edge for write-heavy workloads (Book p. 84 | PDF p. 106).

#### Downsides of LSM-Trees (and Strengths of B-Trees)
- **Compaction interference & tail latency:** Background compaction competes with foreground reads and writes for disk I/O and CPU. While average throughput stays high, high-percentile **tail latency** (p99/p99.9, cf. Chapter 1, Book p. 13) can spike sharply during heavy compaction. B-trees deliver more predictable response times (Book p. 85 | PDF p. 107).
- **Finite write bandwidth hazard:** Disk write bandwidth is shared between incoming writes (WAL + memtable flush) and background compaction. As a database grows, compaction demands more bandwidth. Because SSTable engines typically **do not throttle incoming writes**, an unmonitored write storm can outpace compaction, piling up unmerged segments until **disk space runs out** and reads slow to a crawl (Book p. 85 | PDF p. 107).
- **Strong transactional semantics (single-location keys):** In a B-tree, **each key exists in exactly one place** in the index. In an LSM-tree, copies of a key may exist across multiple segments and the memtable simultaneously. Single-location keys make it much simpler for relational engines to attach **locks directly to key ranges** for strong transactional isolation (Chapter 7) (Book p. 85 | PDF p. 107).

---

## 6. Other Indexing Structures

Everything above covers **primary key** indexes. Real databases need far more (Book p. 85 | PDF p. 107):

### Secondary Indexes (Book pp. 85–86 | PDF pp. 107–108)
Created via `CREATE INDEX`, secondary indexes are essential for **joins** and non-primary-key filters (e.g., querying all rows for a given `user_id` as in Chapter 2, Figure 2-1). Unlike primary keys, **secondary index keys are not unique** — many rows share the same indexed value. Both B-trees and LSM-trees handle this in one of two ways:
1. Store a **list of matching row identifiers** as each key's value (like a postings list in full-text search).
2. **Append a unique row identifier** to every key so every composite index key becomes unique.

### Heap Files, Clustered Indexes, and Covering Indexes (Book pp. 86–87 | PDF pp. 108–109)
- **Heap file (unordered row storage):** Indexes store a **reference/pointer** to a row living in a separate heap file. This avoids duplicating full row data across multiple secondary indexes. If an updated row stays the same size (or shrinks), it overwrites in place. If it **grows**, it must move to a new location — forcing either updates to **all** indexes pointing to it, or leaving a **forwarding pointer** at the old slot.
- **Clustered index:** Stores the **entire indexed row directly inside the index** (saving an extra heap lookup hop). Examples:
  - **MySQL InnoDB:** The primary key is always a clustered index; secondary indexes reference the primary key (not a disk slot) (Book p. 86 | PDF p. 108).
  - **SQL Server:** Allows at most one clustered index per table.
- **Covering index (index with included columns):** A middle ground that stores *some* extra columns inside the secondary index. If a query only reads columns present in the index, the index **covers the query** and avoids touching the heap/primary table altogether.
- **Trade-off:** Clustered and covering indexes speed up reads, but require extra disk space, add write overhead, and add transactional consistency complexity (duplicating row data across indexes) (Book p. 87 | PDF p. 109).

### Multi-Column Indexes (Book p. 87 | PDF p. 109)
- **Concatenated index:** Combines several columns into one sorted key in a fixed order — e.g., `(lastname, firstname)` like a paper phone book.
  - Fast for queries on `lastname` alone, OR `(lastname, firstname)`.
  - **Useless** for queries filtering only on `firstname`.
- **Multi-dimensional indexes:** Required when querying ranges on **multiple columns simultaneously**, such as geospatial bounding boxes: `WHERE latitude BETWEEN lat1 AND lat2 AND longitude BETWEEN lon1 AND lon2`. Standard 1D B-trees or LSM-trees cannot filter both dimensions efficiently.
  - *Option 1:* Map 2D coordinates onto a 1D integer via a **space-filling curve** (e.g., Z-order / Hilbert curve) and index with a normal B-tree.
  - *Option 2:* Use specialized spatial indexes such as **R-trees** (e.g., **PostGIS** implemented via PostgreSQL's **GiST** / Generalized Search Tree framework).
  - *Non-geographic uses:* 3D `(red, green, blue)` product color search in e-commerce, or 2D `(date, temperature)` weather queries (used in **HyperDex**).

### Full-Text Search and Fuzzy Indexes (Book p. 88 | PDF p. 110)
Exact-match and range queries miss typos, synonyms, grammatical inflections, and word proximity. Full-text search engines support **fuzzy querying** — e.g., matching words within a small **edit distance** (edit distance 1 = one character added, removed, or replaced).

- **Apache Lucene's approach:** Stores a sorted term dictionary (SSTable-like), and builds an **in-memory finite state automaton (FSA)** over the characters in the keys (similar to a trie). For fuzzy queries, Lucene transforms the search term into a **Levenshtein automaton** to efficiently find all dictionary words within a target edit distance.
- Beyond edit distance, modern retrieval also relies on document classification and machine learning techniques (Book p. 88 | PDF p. 110).

---

## 7. Keeping Everything in Memory (In-Memory Databases)

Historically, disks were accepted despite their awkwardness for two reasons: **durability** (data survives power loss) and **lower cost per GB** than RAM. As RAM prices have fallen, many datasets fit comfortably in memory, even across clusters (Book p. 88 | PDF p. 110).

### Durability Spectrum (Book p. 89 | PDF p. 111)
- **Volatile cache only:** e.g., **Memcached** — acceptable to lose data on restart.
- **Durable in-memory databases:** Keep all reads served directly from RAM, while ensuring durability via:
  - Special hardware (battery-powered RAM)
  - Append-only log written to disk
  - Periodic snapshots written to disk
  - Replication to other machines
  - *(Note: Disk logs/snapshots are also useful for backups, inspection, and analytics.)*
- **Examples:** **VoltDB**, **MemSQL**, **Oracle TimesTen** (relational in-memory DBs); **RAMCloud** (open-source durable KV store using log-structured storage *both* in RAM and on disk); **Redis** and **Couchbase** (weaker durability by default — asynchronous disk writes).

### Counterintuitive Insight: Why Are In-Memory DBs Actually Faster? (Book p. 89 | PDF p. 111)
> **Not primarily because they avoid reading from disk!** Even disk-based databases rely on the OS page cache, so hot datasets are already served from RAM.  
> In-memory databases are faster because they **avoid the CPU overhead of encoding and decoding in-memory data structures into a form suitable for writing to disk.**

Bonus advantage: In-memory databases can easily offer **rich data models** that are hard to implement with disk-based indexes — for example, **Redis** provides native priority queues and sets (Book p. 89 | PDF p. 111).

### Exceeding RAM: Anti-Caching & Emerging NVM (Book pp. 89–90 | PDF pp. 111–112)
- **Anti-caching:** When a dataset exceeds RAM, instead of letting the OS swap arbitrary memory *pages* to disk (which swaps hot and cold records indiscriminately), the database itself evicts the **least recently used (LRU) records** to disk and loads them back when accessed — operating at **record granularity**. However, **indexes must still fit entirely in RAM** (similar to Bitcask).
- **Non-volatile memory (NVM):** Emerging hardware technologies blending RAM speed with disk persistence remain an active area of database architecture research (Book p. 90 | PDF p. 112).

---

## Summary of Key Complexity Bounds *(Additional Explanation)*

| Engine / Index | Point Lookup | Range Scan | Write | Space Overhead |
|----------------|--------------|------------|-------|----------------|
| Unindexed Append Log | `O(n)` | `O(n)` | `O(1)` append | High until compacted |
| Hash Index (Bitcask) | `O(1)` RAM + ≤1 disk seek | `O(k)` point lookups (inefficient) | `O(1)` append | All keys in RAM + dead log entries |
| LSM-Tree (SSTables + Bloom) | `O(L · log(s))` (Bloom filters skip misses) | Efficient sequential merge-scan across levels | Fast sequential append to WAL + memtable | Low (dense, compressed, tunable via STCS/LCS) |
| B-Tree (branching factor `b`) | `O(log_b N)` (typically 3–4 pages) | Fast if leaves sequential / sibling-linked | `O(log_b N)` + WAL + random page overwrite | Moderate (fragmentation from page splits) |
| In-Memory DB | `O(1)` or `O(log N)` in RAM, zero decoding | Fast in-memory scan | Fast RAM update (+ optional async/sync log) | High $/GB; indexes must fit in RAM |

---

*Next: [02-Transaction-Processing-or-Analytics.md](02-Transaction-Processing-or-Analytics.md) — How transactional (OLTP) and analytical (OLAP) workloads diverge and why data warehouses exist.*
