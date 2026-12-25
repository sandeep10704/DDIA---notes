# 01 — Faults and Partial Failures

**Source Reference:** *Book pp. 273–277 | PDF pp. 295–299*

---

## Table of Contents

1. [Why Distributed Systems Are Fundamentally Different](#1-why-distributed-systems-are-fundamentally-different)
2. [Single Computer vs. Distributed System](#2-single-computer-vs-distributed-system)
3. [Partial Failures and Nondeterminism](#3-partial-failures-and-nondeterminism)
4. [Real-World Infrastructure Weirdness](#4-real-world-infrastructure-weirdness)
5. [Cloud Computing vs. Supercomputing (HPC)](#5-cloud-computing-vs-supercomputing-hpc)
6. [The Fault-Tolerance Philosophy](#6-the-fault-tolerance-philosophy)
7. [Building a Reliable System from Unreliable Components](#7-building-a-reliable-system-from-unreliable-components)
8. [Key Takeaways](#8-key-takeaways)

---

## 1. Why Distributed Systems Are Fundamentally Different

Chapter 8 opens with an intentionally sobering premise: distributed systems are not merely "bigger single-node programs." They introduce **entirely new classes of failure** that do not exist when code runs on a single computer (*Book pp. 273–274 | PDF pp. 295–296*).

In earlier chapters, DDIA touched on failure scenarios somewhat optimistically:
- Replica failover in single-leader replication (*Ch. 5, Book p. 156*)
- Replication lag anomalies (*Ch. 5, Book p. 161*)
- Weak isolation anomalies (*Ch. 7, Book p. 233*)

Chapter 8 adopts a **pessimistic stance** (*Book p. 273 | PDF p. 295*): assume anything that *can* go wrong *will* go wrong. Throughout most of the chapter, Kleppmann assumes faults are **non-Byzantine**—nodes may be slow, crashed, or disconnected, but they do not deliberately lie—until the dedicated discussion of Byzantine faults (*Book p. 273 fn. i, Book p. 304 | PDF p. 295, PDF p. 326*).

---

## 2. Single Computer vs. Distributed System

When software runs on a single computer, programmers benefit from an **idealized, deterministic execution model** (*Book p. 274 | PDF p. 296*):

- Executing the same operation twice on the same input produces the same output.
- If a hardware component genuinely fails (for example, bad RAM or a broken CPU), engineers deliberately design the system to **crash completely**—a Linux kernel panic or Windows Blue Screen of Death (BSOD)—rather than continue running and returning silently corrupted results (*Book p. 274 | PDF p. 296*, ref. [3]).
- This fail-fast choice was built into digital computing from the very first machines: **a total, obvious failure is vastly easier to reason about than silently wrong data.**

In a distributed system, that neat abstraction evaporates (*Book pp. 274–275 | PDF pp. 296–297*).

| Dimension | Single Computer | Distributed System |
|---|---|---|
| **Failure Mode** | Usually total failure (crash/panic) | **Partial failure** (some parts work, some break) |
| **Determinism** | Idealized, predictable | **Nondeterministic** (timing and outcomes vary) |
| **Visibility of Failure** | Usually immediate and clear | Often **ambiguous** (did the operation succeed?) |
| **State Visibility** | Shared memory, single clock | No shared memory, independent clocks |
| **Design Goal** | Fail loudly on hardware fault | Keep operating correctly despite faulty parts |

---

## 3. Partial Failures and Nondeterminism

A **partial failure** occurs when some components of a distributed system break in unpredictable ways while other components continue operating normally (*Book p. 274 | PDF p. 296*).

```mermaid
flowchart LR
    subgraph Single["Single Computer"]
        S1["CPU / RAM / Disk"] -->|"Hardware fault"| S2["Total Failure\n(Kernel Panic / BSOD)"]
    end

    subgraph Dist["Distributed System"]
        D1["Node A (Healthy)"] <-->|"Timeout / Unclear"| D2["Node B (Broken / Slow)"]
        D1 <-->|"Working"| D3["Node C (Healthy)"]
        D2 -.-|"Unknown outcome"| D4["Partial Failure\n(Nondeterministic)"]
    end
```

*Diagram explanation:* On a single machine, hardware failures are deliberately escalated into an obvious total crash. In a distributed system, Node A may talk normally to Node C while getting ambiguous silence from Node B—leaving Node A unsure whether B crashed, is stalled, or actually executed the request before the reply got lost.

Key properties of partial failures (*Book pp. 274–275 | PDF pp. 296–297*):
1. **Nondeterministic outcomes:** Calling the exact same function over the network may succeed once, fail once, or hang indefinitely.
2. **Nondeterministic timing:** Message delivery time has no fixed upper bound.
3. **Ambiguous knowledge:** You frequently **cannot know whether an operation succeeded or failed**—for example, a payment request sent over the network might have been charged right before the response was dropped.

> **Additional explanation:** This ambiguity is why idempotency keys, retries with deduplication, and explicit state reconciliation are foundational patterns in distributed API design.

---

## 4. Real-World Infrastructure Weirdness

To underscore that distributed failures are not merely theoretical, Kleppmann cites Coda Hale's experience with real production outages (*Book p. 274 | PDF p. 296*, ref. [4]):
- Long-lived network partitions inside datacenters
- Failed Power Distribution Units (PDUs) and network switches
- Accidental power cycles of an entire server rack
- Whole-datacenter backbone and power failures
- A hypoglycemic driver crashing a Ford pickup truck directly into a datacenter's HVAC system

Even well-engineered, redundant datacenters experience bizarre physical failures. If you only design for the happy path, production reality will eventually violate your assumptions.

---

## 5. Cloud Computing vs. Supercomputing (HPC)

Not every multi-machine system handles partial failures the same way. DDIA frames a **spectrum** of large-scale computing philosophies (*Book pp. 275–277 | PDF pp. 297–299*):

1. **High-Performance Computing (HPC) / Supercomputing:** Used for compute-intensive scientific tasks (weather forecasting, molecular dynamics) (*Book p. 275 | PDF p. 297*).
2. **Cloud Computing / Internet Services:** Multi-tenant datacenters running online, user-facing services on commodity hardware connected via IP/Ethernet, providing elastic, on-demand, metered resources (*Book p. 275 | PDF p. 297*, ref. [6]).
3. **Enterprise Datacenters:** Sit somewhere between the two extremes.

### How Supercomputers Handle Faults

Supercomputers typically **escalate a partial failure into a total failure** (*Book p. 275 | PDF p. 297*, refs. [7, 8]):
- Computations periodically save state to durable storage (**checkpointing**).
- If a single node fails, the **entire cluster workload is halted**.
- Operators repair or replace the faulty node.
- The job is restarted from the most recent checkpoint.

```mermaid
flowchart LR
    subgraph HPC["HPC / Supercomputing Approach"]
        H1["Run Job"] --> H2["Checkpoint State"]
        H2 --> H3["1 Node Fails"]
        H3 --> H4["Halt Entire Cluster"]
        H4 --> H5["Repair Node & Restart\nfrom Checkpoint"]
    end

    subgraph Cloud["Cloud / Internet Service Approach"]
        C1["Serve Users Continuously"] --> C2["1 Node Fails"]
        C2 --> C3["Route Around Fault\n& Keep Running"]
        C3 --> C4["Replace Node in Background"]
    end
```

*Diagram explanation:* HPC systems convert a single-node fault into a planned cluster-wide stop-and-restart from a checkpoint. Cloud systems cannot afford downtime for online users, so they isolate and tolerate the failed node while continuing to serve traffic.

### Six Reasons Internet Services Cannot Act Like Supercomputers

Kleppmann gives six concrete reasons why the supercomputer model breaks down for cloud/internet systems (*Book pp. 275–276 | PDF pp. 297–298*):

| # | Reason | Supercomputing (HPC) | Internet / Cloud Services |
|---|---|---|---|
| **1** | **Workload & Availability** | Offline batch jobs; pausing for repair is acceptable | **Online, low-latency** services; must stay available continuously |
| **2** | **Hardware Economics** | Specialized, expensive, ultra-reliable hardware; often shared memory / RDMA | **Commodity hardware** (economies of scale) with higher failure rates |
| **3** | **Network Topology** | Specialized low-latency meshes or toruses (*refs. [9, 10]*) | **IP & Ethernet in Clos topologies** for high bisection bandwidth |
| **4** | **Failure Frequency at Scale** | Still restarts regularly; downtime tolerable | With thousands of nodes, **something is always broken**; restarting wastes time recovering (*refs. [7, 8]*) |
| **5** | **Operational Agility** | Scheduled maintenance windows | Fault tolerance enables **rolling upgrades** (*Ch. 4*) and terminating slow/degraded cloud VMs |
| **6** | **Geographic Distribution** | Nodes co-located in one room | **Geo-distributed** across regions over the slow, unreliable public internet |

---

## 6. The Fault-Tolerance Philosophy

Because we cannot stop hardware, software, or networks from failing, Kleppmann concludes that we must **accept the possibility of partial failure** and build fault-tolerance mechanisms directly into software (*Book pp. 276–277 | PDF pp. 298–299*).

Crucial points for engineering teams:
- **Even small systems need this:** Even if your service runs on only a few nodes, sooner or later a disk fills up, a switch hangs, or a node dies.
- **Fault handling must be exercised:** Untested error-handling code is notorious for failing when an actual outage strikes. Injecting faults artificially in testing (e.g., killing processes or dropping packets) exposes hidden assumptions before users do (*Book pp. 277, 280 | PDF pp. 299, 302*).
- **Tolerance ≠ hiding everything:** Showing a clean error message to a user and retrying later can be completely valid fault handling—provided the system recovers cleanly rather than deadlocking or corrupting data (*Book p. 280 | PDF p. 302*).

> **Important mindset shift:** In distributed systems, we deliberately choose to construct a **reliable system out of unreliable components**—which raises a natural question: is that even possible?

---

## 7. Building a Reliable System from Unreliable Components

In a dedicated sidebar (*Book p. 277 | PDF p. 299*), Kleppmann refutes the myth that "a system is only as reliable as its weakest link" (*ref. [11]*).

Real engineering routinely builds **more reliable abstractions on top of less reliable foundations**:

| Lower Layer (Unreliable) | Reliability Mechanism | Higher Layer (More Reliable) |
|---|---|---|
| Noisy wireless radio waves | **Error-correcting codes (ECC)** (*ref. [12]*) | Accurate digital bit stream |
| Unreliable IP packets (dropped, duplicated, reordered) | **TCP** (ACKs, retransmission, deduplication, reordering) | Ordered, reliable byte stream |
| Commodity servers that fail unpredictably | **Replication, quorums, consensus** (*Ch. 5, Ch. 9*) | Highly available, durable database |

### Fundamental Limits

Reliability layering is powerful, **not magic** (*Book p. 277 | PDF p. 299*):
- ECC can fix occasional bit flips, but cannot overcome overwhelming interference that completely swamps the signal (*ref. [13]*).
- TCP can retransmit lost packets and restore order, but **cannot eliminate network delay**—in fact, retransmitting increases latency.
- Each reliable layer narrows the set of failure modes that upper layers must reason about (cross-referenced in DDIA to *"The end-to-end argument"*, *Book p. 519*).

```mermaid
flowchart BT
    L1["Unreliable Physical Layer\n(Radio noise / Fiber cuts / Commodity disks)"]
    L2["Error-Correcting Codes / Checksums\n(Detect & fix bounded corruption)"]
    L3["TCP Protocol\n(Retransmit, reorder, deduplicate — adds delay)"]
    L4["Application / DB Fault Tolerance\n(Quorums, retries, idempotency, timeouts)"]

    L1 --> L2 --> L3 --> L4
```

*Diagram explanation:* Reliability is stacked in layers. Each layer handles specific lower-level faults so the layer above faces a simpler (though never completely fault-free) failure model.

---

## 8. Key Takeaways

1. **Single-machine assumptions fail in distributed systems:** Hardware crashes on one node are usually total and obvious; distributed failures are partial and nondeterministic (*Book pp. 274–275 | PDF pp. 296–297*).
2. **Expect ambiguity:** You often cannot tell whether a remote operation succeeded before a failure occurred (*Book p. 275 | PDF p. 297*).
3. **Cloud ≠ HPC:** Internet services cannot pause the whole cluster and restore from a checkpoint when one node dies; they must route around faults continuously (*Book pp. 275–276 | PDF pp. 297–298*).
4. **Build reliability from unreliable parts—within limits:** Layering mechanisms like ECC and TCP reduces failure modes, but cannot remove fundamental constraints such as delay or total outages (*Book p. 277 | PDF p. 299*).
5. **Test failures intentionally:** Fault-handling paths that never run in testing will break during real incidents (*Book p. 277 | PDF p. 299*).

---

*Previous:* [README.md](./README.md) | *Next:* [02-Unreliable-Networks.md](./02-Unreliable-Networks.md)
