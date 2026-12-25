# Part Introductions Summary

> **Source:** *Designing Data-Intensive Applications* by Martin Kleppmann. Part I (`Book p. 1 | PDF p. 23`), Part II (`Book pp. 145–148 | PDF pp. 167–170`), Part III (`Book pp. 385–387 | PDF pp. 407–409`).

This file captures the important architectural concepts that Martin Kleppmann places inside the **Part Introductions**—especially **Part II's** discussion of shared-memory, shared-disk, and shared-nothing architectures and **Part III's** distinction between *systems of record* and *derived data systems*, which are easy to miss if you only read chapter bodies.

---

## Part I: Foundations of Data Systems (`Book p. 1 | PDF p. 23`)

Covers ideas that apply to **all** data systems, single-node or distributed:
1. [Chapter 1](../01-Part-I-Foundations/Chapter-01/README.md) — Terminology & goals: reliability, scalability, maintainability.
2. [Chapter 2](../01-Part-I-Foundations/Chapter-02/README.md) — Data models and query languages (relational, document, graph, declarative vs. imperative).
3. [Chapter 3](../01-Part-I-Foundations/Chapter-03/README.md) — Storage engine internals (hash indexes, LSM-Trees, B-Trees, columnar storage, OLTP vs. OLAP).
4. [Chapter 4](../01-Part-I-Foundations/Chapter-04/README.md) — Encoding (serialization) and schema evolution (compatibility across databases, services, message passing).

---

## Part II: Distributed Data (`Book pp. 145–148 | PDF pp. 167–170`)

### Why Distribute Data? (`Book p. 145 | PDF p. 167`)
Three core drivers for spreading a database across multiple machines:
- **Scalability:** when data volume, read load, or write load outgrows a single machine.
- **Fault tolerance / high availability:** continuing to operate when individual machines, CPUs, disks, or networks fail.
- **Latency:** placing data geographically closer to users around the globe.

### Scaling to Higher Load: Three Architectural Models (`Book pp. 145–147 | PDF pp. 167–169`)

| Architecture | Hardware Model | Strengths | Weaknesses |
|---|---|---|---|
| **Shared-memory (vertical scaling / scale-up)** | Many CPUs, RAM, and disks joined under one OS | Looks like one machine; simple programming model | Cost grows faster than linearly (double resources ≠ double cost); limited fault tolerance (single OS); NUMA (non-uniform memory access) latency caveats; hardware ceiling |
| **Shared-disk** | Multiple independent machines (own CPU & RAM) sharing storage array over fast network (SAN/NAS) | Easier to add compute nodes; used by some data warehouses | Contention and locking overhead on shared storage limit scalability |
| **Shared-nothing (horizontal scaling / scale-out)** | Independent machines/VMs (*nodes*), each with its own CPU, RAM, and local disks, communicating solely over a standard network | No special hardware required; best price/performance; multi-region geographic distribution; strong fault isolation | Distributed systems complexity: partial failures, replication lag, concurrency, consensus, harder to operate |

*Note on the COST paper (`Book p. 146 | PDF p. 168`):* Kleppmann cautions against unnecessary distribution—a single well-tuned machine can sometimes outperform a poorly configured cluster while avoiding distributed complexity (citing McSherry et al., *Scalability! But at what COST?*).

```mermaid
flowchart TB
    subgraph SM["Shared-Memory (Scale Up)"]
        SM_CPU["CPUs + RAM + Disks\n(Single OS)"]
    end
    subgraph SD["Shared-Disk"]
        SD_N1["Node 1 (CPU+RAM)"] --> SAN["Shared Storage Array (SAN/NAS)"]
        SD_N2["Node 2 (CPU+RAM)"] --> SAN
    end
    subgraph SN["Shared-Nothing (Scale Out)"]
        SN_N1["Node 1 (CPU+RAM+Disk)"] <-->|"Network"| SN_N2["Node 2 (CPU+RAM+Disk)"]
        SN_N2 <-->|"Network"| SN_N3["Node 3 (CPU+RAM+Disk)"]
    end
```

*Diagram explanation:* Shared-memory puts all resources under one operating system; shared-disk separates compute nodes while coupling them at a shared storage array; shared-nothing decouples nodes completely so they coordinate only over the network—the dominant architecture in Part II.

### Replication vs. Partitioning (`Book pp. 147–148 | PDF pp. 169–170`)
- **Replication:** keep a copy of the same data on several nodes (redundancy + lower read latency + failover) → [Chapter 5](../02-Part-II-Distributed-Data/Chapter-05/README.md).
- **Partitioning (Sharding):** split a large database into smaller subsets so different nodes hold different partitions (scale write/storage capacity) → [Chapter 6](../02-Part-II-Distributed-Data/Chapter-06/README.md).
- **Transactions:** concurrent access semantics and failure safety → [Chapter 7](../02-Part-II-Distributed-Data/Chapter-07/README.md).
- **Distributed reality:** unreliable networks, clocks, pauses, and partial failures → [Chapter 8](../02-Part-II-Distributed-Data/Chapter-08/README.md).
- **Consistency & consensus:** formal guarantees and coordination algorithms → [Chapter 9](../02-Part-II-Distributed-Data/Chapter-09/README.md).

---

## Part III: Derived Data (`Book pp. 385–387 | PDF pp. 407–409`)

Parts I and II mostly assume **one** database. Real large-scale applications combine multiple specialized datastores, caches, search indexes, and analytics pipelines.

### Systems of Record vs. Derived Data Systems (`Book p. 386 | PDF p. 408`)

| Dimension | System of Record (Source of Truth) | Derived Data System |
|---|---|---|
| **Role** | Authoritative version of data; new facts land here first | Result of transforming/processing existing data from another system |
| **Representation** | Each fact represented once (typically normalized) | Often redundant and denormalized for fast reads / specific views |
| **Recovery** | Must be durably preserved; cannot be rebuilt from elsewhere | Can be recreated by reprocessing source data if lost or corrupted |
| **Conflict tie-breaker** | By definition, correct in any discrepancy | Updated/rebuilt to match the system of record |
| **Examples** | Primary OLTP database, append-only event log | Caches, search indexes, materialized views, denormalized tables, ML recommendation summaries |

**Crucial insight (`Book p. 386 | PDF p. 408`):** Being a *system of record* or a *derived data system* is **not** an intrinsic property of a database product—it depends on **how your application uses it** in the overall dataflow.

### Part III Chapter Progression (`Book p. 387 | PDF p. 409`)
1. [Chapter 10](../03-Part-III-Derived-Data/Chapter-10/README.md) — Batch-oriented dataflow systems (Unix tools, MapReduce, Spark/Flink/Tez).
2. [Chapter 11](../03-Part-III-Derived-Data/Chapter-11/README.md) — Stream processing (logs, CDC, event sourcing, windowing, joins, fault tolerance).
3. [Chapter 12](../03-Part-III-Derived-Data/Chapter-12/README.md) — Synthesizing the future: data integration, unbundling databases, end-to-end correctness, and ethics/privacy.
