# 08 — Revision Notes (High-Yield Cheat Sheet)

> **Book Reference:** Chapter 6 — Partitioning (Book pp. 199–220 | PDF pp. 221–242)

---

## Core Mental Model (30-Second Summary)

1. **Why partition?** Replication copies the *same* data; partitioning splits *different* data so storage and write/query throughput scale across a shared-nothing cluster (Book pp. 199–200 | PDF pp. 221–222).
2. **Combine with replication:** Every record belongs to **1 partition**; every partition is replicated on **multiple nodes**; each node holds multiple partitions (leader for some, follower for others) (Book pp. 200–201 | PDF pp. 222–223).
3. **Avoid skew & hot spots:** Key-range = sorted + range scans + hot-spot risk; Hash = even spread + no range scans; Hybrid (Cassandra) = hash first column, sort rest; Single hot key -> **key salting** in app (Book pp. 201–205 | PDF pp. 223–227).
4. **Secondary indexes:** **Local (document-partitioned)** = fast writes, scatter/gather reads + tail latency; **Global (term-partitioned)** = fast reads, complex/async writes (Book pp. 206–209 | PDF pp. 228–231).
5. **Rebalancing:** Never `hash mod N`! Use **fixed partitions**, **dynamic split/merge** (pre-split empty DBs!), or **proportional to nodes** (vnodes). Keep a human in the loop for rebalance commits (Book pp. 209–214 | PDF pp. 231–236).
6. **Request routing:** **Any node** (gossip), **routing tier** (`mongos`, `moxi`, Helix), or **partition-aware client** — coordinated via **ZooKeeper**, config server, or gossip (Book pp. 214–216 | PDF pp. 236–238).

---

## One-Line Vocabulary & Terminology Table

| Term | Meaning | Book Ref |
|---|---|---|
| **Partition / Shard / Region / Tablet / vnode / vBucket** | Same concept: subset of a dataset (DDIA / MongoDB & ES / HBase / Bigtable / Cassandra & Riak / Couchbase) | Book p. 199 \| PDF p. 221 |
| **Network partition (netsplit)** | Fault isolating nodes (Ch 8) — NOT database sharding! | Book p. 199 fn. i \| PDF p. 221 |
| **Skew / Hot spot** | Uneven data or load distribution / disproportionately busy partition | Book p. 201 \| PDF p. 223 |
| **Consistent hashing** | Randomly chosen hash-range boundaries (Karger et al.); NOT replica or ACID consistency! | Book p. 204 \| PDF p. 226 |
| **Key salting** | Appending/prepending random number (`00`–`99`) to hot key; fan-out on read | Book p. 205 \| PDF p. 227 |
| **Scatter/gather** | Querying every partition in parallel and merging results (tail latency risk!) | Book p. 207 \| PDF p. 229 |
| **Local index** | Document-partitioned secondary index covering only one partition's docs | Book p. 207 \| PDF p. 229 |
| **Global index** | Term-partitioned secondary index covering all docs; usually async updates | Book pp. 208–209 \| PDF pp. 230–231 |
| **Rebalancing** | Moving load/data between nodes while staying online, fair, and minimal-move | Book p. 209 \| PDF p. 231 |
| **Pre-splitting** | Creating initial partitions on empty dynamically-partitioned DB | Book p. 212 \| PDF p. 234 |
| **Service discovery** | Finding IP/port owning a given partition/key | Book p. 214 \| PDF p. 236 |
| **Gossip protocol** | Peer-to-peer cluster state dissemination (Cassandra, Riak; no ZooKeeper) | Book p. 216 \| PDF p. 238 |
| **MPP** | Massively parallel processing analytical DBs (joins, grouping, aggregations across partitions) | Book p. 216 \| PDF p. 238 |

---

## Numbers & Specific Facts Worth Remembering

- **100** sub-keys from a 2-digit salt (`00`–`99`) (Book p. 205 | PDF p. 227).
- **`hash(key) = 123456`**: `mod 10 = 6`, `mod 11 = 3`, `mod 12 = 0` — classic proof why `hash mod N` fails (Book p. 210 | PDF p. 232).
- **1,000 partitions for 10 nodes** = ~100 partitions/node example for fixed partitioning (Book p. 210 | PDF p. 232).
- **10 GB** = HBase default region split threshold (Book p. 212 | PDF p. 234).
- **256** = Cassandra default virtual nodes (partitions) per node (Book p. 213 | PDF p. 235).
- **MongoDB v2.4** = pivot point where MongoDB added hash partitioning + dynamic splitting (Book pp. 202, 212 | PDF pp. 224, 234).
- **Cassandra 3.0** = improved token allocation avoiding unfair random splits (Book p. 213 | PDF p. 235).
- **MD5** (Cassandra, MongoDB) & **FNV** (Voldemort) = non-cryptographic hashes used; **avoid** Java `Object.hashCode()` and Ruby `Object#hash` (process-dependent!) (Book p. 203 | PDF p. 225).

---

## Database Quick-Reference Matrix

| Database | Key Partitioning | Secondary Index | Rebalancing | Routing / Coordination |
|---|---|---|---|---|
| **HBase** | Key range | Avoided | Dynamic (10 GB split) | ZooKeeper |
| **Bigtable** | Key range | — | Dynamic tablets | Coordination service |
| **RethinkDB** | Key range | — | Dynamic | — |
| **MongoDB** | Range (<2.4) / Range or Hash (2.4+) | Local (doc) | Dynamic (2.4+, pre-split) | Config server + `mongos` |
| **Cassandra** | Hash (MD5) / Compound key | Local (doc) | Proportional (256 vnodes/node) | Any node + Gossip |
| **Riak** | Hash | Local (doc); Global (Riak Search) | Fixed (suggest + confirm) | Any node + Gossip |
| **Couchbase** | Hash | — | Fixed (manual / confirm) | `moxi` routing tier |
| **Voldemort** | Hash (FNV) | Avoided | Fixed (suggest + confirm) | — |
| **Elasticsearch / SolrCloud** | Hash | Local (doc) | Fixed (ES) | ZooKeeper (SolrCloud) |
| **DynamoDB** | Hash / Compound | **Global (async)** | — | Managed routing |
| **Kafka** | Hash / key | — | Fixed topic partitions | ZooKeeper (in book era) |
| **Espresso (LinkedIn)** | — | — | — | Routing tier + Helix (ZooKeeper) |

---

## Common Interview Traps Checklist

- [ ] Don't confuse **database partitioning** with **network partition (netsplit)**.
- [ ] Don't confuse **consistent hashing** with **replica consistency** or **ACID consistency**.
- [ ] Don't claim **hashing eliminates hot spots** — single hot keys (celebrities) still land on one partition!
- [ ] Don't forget **Java `hashCode()` / Ruby `Object#hash`** vary across processes and break partitioning.
- [ ] Don't forget **empty DB cold-start** problem in dynamic partitioning -> mention **pre-splitting**.
- [ ] Don't forget **tail latency amplification** on scatter/gather reads in local secondary indexes.
- [ ] Don't forget **async lag** (and why distributed txns are rare) in global secondary indexes.
- [ ] Don't forget **cascading failure risk** when auto-rebalancing combines with auto failure detection.
