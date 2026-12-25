# 06 — Interview Questions & Detailed Answers

**Source Reference:** *DDIA Chapter 8 (Book pp. 273–320 | PDF pp. 295–342)*

Organized into **4 tiers**:
- **10 Beginner** (Foundations & Definitions)
- **10 Intermediate** (Mechanisms & Failure Modes)
- **10 Advanced** (Formal Models, Subtle Edge Cases & Deep Internals)
- **5 Scenario-Based System Design Q&As** (Real-World Architecture)

> **Study tip:** Attempt to answer each question out loud before reading the detailed reasoning.

---

## Part 1: Beginner (10 Questions)

### B1. What is a "partial failure," and why doesn't it typically happen on a single computer?
**Answer:** A partial failure occurs when some components of a distributed system fail unpredictably while others keep running normally (*Book p. 274 | PDF p. 296*). On a single computer, engineers deliberately designed hardware fault handling to trigger a **total failure** (kernel panic or BSOD) because a complete, obvious crash is much safer and easier to reason about than silently returning corrupted results. In a distributed system, there is no single panic switch—Node A can keep talking normally to Node C while receiving ambiguous silence from Node B, producing **nondeterministic** outcomes.

### B2. Why do cloud/internet services handle failures differently from supercomputers (HPC)?
**Answer:** Supercomputers run offline batch jobs on specialized hardware and handle a single-node failure by halting the entire cluster, repairing the node, and restarting from a durable checkpoint—escalating a partial failure into a total failure (*Book pp. 275–276 | PDF pp. 297–298*). Internet services run **online, low-latency** workloads on commodity hardware across IP/Ethernet (and often multiple regions). At thousands of nodes, something is *always* broken, so stopping the cluster would mean constant downtime. Instead, internet software routes around failed nodes continuously.

### B3. When you send a request over a network and get no response, what are the distinct possible causes?
**Answer:** DDIA highlights **six** possibilities (*Book p. 278 | PDF p. 300*, Figure 8-1): (1) request lost, (2) request queued/delayed, (3) remote node crashed, (4) remote node temporarily paused (e.g., GC), (5) request processed but response lost, and (6) request processed but response delayed. From the sender's viewpoint, cases (1), (3), and (5)—request lost, node down, response lost—are **indistinguishable**.

### B4. Why isn't receiving a TCP ACK enough to know a remote server handled your request?
**Answer:** A TCP ACK only proves the bytes reached the remote machine's **operating system network stack** (*Book p. 281 | PDF p. 303*). The application process might crash before reading the socket buffer, fail during processing, or fail to flush to disk. You need an explicit **application-level response** to confirm processing succeeded.

### B5. What is the difference between a network partition and a database partition in DDIA?
**Answer:** In DDIA, a **database partition** (or *shard*, *Ch. 6*) splits a dataset across machines for scalability. A **network partition** (*netsplit*) is a fault that cuts network communication between parts of a cluster. To avoid confusion, DDIA prefers calling the failure a **network fault** (*Book p. 279 | PDF p. 301*).

### B6. What is the difference between a time-of-day clock and a monotonic clock?
**Answer:** A **time-of-day clock** (e.g., `CLOCK_REALTIME`, `System.currentTimeMillis()`) reports calendar time since the Unix epoch and is synced via NTP, so it can **jump backward or forward**—making it unsafe for measuring elapsed time (*Book pp. 288–289 | PDF pp. 310–311*). A **monotonic clock** (e.g., `CLOCK_MONOTONIC`, `System.nanoTime()`) always moves forward (NTP only slews its rate up to 0.05%) and is ideal for timeouts and durations on **one machine**, though its absolute value is meaningless and cannot be compared across two machines.

### B7. What causes clock drift, and how big can it get on commodity hardware?
**Answer:** Commodity servers use **quartz crystal oscillators** whose tick rate fluctuates with temperature (*Book p. 289 | PDF p. 311*). Google assumes up to **200 ppm** (parts per million) drift: that equals **6 ms** of drift if resynchronized every 30 seconds, or **17 seconds** if resynchronized only once per day.

### B8. What is a "stop-the-world" (STW) GC pause, and why does it matter in distributed systems?
**Answer:** Managed runtimes like the JVM occasionally freeze *all* application threads to run garbage collection—sometimes for seconds or even **several minutes** (*Book p. 296 | PDF p. 318*). From the rest of the cluster's perspective, a GC-paused node looks dead (failing heartbeat checks); when it resumes, it may not realize time passed and can act on expired locks or leadership leases.

### B9. What is a quorum, and why is it usually a majority (`> n/2`)?
**Answer:** A **quorum** is the minimum number of nodes that must vote/agree on a decision (*Book p. 301 | PDF p. 323*). Using an absolute majority (`⌊n/2⌋ + 1`) guarantees **only one majority can exist at a time**, preventing two split sides of a network fault from both electing leaders or making conflicting authoritative decisions. With `2f + 1` nodes, you tolerate `f` failures.

### B10. How do "safety" and "liveness" differ informally?
**Answer:** **Safety** means *"nothing bad happens"* (e.g., no two clients get the same fencing token). **Liveness** means *"something good eventually happens"* (e.g., a non-crashing client eventually gets a response). The keyword **"eventually"** is the classic signal for a liveness property (*Book p. 308 | PDF p. 330*).

---

## Part 2: Intermediate (10 Questions)

### I1. Can you build a reliable system out of unreliable components? Give two examples and their limits.
**Answer:** Yes—the "weakest link" adage is false (*Book p. 277 | PDF p. 299*). Examples: (1) **Error-correcting codes (ECC)** build reliable bit streams over noisy wireless channels; (2) **TCP** builds reliable, ordered streams over unreliable IP packets (via retransmission, deduplication, reordering). **Limits:** Reliability isn't unbounded—severe interference overwhelms ECC, and TCP cannot eliminate network *delay* (retransmitting actually adds latency). Layering simplifies upper-layer failure modes rather than erasing physics.

### I2. Why is setting timeouts too short often more dangerous than setting them too long?
**Answer:** Long timeouts cause slower failover and longer user waits. Overly short timeouts cause **premature failure declarations** (*Book pp. 281–282 | PDF pp. 303–304*): the system assumes a merely slow node is dead, retries operations (causing duplicate side effects like double emails), and shifts its traffic onto remaining nodes—which overload further and also time out, triggering a **cascading failure** (in the extreme, all nodes declare each other dead).

### I3. What are the four layers where queueing causes variable network delays in packet-switched networks?
**Answer:** (*Book pp. 282–283 | PDF pp. 304–305*): (1) **Network switch queues** when multiple input ports converge on one output port (Figure 8-2); (2) **OS queues** on the receiver when all CPU cores are saturated; (3) **Hypervisor/VM pauses** where the VMM buffers packets while another VM runs; (4) **TCP flow control / congestion avoidance (backpressure)** queueing bytes on the *sender* side.

### I4. When should an application choose UDP over TCP, and what trade-off does it accept?
**Answer:** Real-time audio/video apps (VoIP, videoconferencing) choose **UDP** (*Book p. 283 | PDF p. 305*). UDP disables retransmission and flow control, trading **reliability** for **lower delay variability**. Late audio frames are useless anyway—it's better to insert brief silence and let humans retry (*"Could you repeat that?"*). Note that UDP is still affected by switch queueing and OS scheduling.

### I5. How does the Phi Accrual failure detector improve upon fixed timeouts?
**Answer:** Fixed timeouts use one brittle binary threshold (`RTT > T => dead`). The **Phi Accrual failure detector** (used in **Akka** and **Cassandra**, *Book p. 284 | PDF p. 306*) continuously tracks the distribution of heartbeat arrival intervals and outputs a continuous **suspicion score (`φ`)**. During calm periods, a modest delay raises `φ` quickly; during jittery periods, the same delay produces a lower `φ`, reducing false-positive failovers.

### I6. Why don't cloud datacenters use circuit switching like traditional fixed-line telephone networks?
**Answer:** Circuit switching (e.g., ISDN: 16 bits every 250 μs) statically reserves fixed bandwidth along the entire path, giving **bounded delay with zero queueing**—but wastes capacity whenever the line is idle (*Book pp. 284–287 | PDF pp. 306–309*). Internet workloads are **bursty** (web pages, file transfers, RPCs). Packet switching uses **dynamic resource partitioning**: idle slots are instantly reused by others, delivering dramatically higher utilization and lower cost per byte at the price of variable queueing delay.

### I7. List at least five ways NTP-synchronized wall clocks go wrong in production.
**Answer:** (*Book pp. 289–290 | PDF pp. 311–312*): (1) Quartz crystal **drift** (up to 200 ppm); (2) **Forced backward/forward jumps** when drift is too large; (3) **Firewalls** silently blocking NTP; (4) **Network RTT delay** limiting sync accuracy (often 35 ms–1 s over the internet); (5) **Misconfigured NTP servers** off by hours; (6) **Leap seconds** (59- or 61-second minutes, mitigated imperfectly by smearing); (7) **VM pauses** making virtual clocks appear to jump; (8) **Untrusted client devices** changed manually by users.

### I8. Explain how Last Write Wins (LWW) silently drops causally newer writes even with < 5 ms clock skew.
**Answer:** In **Figure 8-3** (*Book p. 292 | PDF p. 314*), Client A writes `x = 1` on Node 1 (clock 2 ms fast → timestamp `42.004`). That write replicates to Node 3 (clock 1 ms slow). Client B reads `x = 1` and increments it to `x = 2` on Node 3 → timestamp `42.003`. Node 2 receives both writes and keeps the higher timestamp (`42.004`), **silently discarding `x = 2`**. LWW cannot distinguish causally sequential writes from concurrent writes.

### I9. Besides GC pauses, list four other reasons a healthy server thread can pause unexpectedly.
**Answer:** (*Book pp. 297–298 | PDF pp. 319–320*): (1) **VM live migration / suspension** by cloud hypervisors; (2) **OS context switches / hypervisor CPU steal** on busy hosts; (3) **Synchronous disk I/O** (including lazy class loading or Amazon EBS network hiccups); (4) **OS swapping/paging & thrashing** under memory pressure; (5) **`SIGSTOP`** (Ctrl-Z or accidental ops command); (6) **Laptop/device sleep** (on client devices).

### I10. Why is checking `lease.isValid()` locally before writing to storage fundamentally broken?
**Answer:** Two flaws (*Book p. 296 | PDF p. 318*): (1) Comparing a remote lease's `expiryTimeMillis` to local `System.currentTimeMillis()` assumes synchronized clocks; (2) Even with a monotonic clock, a **process pause** (GC, VM stall, I/O) can strike *between* the `lease.isValid()` check and the actual write execution. By the time the write reaches storage, the lease may have expired and been granted to another client—corrupting data (as happened in HBase, Figure 8-4).

---

## Part 3: Advanced (10 Questions)

### A1. Why does Google Spanner's TrueTime API work for global snapshots when normal NTP cannot?
**Answer:** Standard OS APIs return a single timestamp and hide uncertainty. **TrueTime** returns a **confidence interval `[earliest, latest]`** (*Book pp. 293–295 | PDF pp. 315–317*). Two transactions `A` and `B` have unambiguous causal order if and only if their intervals do **not overlap** (`A_latest < B_earliest`). Spanner **deliberately waits out the confidence interval length** before committing a read-write transaction (commit wait). This is only practical because Google deploys **GPS receivers or atomic (caesium) clocks** inside every datacenter, keeping uncertainty around **~7 ms**—whereas internet NTP has tens to hundreds of ms of error, which would make commit waits painfully slow.

### A2. Why can't Twitter Snowflake-style distributed ID generators guarantee global snapshot isolation?
**Answer:** As noted in *Book p. 294 fn. vi | PDF p. 316*, Snowflake-style generators allocate **blocks of IDs** to individual nodes. Two causally dependent transactions on different nodes could receive IDs from previously allocated blocks in the wrong order, because block allocation happens on a much coarser timescale than individual database reads and writes.

### A3. Walk through fencing tokens step by step. What happens if the storage server forgets the highest token on restart?
**Answer:** The lock service issues strictly monotonically increasing **fencing tokens** (e.g., ZooKeeper `zxid` or `cversion`). Client 1 gets token `33`, pauses in GC; lease expires; Client 2 gets token `34` and writes to storage with `34`. Storage persists `maxToken = 34`. Client 1 wakes up and writes with `33`; storage checks `33 < 34` and **rejects it** (*Book p. 303 | PDF p. 325*, Figure 8-5). **If storage forgets `maxToken` on crash/restart** (an "amnesia" violation of crash-recovery's durable-storage assumption, *Book p. 309 | PDF p. 331*), Client 1's stale token `33` would be falsely accepted! Therefore, `maxToken` **must be persisted durably** alongside the protected state.

### A4. Why are fencing tokens NOT a defense against malicious clients?
**Answer:** Fencing assumes clients are **honest but possibly delayed or buggy** (*Book p. 304 | PDF p. 326*). A malicious client could simply attach `token = 999999999` to its write, both bypassing the lock and causing legitimate clients with lower tokens to be rejected forever (DoS). Stopping malicious forgery requires **authentication/cryptographic signatures** or **Byzantine fault tolerance**.

### A5. Why is Byzantine Fault Tolerance (BFT) usually a poor defense against software bugs and security compromises inside one organization?
**Answer:** BFT typically requires **`> 2/3` supermajority** (e.g., `3f + 1 = 4` nodes to tolerate 1 traitor) (*Book p. 305 | PDF p. 327*). If all 4 nodes run the **same software**, a software bug triggers on all 4 simultaneously (violating the `f ≤ 1` assumption)—you would need 4 *independent implementations* (prohibitively expensive). Similarly, a security vulnerability on 1 node lets an attacker compromise *all* 4 nodes. Standard auth, encryption, access control, and firewalls are far more effective inside a single trust domain.

### A6. What are "weak forms of lying," and why shouldn't you rely solely on TCP/UDP checksums?
**Answer:** *Weak forms of lying* (*Book p. 306 | PDF p. 328*) are accidental invalid messages caused by hardware glitches, firmware bugs, or misconfigs. TCP/UDP use weak 16-bit checksums, and corrupted packets occasionally slip past them (or corrupt *between* NIC/memory/disk). Defenses: (1) **application-level checksums** (stronger CRCs/hashes), (2) **strict protocol parsing & range/size validation** (avoiding huge allocations/DoS), and (3) **querying multiple NTP servers** with outlier rejection.

### A7. Distinguish the three timing models and the three fault models. Which pair represents real-world server software?
**Answer:** Timing models (*Book pp. 306–307 | PDF pp. 328–329*): **synchronous** (strictly bounded delay, pauses, clock error—unrealistic), **partially synchronous** (bounded *most* of the time, occasionally unbounded—realistic), and **asynchronous** (no bounds, no clocks—very restrictive). Fault models (*Book pp. 307–308 | PDF pp. 329–330*): **crash-stop** (dies permanently), **crash-recovery** (crashes and restarts; disk survives, RAM lost), **Byzantine** (arbitrary/lying behavior). The standard realistic model for datacenter systems is **partially synchronous + crash-recovery**.

### A8. Formally contrast safety and liveness under network partitions. Why can't you weaken safety?
**Answer:** Formally (*Book p. 309 | PDF p. 331*, ref. [90]): if a **safety** property is violated, you can pinpoint the exact instant it broke and the damage is permanent (e.g., two leaders both committed conflicting writes). If a **liveness** property does not hold *right now*, there is still hope it will hold later. Therefore, in distributed algorithms, **safety must ALWAYS hold** in every valid execution of the system model (even if all nodes crash or the network splits indefinitely), whereas **liveness may include caveats** (e.g., "provided a majority is up and the network eventually heals").

### A9. What happens when a real system violates its formal crash-recovery assumption ("node amnesia")?
**Answer:** Crash-recovery assumes durable storage survives restarts intact. In reality, disks corrupt, operators accidentally wipe directories, or SSD firmware bugs temporarily hide drives on reboot (*Book p. 309 | PDF p. 331*). If a node restarts having *forgotten* votes it already cast in a quorum protocol, two disjoint majorities can form—violating **safety**. Practical systems must guard against impossible states (e.g., checking storage metadata/epoch markers) and **fail loudly** for human intervention rather than silently corrupting cluster state.

### A10. Why can "limping" (gray-failure) nodes be worse than completely crashed nodes?
**Answer:** As highlighted in the Chapter 8 Summary (*Book p. 311 | PDF p. 333*), a cleanly dead node quickly triggers explicit errors (`TCP RST`, dead heartbeats) and gets removed from service. A **degraded/"limping" node**—for example, a 1 Gbps NIC dropping to 1 Kb/s due to a driver bug (*ref. [94]*)—may still pass occasional health checks while severely stalling client requests and skewing tail latency across the entire cluster.

---

## Part 4: Scenario-Based System Design Q&As (5 Scenarios)

### S1. Designing a Distributed Cron / Job Scheduler with "At-Most-Once" Execution Side Effects
**Prompt:** You are designing a distributed job scheduler that triggers billing invoices on worker nodes. Workers hold leases from a lock service, but occasionally hit 20-second JVM GC pauses—causing two workers to charge the same customer. How do you fix this using Chapter 8 principles?

**Detailed Reasoning:**
1. **Why it breaks:** Classic Figure 8-4 scenario (*Book p. 302 | PDF p. 324*). A worker checks its lease locally, pauses in STW GC beyond the lease TTL, a second worker acquires the lease and runs the billing job, then the first worker resumes and double-charges.
2. **Primary defense — Fencing tokens:** Have the lease service (e.g., ZooKeeper/etcd/Raft) issue a **monotonically increasing fencing token** per job lease (`token = 33`, `34`, ...). Require the **billing database / payment ledger** itself to persist `last_fencing_token` per `job_id` and atomically reject any write where `incoming_token <= last_fencing_token` (or `<` for multi-step writes with per-step idempotency).
3. **Why fencing alone might hit external API limits:** If charging goes through a third-party payment gateway that does *not* accept your fencing token, you can't force the gateway to reject stale tokens directly. Instead, attach an **idempotency key** (`job_id` + `run_id`) to the gateway call, and commit the intent + fencing token in your own DB first.
4. **Operational GC hardening:** Shrink pause blast radius by treating GC as a planned drain (*Book p. 299 | PDF p. 321*) or using low-pause collectors / periodic rolling restarts.
5. **Clock hygiene:** Never compare remote `lease.expiry` to local `System.currentTimeMillis()`; use monotonic clocks for local lease countdowns and always defer final authority to the fenced storage/DB layer.

---

### S2. Debugging Silent Data Loss in a Multi-Region Active-Active Key-Value Store
**Prompt:** Your team runs a multi-leader KV store across 3 regions using wall-clock Last Write Wins (LWW) for conflict resolution. Customers report that sequential updates (`status = "PENDING"` → `"PAID"`) occasionally revert back to `"PENDING"` with zero errors in logs. Diagnose and propose alternatives.

**Detailed Reasoning:**
1. **Root cause:** Cross-region NTP sync error routinely exceeds a few milliseconds (internet NTP exhibits 35 ms–1 s error, *Book p. 289 | PDF p. 311*). Even slight clock skew lets the causally *earlier* write (`"PENDING"`) get a higher timestamp than `"PAID"`, so LWW silently discards `"PAID"` (*Figure 8-3, Book p. 292 | PDF p. 314*).
2. **Immediate mitigations (if stuck on LWW temporarily):**
   - Monitor clock offset across *every* node and alert/evict nodes drifting above threshold (*Book p. 291 | PDF p. 313*).
   - Use local, redundant GPS/PTP time sources or cloud-provided hardware clocks (e.g., AWS Time Sync) instead of random public NTP servers.
   - Ensure strict leap-second handling (consistent smearing across all servers).
3. **Real architectural fix (eliminate wall-clock LWW):**
   - **Option A — Logical clocks / Version vectors:** Replace physical timestamps with causality-tracking **version vectors** (*Ch. 5, Book p. 184*), surfacing truly concurrent writes as siblings or merging via CRDTs/domain rules.
   - **Option B — Single-leader per key/partition:** Route all writes for a given key to one leader using monotonic sequence numbers.
   - **Option C — TrueTime-style commit wait (if global external consistency required):** Only feasible with atomic/GPS clocks keeping uncertainty intervals tiny (~7 ms, *Book pp. 294–295 | PDF pp. 316–317*).

---

### S3. Preventing Cascading Failovers During Transient Network Congestion
**Prompt:** Your microservices cluster experiences periodic traffic bursts from a nightly batch analytics job sharing the same datacenter switches. Whenever the batch job runs, service nodes falsely mark each other dead, retry aggressively, and trigger a full outage. Redesign the timeout, detection, and networking posture.

**Detailed Reasoning:**
1. **Diagnosis:** Classic **unbounded queueing delay + noisy neighbor** (*Book pp. 282–284 | PDF pp. 304–306*). Switch queues fill up, causing RTT spikes and TCP retransmissions. Hard-coded short timeouts mistake queueing spikes for crashed nodes, triggering retries and failovers that amplify load (**cascading failure**).
2. **Failure detection:** Replace fixed binary timeouts with **adaptive timeouts / Phi Accrual failure detector** (*Book p. 284 | PDF p. 306*), tuned from measured p99/p99.9 RTT distributions during normal and peak periods.
3. **Retry discipline:** Add exponential backoff + jitter, retry budgets, and circuit breakers so retries never double/triple load onto an already congested link.
4. **Traffic isolation / QoS:** Separate latency-sensitive online traffic from bulk batch traffic via **QoS/admission control**, rate-limiting, or dedicated networks/VLANs (*Book p. 286 | PDF p. 308*)—explicitly choosing static partitioning where predictable latency outweighs utilization.
5. **Testing:** Run controlled fault-injection (packet delay, drop, CPU saturation) to verify the cluster degrades gracefully instead of deadlocking or storming (*Book p. 280 | PDF p. 302*).

---

### S4. Designing a Multi-DC Distributed Lock Service Under Asymmetric Network Faults
**Prompt:** You are running a 5-node coordination service (leader + 4 followers). One follower suffers a NIC bug that lets it *receive* all heartbeats but silently drop all *outgoing* packets. Meanwhile, the leader suffers a brief network hiccup isolating it from 3 nodes. How does the system maintain safety?

**Detailed Reasoning:**
1. **Majority quorum (`3 of 5`):** The isolated old leader only sees itself (plus possibly 1 other node = `2 < 3`). It **cannot** form a majority, cannot commit new writes, and cannot renew its lease (*Book p. 301 | PDF p. 323*).
2. **Asymmetric follower:** The follower dropping all outgoing packets receives heartbeats and may think *"I'm healthy!"*—yet since the other nodes never receive its ACKs/votes, it is excluded from quorum math. Crucially, the remaining 4 healthy nodes still form a quorum (`4 >= 3`), so **liveness is preserved**.
3. **Fencing stale leader:** If clients still hold references to the isolated old leader, **fencing tokens** checked by downstream storage reject any late writes carrying the old leader's lower epoch/term token (*Book p. 303 | PDF p. 325*).
4. **Weak-lying / gray-failure mitigation:** Add explicit **application-level health checks** (bidirectional ping/pong) and CRC/checksums on protocol frames so asymmetric or limping NICs are detected and replaced rather than silently dragging down tail latency (*Book pp. 306, 311 | PDF pp. 328, 333*).

---

### S5. Deciding Whether You Actually Need BFT for a Financial Ledger Application
**Prompt:** A stakeholder asks to add Byzantine Fault Tolerance (BFT) to your internal banking ledger running on 5 servers in AWS because "money is critical and we can't tolerate hackers or bugs." How do you advise them?

**Detailed Reasoning:**
1. **Clarify the trust boundary:** All 5 servers are owned and operated by **one organization** inside one cloud account—unlike **Bitcoin** or cross-company consortia where participants are mutually untrusted (*Book p. 305 | PDF p. 327*).
2. **Why BFT doesn't protect against hackers or bugs here:**
   - **Bugs:** Running the same ledger codebase on `3f + 1` nodes means a logic bug executes identically on every node; BFT only helps if you build and maintain `4+` *independent* implementations.
   - **Hackers:** Same OS/software stack means one remote exploit compromises all nodes equally—shattering the `f` traitor bound.
3. **What actually solves their risks:**
   - **Against attackers:** Mutual TLS, strict IAM/auth, encryption at rest/in transit, audit logs, least-privilege access, firewalls, and **input validation/sanitization** at API boundaries.
   - **Against hardware/accidental corruption ("weak forms of lying"):** **Application-level checksums** (plus tamper-evident hash chains if desired), strict schema/range validation, double-entry accounting invariants, and crash-recovery **majority consensus (Raft/Paxos)** with fencing tokens.
4. **When BFT *would* make sense:** Only if the ledger spans **multiple mutually untrusting legal entities** with no shared central operator (permissioned/public blockchain), or runs in **high-radiation aerospace hardware** (*Book p. 305 | PDF p. 327*).

---

*Previous:* [05-Tradeoffs-and-Summary.md](./05-Tradeoffs-and-Summary.md) | *Next:* [07-Revision-Notes.md](./07-Revision-Notes.md)
