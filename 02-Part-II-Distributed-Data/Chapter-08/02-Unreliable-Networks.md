# 02 — Unreliable Networks

**Source Reference:** *Book pp. 277–287 | PDF pp. 299–309*

---

## Table of Contents

1. [Shared-Nothing Architecture & Asynchronous Packet Networks](#1-shared-nothing-architecture--asynchronous-packet-networks)
2. [The Six Things That Can Go Wrong with a Request](#2-the-six-things-that-can-go-wrong-with-a-request)
3. [Network Faults in Practice](#3-network-faults-in-practice)
4. [Detecting Faults](#4-detecting-faults)
5. [Timeouts and Unbounded Delays](#5-timeouts-and-unbounded-delays)
6. [Network Congestion and Queueing](#6-network-congestion-and-queueing)
7. [TCP vs. UDP](#7-tcp-vs-udp)
8. [Adaptive Timeouts & the Phi Accrual Failure Detector](#8-adaptive-timeouts--the-phi-accrual-failure-detector)
9. [Synchronous vs. Asynchronous Networks (Circuit vs. Packet Switching)](#9-synchronous-vs-asynchronous-networks-circuit-vs-packet-switching)
10. [Latency vs. Resource Utilization](#10-latency-vs-resource-utilization)
11. [Key Takeaways](#11-key-takeaways)

---

## 1. Shared-Nothing Architecture & Asynchronous Packet Networks

Modern internet systems overwhelmingly use **shared-nothing** architectures (*Book pp. 277–278 | PDF pp. 299–300*): each machine has its own CPU, memory, and disk, and nodes communicate exclusively over the network. This model dominates because it:
- Requires no specialized hardware (cheap commodity cloud servers).
- Achieves high availability via geographic redundancy across multiple datacenters.

The public internet and most internal datacenter networks (typically Ethernet) are **asynchronous packet networks** (*Book p. 278 | PDF p. 300*): one node can send a message (packet) to another, but the network gives **no guarantee** about *when* it will arrive—or *whether* it will arrive at all.

---

## 2. The Six Things That Can Go Wrong with a Request

When Node A sends a request to Node B and expects a response, six distinct things can go wrong (*Book p. 278 | PDF p. 300*, Figure 8-1):

1. **Request lost:** Someone unplugged a cable, or a packet was dropped on the wire.
2. **Request queued / delayed:** The network or recipient is overloaded; it arrives later.
3. **Remote node crashed / powered down:** The node is completely unresponsive.
4. **Remote node temporarily paused:** e.g., a long garbage collection pause (*Book p. 295 | PDF p. 317*); it will resume later.
5. **Request processed, response lost:** e.g., a misconfigured switch dropped the reply.
6. **Request processed, response delayed:** The network or sender is overloaded; the reply arrives after the sender gave up.

```mermaid
sequenceDiagram
    participant C as Client
    participant N as Network
    participant S as Service

    Note over C,S: Case (a): Request Lost
    C->>N: Request
    N--xS: Dropped!
    C->>C: ??? Timeout (cannot tell why)

    Note over C,S: Case (b): Remote Node Down
    C->>N: Request
    N->>S: Request
    S--xS: Node unresponsive / crashed
    C->>C: ??? Timeout (cannot tell why)

    Note over C,S: Case (c): Response Lost
    C->>N: Request
    N->>S: Request
    S->>S: Processes request (ok!)
    S->>N: Response
    N--xC: Dropped!
    C->>C: ??? Timeout (cannot tell why)
```

*Diagram explanation:* Based on **Figure 8-1** (*Book p. 278 | PDF p. 300*). From the client's perspective, cases (a), (b), and (c) look **identical**—just silence followed by a timeout. Because the network cannot guarantee delivery, the only way a sender learns a packet arrived is via a response, which can itself be lost or delayed (*Book p. 279 | PDF p. 301*).

The usual coping mechanism is a **timeout**: after waiting some time, stop waiting and assume no response is coming. Even then, the sender **still does not know** whether the remote node received and executed the request—or whether a queued request will execute later (*Book p. 279 | PDF p. 301*).

---

## 3. Network Faults in Practice

Network faults are **not rare**, even inside professionally managed datacenters (*Book pp. 279–280 | PDF pp. 301–302*):

- **Frequency in real DCs:** Systematic studies (*ref. [14]*) found a medium-sized datacenter averages **~12 network faults per month**—roughly half disconnecting a single machine, half disconnecting an entire rack (*ref. [15]*).
- **Redundancy vs. human error:** Studies of top-of-rack switches, aggregation switches, and load balancers (*ref. [16]*) showed redundant hardware does not prevent **human configuration errors** (misconfigured switches), a major cause of large outages.
- **Transient cloud glitches & switch upgrades:** Amazon EC2 has historically experienced frequent transient network glitches (*ref. [14]*). Software upgrades on switches can trigger topology recalculations that delay packets for **more than a minute** (*ref. [17]*).
- **Sharks biting undersea cables:** Physical damage happens to long-haul fiber links (*ref. [18]*).
- **Asymmetric (unidirectional) faults:** A faulty NIC or link may drop **all inbound packets** while transmitting outbound packets normally (or vice versa) (*ref. [19]*).

> **Sidebar — Terminology: Network Partitions** (*Book p. 279 | PDF p. 301*): When one part of a network is cut off from another, it is often called a **network partition** (or *netsplit*). DDIA uses the phrase **network fault** instead to avoid confusion with database *partitioning/sharding* (*Ch. 6*).

### Why Testing Faults Matters
Because networks normally work well, software error-handling paths are rarely exercised. When a fault finally occurs, untested code can trigger catastrophic behavior—such as **permanent deadlock** even after the network heals (*ref. [20]*) or **deleting all data** (*ref. [21]*). Tools like Netflix's **Chaos Monkey** (*Book p. 6*) deliberately inject faults to keep defenses honest (*Book p. 280 | PDF p. 302*).

---

## 4. Detecting Faults

Many systems need fast fault detection (*Book pp. 280–281 | PDF pp. 302–303*):
- A **load balancer** must stop sending traffic to a dead application server.
- **Single-leader replication** must promote a new leader when the old leader fails (*Ch. 5, Book p. 156*).

### Explicit Feedback Signals (Helpful, Not Guaranteed)

In specific situations, you *may* receive explicit error feedback instead of pure silence (*Book pp. 280–281 | PDF pp. 302–303*):

| Signal | When It Happens | Limitation |
|---|---|---|
| **TCP `RST` / `FIN`** | Host is reachable, OS is alive, but no process listens on the port | If process crashed *mid-request*, you still don't know how much work completed (*ref. [22]*) |
| **Crash/kill script notification** | Node OS survives process crash and notifies peers for fast takeover (e.g., **HBase**, *ref. [23]*) | Does not fire on power loss, kernel panic, or network cut |
| **DC switch management API** | Querying switch interface for hardware link failures | Unavailable over the public internet, in shared clouds, or if the management plane is down |
| **ICMP Destination Unreachable** | Router knows no route exists to the destination | Routers have no magical remote-failure detector either |

### TCP ACK ≠ Application Processing
Receiving a **TCP ACK** only confirms the remote machine's **OS network stack** received the bytes into its socket buffer (*Book p. 281 | PDF p. 303*, ref. [24]). It does **not** prove the application processed the request or committed it to disk. Therefore, reliable distributed systems require a **positive application-level response**.

In general, assume you may receive **no feedback at all**—you must retry, wait for a timeout, and eventually declare the node dead.

---

## 5. Timeouts and Unbounded Delays

Choosing a timeout exposes a painful trade-off (*Book pp. 281–282 | PDF pp. 303–304*):

| Timeout Setting | Upside | Downside |
|---|---|---|
| **Too long** | Fewer false-positive failovers | Users wait longer during genuine outages; slow recovery |
| **Too short** | Fast failure detection | **Premature failure declaration** → duplicate side effects (e.g., sending an email twice), wasted retries, shifting load to already overloaded nodes → **cascading failure** (worst case: every node declares every other node dead) |

In an **idealized bounded system**, if maximum network delay were `d` and maximum node processing time were `r`, every healthy request would return within `2d + r`—making `2d + r` a clean timeout (*Book p. 282 | PDF p. 304*).

Unfortunately, real asynchronous networks have **unbounded delays** and typical servers provide **no maximum response-time guarantee** (*Book p. 298 | PDF p. 320*).

---

## 6. Network Congestion and Queueing

The **most common cause** of variable network delay is **queueing** (*Book pp. 282–284 | PDF pp. 304–306*, ref. [25]):

```mermaid
flowchart LR
    subgraph Inputs["Sending Nodes (Input Links)"]
        P1["Port 1\n(Black packets)"]
        P2["Port 2\n(Gray packets)"]
        P4["Port 4\n(White packets)"]
    end

    subgraph Switch["Network Switch"]
        Q3["Port 3 Output Queue\n(Fills up -> drops packets!)"]
    end

    Out["Port 3 Output Link\n(Saturated Destination)"]

    P1 --> Q3
    P2 --> Q3
    P4 --> Q3
    Q3 --> Out
```

*Diagram explanation:* Based on **Figure 8-2** (*Book p. 283 | PDF p. 305*). When ports 1, 2, and 4 all send traffic simultaneously to port 3, port 3's output queue fills up. Even with completely healthy hardware, packets are delayed in the queue and eventually **dropped**, forcing retransmissions.

Four distinct layers introduce queueing delays (*Book pp. 282–283 | PDF pp. 304–305*):
1. **Network switch queues:** Converging traffic saturates an output port (Figure 8-2); excess packets are dropped.
2. **Destination OS queues:** If all CPU cores on the receiver are busy, incoming packets sit in an OS buffer waiting to be scheduled.
3. **Virtualization / hypervisor pauses:** On virtualized hosts, a VM may be paused for **tens of milliseconds** while another VM uses the CPU; the VMM buffers incoming packets meanwhile (*ref. [26]*).
4. **TCP flow control / congestion avoidance (backpressure):** TCP deliberately throttles senders when links or receivers are congested, queueing bytes *before they even leave the sender* (*ref. [27]*).

TCP also detects lost packets via an RTT-based retransmission timeout and resends them transparently. While this hides *packet loss* from the application, it exposes *latency spikes* as the app waits for timeout + retransmission + ACK (*Book p. 283 | PDF p. 305*).

> **Queueing explodes near capacity:** A lightly loaded system has tiny queues; as utilization approaches 100%, queueing delays grow dramatically (*Book pp. 283–284 | PDF pp. 305–306*). In public clouds and multi-tenant datacenters, batch workloads (e.g., MapReduce, *Ch. 10*) can saturate shared switches and links—the **noisy neighbor** problem (*refs. [28, 29]*).

---

## 7. TCP vs. UDP

*(Sidebar: Book p. 283 | PDF p. 305)*

| Feature | TCP | UDP |
|---|---|---|
| **Reliability** | Reliable byte stream (ACKs, retransmission, reordering, dedup) | Unreliable datagrams (packets may drop or arrive out of order) |
| **Flow / Congestion Control** | Yes (backpressure queues at sender) | **No** |
| **Delay Variability** | Higher (retransmissions and flow control cause spikes) | Lower (still subject to switch queues and OS scheduling) |
| **Best Fit** | Databases, RPCs, HTTP, file transfers—where missing data breaks correctness | Real-time media (VoIP, videoconferencing)—where **late data is worthless** |

In a VoIP call, waiting to retransmit a lost audio packet misses its playback slot anyway. Instead, the app inserts a brief silence and lets the **human layer retry** (*"Could you repeat that?"*).

---

## 8. Adaptive Timeouts & the Phi Accrual Failure Detector

Because hard-coded timeout guesses are fragile, engineers should first **measure RTT distributions experimentally** across multiple machines and times of day (*Book p. 284 | PDF p. 306*).

A more resilient approach is **adaptive timeouts** that continuously observe response times and jitter and adjust automatically:
- **TCP retransmission timeouts** already work this way based on observed RTTs (*ref. [27]*).
- The **Phi Accrual failure detector** (*ref. [30]*)—used in **Akka** and **Apache Cassandra** (*ref. [31]*)—avoids a hard binary "up/down" threshold and instead outputs a continuous **suspicion level** (`φ`) based on the statistical distribution of recent heartbeat arrival intervals.

> **Additional explanation (how Phi Accrual intuition works):** If heartbeats normally arrive every `1 s ± 0.05 s`, a `2 s` gap produces a high `φ` (very suspicious). If network jitter makes heartbeats fluctuate between `0.5 s` and `2.5 s`, the same `2 s` gap yields a low `φ` (still within normal variance). Callers pick a threshold `φ` that matches their desired false-positive tolerance.

---

## 9. Synchronous vs. Asynchronous Networks (Circuit vs. Packet Switching)

Why can't datacenter networks behave like the traditional **fixed-line telephone network** (non-cellular, non-VoIP), which delivers rock-solid bounded latency (*Book pp. 284–286 | PDF pp. 306–308*)?

### Circuit Switching (Telephone Network — Synchronous)
When you place a landline call, the network allocates a **fixed, guaranteed amount of bandwidth** along the entire route for the call's duration (*ref. [32]*).
- Example: **ISDN** runs at **4,000 frames/second**. Each call receives a fixed **16-bit slot per frame** in each direction—guaranteeing 16 bits every **250 microseconds** (*refs. [33, 34]*).
- Because nobody else can use your reserved slot, **there is no queueing** and maximum end-to-end latency is strictly bounded (**synchronous network**).

### Packet Switching (Ethernet / IP — Asynchronous)
Notice a TCP connection is **not** a circuit: TCP shares links opportunistically and reserves zero bandwidth when idle (aside from optional keepalive packets, *Book p. 285 fn. ii*).
- Ethernet and IP are optimized for **bursty traffic**—web pages, emails, API payloads, file transfers (*Book p. 285 | PDF p. 307*).
- Picking a fixed circuit bandwidth for bursty traffic is lose-lose: too low makes transfers painfully slow; too high causes call setup failures or wastes paid capacity.

```mermaid
flowchart TB
    subgraph Circuit["Circuit-Switched (e.g., Landline ISDN)"]
        C1["Fixed slot reserved at every hop"] --> C2["No queueing, bounded delay"]
        C2 --> C3["Idle silence still wastes bandwidth"]
    end

    subgraph Packet["Packet-Switched (Ethernet / IP)"]
        P1["Packets share links dynamically"] --> P2["Bursty traffic gets full speed"]
        P2 --> P3["Queueing causes unbounded delay"]
    end
```

*Diagram explanation:* Circuit switching trades unused capacity for strictly bounded latency; packet switching trades predictable latency for high utilization and cheap handling of bursty traffic.

### Hybrid Approaches
- **ATM (Asynchronous Transfer Mode):** 1980s competitor to Ethernet (*Book p. 285 fn. iii*); largely vanished outside telephone core switches.
- **InfiniBand:** Uses link-layer end-to-end flow control to reduce switch queueing (*ref. [35]*), though still susceptible to congestion (*ref. [36]*).
- **QoS + Admission Control:** With careful traffic prioritization and rate-limiting, packet networks can *emulate* circuit switching for statistically bounded delays (*refs. [25, 32]*).

---

## 10. Latency vs. Resource Utilization

The core insight of this section is economic, not physical (*Book pp. 286–287 | PDF pp. 308–309*):

> **Unbounded delays in packet networks are not a law of nature—they are a cost/benefit trade-off.**

- **Static resource partitioning** (phone circuit with 10,000 fixed slots): even if 9,999 callers are silent, the wire stays reserved. Result: **predictable latency, low utilization, higher cost per byte**.
- **Dynamic resource partitioning** (internet packet switching): every idle byte is immediately used by another customer's traffic. Result: **high utilization, lower cost, variable queueing delays**.

The exact same trade-off appears on CPUs: multiple threads dynamically share cores (causing OS run-queue pauses, improving utilization), and multiple VMs share physical hosts (causing hypervisor steal time, lowering hardware cost) (*Book p. 286 | PDF p. 308*).

Because QoS and admission control are **not enabled** in multi-tenant datacenters, public clouds, or the public internet (*Book p. 286 fn. iv* notes BGP/ISP peering only resembles dedicated capacity at coarse, long-timescale levels), distributed software must assume variable, unbounded delays and calibrate timeouts empirically.

---

## 11. Key Takeaways

1. **Silence is ambiguous:** Request lost, remote node down, and response lost all look identical on an async network (*Book p. 278 | PDF p. 300*).
2. **TCP ACK ≠ done:** Require an explicit application-level response to know a request was processed (*Book p. 281 | PDF p. 303*).
3. **Faults happen constantly:** Switch misconfigs, asymmetric NIC drops, topology updates, and even sharks cause outages; always test fault paths (*Book pp. 279–280 | PDF pp. 301–302*).
4. **Queueing drives latency variance:** Switch buffers, OS CPU queues, VM pauses, and TCP flow control all add delay—especially near saturation (*Book pp. 282–284 | PDF pp. 304–306*).
5. **Prefer adaptive timeouts:** Measure real RTTs; tools like the Phi Accrual detector reduce false-positive cascading failures (*Book p. 284 | PDF p. 306*).
6. **Packet switching is an economic choice:** Dynamic sharing beats static circuits on cost and bursty workloads, at the price of unbounded queueing delays (*Book pp. 285–287 | PDF pp. 307–309*).

---

*Previous:* [01-Faults-and-Partial-Failures.md](./01-Faults-and-Partial-Failures.md) | *Next:* [03-Unreliable-Clocks.md](./03-Unreliable-Clocks.md)
