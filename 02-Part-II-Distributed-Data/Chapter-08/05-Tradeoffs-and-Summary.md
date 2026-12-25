# 05 — Trade-offs and Summary

**Source Reference:** *Book pp. 273–312 | PDF pp. 295–334*

This file consolidates every major trade-off, comparison matrix, and architectural synthesis from Chapter 8 into quick-reference tables.

---

## 1. Timing Models Comparison

*(Book pp. 306–307 | PDF pp. 328–329)*

| Timing Model | Network Delay | Process Pauses | Clock Error | Realism | Algorithmic Impact |
|---|---|---|---|---|---|
| **Synchronous** | Strictly bounded | Strictly bounded | Strictly bounded (*not zero, just bounded*, *ref. [88]*) | **Unrealistic** for commodity DCs / internet | Easy to design algorithms; breaks if bound ever violated |
| **Partially Synchronous** | Bounded *most* of the time; occasionally unbounded | Bounded *most* of the time; occasionally unbounded | Bounded *most* of the time; occasionally unbounded | **Most realistic** model for real distributed systems | Practical algorithms (Raft, Paxos, PBFT); safety always holds, liveness holds when sync resumes |
| **Asynchronous** | **No bound** | **No bound** | **No clocks** (cannot even use timeouts!) | Overly pessimistic for some cases, safest mathematically | Extremely restrictive; some problems impossible (e.g., FLP, *Ch. 9*) |

---

## 2. Node Fault Models Comparison

*(Book pp. 304–308 | PDF pp. 326–330)*

| Fault Model | Allowed Node Behavior | Stable Storage | Typical Quorum Size (tolerate `f` faults) | Where Used |
|---|---|---|---|---|
| **Crash-stop** | Crashes permanently; never restarts | N/A (node never returns) | `2f + 1` (simple majority) | Simplest theoretical model |
| **Crash-recovery** | Crashes and restarts later | Disk survives; in-memory state lost | `2f + 1` (simple majority) | **Most real-world databases** (paired with partial synchrony) |
| **Byzantine (arbitrary)** | Anything—can send arbitrary, conflicting, or maliciously crafted messages | May be corrupted or lied about | `3f + 1` (`> 2/3` supermajority) | Aerospace (radiation), blockchains / P2P (no central authority) |

> **Default practical assumption for enterprise/cloud databases:** **Partially synchronous + crash-recovery** (*Book p. 308 | PDF p. 330*). Note that real hardware can still violate "stable storage survives crashes" (disk corruption, firmware bugs, accidental wipes—*Book p. 309 | PDF p. 331*).

---

## 3. Clock Types Comparison

*(Book pp. 288–295 | PDF pp. 310–317)*

| Aspect | Time-of-Day Clock (Wall Clock) | Monotonic Clock | Logical Clock | TrueTime (Confidence Interval) |
|---|---|---|---|---|
| **What It Measures** | Calendar time since Unix epoch | Elapsed time on a single node | Causal / relative event order (counters) | Physical UTC as `[earliest, latest]` |
| **Examples** | `CLOCK_REALTIME`, `System.currentTimeMillis()` | `CLOCK_MONOTONIC`, `System.nanoTime()` | Lamport timestamps, version vectors | Google Spanner TrueTime API |
| **Can Jump Backward?** | **Yes** (NTP forced reset) | **No** (NTP only slews ≤ 0.05%) | **No** (strictly increments) | Uncertainty interval shrinks/grows, never lies |
| **Safe Across Nodes?** | Only within sync error (ms–s) | **Never** | **Yes** (core purpose) | **Yes** (if intervals don't overlap) |
| **Primary Use Case** | Human-readable dates, logs, expiry | Timeouts, latency percentiles, TTL timers | Ordering events, conflict detection | Global snapshot isolation (with commit wait) |
| **Cost / Infrastructure** | Commodity quartz + NTP | Built-in CPU/OS timer | Pure software | GPS + atomic (caesium) clocks in every DC (~7 ms uncertainty) |

---

## 4. Circuit Switching vs. Packet Switching

*(Book pp. 284–287 | PDF pp. 306–309)*

| Dimension | Circuit Switching (e.g., Landline ISDN) | Packet Switching (Ethernet / IP) |
|---|---|---|
| **Network Class** | Synchronous | Asynchronous |
| **Bandwidth Allocation** | Static reservation along entire route | Dynamic sharing on every hop |
| **Queueing** | None (guaranteed slot per frame) | Common (switch, OS, VM, TCP flow control) |
| **Latency** | **Strictly bounded** | **Unbounded / variable** |
| **Idle Resource Utilization** | Poor (reserved capacity wasted during silence) | **High** (idle capacity immediately reused) |
| **Bursty Traffic** | Awkward (hard to pick fixed rate) | **Excellent** (absorbs bursts opportunistically) |
| **Cost per Byte** | High | **Low** |
| **Example** | Fixed-line telephone (16 bits every 250 μs) | Web, APIs, cloud datacenters, email |

---

## 5. Safety vs. Liveness Properties

*(Book pp. 308–309 | PDF pp. 330–331)*

| Dimension | Safety | Liveness |
|---|---|---|
| **Intuition** | *"Nothing bad happens"* | *"Something good eventually happens"* |
| **Tell-tale Keyword** | Always / Never / Unique / Monotonic | **"Eventually"** |
| **Violation Signature** | Can point to an **exact moment** when it broke; irreversible | Cannot point to a violation moment; still hope in the future |
| **Requirement Under Faults** | **Must ALWAYS hold** in all scenarios of the system model (even if all nodes crash) | **May include caveats** (e.g., requires majority alive and network eventually recovering) |
| **Fencing Token Example** | Uniqueness & monotonic sequence | Availability (non-crashing node eventually gets a token) |
| **Consistency Example** | No lost committed writes, no split-brain corruption | Eventual consistency (*ref. [89]*), leader election completes |

---

## 6. Cloud Computing vs. Supercomputing (HPC)

*(Book pp. 275–277 | PDF pp. 297–299)*

| Dimension | Supercomputing (HPC) | Cloud / Internet Services |
|---|---|---|
| **Failure Strategy** | Escalate partial → total failure (halt, repair, restart from checkpoint) | Tolerate partial failure (keep serving, route around fault) |
| **Primary Workload** | Offline batch computation | Online, low-latency, user-facing |
| **Hardware** | Expensive, specialized, high reliability | Commodity hardware, high failure rate at scale |
| **Networking** | Specialized mesh/torus topologies | IP/Ethernet in Clos topologies |
| **Topology** | Co-located in one room | Geo-distributed across regions |

---

## 7. Failure Modes & Defense Strategies Matrix

| Threat | What Breaks | Naive (Broken) Approach | Effective Defense (*DDIA Ch. 8*) |
|---|---|---|---|
| **Packet loss / slow node / lost reply** | Caller can't tell whether write succeeded | Assume failure & blindly re-run non-idempotent op | Timeouts + retries + app-level response + idempotency (*Ch. 8 pp. 278–281*) |
| **Flapping / premature timeouts** | Cascading failure & duplicate work | Tiny hard-coded timeout | Measure RTTs; **Phi Accrual** / adaptive failure detector (*p. 284*) |
| **Clock skew (NTP drift/jumps)** | LWW silently drops causally newer writes | Trust wall-clock timestamps for ordering | Logical clocks / version vectors; or TrueTime + commit wait; monitor clock offsets (*pp. 291–295*) |
| **Elapsed time miscalculation** | Negative durations or premature TTL expiry | `System.currentTimeMillis()` | **Monotonic clock** (`CLOCK_MONOTONIC`, `System.nanoTime()`) (*pp. 288–289*) |
| **Process pauses (GC, VM, I/O, `SIGSTOP`)** | Client acts on expired distributed lock/lease | Check `lease.isValid()` locally before writing | **Fencing tokens** monotonically issued by lock service & **checked by storage server** (*pp. 295–304*) |
| **Split brain / lone-node delusion** | Node thinks it's healthy & still leader | Trust local self-assessment or single peer | **Majority quorum** (`> n/2` votes) (*pp. 300–301*) |
| **Weak lying (bit flips, bugs, bad inputs)** | Silent data corruption or DoS | Rely solely on TCP/UDP checksums | App-level checksums, strict protocol parsing/size limits, multi-NTP outlier rejection (*p. 306*) |
| **Malicious / arbitrary nodes** | Fake messages & fake fencing tokens | Standard crash-recovery consensus | BFT (`3f+1`, untrusted P2P) or auth/encryption/input validation (centralized web apps) (*pp. 304–306*) |
| **Theory vs. reality gaps** | Node loses durable disk state ("amnesia") | Blindly trust formal proof assumptions | Fault-injection testing (Chaos Monkey) + fail loudly on impossible states (*pp. 280, 309–310*) |

---

## 8. Chapter 8 Big-Picture Synthesis

```mermaid
flowchart TD
    Root["Why Distributed Systems Are Hard\n(Book pp. 310-312)"]
    T1["Unreliable Networks\n(drops, queues, asymmetric faults)"]
    T2["Unreliable Clocks\n(drift, jumps, leap seconds, VM stalls)"]
    T3["Process Pauses\n(GC, VM migration, paging, SIGSTOP)"]
    T4["No Shared Memory /\nNo Global Knowledge"]

    D1["Quorums (> n/2 majority)"]
    D2["Fencing Tokens\n(checked by server)"]
    D3["Logical Clocks or\nTrueTime + Commit Wait"]
    D4["Explicit System Model\n(Partial Sync + Crash-Recovery)"]
    D5["Safety Always /\nLiveness Eventually"]

    Root --> T1
    Root --> T2
    Root --> T3
    T1 --> T4
    T2 --> T4
    T3 --> T4

    T4 --> D1
    T4 --> D2
    T4 --> D3
    T4 --> D4
    D4 --> D5
```

*Diagram explanation:* Chapter 8 synthesizes why distributed systems behave nothing like single-machine programs: unreliable networks, unreliable clocks, and arbitrary process pauses remove shared knowledge and exact time. Engineers regain correctness using quorums, server-checked fencing tokens, logical clocks (or TrueTime), explicit system models, and clear separation of safety vs. liveness.

### Golden Engineering Principle from Chapter 8 (*Book p. 311 | PDF p. 333*)

> **If you can solve a problem on a single machine, do so.** Modern single machines are remarkably capable (*ref. [95]*). Distribute only when you genuinely need scalability beyond one machine, fault tolerance across machines, or low geographic latency.

---

*Previous:* [04-Knowledge-Truth-and-Lies.md](./04-Knowledge-Truth-and-Lies.md) | *Next:* [06-Interview-Questions.md](./06-Interview-Questions.md)
