# 04 — Rebalancing Partitions

> **Book Reference:** Book pp. 209–214 | PDF pp. 231–236

---

## Why Clusters Need Rebalancing

Over time, things change in a distributed database (Book p. 209 | PDF p. 231):
- **Query throughput increases** -> you add more CPUs/nodes to handle load.
- **Dataset size increases** -> you add more disks and RAM.
- **A machine fails** -> surviving machines must take over its partitions.

**Rebalancing** is the process of moving load (data and requests) from one node to another in a shared-nothing cluster.

### Three Minimum Requirements for Good Rebalancing (Book p. 209 | PDF p. 231)

1. **Fairness:** After rebalancing, the load (data storage, read and write requests) is shared fairly across all nodes.
2. **Continuous availability:** While rebalancing is in progress, the database continues accepting reads and writes.
3. **Minimal data movement:** No more data than necessary moves between nodes, keeping rebalancing fast and minimizing network and disk I/O load.

---

## How NOT to Rebalance: `hash mod N`

A tempting naive formula assigns key `k` to node `hash(k) mod N`, where `N` is the number of nodes (Book p. 210 | PDF p. 232).

**Why this fails catastrophically:** whenever `N` changes (adding or removing even a single node), almost **every key** maps to a different node!

*Book example (`hash(key) = 123456`, Book p. 210 | PDF p. 232):*
- `N = 10`: `123456 mod 10 = 6`
- `N = 11`: `123456 mod 11 = 3` (moved!)
- `N = 12`: `123456 mod 12 = 0` (moved again!)

The huge data movement makes rebalancing prohibitively expensive.

### Additional Implementation Example — Not in Book

```python
# Additional implementation example — not in book
# Demonstrating why hash(key) mod N causes massive key churn when adding 1 node
keys = [f"user_{i}" for i in range(100_000)]

def mod_bucket(k: str, n: int) -> int:
    # Using deterministic sum-of-bytes stand-in; real systems use MD5/FNV
    import hashlib
    h = int(hashlib.md5(k.encode()).hexdigest()[:8], 16)
    return h % n

moved = sum(1 for k in keys if mod_bucket(k, 10) != mod_bucket(k, 11))
print(f"Keys moved from N=10 to N=11: {moved:,} ({moved / len(keys):.1%})")
# Output is ~90.9% of keys moved (ideal minimum when adding 1 node to 10 is 1/11 = ~9.1%)!
```

*Explanation:* With `hash mod N`, adding 1 node to a 10-node cluster reshuffles ~91% of keys instead of the theoretical minimum of `1 / 11 ≈ 9.1%`.

---

## Strategy 1: Fixed Number of Partitions

Create **many more partitions than nodes** at initial setup (e.g., 1,000 partitions for 10 nodes -> ~100 partitions per node) (Book pp. 210–211 | PDF pp. 232–233).

- When a new node joins, it **steals a few partitions from every existing node** until load is balanced again.
- When a node leaves/fails, the reverse happens: its partitions are reassigned across surviving nodes.
- **Crucial property:** The *number of partitions* and the *key-to-partition mapping* **never change**. Only the **partition-to-node assignment** changes, moving **entire partitions** intact (Book p. 210 | PDF p. 232).
- While a partition is transferring over the network, the old assignment continues serving reads and writes.

```mermaid
flowchart TB
    subgraph Before["Before Rebalancing (4 Nodes, 20 Partitions)"]
        B0["Node 0: p0, p4, p8, p12, p16"]
        B1["Node 1: p1, p5, p9, p13, p17"]
        B2["Node 2: p2, p6, p10, p14, p18"]
        B3["Node 3: p3, p7, p11, p15, p19"]
    end

    subgraph After["After Rebalancing (5 Nodes, 20 Partitions)"]
        A0["Node 0: p0, p8, p12, p16"]
        A1["Node 1: p1, p5, p13, p17"]
        A2["Node 2: p2, p6, p10, p18"]
        A3["Node 3: p3, p7, p11, p15"]
        A4["Node 4 (NEW): p4, p9, p14, p19"]
    end

    B0 -->|"moves p4"| A4
    B1 -->|"moves p9"| A4
    B2 -->|"moves p14"| A4
    B3 -->|"moves p19"| A4
```

*Explanation:* Directly matches **Figure 6-6** (Book p. 211 | PDF p. 233). Out of 20 total partitions across 4 nodes (5 each), adding Node 4 moves exactly **4 partitions**—one from each existing node (`p4`, `p9`, `p14`, `p19`)—leaving all other 16 partitions untouched. Every node now owns 4 partitions (20% each, ideal fairness!).

### Strengths & Tradeoffs
- **Hardware heterogeneity:** You can assign *more* partitions to more powerful machines so they shoulder a larger share of load (Book p. 211 | PDF p. 233).
- **Used by:** **Riak**, **Elasticsearch**, **Couchbase**, and **Voldemort** (Book p. 211 | PDF p. 233).
- **Hard tuning decision:** Because the partition count is typically fixed at creation (operationally simpler than splitting/merging), it **caps the maximum number of nodes** in your cluster (you can't have fewer than 1 partition per node).
- **Sizing dilemma when dataset size varies wildly:**
  - *Too few partitions* -> each partition grows huge -> rebalancing and failure recovery become very expensive.
  - *Too many partitions* -> excessive per-partition metadata and management overhead.

---

## Strategy 2: Dynamic Partitioning

For **key-range partitioned** databases, fixed boundaries are awkward: a bad guess could put all data in one partition and leave the rest empty (Book p. 212 | PDF p. 234).

**Dynamic partitioning** adapts the number of partitions to the **actual data volume**:
- When a partition exceeds a configured size threshold (e.g., **HBase defaults to 10 GB**), it is **split into two halves**, each holding roughly half the data (analogous to top-level B-tree page splitting, Chapter 3 Book p. 79).
- Conversely, if deletes shrink a partition below a lower threshold, it is **merged** with an adjacent partition.
- One half of a split partition can be transferred to another node to balance load (in HBase, file transfers happen via **HDFS**) (Book p. 212 | PDF p. 234).

```mermaid
flowchart LR
    E["Empty DB: 1 Partition (Node A)"] -->|"Writes grow > 10 GB"| S["Split into 2 Halves (P0, P1)"]
    S -->|"Move P1 to Node B"| B["P0 on Node A | P1 on Node B"]
    B -->|"Deletes shrink below min"| M["Merge Adjacent Partitions"]
```

*Explanation:* Dynamic partitioning keeps each partition within a healthy min–max size bound (Book p. 212 | PDF p. 234). Small datasets start with minimal overhead; huge datasets automatically split so no single partition grows unwieldy.

### The Empty-Database Caveat & Pre-Splitting
- **Caveat:** A brand-new empty database starts with **only one partition**. Until it reaches the split threshold, **all writes hit a single node** while every other node sits idle (Book p. 212 | PDF p. 234).
- **Mitigation — pre-splitting:** HBase and MongoDB let administrators pre-configure initial partition boundaries on an empty database (for key-range partitioning, this requires knowing the expected key distribution ahead of time).
- **Also works for hashing!** Since **version 2.4**, **MongoDB** supports both key-range and hash partitioning and dynamically splits partitions in either mode (Book p. 212 | PDF p. 234).
- **Used by:** **HBase**, **RethinkDB**, and **MongoDB (v2.4+)** (Book p. 212 | PDF p. 234).

---

## Strategy 3: Partitioning Proportionally to Nodes

Compare how the three strategies scale (Book p. 213 | PDF p. 235):

| Strategy | Number of Partitions | Size of Each Partition |
|---|---|---|
| **Fixed number** | Constant (independent of nodes & data) | Proportional to **dataset size** |
| **Dynamic** | Proportional to **dataset size** | Bounded between configured min & max |
| **Proportional to nodes** | Proportional to **number of nodes** | Grows with data while node count is fixed; shrinks when nodes are added |

In **partitioning proportionally to nodes** (used by **Cassandra** and **Ketama**):
- Each node owns a **fixed number of partitions** (e.g., Cassandra's default is **256 partitions per node**) (Book p. 213 | PDF p. 235).
- As data grows with a constant cluster size, partitions grow proportionally.
- When a **new node joins**, it **randomly chooses a fixed number of existing partitions to split**, takes ownership of one half of each split partition, and leaves the other half where it was (Book p. 213 | PDF p. 235).

```mermaid
flowchart TD
    J["New Node Joins Cluster"] --> P["Randomly Picks Existing Partitions to Split"]
    P --> S1["Split Partition X -> Keeps Half, Leaves Half"]
    P --> S2["Split Partition Y -> Keeps Half, Leaves Half"]
    P --> S3["Split Partition Z -> Keeps Half, Leaves Half"]
    S1 --> E["Over ~256 vnodes/node, random splits average out"]
    S2 --> E
    S3 --> E
```

*Explanation:* Picking random split boundaries requires **hash-based partitioning** (so keys are uniformly distributed across the hash space) and closely matches Karger et al.'s original **consistent hashing** (Book p. 213 | PDF p. 235). Random choices can yield unfair individual splits, but averaging over many partitions per node (256 by default in Cassandra) smooths the distribution. **Cassandra 3.0** later introduced an alternative token-allocation algorithm that avoids unfair splits even better. Newer hash algorithms such as **Jump Consistent Hash** achieve a similar effect with lower metadata overhead.

---

## Operations: Automatic vs. Manual Rebalancing

Who should trigger rebalancing? Systems sit on a spectrum from **fully automatic** (system decides without human intervention) to **fully manual** (admin explicitly configures every partition assignment) (Book p. 213–214 | PDF p. 235–236).

- **Middle ground (recommended compromise in several DBs):** **Couchbase**, **Riak**, and **Voldemort** automatically generate a *suggested* partition assignment, but require an administrator to **commit** it before any data moves (Book p. 213 | PDF p. 235).
- **Pros of automatic rebalancing:** Convenient; less day-to-day operational maintenance.
- **Dangers of automatic rebalancing (Book pp. 213–214 | PDF pp. 235–236):**
  - Rebalancing is **expensive**—it reroutes traffic and transfers massive data volumes across the network, potentially starving live client requests.
  - Combined with **automatic failure detection**, it can trigger a **cascading failure**:
    1. A node is merely *overloaded* and temporarily slow to respond.
    2. Other nodes mistake it for *dead*.
    3. Automatic rebalancing kicks in to shift its partitions elsewhere.
    4. That adds *even more* load to the overloaded node, the rest of the cluster, and the network—pushing other nodes over the edge!
- **Keeping a human in the loop:** Slower than automation, but prevents nasty operational surprises and cascading outages (Book p. 214 | PDF p. 236).

---

## Key Takeaways

1. Never use `hash mod N`: changing `N` reshuffles nearly all keys (Book p. 210 | PDF p. 232).
2. **Fixed partitions** move whole partitions intact and keep rebalancing simple, but fix your max cluster size and partition-count tradeoff upfront (Book pp. 210–211 | PDF pp. 232–233).
3. **Dynamic partitioning** keeps partition sizes bounded (e.g., HBase 10 GB splits) and adapts to data growth, though empty DBs need **pre-splitting** (Book p. 212 | PDF p. 234).
4. **Proportional-to-nodes** (Cassandra 256 vnodes/node) keeps partition sizes stable as nodes scale alongside data (Book p. 213 | PDF p. 235).
5. **Fully automatic rebalancing** paired with automatic failure detection risks cascading failures—having a human confirm the plan avoids surprises (Book pp. 213–214 | PDF pp. 235–236).
