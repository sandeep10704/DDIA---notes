# 03 — Unreliable Clocks

**Source Reference:** *Book pp. 287–299 | PDF pp. 309–321*

---

## Table of Contents

1. [Why Time Is Hard in Distributed Systems](#1-why-time-is-hard-in-distributed-systems)
2. [Monotonic Clocks vs. Time-of-Day Clocks](#2-monotonic-clocks-vs-time-of-day-clocks)
3. [NTP, Clock Synchronization, and Eight Ways Clocks Go Wrong](#3-ntp-clock-synchronization-and-eight-ways-clocks-go-wrong)
4. [Relying on Synchronized Clocks: The Danger of LWW](#4-relying-on-synchronized-clocks-the-danger-of-lww)
5. [Clock Readings Have a Confidence Interval](#5-clock-readings-have-a-confidence-interval)
6. [Synchronized Clocks for Global Snapshots (TrueTime & Spanner)](#6-synchronized-clocks-for-global-snapshots-truetime--spanner)
7. [Process Pauses](#7-process-pauses)
8. [Real-Time Systems vs. Server-Side Data Systems](#8-real-time-systems-vs-server-side-data-systems)
9. [Limiting the Impact of Garbage Collection](#9-limiting-the-impact-of-garbage-collection)
10. [Key Takeaways](#10-key-takeaways)

---

## 1. Why Time Is Hard in Distributed Systems

Applications rely on clocks for two fundamentally different kinds of questions (*Book p. 287 | PDF p. 309*):
- **Durations (elapsed time):** Did a request time out? What is the p99 response time? How many queries/second in the last 5 minutes? How long did a user stay on the site?
- **Points in time (timestamps):** When was this article published? When should a reminder email fire? When does a cache entry expire? What timestamp goes in this log line?

In a distributed system, network communication is **non-instantaneous and variable**. A message is always received *after* it was sent, but you never know *by how much*—making it very hard to establish the global order of events across machines (*Book pp. 287–288 | PDF pp. 309–310*).

Each computer contains an imperfect **quartz crystal oscillator** that drifts slightly over time. The standard way to align them is **NTP (Network Time Protocol)** (*ref. [37]*), which adjusts computer clocks using servers backed by higher-accuracy sources such as GPS receivers.

---

## 2. Monotonic Clocks vs. Time-of-Day Clocks

Modern computers expose **two completely different types of clocks** (*Book pp. 288–289 | PDF pp. 310–311*). Mixing them up causes subtle bugs.

| Property | Time-of-Day Clock (Wall Clock) | Monotonic Clock |
|---|---|---|
| **Purpose** | Current calendar date & time (points in time) | Measuring **durations** (timeouts, latencies) |
| **APIs** | Linux `clock_gettime(CLOCK_REALTIME)` (*fn. v: "real-time" ≠ RTOS*), Java `System.currentTimeMillis()` | Linux `clock_gettime(CLOCK_MONOTONIC)`, Java `System.nanoTime()` |
| **Epoch / Reference** | Seconds/ms since `1970-01-01 00:00:00 UTC` (Gregorian, ignoring leap seconds) | Arbitrary (e.g., nanoseconds since boot); **meaningless absolute value** |
| **NTP Behavior** | Synchronized via NTP; **can jump backward or forward** on reset | NTP may **slew** rate (speed up/slow down by up to **0.05%** by default); **never jumps** |
| **Cross-Machine Comparison** | Roughly comparable (subject to sync error!) | **Impossible**—each machine has its own origin |
| **Resolution** | Historically coarse (10 ms on older Windows, *ref. [39]*); finer on modern OSes | Typically microseconds or finer |
| **Good for Elapsed Time?** | **NO**—a backward jump yields negative duration (*ref. [38]*) | **YES** (within one node) |

> **Hardware caveat on monotonic clocks:** On multi-socket servers, separate CPUs may have separate timers. The OS attempts to compensate and preserve monotonicity across threads migrated between CPUs, so treat absolute monotonicity with a pinch of salt (*Book p. 289 | PDF p. 311*, ref. [40]).

---

## 3. NTP, Clock Synchronization, and Eight Ways Clocks Go Wrong

Even when NTP is configured, computer clocks are surprisingly inaccurate (*Book pp. 289–290 | PDF pp. 311–312*):

1. **Clock drift (temperature-dependent):** Quartz oscillators run faster or slower depending on temperature. Google assumes a worst-case drift of **200 ppm** (parts per million) (*ref. [41]*):
   - Resynced every **30 seconds** → up to **6 ms** drift
   - Resynced once per **day** → up to **17 seconds** drift
2. **Forced clock jumps:** If a clock drifts too far from its NTP server, NTP may either refuse to synchronize or forcibly reset the clock—jumping backward or forward instantaneously (*ref. [37]*).
3. **Firewalled-off NTP:** A firewall rule can silently block NTP traffic, leaving the drift unnoticed.
4. **Network delay bounds NTP accuracy:** Over the public internet, an experiment measured a minimum **35 ms error** (*ref. [42]*), with occasional spikes around **1 second**; large delays can cause the NTP client to give up.
5. **Misconfigured NTP servers:** Some public NTP servers have been wrong by hours (*refs. [43, 44]*). NTP queries multiple servers and rejects outliers, but betting data correctness on external servers remains risky.
6. **Leap seconds:** Occasionally a minute has **59 or 61 seconds**, crashing many large production systems (*refs. [38, 46]*). Mitigation: **leap second smearing**—spreading the extra second gradually across a full day (*refs. [47, 48]*), though different NTP servers smear differently (*ref. [49]*).
7. **Virtualized hardware clocks:** In VMs (*ref. [50]*), the clock is virtualized. When a VM is paused for tens of milliseconds by the hypervisor, the guest OS wakes up and observes its clock **suddenly jumping forward** (*ref. [26]*).
8. **Untrusted client devices:** On mobile phones or embedded devices, users can manually change date/time (e.g., cheating in mobile games by setting the clock ahead).

> **High accuracy IS achievable—at a price:** Europe's **MiFID II** financial regulation draft requires high-frequency trading funds to synchronize clocks within **100 microseconds of UTC** (*ref. [51]*), achievable using **GPS receivers + PTP (Precision Time Protocol)** (*ref. [52]*) plus continuous monitoring (*Book p. 290 | PDF p. 312*).

---

## 4. Relying on Synchronized Clocks: The Danger of LWW

Unlike broken hardware that crashes loudly, broken clocks produce **silent, subtle data loss** (*Book p. 291 | PDF p. 313*, refs. [53, 54]). Any system relying on synchronized clocks **must monitor clock offsets** across every machine and remove badly drifting nodes from the cluster.

### Timestamps for Ordering Events (Figure 8-3)

```mermaid
sequenceDiagram
    participant CA as Client A
    participant N1 as Node 1 (fast clock)
    participant N2 as Node 2
    participant N3 as Node 3 (slow clock)
    participant CB as Client B

    CA->>N1: set x = 1
    N1-->>CA: ok (ts = 42.004)
    N1->>N3: replicate (x = 1, ts = 42.004)
    N1->>N2: replicate (x = 1, ts = 42.004)

    Note over N3: Receives x = 1, then Client B increments x!
    CB->>N3: increment x += 1 (so x = 2)
    N3-->>CB: ok (ts = 42.003)
    N3->>N2: replicate (x = 2, ts = 42.003)

    Note over N2: LWW compares 42.004 > 42.003 -> DROPS x = 2!
```

*Diagram explanation:* Based on **Figure 8-3** (*Book p. 292 | PDF p. 314*). Even with excellent clock sync (< 3 ms skew between Node 1 and Node 3), Client B's **causally later** write (`x = 2`, timestamp `42.003`) receives an *earlier* timestamp than Client A's write (`x = 1`, timestamp `42.004`). When Node 2 applies **Last Write Wins (LWW)**, it picks `x = 1` and **silently discards Client B's increment**.

### Why Last Write Wins (LWW) Is Dangerous
LWW is widely used in multi-leader and leaderless databases such as **Cassandra** (*ref. [53]*) and **Riak** (*ref. [54]*; see *Book p. 186*). Generating timestamps on clients does not solve the underlying problem (*Book pp. 292–293 | PDF pp. 314–315*):

1. **Silent write loss:** A node with a lagging clock cannot overwrite values written by a node with a fast clock until the clock skew elapses (*refs. [54, 55]*).
2. **Cannot distinguish sequential vs. concurrent writes:** In Figure 8-3, `x = 2` was causally after `x = 1`, yet timestamps make them indistinguishable from concurrent writes. True causality requires tracking mechanisms like **version vectors** (*Ch. 5, Book p. 184*).
3. **Timestamp collisions:** When two writes share the exact same timestamp, tiebreakers (e.g., a large random number) can arbitrarily drop the causally later write (*ref. [53]*).

> **Safer alternative — Logical clocks:** Physical clocks (time-of-day and monotonic) measure elapsed seconds. **Logical clocks** (*refs. [56, 57]*) are incrementing counters designed specifically to capture *relative ordering* of events without relying on quartz oscillators (covered in *Ch. 9, "Ordering Guarantees", Book p. 339*).

### Additional Implementation Example — Not in Book: LWW Silent Data Loss Demo (Python)

```python
# Additional implementation example — not in book
# Demonstrates how a 2 ms clock skew silently drops a causally later write under LWW.

class Node:
    def __init__(self, name: str, clock_offset_ms: float):
        self.name = name
        self.clock_offset_ms = clock_offset_ms
        self.data = {}  # key -> (value, timestamp_ms)

    def write(self, key: str, value, true_time_ms: float):
        ts = true_time_ms + self.clock_offset_ms
        self.apply(key, value, ts)
        return (key, value, ts)

    def apply(self, key: str, value, ts: float):
        current = self.data.get(key)
        if current is None or ts > current[1]:
            self.data[key] = (value, ts)
        # Else: silently dropped!

n1 = Node("Node 1", clock_offset_ms=+2.0)   # 2 ms fast
n3 = Node("Node 3", clock_offset_ms=-1.0)   # 1 ms slow
n2 = Node("Node 2", clock_offset_ms=0.0)

msg_a = n1.write("x", 1, true_time_ms=42002.0)  # ts = 42004.0
msg_b = n3.write("x", 2, true_time_ms=42004.0)  # causally 2 ms later, ts = 42003.0

n2.apply(*msg_a)
n2.apply(*msg_b)

print("Node 2 final value:", n2.data["x"])
# Output: Node 2 final value: (1, 42004.0)  --> Client B's x=2 silently lost!
```

---

## 5. Clock Readings Have a Confidence Interval

A clock with microsecond or nanosecond **resolution** does *not* have microsecond **accuracy** (*Book p. 293 | PDF p. 315*):
- A machine syncing to a local NTP server every minute typically has **several milliseconds** of error.
- Over the public internet, error is typically **tens of milliseconds** and can spike past **100 ms** (*ref. [57]*).

Every clock reading is therefore really a **range (confidence interval)**—for example, `[10.3 s, 10.5 s]`—rather than an exact point (*ref. [58]*). Its width combines:
- Clock drift accumulated since the last sync
- Uncertainty of the upstream NTP server itself
- Network round-trip time variability

Most operating system APIs (`clock_gettime()`) **hide this uncertainty** and return only a single number. A notable exception is **Google's TrueTime API in Spanner** (*ref. [41]*), which explicitly returns `[earliest, latest]` (*Book p. 294 | PDF p. 316*).

---

## 6. Synchronized Clocks for Global Snapshots (TrueTime & Spanner)

Snapshot isolation (*Ch. 7, Book p. 237*) requires **monotonically increasing transaction IDs** that respect causality across partitions. Generating them from a single coordinator creates a bottleneck at high throughput (*Book p. 294 | PDF p. 316*).

> **Footnote vi (*Book p. 294 | PDF p. 316*):** Distributed ID generators like **Twitter Snowflake** allocate blocks of IDs to nodes. They do *not* guarantee causal ordering across nodes because block assignment occurs on a much coarser timescale than individual database reads and writes.

**Google Spanner** (*refs. [59, 60]*) implements snapshot isolation across datacenters using **TrueTime confidence intervals** (*Book pp. 294–295 | PDF pp. 316–317*):
- Given two timestamp intervals `A = [A_earliest, A_latest]` and `B = [B_earliest, B_latest]`:
  - If **`A_latest < B_earliest`** (intervals do *not* overlap), then **B definitely happened after A**.
  - If the intervals **overlap**, the order is uncertain.
- To guarantee causal order, Spanner **deliberately waits out the duration of the confidence interval** before committing a read-write transaction (commit wait).
- To keep that wait short, Google deploys **GPS receivers or atomic (caesium) clocks** inside every datacenter, shrinking uncertainty to roughly **7 ms** (*ref. [41]*).

```mermaid
flowchart LR
    subgraph NonOverlap["Non-Overlapping (Order Certain)"]
        A1["Tx A: [100, 107] ms"] --- G1["Gap"] --- B1["Tx B: [110, 117] ms"]
    end

    subgraph Overlap["Overlapping (Order Uncertain)"]
        A2["Tx A: [100, 107] ms"] --- B2["Tx B: [104, 111] ms"]
    end

    NonOverlap --> R1["A_latest (107) < B_earliest (110)\n-> B definitely after A"]
    Overlap --> R2["Intervals overlap!\n-> Spanner waits out uncertainty before committing"]
```

*Diagram explanation:* TrueTime turns clock error from a hidden bug into an explicit interval. Spanner enforces global causal ordering by waiting until the commit timestamp uncertainty window has safely passed before making a transaction visible.

---

## 7. Process Pauses

Even if you somehow had perfectly synchronized clocks, **a single thread inside a healthy node can suddenly freeze mid-execution** (*Book pp. 295–298 | PDF pp. 317–320*).

Consider a single-leader database where the leader holds a **lease** (a lock with an expiry timeout, *ref. [63]*) to prove it is still the leader:

```java
// From DDIA, Book p. 296 | PDF p. 318 (conceptual lease loop)
while (true) {
    request = getIncomingRequest();

    // Ensure that the lease always has at least 10 seconds remaining
    if (lease.expiryTimeMillis - System.currentTimeMillis() < 10000) {
        lease = lease.renew();
    }

    if (lease.isValid()) {
        process(request);
    } else {
        // Handle expired lease
    }
}
```

This code contains **two fatal flaws** (*Book p. 296 | PDF p. 318*):
1. **Synchronized clock assumption:** `expiryTimeMillis` was issued by a remote node, yet it is compared to the local `System.currentTimeMillis()`.
2. **Assumes zero pause between check and action:** Even if `lease.isValid()` used a monotonic clock, a **15-second pause** right *after* the check lets the lease expire and a new leader take over—while the paused thread wakes up and executes `process(request)` believing it is still the leader!

### Seven Causes of Unexpected Process Pauses

| # | Cause | Details & Citation |
|---|---|---|
| **1** | **Stop-the-World (STW) GC** | Language runtimes like the JVM occasionally pause all threads for seconds or even **several minutes** (*ref. [64]*). Even "concurrent" collectors like HotSpot CMS must stop the world briefly (*ref. [65]*). |
| **2** | **VM Suspension & Live Migration** | Cloud hypervisors suspend VMs, copy memory, and resume on another host; pause length depends on memory write rate (*ref. [67]*). |
| **3** | **End-User Device Suspension** | Closing a laptop lid or sleeping a phone halts execution arbitrarily. |
| **4** | **OS Context Switch / Hypervisor Steal Time** | A busy CPU run queue or another VM running on the same physical core preempts the thread. |
| **5** | **Synchronous Disk I/O** | Blocking reads (even unexpected ones like Java classloader lazy loading, *ref. [68]*); I/O and GC can compound each other (*ref. [69]*). Network-attached block storage like **Amazon EBS** adds network latency variance (*ref. [29]*). |
| **6** | **OS Swapping / Paging** | Page faults fetch memory from disk; severe pressure causes **thrashing**. Many servers disable swap so the OOM killer terminates the process instead of stalling it. |
| **7** | **`SIGSTOP` Signal** | Pressing `Ctrl+Z` in a shell or an accidental ops command freezes the process until `SIGCONT` arrives. |

> **Why single-machine concurrency primitives don't help:** On a single machine, mutexes, semaphores, and atomic instructions protect shared memory. In a distributed system, nodes share no memory and can only communicate over an unreliable network (*Book pp. 297–298 | PDF pp. 319–320*).

---

## 8. Real-Time Systems vs. Server-Side Data Systems

*(Book pp. 298–299 | PDF pp. 320–321)*

**Hard real-time systems**—aircraft flight controls, rockets, industrial robots, automotive airbags—*must* meet strict response deadlines or the entire system fails catastrophically.

> **Sidebar — Is "real-time" really real?** (*Book p. 298 | PDF p. 320*): In **embedded systems**, *real-time* means mathematically guaranteed response deadlines. On the **web**, *real-time* usually just means pushing data to browsers/streams quickly (*Ch. 11*), with no hard deadline guarantee.

Meeting hard real-time guarantees requires:
- A **Real-Time Operating System (RTOS)** with guaranteed CPU scheduling
- Documented worst-case execution times for every code path
- Severely restricted or forbidden dynamic memory allocation (real-time GCs must bound work per allocation)
- Exhaustive testing and measurement

For most server-side data systems, hard real-time is **too expensive, too restrictive, and lowers throughput** (it sacrifices resource utilization for predictable latency—the same trade-off from *Book p. 286 | PDF p. 308*).

---

## 9. Limiting the Impact of Garbage Collection

Although server software cannot eliminate pauses entirely, practical techniques shrink their blast radius (*Book p. 299 | PDF p. 321*):

1. **Treat GC as a brief planned outage:** If the runtime warns the application before a GC cycle, the node can stop accepting new requests, drain in-flight requests, and perform GC offline—sharply reducing client tail latency (*refs. [70, 71]*; common in high-frequency trading, *ref. [72]*).
2. **Short-lived GC + periodic restart:** Use GC only for short-lived objects (young generation). Before long-lived objects accumulate enough to trigger a full STW GC, drain traffic and gracefully restart the process—just like a rolling upgrade (*refs. [65, 73]*).

---

## 10. Key Takeaways

1. **Two clocks, two jobs:** Use **monotonic clocks** for durations on one machine; use **time-of-day clocks** for timestamps—never assume they won't jump (*Book pp. 288–289 | PDF pp. 310–311*).
2. **NTP is imperfect:** Drift (up to 200 ppm), jumps, firewalls, network RTT, bad servers, leap seconds, and VM pauses all corrupt wall-clock accuracy (*Book pp. 289–290 | PDF pp. 311–312*).
3. **LWW silently drops data:** Clock skew of just a few milliseconds can erase causally newer writes with zero errors (*Book pp. 291–293 | PDF pp. 313–315*).
4. **Confidence intervals matter:** Every clock reading is an interval `[earliest, latest]`. Spanner's TrueTime works because it deploys atomic/GPS clocks *and* explicitly waits out the uncertainty window (*Book pp. 293–295 | PDF pp. 315–317*).
5. **Process pauses break leases:** GC pauses, VM migration, disk I/O, swapping, and `SIGSTOP` can freeze a thread right between checking a lease and acting on it (*Book pp. 295–298 | PDF pp. 317–320*).

---

*Previous:* [02-Unreliable-Networks.md](./02-Unreliable-Networks.md) | *Next:* [04-Knowledge-Truth-and-Lies.md](./04-Knowledge-Truth-and-Lies.md)
