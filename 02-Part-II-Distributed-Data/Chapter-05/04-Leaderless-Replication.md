# 04 — Leaderless Replication (Dynamo-Style)

> Source: *Designing Data-Intensive Applications*, Chapter 5 (**Book pp. 177–191 | PDF pp. 199–213**).

---

## 1. The Dynamo-Style Model

In **leaderless replication**, there is no designated leader at all—**any replica can directly accept writes from clients** (Book p. 177 | PDF p. 199). Although the idea dates back to early distributed databases (refs `[1, 44]`), it re-emerged after **Amazon's Dynamo** system paper in 2007 (`[37]`). Open-source databases inspired by Dynamo include **Riak**, **Cassandra**, and **Voldemort**—collectively called **Dynamo-style** databases.

> **Common confusion (Book p. 177 fn. vi | PDF p. 199):** Amazon's *internal* **Dynamo** (`[37]`) used leaderless replication, whereas **AWS DynamoDB** is a *completely different* database that uses **single-leader replication**.

In a leaderless database, either the **client** sends writes directly to several replicas in parallel, or a **coordinator node** sends them on the client's behalf. Crucially, unlike a leader, a coordinator **does not enforce a particular ordering of writes** (Book p. 178 | PDF p. 200).

---

## 2. Writing When a Node Is Down (No Failover!)

One of the defining properties of leaderless replication is that **failover does not exist** (Book p. 178 | PDF p. 200).

```mermaid
sequenceDiagram
    participant U1 as "User 1234 (Write)"
    participant U2 as "User 2345 (Read)"
    participant R1 as "Replica 1"
    participant R2 as "Replica 2"
    participant R3 as "Replica 3 (Down then Back)"

    U1->>R1: Write v7
    U1->>R2: Write v7
    U1--xR3: Write v7 (Unavailable!)
    R1-->>U1: OK (v7)
    R2-->>U1: OK (v7)
    Note over U1: 2 of 3 OK -> Write succeeds!

    Note over R3: Replica 3 comes back online (still has stale v6)
    U2->>R1: Read key
    U2->>R2: Read key
    U2->>R3: Read key
    R1-->>U2: v7
    R2-->>U2: v7
    R3-->>U2: v6 (stale!)
    Note over U2: Version numbers reveal v7 > v6
    U2->>R3: Read repair: Write v7
```

**Diagram explanation:** Based on Figure 5-10 (Book p. 178 | PDF p. 200), Replica 3 is down during User 1234's write, but receiving 2 of 3 acknowledgments counts as success. When Replica 3 recovers, it holds stale `v6`. When User 2345 reads from all 3 replicas in parallel, version numbers identify `v7` as newer, and the client performs **read repair** to bring Replica 3 up to date.

### Two Catch-Up Mechanisms for Stale Replicas (Book pp. 178–179 | PDF pp. 200–201)

1. **Read repair:** When a client reads from multiple replicas in parallel and receives conflicting versions, it writes the newer value back to the stale replica(s). Effective for **frequently read** values, but does nothing for rarely read keys.
2. **Anti-entropy process:** A background process continuously searches for differences between replicas and copies missing data from one replica to another. Unlike leader-based replication logs, it does **not** copy writes in any particular order, and lag may be significant before data is copied. *(Note: Voldemort lacked an anti-entropy process at the time of writing, meaning rarely read keys risk permanent loss if other replicas fail.)*

---

## 3. Quorums for Reading and Writing (`w + r > n`)

Generalizing the 3-replica example (Book pp. 179–180 | PDF pp. 201–202):
- Suppose there are **`n`** replicas for a value.
- Every **write** must be confirmed by **`w`** nodes to be considered successful.
- Every **read** must query at least **`r`** nodes.
- If **`w + r > n`**, the read set and write set **must overlap by at least one node**—so we expect to see an up-to-date value among the `r` responses (known as a **strict quorum**, ref `[44]`, Book p. 179 fn. vii | PDF p. 201).

```mermaid
flowchart LR
    subgraph Cluster["n = 5 Replicas"]
        N1["Node 1 (W)"]
        N2["Node 2 (W)"]
        N3["Node 3 (W + R - Overlap!)"]
        N4["Node 4 (R)"]
        N5["Node 5 (R)"]
    end
    W["Write (w = 3)"] --> N1
    W --> N2
    W --> N3
    R["Read (r = 3)"] --> N3
    R --> N4
    R --> N5
```

**Diagram explanation:** Based on Figure 5-11 (Book p. 180 | PDF p. 202), with `n = 5`, `w = 3`, and `r = 3`, `w + r = 6 > 5`, guaranteeing that any 3 nodes chosen for a read intersect any 3 nodes that confirmed the write on at least 1 node (here, Node 3).

### Common Tuning Choices
- **Balanced majority:** Choose odd `n` (typically 3 or 5) and set `w = r = (n + 1) / 2` (rounded up). Tolerates up to `< n / 2` node failures (`1` failure for `n = 3, w = r = 2`; `2` failures for `n = 5, w = r = 3`).
- **Read-heavy optimization:** `w = n, r = 1` → fast reads, but **a single failed node blocks all writes**.
- **Eventual / low-latency (`w + r <= n`):** Higher availability and lower latency (reads and writes still succeed during larger outages), at the cost of a higher probability of stale reads.
- **Note on cluster size:** A cluster can have *many more* than `n` nodes; each key is stored on a subset of `n` replicas (partitioning, Chapter 6). Also, **flexible quorums** (`[45]`) show that sets only need to intersect—not strictly be majorities.

> **Important nuance:** Clients still send reads and writes to **all `n` replicas in parallel**; `w` and `r` simply control **how many responses we wait for** before considering the operation complete (Book p. 180 | PDF p. 202).

---

## 4. Limitations of Quorum Consistency

Even when **`w + r > n`**, a read can **still return stale values**! Kleppmann documents **six edge cases** (Book pp. 181–182 | PDF pp. 203–204):

1. **Sloppy quorum:** The `w` writes may land on *different* nodes than the `r` reads, destroying overlap (ref `[46]`; see Section 6).
2. **Concurrent writes:** Two writes happen concurrently without a clear ordering. Merging via **Last Write Wins (LWW)** silently discards writes due to clock skew (`[35]`).
3. **Concurrent write and read:** A write might exist on only *some* replicas while a read runs—it is undefined whether the read returns the old or new value.
4. **Partially failed write (`< w` succeeded):** If a write succeeds on fewer than `w` replicas and returns an error to the client, **the replicas that succeeded do NOT roll back** (`[47]`). Subsequent reads may still return that "failed" write!
5. **Node restored from an old replica:** If a node carrying the new value fails and is rebuilt from a replica with an *old* value, the number of nodes holding the new value drops below `w`, breaking the quorum condition.
6. **Unlucky timing (non-linearizability):** Even when every node works properly, overlapping operations can produce anomalies violating linearizability (Chapter 9, Book p. 334).

> **Key takeaway (Book p. 182 | PDF p. 204):** Do **not** treat `w` and `r` as absolute guarantees—think of them as **probabilistic knobs** controlling the likelihood of stale reads. Dynamo-style databases generally do **not** guarantee read-after-write, monotonic reads, or consistent prefix reads. Stronger guarantees require **transactions** (Chapter 7) or **consensus** (Chapter 9).

---

## 5. Monitoring Staleness

In **leader-based** replication, monitoring lag is straightforward: subtract the follower's current position in the replication log from the leader's position (Book p. 182 | PDF p. 204).

In **leaderless** replication, there is **no fixed write order**, making staleness much harder to measure (Book pp. 182–183 | PDF pp. 204–205). If a database relies solely on **read repair** (no anti-entropy), rarely read keys could stay arbitrarily out of date.
- Research such as **Probabilistically Bounded Staleness (PBS)** (Bailis et al., ref `[48]`) models expected staleness mathematically as a function of `n`, `w`, and `r`. Although not yet widely exposed as standard database metrics, quantifying *"eventual"* is essential for operability.

---

## 6. Sloppy Quorums and Hinted Handoff

Suppose a network partition cuts a client off from some of a key's `n` designated "home" nodes, even though the client can still reach *other* nodes in the cluster (Book pp. 183–184 | PDF pp. 205–206).
- Under a **strict quorum**, writes fail because fewer than `w` home nodes are reachable.
- Under a **sloppy quorum** (`[37]`), the database accepts writes on **whichever `w` reachable nodes** exist—even if they are *not* among the designated `n` home nodes (like temporarily storing something on a neighbor's couch).
- **Hinted handoff:** Once the network interruption heals, the temporary nodes forward the writes back to the proper home nodes.

**Critical caveat:** Sloppy quorums improve **write availability** (ensuring the write is durably stored on `w` nodes *somewhere*), **NOT strict quorum overlap!** Even with `w + r > n`, reads will likely miss the latest write until hinted handoff finishes (Book p. 184 | PDF p. 206).

| Database | Sloppy Quorum Default | Reference |
|---|---|---|
| **Riak** | **Enabled** by default | Book p. 184 \| PDF p. 206 |
| **Cassandra** | **Disabled** by default | Book p. 184 \| PDF p. 206 |
| **Voldemort** | **Disabled** by default | Book p. 184 \| PDF p. 206 |

---

## 7. Multi-Datacenter Leaderless Replication

Leaderless systems adapt naturally to multiple datacenters because they already tolerate concurrent writes, network partitions, and latency spikes (Book p. 184 | PDF p. 206):
- **Cassandra & Voldemort:** `n` spans **all datacenters**, and configuration specifies how many replicas sit in each DC. Writes are sent to all replicas, but the client usually waits only for acknowledgment from a quorum within its **local datacenter** (cross-DC links replicate asynchronously; configurable).
- **Riak:** Keeps all `n` replicas within **one datacenter**, while cross-DC replication runs asynchronously in the background between clusters (conceptually similar to multi-leader replication).

---

## 8. Detecting Concurrent Writes

In Dynamo-style databases, multiple clients can write the same key simultaneously—and even normal writes, read repair, or hinted handoff can cause events to arrive in **different orders** at different nodes (Book pp. 184–185 | PDF pp. 206–207).

In Figure 5-12 (Book p. 185 | PDF p. 207), Clients A and B concurrently write key `X` across 3 nodes:
- **Node 1** receives only write `A` (misses `B` due to a brief outage).
- **Node 2** receives `A` then `B` → ends with **`B`**.
- **Node 3** receives `B` then `A` → ends with **`A`**.

If nodes blindly overwrite values, they become **permanently inconsistent**.

### 8.1 Last Write Wins (LWW) — Discard Concurrent Writes
Force an arbitrary total order by attaching a timestamp to every write and keeping only the latest (highest timestamp), dropping older writes (Book p. 186 | PDF p. 208).
- **Systems:** **Only** conflict resolution supported by **Cassandra** (`[53]`); optional in **Riak** (`[35]`).
- **Trade-off:** Guarantees **convergence**, at the cost of **durability**! Concurrent writes—and even *non-concurrent* writes under clock skew (Chapter 8, Book p. 291)—are **silently discarded**.
- **When safe:** Only when keys are written **once and treated as immutable** (e.g., Cassandra's recommended pattern of generating a new UUID per write, `[53]`).

### 8.2 The "Happens-Before" Relation and Concurrency
Borrowed from Lamport (`[54]`, Book pp. 186–187 | PDF pp. 208–209):
- Operation **A *happens before* B** (`A → B`) if B **knows about, depends on, or builds upon** A (e.g., the insert before update in Figure 5-9).
- Two operations **A and B are *concurrent*** (`A || B`) if **neither happens before the other**—that is, neither knows about the other.
- **Crucial insight:** Concurrency in distributed systems is about **causal dependency**, *not* physical wall-clock time! Two operations separated by an hour can still be concurrent if network delays prevented either client from seeing the other's write (analogous to relativistic light cones).
- For any two operations `A` and `B`, there are exactly three possibilities: `A → B`, `B → A`, or `A || B`.

### 8.3 Capturing the Happens-Before Relationship (Single-Replica Algorithm)
Book pp. 187–190 | PDF pp. 209–212 walks through a shopping-cart example (Figures 5-13 and 5-14) on a single replica to show how version numbers distinguish overwrites from concurrent writes:

**The 4 Server Rules:**
1. The server maintains a **version number per key**, increments it on every write, and stores the new version number alongside the written value.
2. When a client **reads** a key, the server returns **all un-overwritten values** plus the **latest version number**. (A client *must* read a key before writing it.)
3. When a client **writes** a key, it must include the **version number from its prior read** and **merge together** all values received in that prior read. (The write response acts like a read, returning all current values and the new version number.)
4. When the server receives a write with a given version number, it **overwrites all values with that version number or below** (since they are known to be included in the merged write), and **keeps all values with a higher version number** (because they are **concurrent** with the incoming write!). A write with *no* version number is concurrent with everything.

**Step-by-Step Walkthrough (Figures 5-13 & 5-14, Book pp. 188–189 | PDF pp. 210–211):**

| Step | Action | Version Sent | Server State After Write |
|---|---|---|---|
| 1 | Client 1 adds `milk` | *(none)* | `v1: [milk]` |
| 2 | Client 2 adds `eggs` | *(none — concurrent!)* | `v1: [milk]`, `v2: [eggs]` |
| 3 | Client 1 adds `flour` (had `[milk]`) | `v1` | `v2: [eggs]` *(kept!)*, `v3: [milk, flour]` *(supersedes v1)* |
| 4 | Client 2 adds `ham` (had `[eggs]` & merged `[milk]`) | `v2` | `v3: [milk, flour]` *(kept!)*, `v4: [eggs, milk, ham]` *(supersedes v2)* |
| 5 | Client 1 adds `bacon` (had `[milk, flour]` & `[eggs]`) | `v3` | `v4: [eggs, milk, ham]` *(kept!)*, `v5: [milk, flour, eggs, bacon]` *(supersedes v3)* |

### 8.4 Merging Concurrently Written Values (Siblings & Tombstones)
- Concurrent values kept on the server are called **siblings** (Riak terminology; Book p. 190 | PDF p. 212).
- Merging via **set union** works for an *add-only* shopping cart (yielding `[milk, flour, eggs, bacon, ham]`), **but fails when deleting items**: if Client 1 removes `eggs` while Client 2 adds `bacon`, a naive union **resurrects `eggs`**!
- **Solution — Tombstones:** Do *not* physically delete the entry; leave a **deletion marker** (called a **tombstone**, cf. Chapter 3 "Hash Indexes", Book p. 72) with the appropriate version number so merging knows the item was deleted (Book p. 191 | PDF p. 213).
- **CRDTs** (refs `[38, 39, 55]`, e.g., Riak datatypes) automate this merging cleanly, including preserving deletions without requiring custom client code.

---

## 9. Version Vectors (and Version Vectors vs. Vector Clocks)

The single-replica algorithm above uses **one version number per key**, which breaks down when **multiple replicas accept writes concurrently** (Book p. 191 | PDF p. 213).

Instead, we need a **version number *per replica* as well as *per key***:
- Each replica increments its **own** version number when processing a write.
- Each replica also tracks the version numbers it has seen from **every other replica**.
- The collection of version numbers across all replicas is called a **version vector** (`[56]`).
- **Riak 2.0** uses an improved variant called a **dotted version vector** (`[57, 58, 59]`).

Just like in the single-replica case, version vectors are returned to clients on reads and sent back on subsequent writes (Riak encodes this metadata as an opaque string called a **causal context**). It is completely safe to read from one replica and subsequently write to a different replica: concurrent writes may create siblings, but **no data is lost** as long as siblings are merged correctly (Book p. 191 | PDF p. 213).

> **Callout — "Version vectors and vector clocks"** (Book p. 191 | PDF p. 213): Version vectors are often loosely called *vector clocks*, even though they are **not quite the same**—there is a subtle mathematical difference (refs `[57, 60, 61]`, notably Baquero's *"Version Vectors Are Not Vector Clocks"*). Specifically, when comparing the **state of replicas**, **version vectors** are the correct data structure (whereas vector clocks order arbitrary events across processes).

*(Additional implementation example — not in book)*: A compact Python demo comparing two version vectors and simulating strict quorum overlap:
```python
def compare_vv(v1: dict[str, int], v2: dict[str, int]) -> str:
    """Compare two version vectors: 'before', 'after', 'equal', or 'concurrent'."""
    keys = set(v1) | set(v2)
    v1_le_v2 = all(v1.get(k, 0) <= v2.get(k, 0) for k in keys)
    v2_le_v1 = all(v2.get(k, 0) <= v1.get(k, 0) for k in keys)
    if v1_le_v2 and v2_le_v1:
        return "equal"
    if v1_le_v2:
        return "before"      # v1 happens-before v2 -> safe to overwrite v1
    if v2_le_v1:
        return "after"       # v2 happens-before v1 -> keep v1
    return "concurrent"      # neither dominates -> keep siblings & merge!

def merge_vv(v1: dict[str, int], v2: dict[str, int]) -> dict[str, int]:
    """Element-wise max to produce the merged causal context."""
    return {k: max(v1.get(k, 0), v2.get(k, 0)) for k in set(v1) | set(v2)}

# Example
a = {"R1": 2, "R2": 1}
b = {"R1": 1, "R2": 3}
print(compare_vv(a, b))   # 'concurrent' -> keep siblings!
print(merge_vv(a, b))     # {'R1': 2, 'R2': 3}

# Quorum overlap check
def has_strict_quorum(n: int, w: int, r: int) -> bool:
    return w + r > n

print(has_strict_quorum(5, 3, 3))  # True  (overlap >= 1)
print(has_strict_quorum(5, 2, 2))  # False (stale reads likely)
```

---

> **Navigation:** Previous: [03-Multi-Leader-Replication.md](03-Multi-Leader-Replication.md) · Next: [05-Tradeoffs-and-Comparisons.md](05-Tradeoffs-and-Comparisons.md)
