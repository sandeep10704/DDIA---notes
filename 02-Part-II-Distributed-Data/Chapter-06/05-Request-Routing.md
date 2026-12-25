# 05 — Request Routing

> **Book Reference:** Book pp. 214–217 | PDF pp. 236–239

---

## The Problem: Service Discovery for Partitions

Once data is partitioned and partitions rebalance across nodes, a client asking for key `"foo"` faces a concrete question (Book p. 214 | PDF p. 236): **which IP address and port should it connect to?**

This is an instance of the general **service discovery** problem—not unique to databases, but common across distributed software.

---

## Three High-Level Request Routing Approaches (Figure 6-7)

```mermaid
flowchart TB
    subgraph A1["Approach 1: Contact Any Node"]
        C1["Client"] -->|"get 'foo' (round-robin)"| N0_1["Node 0 (knows mapping)"]
        N0_1 -->|"forwards to owner"| N2_1["Node 2 (owns 'foo')"]
    end

    subgraph A2["Approach 2: Routing Tier"]
        C2["Client"] -->|"get 'foo'"| RT["Routing Tier (knows mapping)"]
        RT -->|"routes to owner"| N2_2["Node 2 (owns 'foo')"]
    end

    subgraph A3["Approach 3: Partition-Aware Client"]
        C3["Client (knows mapping)"] -->|"connects directly"| N2_3["Node 2 (owns 'foo')"]
    end
```

*Explanation:* Directly mirrors **Figure 6-7** (Book p. 215 | PDF p. 237):
1. **Contact any node** (e.g., via a round-robin load balancer). If that node owns the partition for `"foo"`, it handles the request directly; otherwise it **forwards** the request to the owning node, receives the reply, and relays it back to the client.
2. **Routing tier:** Clients send all requests to a **partition-aware load balancer / proxy** first. The routing tier does not store data or execute queries itself—it only determines the right node and forwards the request.
3. **Partition-aware client:** The client itself knows the partitioning scheme and current partition-to-node assignment, so it connects **directly** to the right node with **zero extra network hops**.

### The Shared Hard Problem
In *all three* approaches, the critical question is the same (Book pp. 214–215 | PDF pp. 236–237): **how does the component making the routing decision learn about changes in partition-to-node assignment?**

Everyone must agree on the mapping; otherwise requests go to the wrong nodes and are mishandled. Reaching agreement reliably in a distributed system requires consensus protocols—which are notoriously hard to implement correctly (covered in **Chapter 9**).

---

## Coordination Service: ZooKeeper (Figure 6-8)

Rather than inventing their own consensus layer, many distributed data systems delegate cluster metadata tracking to a **separate coordination service** such as **Apache ZooKeeper** (Book pp. 215–216 | PDF pp. 237–238).

```mermaid
flowchart LR
    Nodes["DB Nodes (register themselves)"] -->|"register / heartbeat"| ZK["ZooKeeper (Authoritative Partition-to-Node Map)"]
    ZK -->|"push watch notification on change"| RT["Routing Tier / Partition-Aware Client"]
    C["Client"] -->|"get 'Danube'"| RT
    RT -->|"10.20.30.102 (Partition 2)"| N2["Node 2"]
```

*Explanation:* Conceptualized from **Figure 6-8** (Book p. 215 | PDF p. 237). Each node registers itself in ZooKeeper, which maintains the **authoritative mapping** of key ranges / partitions to nodes and IP addresses (e.g., `Ceara–Deluc -> Partition 2 -> node 2 -> 10.20.30.102`). Whenever a partition changes ownership or a node is added/removed, **ZooKeeper notifies** every subscribed routing tier or partition-aware client so its routing table stays current.

### Real-World Coordination & Routing Examples (Book p. 216 | PDF p. 238)

| System | Mechanism | Details |
|---|---|---|
| **HBase, SolrCloud, Kafka** | **ZooKeeper** | Track partition assignment via ZooKeeper |
| **LinkedIn Espresso** | **Helix** (on top of ZooKeeper) | Uses a routing tier informed by Helix |
| **MongoDB** | Own **config server** + **`mongos`** | Config server stores mapping; `mongos` daemons act as the routing tier |
| **Couchbase** | Manual rebalance + **`moxi`** | Does not rebalance automatically (simplifies design); `moxi` routing tier learns routing changes from cluster nodes |
| **Cassandra & Riak** | **Gossip protocol** | Approach 1 (contact any node). Nodes disseminate cluster state changes directly among themselves—more complexity in DB nodes, **avoids external ZooKeeper dependency** |

### Role of DNS (Book p. 216 | PDF p. 238)
When using a routing tier (Approach 2) or contacting any node (Approach 1), clients still need the IP addresses of the nodes or routers. Because those host addresses change far less frequently than partition-to-node ownership, **DNS** is usually sufficient to discover them.

---

## Parallel Query Execution (MPP)

So far, Chapter 6 focused on relatively simple queries—single-key reads/writes and scatter/gather for document-partitioned secondary indexes—which is the typical feature set of most **NoSQL distributed datastores** (Book p. 216 | PDF p. 238).

**Massively Parallel Processing (MPP)** relational database products—commonly used for **analytics and data warehouses**—support much richer queries involving **joins, filtering, grouping, and aggregation** (Book p. 216 | PDF p. 238):
- The **query optimizer** breaks a complex analytical query into a plan of execution stages and partitions.
- Many stages run **in parallel across different nodes** of the cluster simultaneously, each scanning and aggregating its local partition before combining intermediate results.
- This delivers massive speedups when queries must scan large fractions of a huge dataset (see **Chapter 10** for how batch processing and dataflow engines generalize this model).

---

## Key Takeaways

1. Request routing is a **service discovery** problem with three patterns: **contact any node**, **routing tier**, or **partition-aware client** (Book pp. 214–215 | PDF pp. 236–237).
2. Many systems use **ZooKeeper** (HBase, SolrCloud, Kafka, Espresso/Helix) or custom **config servers** (MongoDB `mongos`) to track authoritative partition maps (Book pp. 215–216 | PDF pp. 237–238).
3. **Cassandra** and **Riak** avoid ZooKeeper by using a **gossip protocol** among nodes and forwarding requests from any node (Book p. 216 | PDF p. 238).
4. **MPP databases** parallelize complex analytical queries (joins, aggregations) across partitions—bridging into Chapter 10 (Book p. 216 | PDF p. 238).
5. **Multi-partition writes** remain hard to reason about under partial failures (one partition succeeds, another fails)—setting the stage for **Chapters 7 and 9** (Book p. 217 | PDF p. 239).
