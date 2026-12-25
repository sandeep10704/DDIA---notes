# 07 — Revision Notes (High-Yield Cheat Sheet)

**Source Reference:** *DDIA Chapter 8 — The Trouble with Distributed Systems (Book pp. 273–320 | PDF pp. 295–342)*

---

## 1. The One-Minute Summary

- **Single computer:** Idealized, deterministic; hardware faults usually cause **total failure** (panic/BSOD) so bad data isn't returned silently (*p. 274 | PDF p. 296*).
- **Distributed system:** **Partial failures** are **nondeterministic**; you often cannot know whether an operation succeeded (*pp. 274–275 | PDF pp. 296–297*).
- **Three core troubles:** (1) **Unreliable networks**, (2) **Unreliable clocks**, (3) **Process pauses** (*p. 310 | PDF p. 332*).
- **Three core defenses:** (1) **Majority quorums**, (2) **Fencing tokens** (enforced by server), (3) **Explicit system models** separating **safety** from **liveness**.
- **Golden rule:** If you can solve it on a **single machine**, do so (*p. 311 | PDF p. 333*).

---

## 2. Quick-Recall Numbers & Facts

| Fact / Metric | Value | Source |
|---|---|---|
| Medium-sized DC network fault rate | ~**12 faults/month** (half single host, half full rack) | *p. 279 \| PDF p. 301* |
| Switch upgrade packet delay | > **1 minute** | *p. 279 \| PDF p. 301* |
| ISDN circuit-switched guarantee | **4,000 frames/sec**, **16 bits every 250 μs** | *p. 284 \| PDF p. 306* |
| NTP monotonic slew cap | ≤ **0.05%** rate adjustment (never jumps) | *p. 289 \| PDF p. 311* |
| Google worst-case quartz drift | **200 ppm** → **6 ms** / 30 s, **17 s** / day | *p. 289 \| PDF p. 311* |
| Public internet NTP error | Min **35 ms**, spikes ~**1 s** | *p. 290 \| PDF p. 312* |
| MiFID II HFT clock sync target | **100 μs** of UTC (via GPS + PTP) | *p. 290 \| PDF p. 312* |
| Google Spanner TrueTime uncertainty | ~**7 ms** (GPS + atomic caesium clocks in every DC) | *p. 295 \| PDF p. 317* |
| Majority quorum formula | `⌊n/2⌋ + 1` → tolerates **`f`** faults with **`2f + 1`** nodes | *p. 301 \| PDF p. 323* |
| BFT supermajority | **`> 2/3`** → typically **`3f + 1`** nodes (4 for 1 fault) | *p. 305 \| PDF p. 327* |

---

## 3. Section-by-Section Flashcards

### A. Faults & Partial Failures (*pp. 273–277 | PDF pp. 295–299*)
- **HPC/Supercomputing:** Checkpointing → halt whole cluster on 1 fault → repair → restart.
- **Cloud/Internet:** Online, commodity HW, Clos IP/Ethernet, thousands of nodes (always something broken), rolling upgrades, geo-distributed → must tolerate partial failures in software.
- **Reliable from unreliable:** ECC over radio; TCP over IP. Limits remain (noise overwhelms ECC; TCP adds delay).

### B. Unreliable Networks (*pp. 277–287 | PDF pp. 299–309*)
- **6 failure scenarios (Fig 8-1):** Request lost, request delayed, node crashed, node paused, response lost, response delayed.
- **Indistinguishable:** Request lost ≡ node down ≡ response lost.
- **TCP ACK ≠ done:** Only proves OS socket received bytes; need **app-level response**.
- **Explicit hints (not guaranteed):** TCP `RST`/`FIN`, crash-notify script (HBase), switch mgmt API, ICMP Unreachable.
- **Network partition = netsplit:** DDIA calls it *network fault* to avoid confusion with sharding (*Ch. 6*).
- **4 queueing layers:** Switch queue (Fig 8-2) → OS CPU queue → Hypervisor VM pause → TCP flow control/backpressure.
- **TCP vs. UDP:** UDP skips retransmission/flow control → lower delay variance for VoIP/video (late data worthless).
- **Timeouts:** Too short → duplicates + cascading failure. Too long → slow recovery. Use **adaptive timeouts** / **Phi Accrual** (Akka, Cassandra).
- **Circuit vs. Packet:** Static reservation (bounded delay, low utilization) vs. dynamic sharing (bursty-friendly, high utilization, unbounded queueing) — **economic trade-off, not physics**.

### C. Unreliable Clocks (*pp. 287–295 | PDF pp. 309–317*)
- **Time-of-day (`CLOCK_REALTIME`, `currentTimeMillis`):** Wall clock; NTP can **jump backward/forward**; BAD for durations.
- **Monotonic (`CLOCK_MONOTONIC`, `nanoTime`):** Always forward; slews ≤ 0.05%; GOOD for durations on **1 node only**; meaningless across nodes.
- **8 NTP/clock failures:** Drift, jumps, firewalls, RTT delay, bad servers, leap seconds (59/61 s; smearing varies), VM virtual clock jumps, untrusted user devices.
- **LWW danger (Fig 8-3):** < 3 ms skew silently drops causally newer write (Cassandra, Riak). Fix with **logical clocks / version vectors** or **TrueTime + commit wait**.
- **TrueTime (Spanner):** Returns `[earliest, latest]`; if `A_latest < B_earliest`, `B` definitely after `A`; waits out uncertainty before committing. Note: Snowflake IDs do *not* guarantee cross-node causality.

### D. Process Pauses (*pp. 295–299 | PDF pp. 317–321*)
- **7 pause causes:** STW GC, VM live migration, device sleep, OS context switch/CPU steal, sync disk I/O (incl. lazy classloading, EBS), swapping/paging, `SIGSTOP`.
- **Hard real-time:** RTOS + WCET + bounded alloc; costly & lower throughput; impractical for typical DB servers. Web "real-time" ≠ embedded real-time.
- **GC mitigation:** Warn app → drain traffic → run GC; or GC young gen only + periodic rolling restart.

### E. Knowledge, Truth, and Lies (*pp. 300–310 | PDF pp. 322–332*)
- **Truth = majority quorum (`> n/2`):** Only one majority exists at any time.
- **Leases fail (Fig 8-4, HBase bug):** Check `lease.isValid()` → STW GC → lease expires → new client writes → old client wakes up & corrupts file.
- **Fencing tokens (Fig 8-5):** Lock server returns monotonic token (e.g., ZooKeeper `zxid`, `cversion`); **storage server MUST reject older tokens**. Doesn't stop malicious clients.
- **Byzantine faults:** Arbitrary/lying nodes (`3f+1` BFT). Used in aerospace & P2P/blockchains (Bitcoin). Rare in single-org DCs (same code = same bug/exploit). Use auth/TLS/input validation instead.
- **Weak forms of lying:** App-level checksums, strict protocol parsing/size limits, multi-NTP outlier rejection.
- **System models:**
  - *Timing:* Synchronous | **Partially synchronous** ★ | Asynchronous
  - *Faults:* Crash-stop | **Crash-recovery** ★ | Byzantine
- **Safety vs. Liveness:**
  - *Safety:* "Nothing bad happens" — exact violation moment, permanent; **MUST ALWAYS hold**.
  - *Liveness:* "Something good *eventually* happens" — may require majority alive & network healing.
- **Model vs. Reality:** Disk amnesia, wiped files, firmware bugs break crash-recovery. Prove in model + fault-inject in practice.

---

## 4. Memorable Mnemonics

- **"N-C-P"** — The 3 Troubles: **N**etworks, **C**locks, **P**auses.
- **"L-D-C-P-R-D"** — Fig 8-1 Request Outcomes: **L**ost, **D**elayed, **C**rashed, **P**aused, **R**esponse lost, Response **D**elayed.
- **"M-D / T-P"** — **M**onotonic for **D**urations; **T**ime-of-day for **P**oints in time.
- **"S-A / L-E"** — **S**afety **A**lways holds; **L**iveness **E**ventually holds.
- **"2f+1 / 3f+1"** — Crash majority = `2f + 1`; Byzantine supermajority = `3f + 1`.

---

## 5. Pre-Interview Checklist

- [ ] Can draw Figure 8-1 (indistinguishable silence) and Figure 8-5 (fencing tokens) from memory.
- [ ] Can explain why `System.currentTimeMillis()` breaks timeouts and why LWW drops sequential writes.
- [ ] Can compare TrueTime confidence intervals vs. Snowflake vs. Lamport/version vectors.
- [ ] Can list 5+ causes of unexpected process pauses and explain why checking `lease.isValid()` fails.
- [ ] Can state the realistic system model (**partially synchronous + crash-recovery**).
- [ ] Can distinguish safety vs. liveness using fencing tokens as the concrete example.
- [ ] Can articulate why BFT is usually unnecessary inside a single-org datacenter.
- [ ] Remember the final rule: *don't distribute if a single machine suffices!*

---

*Previous:* [06-Interview-Questions.md](./06-Interview-Questions.md) | *Back to:* [README.md](./README.md)
