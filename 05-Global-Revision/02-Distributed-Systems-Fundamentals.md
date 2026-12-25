# 02 — Distributed Systems Fundamentals

> **Primary Sources:** [Chapter 8](../02-Part-II-Distributed-Data/Chapter-08/README.md) (`Book pp. 273–320 | PDF pp. 295–342`) & [Chapter 9](../02-Part-II-Distributed-Data/Chapter-09/README.md) (`Book pp. 321–384 | PDF pp. 343–406`), with cross-links to Ch 1, Ch 5, and Ch 12.
> **Golden Rule:** *"If you can solve a problem on a single machine, do so"* (`Book p. 311 | PDF p. 333`).

---

## 1. Faults & Partial Failures (`Book pp. 273–277 | PDF pp. 295–299`)

| Environment | Failure Characteristic | Typical Strategy |
| :--- | :--- | :--- |
| **Single computer** | Mostly deterministic; severe HW fault triggers total crash (panic/BSOD) so bad data isn't returned silently | Crash cleanly, restart |
| **HPC / Supercomputer** | Halt whole cluster on 1 fault, repair, resume from checkpoint | Checkpointing + global stop |
| **Cloud / Internet service** | **Partial failures** are **nondeterministic**; thousands of commodity nodes mean *something is always broken* | Tolerate faults in software, rolling upgrades, geo-redundancy |

- Building reliability from unreliable parts (e.g., ECC over radio, TCP over IP) hits physical limits: severe noise overwhelms ECC, and TCP trades delay for reliability (`Book p. 277 | PDF p. 299`).

---

## 2. Unreliable Networks (`Book pp. 277–287 | PDF pp. 299–309`)

### 2.1 Indistinguishable Failure Modes (Figure 8-1)
When a client sends a request and gets no reply, **six scenarios are indistinguishable from silence** (`Book p. 278 | PDF p. 300`):
1. Request lost in the network.
2. Request queued / delayed.
3. Remote node crashed.
4. Remote node paused (e.g., GC/VM stop).
5. Response lost in the network.
6. Response queued / delayed.

```mermaid
sequenceDiagram
    participant C as "Client"
    participant N as "Asynchronous Network"
    participant S as "Server"
    C->>N: "Send request"
    Note over C,S: "Indistinguishable: req lost, delayed, S crashed, S paused, resp lost, resp delayed"
    N--xS: "Possibility A: dropped before arrival"
    S--xN: "Possibility B: executed, reply dropped"
    Note over C: "Timeout fires - outcome UNKNOWN!"
```

*Explanation:* A timeout only tells the client that no response arrived within the deadline — never whether the server executed the request. **TCP ACK ≠ work done**; it only proves the remote OS socket buffered the bytes. Always require an application-level reply (and make retries idempotent).

### 2.2 Real-World Network Facts & Queueing
- Medium-sized datacenter experiences **~12 network faults/month** (half single-host, half full-rack); switch firmware upgrades can stall packets for **> 1 minute** (`Book p. 279 | PDF p. 301`).
- **Four queueing layers** create unbounded delays: (1) network switch queue (Fig. 8-2), (2) OS CPU scheduler queue, (3) hypervisor VM pause/CPU steal, (4) TCP flow control/backpressure.
- **Packet-switched vs. circuit-switched:** Circuit-switched networks (e.g., ISDN: 4,000 frames/s, 16 bits every 250 μs) give bounded delay but waste idle capacity. Packet-switched IP/Ethernet maximizes utilization for bursty traffic at the cost of unbounded queueing — an **economic trade-off, not physics** (`Book p. 284 | PDF p. 306`).
- **TCP vs. UDP:** UDP skips retransmission and flow control, reducing delay variance for VoIP/video where late packets are useless.
- **Timeouts:** Too short → premature failover, duplicate executions, cascading failures. Too long → slow outage recovery. Prefer **adaptive timeouts** / **Phi Accrual failure detectors** (Akka, Cassandra).
- **Explicit failure hints (not guarantees):** TCP `RST`/`FIN`, crash-notify scripts (HBase), switch management APIs, ICMP Unreachable.
- **Terminology note:** A *network partition (netsplit)* is a network fault isolating nodes (`Book p. 199 fn. i | PDF p. 221`) — distinct from *database partitioning* (sharding).

---

## 3. Unreliable Clocks (`Book pp. 287–295 | PDF pp. 309–317`)

| Clock Type | API Examples | Behavior | Safe For | Unsafe For |
| :--- | :--- | :--- | :--- | :--- |
| **Time-of-day** | `CLOCK_REALTIME`, `System.currentTimeMillis()` | Synced to UTC via NTP; **can jump forward or backward** | Wall-clock timestamps, rough cross-node display | Measuring durations, timeouts, causal ordering |
| **Monotonic** | `CLOCK_MONOTONIC`, `System.nanoTime()` | Guaranteed non-decreasing; NTP slews rate ≤ **0.05%** (never jumps) | Measuring elapsed time & timeouts **on 1 node** | Comparing timestamps across two nodes |

### 3.1 Anchor Clock Facts & Failure Modes
- **8 NTP/clock failure modes:** quartz drift (**200 ppm** worst case at Google → 6 ms / 30 s, 17 s / day), abrupt NTP jumps, blocked NTP firewalls, asymmetric RTT error (public internet NTP: **≥ 35 ms**, spikes ~**1 s**), misconfigured NTP servers, **leap seconds** (59/61 s minutes; smearing varies), VM virtual clock jumps, and untrusted client device clocks (`Book pp. 289–290 | PDF pp. 311–312`).
- **Regulatory contrast:** MiFID II high-frequency trading mandates **100 μs** UTC accuracy via GPS + PTP (`Book p. 290 | PDF p. 312`).
- **LWW danger (Figure 8-3):** Even **< 3 ms** clock skew silently drops causally newer writes under Last Write Wins (Cassandra, Riak) (`Book p. 292 | PDF p. 314`). Fix with logical clocks / version vectors (Ch 5, Ch 9) — not wall clocks!
- **Google Spanner TrueTime (`Book p. 295 | PDF p. 317`):** Uses GPS + atomic caesium clocks per datacenter to return an uncertainty interval `[earliest, latest]` (~**7 ms**). If `A_latest < B_earliest`, `B` definitely happened after `A`; Spanner **waits out the uncertainty interval** before committing so transactions order consistently in real time. Note: Twitter Snowflake IDs do *not* guarantee cross-node causality.

---

## 4. Process Pauses (`Book pp. 295–299 | PDF pp. 317–321`)

A running thread can be suspended unexpectedly at **any line of code** — even after checking a timer:
1. Stop-the-world (STW) garbage collection pauses.
2. Hypervisor VM live migration / virtual machine suspension.
3. Laptop/device sleep.
4. OS context switches and VM CPU steal.
5. Synchronous disk I/O (including lazy JVM classloading and remote block storage like EBS).
6. Memory swapping / paging to disk.
7. Explicit signals (`SIGSTOP`).

- **Hard real-time systems** (RTOS + worst-case execution time analysis + bounded allocation) are expensive and sacrifice throughput — impractical for general server DBs. Web "real-time" ≠ embedded real-time.
- **GC mitigation:** Warn the application before GC so it drains traffic first, or run GC only on young generation and perform periodic rolling restarts before full GC triggers.

---

## 5. Truth, Majority Quorums & Fencing Tokens (`Book pp. 300–305 | PDF pp. 322–327`)

A single node cannot trust its own judgment (*"am I still the leader?"*). **Truth is defined by a majority quorum:**
- Quorum size: **`⌊n/2⌋ + 1`** nodes → tolerates **`f`** crash faults using **`2f + 1`** nodes (e.g., 3 nodes survive 1 crash; 5 survive 2). Only **one** majority can exist at any time (`Book p. 301 | PDF p. 323`).

### 5.1 Why Leases Fail & How Fencing Tokens Fix Them (Figures 8-4 & 8-5)
Checking `lease.isValid()` before writing is broken if the client pauses (e.g., STW GC) right after the check — its lease expires, another client acquires the lock, and the paused client wakes up and corrupts storage!

```mermaid
sequenceDiagram
    participant C1 as "Client 1 (Old Leader)"
    participant LS as "Lock Service (Monotonic Counter)"
    participant ST as "Storage Server (Enforces Max Token)"
    participant C2 as "Client 2 (New Leader)"

    C1->>LS: "Acquire lock"
    LS-->>C1: "Lease + Token 33"
    Note over C1: "STW GC pause! Lease expires."
    C2->>LS: "Acquire lock"
    LS-->>C2: "Lease + Token 34"
    C2->>ST: "Write (Token 34)"
    ST-->>C2: "OK (max_token = 34)"
    C1->>ST: "Write (Token 33)"
    ST-->>C1: "REJECTED (33 < 34)!"
```

*Explanation:* The lock service issues a strictly increasing **fencing token** (e.g., ZooKeeper `zxid` or `cversion`) with every lease. Crucially, the **storage server itself** must track the highest seen token and reject stale writes — turning a timing race into a deterministic safety check (`Book pp. 301–302 | PDF pp. 323–324`). Fencing tokens do *not* stop malicious clients that forge tokens.

---

## 6. Byzantine Faults (`Book pp. 305–307 | PDF pp. 327–329`)

- A **Byzantine fault** occurs when nodes behave arbitrarily or maliciously (lying, sending conflicting messages to different peers).
- **Byzantine Fault Tolerance (BFT)** requires a **`> 2/3` supermajority** — typically **`3f + 1`** nodes to tolerate `f` malicious nodes (4 nodes for 1 fault) (`Book p. 305 | PDF p. 327`).
- **When needed:** Aerospace/safety-critical hardware (cosmic rays) and permissionless P2P networks / blockchains (e.g., Bitcoin).
- **Why rare in single-org datacenters:** All nodes run the same software (a bug hits every node simultaneously, defeating `3f+1`!). Defend instead with authentication, TLS, input validation, strict protocol size limits, app-level checksums, and multi-NTP outlier rejection.

---

## 7. System Models, Safety & Liveness (`Book pp. 307–310 | PDF pp. 329–332`)

| Axis | Option 1 (Strongest / Ideal) | Option 2 (Realistic Default ★) | Option 3 (Weakest / Worst-Case) |
| :--- | :--- | :--- | :--- |
| **Timing assumptions** | **Synchronous** (bounded delay, pause, drift) | **Partially synchronous** (behaves mostly well, occasional unbounded spikes) | **Asynchronous** (no bounds, no clocks at all) |
| **Node fault assumptions** | **Crash-stop** (dead node never returns) | **Crash-recovery** (crashes & restarts with durable disk state) | **Byzantine** (arbitrary/lying behavior) |

- **Safety vs. Liveness:**
  - **Safety** = *"Nothing bad ever happens."* If violated, there is a discrete moment and permanent damage (e.g., two clients holding the same lock). **Must ALWAYS hold**, even during outages or partitions.
  - **Liveness** = *"Something good eventually happens."* May stall temporarily until a majority is reachable and the network heals (e.g., eventually returning a response).
- **Model vs. Reality:** Hardware amnesia, wiped disks, and firmware bugs can violate crash-recovery assumptions. Prove correctness in a formal model, then **fault-inject in practice** (`Book p. 310 | PDF p. 332`).

---

## 8. Key Theoretical Results (`Book pp. 324–375 | PDF pp. 346–397`)

| Theorem / Result | Precise Statement | Practical Implication | Citation |
| :--- | :--- | :--- | :--- |
| **CAP Theorem** (Brewer / Gilbert–Lynch) | Choose **Linearizable (C)** OR **Available (A)** when a **Partition (P)** occurs (*NOT* "pick 2 of 3"!) | Very narrow scope: ignores latency delays & weaker consistency models (e.g., causal) | `Book pp. 336–337 \| PDF pp. 358–359` |
| **Attiya & Welch Bound** | Latency of linearizable reads/writes ≥ network delay uncertainty | Even without partitions, **performance** is the main reason DBs drop linearizability | `Book p. 338 \| PDF p. 360` |
| **Causal Consistency Optimality** | Strongest consistency model that stays **available under partitions** and **doesn't slow down due to network delay** | Sweet spot for geo-distributed, offline-capable apps | `Book p. 341 \| PDF p. 363` |
| **FLP Impossibility** (Fischer–Lynch–Paterson) | No deterministic algorithm guarantees consensus in a pure **asynchronous crash-stop** model | Bypassed in practice via **partial synchrony (timeouts)** or randomization | `Book p. 353 \| PDF p. 375` |
| **Primitive Equivalence** | Linearizable **CAS** ⇔ **Total Order Broadcast** ⇔ **Consensus** | Plain R/W register is strictly easier; consensus is required for locks, leaders & uniqueness | `Book pp. 350–352 \| PDF pp. 372–374` |
| **Nonblocking Atomic Commit** | Impossible without a **perfect failure detector** | 3PC breaks atomicity under unbounded delays or pauses | `Book p. 359 \| PDF p. 381` |

### Related Synthesis Links
- Deep dive into consistency levels, Lamport clocks, 2PC, and Raft/Paxos/Zab: [05-Transactions-and-Consistency-Reference.md](05-Transactions-and-Consistency-Reference.md)
- Failure-mode diagrams (indistinguishable silence, fencing tokens): [08-Most-Important-Diagrams.md](08-Most-Important-Diagrams.md)
