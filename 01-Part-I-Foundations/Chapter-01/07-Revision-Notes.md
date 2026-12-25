# 07 — Revision Notes (Quick Reference Sheet)

> **Source:** Chapter 1 — *Reliable, Scalable, and Maintainable Applications* (`Book pp. 3–25 | PDF pp. 25–47`).
> Use this sheet for fast pre-interview review and spaced repetition.

---

## 1. Visual Mental Model

```mermaid
flowchart LR
    Data["Data-Intensive App (Volume, Complexity, Rate of Change)"]
    Comp["Composite System (DB + Cache + Search + Stream + Batch)"]
    R["Reliability (HW + SW + Human Faults)"]
    S["Scalability (Load + Percentiles + Scaling)"]
    M["Maintainability (Ops + Simplicity + Evolvability)"]

    Data --> Comp
    Comp --> R
    Comp --> S
    Comp --> M
```

*Explanation:* Modern data-intensive applications stitch specialized tools into composite data systems and judge every architectural choice against reliability, scalability, and maintainability.

---

## 2. Core Definitions (One-Liners)

| Term | Crisp Definition | Source |
| :--- | :--- | :--- |
| **Data-intensive** | Bottlenecked by data volume, complexity, or speed of change (not CPU) | `Book p. 3 \| PDF p. 25` |
| **Reliability** | Working correctly (function, perf, security) even when faults occur | `Book p. 6 \| PDF p. 28` |
| **Fault** | One component deviating from its specification | `Book p. 7 \| PDF p. 29` |
| **Failure** | Whole system stops providing required service to users | `Book p. 7 \| PDF p. 29` |
| **Fault-tolerant** | Handles *specific anticipated* faults without causing system failure | `Book pp. 6–7 \| PDF pp. 28–29` |
| **Scalability** | Ability to cope with increased load via defined strategies & added resources | `Book p. 10 \| PDF p. 32` |
| **Load parameters** | Concise numbers describing workload (RPS, R:W ratio, fan-out distribution) | `Book p. 11 \| PDF p. 33` |
| **Fan-out** | Requests to other services triggered by one incoming request | `Book p. 11 \| PDF p. 33` |
| **Response time** | Total time client sees: service time + network + queueing delay | `Book p. 14 \| PDF p. 36` |
| **Latency** | Strictly time spent *waiting* to be handled (latent) | `Book p. 14 \| PDF p. 36` |
| **Tail latency** | High response-time percentiles (`p95`, `p99`, `p99.9`) | `Book p. 15 \| PDF p. 37` |
| **Head-of-line blocking** | Fast requests delayed behind slow prior requests in a limited server queue | `Book p. 16 \| PDF p. 38` |
| **Tail latency amplification** | Parallel fan-out waits for slowest backend call | `Book pp. 16–17 \| PDF pp. 38–39` |
| **Shared-nothing** | Horizontal scaling (scale out) across independent machines | `Book p. 17 \| PDF p. 39` |
| **Elastic scaling** | Auto-adding resources upon detected load increases | `Book p. 17 \| PDF p. 39` |
| **Operability** | Easy for ops teams to keep the system running smoothly | `Book p. 19 \| PDF p. 41` |
| **Accidental complexity** | Complexity from implementation, not inherent in the user problem | `Book p. 21 \| PDF p. 43` |
| **Evolvability** | Data-system-level agility: ease of adapting to unanticipated future change | `Book pp. 19, 22 \| PDF pp. 41, 44` |

---

## 3. Essential Formulas & Anchor Numbers

| Concept | Formula / Anchor Value | Takeaway |
| :--- | :--- | :--- |
| **Disk failure rate** | $\lambda = N / \text{MTTF}$; 10k disks @ 10–50 yr MTTF → **~1 disk/day** avg | HW failure is routine at scale |
| **Human vs. HW outages** | HW faults: **10–25%**; Operator config error: **#1 cause** (Ref [13]) | Invest in UX, sandboxes, rollback, telemetry |
| **Twitter (Nov 2012)** | Post: **4.6k/s avg, >12k/s peak** · Timeline read: **300k/s** · Avg followers: **~75** → **345k writes/s** · Celebrity: **>30M followers** (5 s target) | Averages hide skew → hybrid fan-out |
| **Amazon perf impact** | SLA target: **`p99.9`** · +100 ms → **−1% sales** · +1 s → **−16% satisfaction** | Slowest users often = most valuable |
| **Tail latency amplification** | $P(\text{slow}) = 1 - (1 - p)^n$ *(for $n$ independent calls)* | 7 calls @ p99 → **6.8%** slow; 100 calls @ p99 → **63.4%** slow |
| **Throughput trap** | `100k req/s × 1 kB` = **`100 MB/s`** = `3 req/min × 2 GB` | Same MB/s ≠ same architecture |
| **Scaling cadence** | Expect architectural rethink roughly every **`10×` load jump** | Avoid premature 1000× design |

---

## 4. High-Yield Comparison Tables

### Pull vs. Push vs. Hybrid Fan-out
| | Pull (On Read) | Push (On Write) | Hybrid |
| :--- | :--- | :--- | :--- |
| Write cost | $O(1)$ | $O(\text{followers})$ | $O(\text{followers})$ normal / $O(1)$ celebrity |
| Read cost | High (join + sort) | Very low (cache lookup) | Low (cache + celebrity merge) |
| Skew resilience | Good | Poor (30M+ spikes) | Excellent |

### Fault Types
| | Hardware | Software | Human |
| :--- | :--- | :--- | :--- |
| Pattern | Random, uncorrelated | Systematic, **correlated** | Config/change mistakes |
| Example | Dead disk, power loss | Leap second bug (2012) | Bad routing flag |
| Core fix | Redundancy / multi-node FT | Isolation, tests, invariants | Safe defaults, sandboxes, rollback |

---

## 5. Common Misconceptions (Do Not Fall For These!)

1. **"System X is scalable."** → Meaningless without naming specific **load parameters** (`Book p. 10 | PDF p. 32`).
2. **"Our average latency is 50 ms, so users are happy."** → Mean hides outliers; use `p50`/`p95`/`p99`/`p99.9` (`Book pp. 14–15 | PDF pp. 36–37`).
3. **"Let's average the `p99` across all 20 servers."** → **Mathematically meaningless!** Merge histograms (t-digest / HdrHistogram) (`Book p. 16 | PDF p. 38`).
4. **"Hardware faults cause most outages."** → No: only **10–25%**. Human/config errors lead (`Book p. 9 | PDF p. 31`).
5. **"Same MB/s throughput means same architecture."** → `100k req/s × 1 kB` vs. `3 req/min × 2 GB` have totally different bottlenecks (`Book p. 18 | PDF p. 40`).
6. **"Simplicity means fewer features / simpler UI."** → It means eliminating **accidental complexity** for engineers (`Book pp. 19, 21 | PDF pp. 41, 43`).
7. **"Start distributed on day one for scale."** → Stateful distribution adds massive complexity; scale up until cost or HA forces distribution (`Book p. 18 | PDF p. 40`).
8. **"Server-side metrics match user experience."** → Measure **client-side** response time with open-loop load testing (`Book p. 16 | PDF p. 38`).

---

## 6. Critical Takeaways (Top 7)

1. Your application code + DB + cache + search + queue = a **composite data system** whose guarantees *you* own.
2. You can't eliminate faults—design **fault tolerance** (and continuously test it, e.g., Chaos Monkey) to stop faults from becoming failures.
3. Hardware redundancy gives way to **software fault tolerance**, unlocking zero-downtime **rolling upgrades**.
4. Always describe **load distributions** (not just averages) and **response-time percentiles** (not just means).
5. Parallel backend fan-out causes **tail latency amplification** (`1 - (1 - p)^n`).
6. Most software cost is **maintenance**—build for **operability**, **simplicity** (via strong abstractions), and **evolvability**.
7. Every architecture involves **trade-offs**—make compromises (like cutting prototype reliability) *consciously*.

---

## 7. Quick Revision Checklist

- [ ] Can I draw **Figure 1-1** (composite data system with CDC loop) from memory?
- [ ] Can I define **fault vs. failure** and explain Netflix **Chaos Monkey**?
- [ ] Can I compute expected daily disk failures for 10,000 disks?
- [ ] Can I explain why **software bugs** correlate across nodes (2012 leap second)?
- [ ] Can I list the **6 mitigations** for human error?
- [ ] Can I walk through Twitter's **pull → push → hybrid** evolution with Nov 2012 numbers?
- [ ] Can I distinguish **latency** vs. **response time** and **open-loop** vs. **closed-loop** testing?
- [ ] Can I explain **why averaging percentiles fails** with a 2-machine counterexample?
- [ ] Can I calculate **tail latency amplification** with `1 - (1 - p)^n`?
- [ ] Can I explain **scale up vs. out** and **elastic vs. manual** scaling trade-offs?
- [ ] Can I differentiate **essential vs. accidental complexity** and define **evolvability**?

---

## Navigation

- **Previous:** [06-Interview-Questions.md](06-Interview-Questions.md)
- **Chapter Home:** [README.md](README.md)
- **Master Index:** [INDEX.md](../../INDEX.md)
