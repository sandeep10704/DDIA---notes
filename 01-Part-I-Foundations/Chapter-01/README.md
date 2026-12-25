# Chapter 1: Reliable, Scalable, and Maintainable Applications

> **Source:** *Designing Data-Intensive Applications* by Martin Kleppmann (O'Reilly Media, 2017) — Part I: Foundations of Data Systems, Chapter 1 (`Book pp. 3–26 | PDF pp. 25–48`). Part I introduction context: `Book p. 1 | PDF p. 23`.
> **Citation convention:** `Book p. X | PDF p. Y` where `PDF page = Book page + 22`.
> **Note on PDF blanks:** `PDF p. 24 (Book p. 2)` and `PDF p. 48 (Book p. 26)` contain no extractable text (standard blank verso pages flanking Chapter 1).

---

## Why This Chapter Matters

Before diving into storage engines, replication protocols, distributed consensus, or stream processing, Chapter 1 establishes the **vocabulary, mental models, and engineering goals** used throughout the rest of the book (`Book p. 1 | PDF p. 23`; `Book pp. 3, 22 | PDF pp. 25, 44`).

Modern applications are rarely limited by raw CPU power—they are **data-intensive**, constrained by the **volume of data**, the **complexity of data**, and the **speed at which data changes** (`Book p. 3 | PDF p. 25`). Most engineers do not build databases from scratch; instead, they compose general-purpose tools (databases, caches, search indexes, message queues, batch pipelines) into custom data systems tailored to their application (`Book pp. 3–5 | PDF pp. 25–27`). Doing that well requires clearly reasoning about three core nonfunctional pillars:

1. **Reliability** — continuing to work correctly even when faults happen (`Book pp. 6–10 | PDF pp. 28–32`).
2. **Scalability** — staying fast and reliable as load, data volume, or complexity grows (`Book pp. 10–18 | PDF pp. 32–40`).
3. **Maintainability** — staying easy for engineers and operations teams to operate, understand, and evolve over time (`Book pp. 18–22 | PDF pp. 40–44`).

---

## Chapter 1 Concept Map

```mermaid
flowchart TD
    Ch1["Chapter 1: Data-Intensive Applications"]
    TDS["Thinking About Data Systems (Composite APIs)"]
    R["1. Reliability"]
    S["2. Scalability"]
    M["3. Maintainability"]

    Ch1 --> TDS
    Ch1 --> R
    Ch1 --> S
    Ch1 --> M

    R --> R1["Faults vs. Failures"]
    R --> R2["Hardware Faults (MTTF, Redundancy)"]
    R --> R3["Software Errors (Systematic, Correlated)"]
    R --> R4["Human Errors (Config, Sandboxes, Telemetry)"]

    S --> S1["Describing Load (Load Parameters, Fan-out)"]
    S --> S2["Describing Performance (p50, p95, p99, p999)"]
    S --> S3["Tail Latency Amplification"]
    S --> S4["Coping with Load (Up vs. Out, Elastic vs. Manual)"]

    M --> M1["Operability (Easy for Ops)"]
    M --> M2["Simplicity (Accidental Complexity & Abstractions)"]
    M --> M3["Evolvability (Easy to Change)"]
```

*Explanation:* Chapter 1 starts by reframing application code plus stitched-together storage components as a composite data system, then organizes all engineering concerns into three pillars—reliability, scalability, and maintainability—each broken down into concrete definitions, failure modes, metrics, and design strategies.

---

## Reading Order & File Map

| File | Topic | Source Pages | What You'll Learn |
| :--- | :--- | :--- | :--- |
| [01-Thinking-About-Data-Systems.md](01-Thinking-About-Data-Systems.md) | Foundations & Composite Systems | `Book pp. 1, 3–6 \| PDF pp. 23, 25–28` | Data-intensive vs. compute-intensive, 5 building blocks, blurring boundaries (Redis/Kafka), Figure 1-1 architecture, functional vs. nonfunctional requirements |
| [02-Reliability.md](02-Reliability.md) | Reliability & Fault Tolerance | `Book pp. 6–10 \| PDF pp. 28–32` | Fault vs. failure, Chaos Monkey, hardware faults & MTTF math, software systematic/correlated bugs, human error mitigations, when to trade off reliability |
| [03-Scalability.md](03-Scalability.md) | Scalability, Load & Performance | `Book pp. 10–18 \| PDF pp. 32–40` | Load parameters, Twitter home timeline (pull/push/hybrid), latency vs. response time, percentiles (`p50`/`p95`/`p99`/`p999`), tail latency amplification formula, scaling up vs. out, elastic vs. manual |
| [04-Maintainability.md](04-Maintainability.md) | Maintainability Principles | `Book pp. 18–22 \| PDF pp. 40–44` | Operability duties & system traits, essential vs. accidental complexity, abstractions, evolvability (data-system agility) |
| [05-Tradeoffs-and-Summary.md](05-Tradeoffs-and-Summary.md) | Synthesis & Trade-offs | `Book pp. 5, 10, 17–18, 22–23 \| PDF pp. 27, 32, 39–40, 44–45` | Cross-pillar tensions, lifecycle evolution matrix, chapter summary, key referenced papers index |
| [06-Interview-Questions.md](06-Interview-Questions.md) | Interview Prep (35 Questions) | Full chapter | 10 beginner, 10 intermediate, 10 advanced, and 5 scenario-based system design questions with detailed reasoning |
| [07-Revision-Notes.md](07-Revision-Notes.md) | Quick Revision Sheet | Full chapter | Condensed definitions, formulas, comparison tables, misconceptions, critical takeaways, and checklist |

---

## Key Case Studies & Benchmarks in Chapter 1

| Case Study / Example | Core Lesson | Source |
| :--- | :--- | :--- |
| **Netflix Chaos Monkey** | Deliberately terminate processes/instances to continuously test fault-tolerance paths | `Book p. 7 \| PDF p. 29` |
| **Hard Disk MTTF (10–50 yrs)** | On a 10,000-disk cluster, expect ~1 disk failure per day on average | `Book p. 7 \| PDF p. 29` |
| **June 30, 2012 Leap Second Bug** | Linux kernel bug illustrating correlated, systematic software failure across many nodes | `Book p. 8 \| PDF p. 30` |
| **Internet Service Outage Study** | Operator config errors are the leading cause; hardware faults account for only 10–25% of outages | `Book p. 9 \| PDF p. 31` |
| **Twitter Home Timelines (Nov 2012)** | Load parameters & fan-out trade-offs (4.6k–12k writes/s, 300k reads/s, 75 avg vs. 30M+ celebrity followers) | `Book pp. 11–13 \| PDF pp. 33–35` |
| **Amazon Response-Time Studies** | Internal SLA at `p99.9` (most valuable users have most data); +100 ms → −1% sales; +1 s → −16% satisfaction | `Book p. 15 \| PDF p. 37` |
| **Multi-Backend Fan-out (Figure 1-5)** | Tail latency amplification: 7 parallel backend calls wait for slowest (487 ms outlier) | `Book pp. 16–17 \| PDF pp. 38–39` |

---

## Navigation

- **Up:** [Master Index](../../INDEX.md)
- **Next Chapter:** [Chapter 2 — Data Models and Query Languages](../Chapter-02/README.md) (`Book pp. 27–68 | PDF pp. 49–90`)
- **Related Chapters:** [Ch 3 — Storage and Retrieval](../Chapter-03/README.md) · [Ch 4 — Encoding and Evolution](../Chapter-04/README.md) · [Ch 5 — Replication](../../02-Part-II-Distributed-Data/Chapter-05/README.md) (HW fault tolerance) · [Ch 6 — Partitioning](../../02-Part-II-Distributed-Data/Chapter-06/README.md) (scalability) · [Ch 8 — Trouble with Distributed Systems](../../02-Part-II-Distributed-Data/Chapter-08/README.md) (partial failures/leap seconds) · [Ch 11 — Stream Processing](../../03-Part-III-Derived-Data/Chapter-11/README.md) (CDC/derived loops) · [Ch 12 — Future of Data Systems](../../03-Part-III-Derived-Data/Chapter-12/README.md) (write/read boundary)
- **Start Reading:** [01-Thinking-About-Data-Systems.md](01-Thinking-About-Data-Systems.md)
