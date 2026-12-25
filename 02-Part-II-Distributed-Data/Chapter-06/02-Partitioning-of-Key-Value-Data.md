# 02 — Partitioning of Key-Value Data

> **Book Reference:** Book pp. 201–205 | PDF pp. 223–227

---

## The Goal: Even Spread vs. Skew and Hot Spots

Assuming records are accessed primarily by primary key (a key-value model), the core goal of partitioning is to **spread both data and query load evenly across nodes** (Book p. 201 | PDF p. 223). In an ideal 10-node cluster (ignoring replication), each node stores 10% of the data and handles 10% of reads and writes—yielding 10× capacity and throughput.

When partitioning fails to distribute evenly, we get:
- **Skew:** An unfair distribution where some partitions hold disproportionately more data or receive more queries than others. Skew severely reduces the effectiveness of partitioning (Book p. 201 | PDF p. 223).
- **Hot spot:** A partition experiencing disproportionately high load. In the worst case, all traffic hits a single partition while 9 out of 10 nodes sit completely idle (Book p. 201 | PDF p. 223).

### Why Not Just Assign Records Randomly?

Assigning each record to a random node achieves an almost perfectly even distribution on writes—**but destroys read performance** (Book p. 201 | PDF p. 223). Because you have no way to predict which node holds key `k`, every read would have to query *all* nodes in parallel.

We need a deterministic way to map a key to a partition. The book covers two main strategies: **key range** and **hash of key**.

---

## Strategy 1: Partitioning by Key Range

Assign a **continuous range of keys** (from some minimum to some maximum) to each partition—just like the volumes of a paper encyclopedia (Figure 6-2, Book p. 202 | PDF p. 224).

```mermaid
flowchart LR
    K["Incoming Key (e.g. 'cat')"] --> M["Range Map (Adapted Boundaries)"]
    M -->|"A - B"| P0["Partition 0 (Sorted Keys)"]
    M -->|"C - F"| P1["Partition 1 (Sorted Keys)"]
    M -->|"G - L"| P2["Partition 2 (Sorted Keys)"]
    M -->|"M - R"| P3["Partition 3 (Sorted Keys)"]
    M -->|"S - Z"| P4["Partition 4 (Sorted Keys)"]
```

*Explanation:* Inspired by the encyclopedia analogy (Book p. 202 | PDF p. 224). Each partition owns a contiguous range of keys kept in **sorted order** (e.g., inside SSTables/LSM-trees, Chapter 3 Book p. 76). Boundaries are **not** evenly spaced alphabetically—letters like `T–U–V–X–Y–Z` may share one partition while `A–B` gets its own, adapting to the actual density of keys.

### Key Properties
- **Direct routing:** Knowing the range boundaries and partition-to-node mapping lets a client or router jump directly to the single node owning a key (Book p. 202 | PDF p. 224).
- **Adaptive boundaries:** Boundaries can be set manually by an admin or adjusted automatically by the database (see [04-Rebalancing-Partitions.md](04-Rebalancing-Partitions.md)) to avoid skew from non-uniform data distributions.
- **Used by:** **Bigtable**, **HBase**, **RethinkDB**, and **MongoDB prior to v2.4** (Book p. 202 | PDF p. 224).

### Big Advantage: Efficient Range Scans
Because keys stay sorted within each partition, you can fetch contiguous ranges cheaply and even use a **concatenated key** (multi-column index, Chapter 3 Book p. 87) to group related records together.
- *Book example (Book p. 202 | PDF p. 224):* IoT sensor data keyed by timestamp `year-month-day-hour-minute-second` makes querying all readings for a specific month straightforward.

### Big Disadvantage: Access-Pattern Hot Spots
Even if data volume is evenly distributed over time, **write/read patterns** can create hot spots (Book p. 203 | PDF p. 225):
- *Problem:* If the primary key is a timestamp (say, one partition per day), **every write today** lands on the *same* partition while historical partitions sit idle.
- *Book workaround:* Prefix the timestamp with another attribute—e.g., `(sensor_name, timestamp)`. Writes now spread across all active sensors' partitions.
- *Tradeoff:* Fetching readings across *multiple* sensors for a given time range now requires issuing separate range queries for each sensor name (Book p. 203 | PDF p. 225).

---

## Strategy 2: Partitioning by Hash of Key

To reduce skew and hot spots, many distributed datastores pass each key through a **hash function** first, then assign each partition a **range of hash values** (Figure 6-3, Book pp. 203–204 | PDF pp. 225–226).

```mermaid
flowchart LR
    K1["Key: 'user_1001'"] --> H["Hash Function (e.g. MD5 / FNV)"]
    K2["Key: 'user_1002'"] --> H
    K3["Key: 'user_1003'"] --> H
    H -->|"0 .. 0x3FFFFFFF"| P0["Partition 0"]
    H -->|"0x40000000 .. 0x7FFFFFFF"| P1["Partition 1"]
    H -->|"0x80000000 .. 0xBFFFFFFF"| P2["Partition 2"]
    H -->|"0xC0000000 .. 0xFFFFFFFF"| P3["Partition 3"]
```

*Explanation:* A good hash function maps even very similar keys (`user_1001`, `user_1002`) uniformly across the hash space (e.g., `0` to `2^32 - 1`), breaking up input clusters (Book p. 203 | PDF p. 225). Each partition owns a contiguous interval of *hashes*, not original keys.

### Hash Function Requirements
- **Does NOT need to be cryptographic** (Book p. 203 | PDF p. 225):
  - **Cassandra** and **MongoDB** use **MD5**.
  - **Voldemort** uses **Fowler–Noll–Vo (FNV)**.
- **CRITICAL pitfall — avoid built-in language hash functions!** (Book p. 203 | PDF p. 225):
  - Functions designed for in-memory hash tables—such as Java's `Object.hashCode()` and Ruby's `Object#hash`—can return **different values for the same key in different processes** (due to randomized hash seeds or JVM/runtime details). Using them for database partitioning causes different nodes to disagree on where a key lives!

### Sidebar: Consistent Hashing (Book p. 204 | PDF p. 226)
- Originally defined by **Karger et al. (1997)** for internet-wide caching systems like CDNs, *consistent hashing* places partition boundaries **randomly** around the hash space so nodes can join/leave without central control or distributed consensus.
- **Terminology warning:** "Consistent" here has **nothing** to do with replica consistency (Chapter 5) or ACID consistency (Chapter 7). It only describes a specific rebalancing technique.
- **Kleppmann's note:** Classic consistent hashing actually works poorly for databases (citing Lamping & Veach, *Jump Consistent Hash*, 2014) and is rarely used verbatim in modern DBs, even though marketing docs often misuse the label. Prefer the clearer term **hash partitioning** (Book p. 204 | PDF p. 226).

### Big Disadvantage: Loss of Range Queries
Because hashing destroys key sort order, adjacent keys are scattered across all partitions (Book p. 204 | PDF p. 226):
- **MongoDB** (when using hash-based sharding) must send any range query to **all** partitions.
- **Riak**, **Couchbase**, and **Voldemort** do not support range queries on the primary key at all.

---

## Hybrid Approach: Compound Primary Key (Cassandra)

**Cassandra** combines the best of both worlds using a **compound primary key** (Book pp. 204–205 | PDF pp. 226–227):
- **First column (partition key):** Hashed to decide *which partition* owns the row.
- **Remaining columns (clustering columns):** Kept as a **concatenated index** sorted inside that partition's SSTables.

*Result:*
- You **cannot** run an efficient range scan across the *first* column (e.g., across multiple `user_id`s).
- You **can** run a very efficient range scan across the remaining columns **for a fixed first column**.

*Book example — social media updates (Book p. 205 | PDF p. 227):* Primary key `(user_id, update_timestamp)`. Different users are spread evenly across partitions via `hash(user_id)`. All of a single user's updates live on one partition, sorted by `update_timestamp`, so fetching that user's posts from the last week is a single-partition range scan.

---

## Skewed Workloads and Relieving Hot Spots (Key Salting)

Hashing **reduces** hot spots, but it **cannot eliminate** them entirely (Book p. 205 | PDF p. 227):
- If millions of requests target the **exact same key** (e.g., a celebrity on social media with millions of followers triggering a storm of writes/comments on one ID—the book references the Justin Bieber Twitter load case, ref [14]), the hash of that key is always identical, so **100% of traffic still hits a single partition**.

Most databases cannot fix single-key skew automatically; it is the **application's responsibility** (Book p. 205 | PDF p. 227).

### Key Salting (Key Splitting)

Append or prepend a **random number** to the hot key so writes scatter across multiple partitions:
- E.g., adding a 2-digit decimal number (`00`–`99`) splits one hot key into **100 sub-keys**, spreading writes across up to 100 partitions (Book p. 205 | PDF p. 227).

```mermaid
flowchart LR
    W["Write storm to 'celeb_42'"] --> S["App adds random salt 00..99"]
    S --> K0["'00_celeb_42'"]
    S --> K1["'01_celeb_42'"]
    S --> K99["'99_celeb_42'"]
    K0 --> P0["Partition A"]
    K1 --> P1["Partition B"]
    K99 --> P99["Partition N"]

    R["Read 'celeb_42'"] --> Q["Fan-out to ALL 100 salted keys & merge"]
    Q --> P0
    Q --> P1
    Q --> P99
```

*Explanation:* Salting trades **write scalability** against **read amplification** and **bookkeeping complexity** (Book p. 205 | PDF p. 227). Because every read must query all 100 salted variants and combine results, you should *only* salt the small subset of keys known to be hot—requiring the application to track which keys are salted.

---

### Additional Implementation Example — Not in Book

Below are two minimal Python sketches illustrating concepts discussed above (clearly outside the book text):

```python
# Additional implementation example — not in book
import hashlib
import random
from bisect import bisect_right


# 1) Key-salting helper for hot keys (writes scatter; reads fan out)
class HotKeySalter:
    def __init__(self, hot_keys: set[str], buckets: int = 100):
        self.hot_keys = hot_keys
        self.buckets = buckets

    def write_key(self, key: str) -> str:
        if key not in self.hot_keys:
            return key
        salt = random.randrange(self.buckets)
        return f"{salt:02d}_{key}"

    def read_keys(self, key: str) -> list[str]:
        if key not in self.hot_keys:
            return [key]
        return [f"{s:02d}_{key}" for s in range(self.buckets)]


# 2) Minimal consistent-hashing ring with virtual nodes (uses stable MD5, NOT Python hash())
class HashRing:
    def __init__(self, nodes: list[str], vnodes_per_node: int = 64):
        self.positions: list[int] = []
        self.ring: dict[int, str] = {}
        for node in nodes:
            for i in range(vnodes_per_node):
                pos = self._hash(f"{node}#vn{i}")
                self.positions.append(pos)
                self.ring[pos] = node
        self.positions.sort()

    @staticmethod
    def _hash(key: str) -> int:
        # Deterministic across processes/restarts (unlike built-in hash())
        return int(hashlib.md5(key.encode("utf-8")).hexdigest()[:8], 16)

    def get_node(self, key: str) -> str:
        h = self._hash(key)
        idx = bisect_right(self.positions, h) % len(self.positions)
        return self.ring[self.positions[idx]]
```

> **Note:** Real production systems (like Cassandra's 256 vnodes/node or Jump Consistent Hash) use more sophisticated token allocation to minimize variance and metadata overhead (see [04-Rebalancing-Partitions.md](04-Rebalancing-Partitions.md)).

---

## Key Takeaways

1. **Key-range partitioning** preserves sort order (great for range scans) but risks hot spots on sequential/timestamp keys (Book pp. 202–203 | PDF pp. 224–225).
2. **Hash partitioning** spreads keys evenly using a deterministic hash (MD5/FNV—never `hashCode()`/`Object#hash`), but destroys ordering and range queries (Book pp. 203–204 | PDF pp. 225–226).
3. **Cassandra's compound key** hashes the first column and sorts by the remaining columns inside each partition (Book pp. 204–205 | PDF pp. 226–227).
4. **Key salting** mitigates single-key celebrity hot spots at the cost of scatter/gather reads and tracking which keys are hot (Book p. 205 | PDF p. 227).
