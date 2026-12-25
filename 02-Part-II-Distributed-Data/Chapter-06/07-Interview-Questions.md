# 07 — Interview Questions (35 Q&As with Detailed Reasoning)

> **Book Reference:** Chapter 6 — Partitioning (Book pp. 199–220 | PDF pp. 221–242)
> All 35 questions include detailed reasoning answers distinguishing book facts from engineering synthesis.

---

## Beginner Questions (1–10)

### B1. What is the difference between replication and partitioning?
**Answer:** Replication stores **multiple copies of the same data** on different nodes, primarily for fault tolerance, availability, and read latency/scaling. Partitioning (sharding) breaks a dataset into **disjoint subsets** where each record belongs to **exactly one partition**, primarily for **scalability** when a dataset outgrows a single node's disk/RAM or write/query throughput exceeds one machine (Book pp. 199–200 | PDF pp. 221–222). In practice, systems almost always combine both: each partition is replicated onto multiple nodes.

### B2. What are the alternative names for a "partition" across popular databases?
**Answer:** They all refer to the same concept—a subset of a partitioned dataset—but vendors use different terminology (Book p. 199 sidebar | PDF p. 221): **shard** (MongoDB, Elasticsearch, SolrCloud), **region** (HBase), **tablet** (Bigtable), **vnode** (Cassandra, Riak), and **vBucket** (Couchbase). DDIA standardizes on *partition*.

### B3. Is database partitioning the same as a network partition?
**Answer:** No. *Database partitioning* (Chapter 6) is an **intentional** architectural technique to split data across nodes for scalability. A *network partition* or netsplit (Chapter 8) is an **unplanned fault** where a network issue breaks communication between subsets of nodes in a cluster (Book p. 199 fn. i | PDF p. 221).

### B4. How do partitioning and leader-follower replication work together?
**Answer:** Each partition has **one leader** on one node and **followers** on other nodes. Because a single physical node stores **multiple partitions**, it typically acts as the **leader for some partitions** and a **follower for others** (Figure 6-1, Book p. 201 | PDF p. 223). That distributes write leadership across the entire cluster while keeping every partition replicated for fault tolerance.

### B5. What are "skew" and a "hot spot"?
**Answer:** **Skew** is an unfair distribution where some partitions hold much more data or receive much more traffic than others, eroding the benefits of partitioning. A **hot spot** is a partition carrying disproportionately high load—in the worst case, all traffic hits one partition while the other 9 nodes in a 10-node cluster sit idle (Book p. 201 | PDF p. 223).

### B6. Why don't databases just assign each record to a random node?
**Answer:** Random assignment spreads writes and storage almost perfectly evenly, **but destroys read performance**: because the placement is non-deterministic, a reader cannot tell which node holds a given key and must query **every node in parallel** to find it (Book p. 201 | PDF p. 223).

### B7. What is the main advantage and main disadvantage of key-range partitioning?
**Answer:** **Advantage:** Keys stay sorted inside each partition, making **range scans** fast and enabling concatenated keys (e.g., querying all sensor readings in a given month from one partition). **Disadvantage:** Certain access patterns—especially monotonically increasing keys like timestamps—funnel all writes into a single "today" partition, creating **hot spots** (Book pp. 202–203 | PDF pp. 224–225).

### B8. What is the main advantage and main disadvantage of hash partitioning?
**Answer:** **Advantage:** A good hash function maps even very similar keys uniformly across the hash space, breaking up skewed distributions and reducing hot spots. **Disadvantage:** Hashing destroys sort order, so **range queries become inefficient** (must fan out to all partitions, as in MongoDB hash mode) or completely unsupported (Riak, Couchbase, Voldemort) (Book pp. 203–204 | PDF pp. 225–226).

### B9. What is rebalancing, and what are its three minimum requirements?
**Answer:** **Rebalancing** is moving data and request load from one node to another when throughput grows, datasets grow, or nodes fail/join. Its three minimum requirements are (Book p. 209 | PDF p. 231): (1) **fairness** (balanced data and load afterward), (2) **availability** (cluster keeps accepting reads and writes during rebalancing), and (3) **minimal data movement** (move no more data than necessary to reduce network and disk I/O).

### B10. What are the three basic ways to route a client request to the right partition node?
**Answer:** (Figure 6-7, Book pp. 214–215 | PDF pp. 236–237):
1. **Contact any node** (e.g., via round-robin load balancer); that node forwards the request to the owning node if needed.
2. **Routing tier:** Send all requests to a partition-aware proxy/load balancer that routes to the right node.
3. **Partition-aware client:** The client caches the partition-to-node mapping and connects directly to the right node.

---

## Intermediate Questions (11–20)

### I1. Why must key-range partition boundaries NOT be evenly spaced?
**Answer:** Real-world keys are rarely uniformly distributed. Using the book's encyclopedia analogy (Book p. 202 | PDF p. 224), far more words start with `A` or `S` than `X`, `Y`, or `Z`. If you split ranges evenly by alphabet, some volumes would explode while others stayed nearly empty. Boundaries must **adapt to the actual data distribution**, either manually or dynamically.

### I2. How do you fix timestamp hot spots in a key-range partitioned sensor database, and what is the tradeoff?
**Answer:** Instead of using `timestamp` alone as the key, **prefix it with another identifier** such as `(sensor_name, timestamp)` (Book p. 203 | PDF p. 225). Writes now spread evenly across all active sensors' partitions. **Tradeoff:** Fetching readings across *multiple* sensors for the same time window is no longer a single range scan—you must issue a separate range query per sensor name and merge the results.

### I3. Why is Java's `Object.hashCode()` or Ruby's `Object#hash` unsafe for database partitioning?
**Answer:** Those functions are built for in-memory hash tables, not distributed routing. They may produce **different hash values for the exact same input key in different processes** (e.g., due to process restarts or hash randomization) (Book p. 203 | PDF p. 225). Different nodes or clients would disagree on which partition owns a key. Partitioning needs a deterministic hash like **MD5** (Cassandra, MongoDB) or **FNV** (Voldemort)—it does *not* need to be cryptographically strong.

### I4. How does Cassandra's compound primary key combine hash and range partitioning?
**Answer:** In Cassandra, **only the first column** (the partition key) is hashed to determine which node/partition holds the row. The **remaining columns** (clustering columns) act as a concatenated index sorted inside that partition's SSTables (Book pp. 204–205 | PDF pp. 226–227). For a social media table keyed `(user_id, update_timestamp)`, users scatter evenly across the cluster, yet querying one user's timeline over a date range is a fast, single-partition range scan.

### I5. Does hash partitioning eliminate hot spots completely? Explain with an example.
**Answer:** **No.** Hashing spreads *different* keys evenly, but identical keys always produce the identical hash (Book p. 205 | PDF p. 227). If millions of users simultaneously comment on or read a single celebrity's record (e.g., Justin Bieber on Twitter), all of that traffic hits **one single partition**. Most databases cannot auto-heal single-key skew; the application must use techniques like **key salting** (appending/prepending a random number like `00`–`99` to split writes across 100 sub-keys) and accept fan-out reads plus bookkeeping for which keys are salted.

### I6. Compare local (document-partitioned) and global (term-partitioned) secondary indexes.
**Answer:** A **local index** covers only the documents inside its own partition (Book p. 207 | PDF p. 229). Writes stay on one partition (fast, simple), but secondary-index reads must **scatter/gather** across *all* partitions, incurring tail-latency amplification. A **global index** covers all documents across the cluster and is itself partitioned by term (Book pp. 208–209 | PDF pp. 230–231). Secondary-index reads hit only the single index partition owning that term (fast), but writes may update multiple index partitions on other nodes—so they are usually updated **asynchronously** unless distributed transactions are used.

### I7. Why does scatter/gather suffer from tail latency amplification?
**Answer:** When a local secondary-index query fans out to `P` partitions in parallel, the caller cannot return the final merged response until **every single partition** replies (Book p. 207 | PDF p. 229; cross-ref Chapter 1, Book p. 16). Even if each partition has a 99% chance of replying in 20 ms and a 1% chance of taking 500 ms (due to GC pause, disk contention, or network jitter), querying 100 partitions in parallel yields a `1 - 0.99^100 ≈ 63%` probability that *at least one* partition is slow—so the overall query hits the slow tail far more often than any individual node.

### I8. Why is `hash(key) mod N` terrible for rebalancing?
**Answer:** Because the modulo depends directly on `N` (the number of nodes). Changing `N` even by 1 (e.g., `10 → 11`) changes the bucket of almost every key (`123456 mod 10 = 6`, `mod 11 = 3`, `mod 12 = 0`) (Book p. 210 | PDF p. 232). Nearly 100% of data (`~N/(N+1) ≈ 91%` for 10→11) must be moved across the network instead of the ideal minimum of `1/(N+1) ≈ 9%`.

### I9. What is the "empty database" problem in dynamic partitioning, and how is it solved?
**Answer:** A brand-new dynamically partitioned database starts with **a single partition** because it has not crossed the split threshold (e.g., HBase's 10 GB default) yet (Book p. 212 | PDF p. 234). Until that first split occurs, **all writes hit one node** while every other node in the cluster sits idle. The mitigation is **pre-splitting**—configuring an initial set of partitions on the empty database (supported by HBase and MongoDB). For key-range partitioning, pre-splitting requires knowing or estimating the key distribution beforehand.

### I10. Why does Cassandra use ZooKeeper? Trick question!
**Answer:** **It doesn't!** (Book p. 216 | PDF p. 238). Unlike HBase, SolrCloud, Kafka, and LinkedIn's Espresso (via Helix), **Cassandra and Riak** use a **gossip protocol** directly among database nodes to disseminate cluster state changes, paired with Approach 1 routing (any node can accept a request and forward it to the owner). This avoids operating and depending on an external ZooKeeper cluster, at the cost of greater complexity inside the database nodes themselves.

---

## Advanced Questions (21–30)

### A1. Explain why "consistent hashing" is a confusing term and how DDIA evaluates it for databases.
**Answer:** Defined by Karger et al. (1997) for internet-wide caches (CDNs), *consistent hashing* picks random partition boundaries around a hash ring so caches can join/leave without centralized coordination or consensus (Book p. 204 | PDF p. 226). The word "consistent" has **nothing** to do with replica consistency (Chapter 5) or ACID consistency (Chapter 7)—it purely describes a rebalancing approach. Kleppmann notes that classic consistent hashing actually works poorly for databases (citing Lamping & Veach's *Jump Consistent Hash*, 2014) and is rarely implemented verbatim; many database docs misuse the term when they simply mean **hash partitioning** (Book pp. 204, 213 | PDF pp. 226, 235).

### A2. Compare the scaling invariants of fixed, dynamic, and node-proportional partitioning.
**Answer:** (Book p. 213 | PDF p. 235):
- **Fixed partitions:** `# partitions` is **constant**; partition size `∝ dataset size`. Operationally simplest, supports heterogeneous hardware, but caps max nodes and makes choosing the initial count hard if dataset size varies widely.
- **Dynamic partitioning:** `# partitions ∝ dataset size`; partition size stays **bounded** (`min`–`max`). Ideal for key ranges and unknown data volume, but needs pre-splitting on empty DBs and split/merge logic.
- **Proportional to nodes:** `# partitions ∝ # nodes` (fixed vnodes/node, e.g., Cassandra's 256). Partition size grows with data while node count is fixed, and **shrinks** when nodes are added—keeping sizes stable as cluster capacity grows alongside data. Requires hash partitioning and enough vnodes per node (or Cassandra 3.0's improved token allocator) to smooth out random split variance.

### A3. Why can fully automatic rebalancing cause cascading failures in production?
**Answer:** Rebalancing is resource-intensive: moving gigabytes/terabytes across the network and disk consumes CPU, I/O, and bandwidth needed by live client requests (Book pp. 213–214 | PDF pp. 235–236). When combined with **automatic failure detection**:
1. One node becomes temporarily **overloaded** and responds slowly (e.g., GC pause or spike).
2. Other nodes **mistake slowness for failure** and declare it dead.
3. Auto-rebalancing immediately starts moving its partitions off the node (or replicating its data to new owners).
4. That extra load worsens contention on the already overloaded node, neighboring nodes, and the network—making *them* slow too, triggering more false-positive failure detections and a **cascading outage**.
That is why systems like Couchbase, Riak, and Voldemort propose a rebalancing plan automatically but require a **human operator to confirm/commit** it.

### A4. Why are global secondary indexes usually updated asynchronously? What goes wrong if you update them synchronously?
**Answer:** In a term-partitioned global index, a single document write (say, updating `color` and `make`) can touch **three different nodes**: the document partition, the `color` index partition, and the `make` index partition (Book pp. 208–209 | PDF pp. 230–231). Keeping all three *synchronously* consistent requires a **distributed transaction** (e.g., two-phase commit, Chapters 7 & 9), which adds cross-node round trips, holds locks longer, hurts availability under partial failures, and isn't even supported by many NoSQL stores. Updating asynchronously (like **DynamoDB GSIs**, typically sub-second lag) keeps writes fast and decoupled, at the cost of briefly stale reads from the index—or longer lag during infrastructure faults.

### A5. Why is hand-rolling secondary indexes in application code on top of a KV store dangerous?
**Answer:** Maintaining a primary record and a separate index record from application code requires two separate writes without cross-key atomicity (Book p. 206 fn. ii | PDF p. 228). Under **intermittent failures** (app crashes or network drops between write 1 and write 2) or **concurrent writers** (writer A updates primary, writer B updates primary, then B's index write finishes before A's), the primary data and secondary index **silently diverge**—leaving dangling pointers or missing rows. Proper solutions require database-level transactions or durable change-data-capture pipelines (Chapters 7 & 12).

### A6. In a fixed-partition system with 1,000 partitions across 10 nodes, what happens if you later scale to 100 nodes vs. 1,500 nodes? And what if your dataset grows 100×?
**Answer:** Scaling from 10 to 100 nodes works smoothly: partitions shrink from ~100/node to ~10/node by moving intact partitions (Book pp. 210–211 | PDF pp. 232–233). Scaling to **1,500 nodes is impossible** without changing the partition count (which fixed-partition DBs generally avoid), because you cannot have fewer than 1 partition per node—500 nodes would sit idle! If the dataset grows 100× while the partition count stays at 1,000, each partition becomes **100× larger**, making partition transfers, rebalancing, and node-failure recovery painfully slow and expensive.

### A7. In a term-partitioned global index, when should you partition the index by the term itself vs. by `hash(term)`?
**Answer:** Partition **by the term itself** when you need efficient **range scans on the secondary attribute** (e.g., `asking_price BETWEEN 5000 AND 10000`) (Book p. 208 | PDF p. 230). Partition **by `hash(term)`** when you only need exact equality lookups on the term (e.g., `color = "red"`) and want **more even load distribution** across index partitions—avoiding skew from common prefixes or clustered values. Note that even with `hash(term)`, an extremely common term (e.g., `color = "black"` covering 40% of cars) still creates a hot index partition.

### A8. Why does a "partition-aware client" reduce latency compared to a routing tier, and why don't all systems use it?
**Answer:** A partition-aware client eliminates the extra network hop through an intermediary proxy/router, connecting directly to the node owning the partition (Book pp. 214–215 | PDF pp. 236–237). **Why not always use it?** Every client language/driver must implement the partitioning logic, maintain a live subscription to cluster metadata (e.g., ZooKeeper watches), and handle stale-routing retries gracefully during rebalancing. A routing tier (`mongos`, `moxi`, Helix router) centralizes that complexity so thin/polyglot clients stay simple, and lets DNS handle router discovery.

### A9. How does MPP (Massively Parallel Processing) query execution differ from typical NoSQL scatter/gather?
**Answer:** Typical NoSQL datastores support simple single-key operations plus basic scatter/gather for document-partitioned secondary indexes (Book p. 216 | PDF p. 238). **MPP analytical databases** include a distributed **query optimizer** that decomposes complex relational queries—**joins, filtering, grouping, and aggregations**—into multi-stage parallel execution plans across partitions (often shuffling intermediate rows across nodes between stages). This dramatically accelerates scans over huge datasets, bridging directly into Chapter 10's batch/dataflow processing.

### A10. Suppose you use ZooKeeper for partition routing. What happens if a client has a slightly stale cached routing table during a rebalance?
**Answer:** *(Synthesis extending Book pp. 210, 215 | PDF pp. 232, 237.)* Because ZooKeeper watch notifications are asynchronous, there is always a brief window where a partition has moved from Node A to Node B, yet a client still sends a request to Node A. Systems handle this safely by keeping the old node aware of the handover: Node A either **rejects the request with a "not owner / moved" redirect** (prompting the client to refresh its metadata and retry) or **temporarily forwards** the request to Node B. Without fencing/version epochs (covered in Chapters 8–9), stale routing risks split-brain writes to the wrong node.

---

## Scenario-Based System Design Q&As (31–35)

### S1. Design the partitioning strategy for a global social media timeline (e.g., Twitter/X) with extreme celebrity skew.
**Answer:**
1. **Primary key choice:** Use a **compound key** modeled after Cassandra: `(user_id, post_timestamp)` (Book pp. 204–205 | PDF pp. 226–227). Hash `user_id` (MD5/FNV, never `hashCode()`) to distribute different users evenly across nodes; sort `post_timestamp` descending inside each partition so fetching a user's recent posts is a single-partition range scan.
2. **Handling celebrity hot keys (comments/likes/writes):** Hashing won't stop a write storm onto a single celebrity's `post_id` (Book p. 205 | PDF p. 227). Apply **key salting** *only* to flagged hot keys—e.g., append a random `00`–`99` bucket suffix so writes scatter across up to 100 partitions. Keep a small metadata registry (cached in app/service config) marking which IDs are salted so normal low-traffic keys avoid unnecessary fan-out reads.
3. **Reads on salted keys:** Fan out to all 100 buckets (or maintain pre-aggregated/async counters) and merge results, paired with caching/CDN for hot reads.
4. **Rebalancing:** Use node-proportional vnodes (e.g., Cassandra) or dynamic hash-range splitting with careful operational gating so adding capacity doesn't trigger cascading failures during a viral event.

### S2. Design storage partitioning for an IoT fleet of 1 million industrial sensors emitting readings every second.
**Answer:**
1. **Avoid naive timestamp key:** Partitioning by `timestamp` alone puts 100% of current writes onto "today's" partition while historical partitions sit idle (Book p. 203 | PDF p. 225).
2. **Recommended key:** Use a composite key **`(sensor_id, timestamp)`** (key-range or compound hash+sort). Writes spread uniformly across all 1M active sensors, and querying one sensor's readings for the last week is a single contiguous range scan (Book pp. 202–203 | PDF pp. 224–225).
3. **If a few sensors emit 100× more data:** Salt the hot `sensor_id` into `(sensor_id, bucket, timestamp)` where `bucket` is `0..K-1`, trading multi-bucket reads for write throughput.
4. **Time-windowed analytics across *all* sensors:** Recognize that `(sensor_id, timestamp)` makes cross-sensor time queries scatter across partitions. Route heavy fleet-wide aggregations to a separate **MPP / analytical store** (Book p. 216 | PDF p. 238) or pre-aggregated derived index (Chapter 12) rather than overloading the OLTP ingestion cluster.
5. **Rebalancing:** Dynamic key-range partitioning (like HBase) with **pre-splitting** before launch so day-1 ingestion doesn't slam a single empty region (Book p. 212 | PDF p. 234).

### S3. You are building a used-car marketplace with 500M listings searchable by `color`, `make`, `year`, and `price_range`. Local or global secondary indexes?
**Answer:**
- **Workload split:** Most marketplaces are heavily **read-dominated** for searches (users filter by `color + make + price_range`), while listing creates/updates are relatively rare compared to searches.
- **If using Local (document-partitioned) indexes** (e.g., Elasticsearch/MongoDB): Writes hit 1 partition and stay strongly consistent locally, **but** every search scatters to all shards. With 50+ shards, tail latency amplification hurts p99 search latency unless shards are kept small/replicated and queries are parallelized carefully (Book p. 207 | PDF p. 229).
- **If using Global (term-partitioned) indexes** (e.g., DynamoDB GSIs): Exact lookups like `make = "honda"` hit just 1 index partition, and a term-ordered index on `price` supports efficient range scans without scatter/gather (Book p. 208 | PDF p. 230). **Tradeoffs:** Listings update asynchronously (acceptable—a 200 ms lag before a newly posted car appears in search is totally fine!), and fetching full car documents for the matching IDs may still hit multiple data partitions (mitigate by projecting summary fields directly into the GSI).
- **Pragmatic production choice:** If multi-attribute faceted search (arbitrary combinations of `color`, `make`, `year`, keywords) dominates, a **dedicated search engine** (Elasticsearch/SolrCloud using local inverted indexes with tuned shard counts) or a **hybrid** (primary OLTP DB + async CDC to search index, Chapter 12) beats maintaining dozens of global indexes directly on the write path.

### S4. Your team's 10-node fixed-partition cluster (using 100 partitions) is running out of disk and CPU, and you expect 50× growth over the next 2 years. What problems are you about to hit and how do you migrate?
**Answer:**
1. **The cap problem:** With only **100 fixed partitions**, the hard ceiling is **100 nodes** (1 partition/node). At 50× growth, you may need 500 nodes—or even if you stay at 50 nodes, each partition grows **25× larger** than today, making recovery and rebalancing painfully slow (Book p. 211 | PDF p. 233).
2. **Immediate risk of `hash mod N` temptation:** Do *not* switch to `hash mod N` to rebalance—every node addition would reshuffle nearly the entire cluster (Book p. 210 | PDF p. 232).
3. **Migration options:**
   - Move to **dynamic partitioning** (if key-range or MongoDB v2.4+ hash splitting) so partitions split automatically as data grows, **pre-splitting** the target cluster before backfill.
   - Or move to a **node-proportional** scheme (like Cassandra with 256 vnodes/node) or a **much larger fixed partition count** (e.g., 4,096–16,384 partitions if metadata overhead permits, leaving massive headroom).
4. **Operational safety:** Disable blind auto-rebalancing during migration and use **suggest-and-confirm** batching with rate limiting so live traffic is not starved (Book pp. 213–214 | PDF pp. 235–236).

### S5. Design request routing for a polyglot microservices company (Go, Python, Java, Node.js) running a partitioned KV store that rebalances occasionally.
**Answer:**
1. **Why NOT Approach 3 (partition-aware client) initially?** Building and maintaining smart, bug-free client libraries with ZooKeeper watches, reconnection logic, and failover handling across **four languages** creates huge engineering overhead and version skew bugs.
2. **Recommended choice — Approach 2 (Routing Tier)** (like `mongos` in MongoDB, `moxi` in Couchbase, or Espresso's Helix-backed router; Book pp. 215–216 | PDF pp. 237–238):
   - Expose a stateless routing tier behind **DNS** (router IPs change rarely, so DNS suffices).
   - Back the routing tier with **ZooKeeper** (or etcd/Consul) where storage nodes register and publish authoritative partition ownership maps.
   - Routers subscribe to watch notifications so ownership updates propagate quickly without polling.
   - Every microservice (regardless of language) uses a thin, dumb client talking standard HTTP/gRPC to the routing tier.
3. **Alternative if you want zero external coordination dependency:** Adopt **Approach 1** with a **gossip protocol** (Cassandra/Riak model)—services hit any DB node via round-robin DNS/LB, and nodes forward internally. Accept the extra hop on misses and more complex DB node code in exchange for not running ZooKeeper.
4. **When to upgrade to Approach 3:** Only if ultra-low latency (eliminating the single extra router hop) becomes a proven bottleneck *and* you can standardize client access through one well-maintained SDK/sidecar.
