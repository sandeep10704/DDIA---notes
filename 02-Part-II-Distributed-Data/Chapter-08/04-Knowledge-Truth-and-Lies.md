# 04 — Knowledge, Truth, and Lies

**Source Reference:** *Book pp. 300–310 | PDF pp. 322–332*

---

## Table of Contents

1. [A Node Cannot Know Anything for Sure](#1-a-node-cannot-know-anything-for-sure)
2. [The Truth Is Defined by the Majority (Quorums)](#2-the-truth-is-defined-by-the-majority-quorums)
3. [The Leader and the Lock (Why Leases Fail)](#3-the-leader-and-the-lock-why-leases-fail)
4. [Fencing Tokens](#4-fencing-tokens)
5. [Byzantine Faults & the Byzantine Generals Problem](#5-byzantine-faults--the-byzantine-generals-problem)
6. [Weak Forms of Lying](#6-weak-forms-of-lying)
7. [System Model and Reality](#7-system-model-and-reality)
8. [Correctness Properties: Safety vs. Liveness](#8-correctness-properties-safety-vs-liveness)
9. [Mapping System Models to the Real World](#9-mapping-system-models-to-the-real-world)
10. [Key Takeaways](#10-key-takeaways)

---

## 1. A Node Cannot Know Anything for Sure

In a distributed system, **a node cannot be certain of its own state in the cluster**—it can only make inferences from messages it receives (or fails to receive) (*Book p. 300 | PDF p. 322*). Because a node cannot distinguish between a local network glitch, a remote crash, and a process pause, the engineering solution is:
1. Explicitly state our assumptions (**system model**).
2. Design the system to satisfy those assumptions.
3. Prove algorithms correct *within* that model.

---

## 2. The Truth Is Defined by the Majority (Quorums)

Consider three vivid scenarios showing why a single node cannot trust its own judgment (*Book pp. 300–301 | PDF pp. 322–323*):

1. **Asymmetric receive-only fault:** A node keeps receiving everyone's messages, yet its NIC drops all outgoing packets (*ref. [19]*). It can hear the other nodes declaring it dead—like a person screaming *"I'm not dead!"* that nobody hears.
2. **Isolated node:** A node realizes none of its outgoing messages are acknowledged, yet remains helpless as the rest of the cluster elects a replacement.
3. **Long GC pause:** A node freezes for 1 minute in a stop-the-world GC pause. The cluster declares it dead; it wakes up believing *zero time has passed*.

**Moral:** A node cannot trust its own self-assessment, nor rely on a single peer. Instead, distributed systems rely on a **quorum**—a minimum number of votes required for a decision, usually an **absolute majority** (`> n/2` nodes) (*Book p. 301 | PDF p. 323*; cf. *Ch. 5, p. 179*):

| Cluster Size (`n`) | Majority Quorum (`⌊n/2⌋ + 1`) | Failures Tolerated (`f`) |
|---|---|---|
| `3` nodes | `2` votes | `1` node |
| `5` nodes | `3` votes | `2` nodes |
| `2f + 1` nodes | `f + 1` votes | `f` nodes |

A majority quorum works because **only one majority can exist at any point in time** (any two majorities must overlap in at least one node).

```mermaid
flowchart LR
    subgraph Cluster["5-Node Cluster (Majority = 3)"]
        N1["Node 1\n(Isolated / Dead?)"]
        N2["Node 2"]
        N3["Node 3"]
        N4["Node 4"]
        N5["Node 5"]
    end

    N2 --- N3 --- N4 --- N5
    N1 -.-x|"Network fault"| N2

    Q["Majority Side (4 >= 3)\nDefines truth & elects leader"]
    M["Minority Side (1 < 3)\nCannot form quorum"]

    N3 --> Q
    N1 --> M
```

*Diagram explanation:* In a 5-node cluster, if Node 1 is partitioned away, Nodes 2–5 form a 4-node majority (`4 > 5/2`). Node 1 cannot form a second majority (`1 < 3`), so the majority's decision is authoritative—preventing split brain.

---

## 3. The Leader and the Lock (Why Leases Fail)

Many systems require **uniqueness** ("there can be only one") (*Book pp. 301–302 | PDF pp. 323–324*):
- Only **one leader** per database partition (to avoid split brain, *Ch. 5, p. 156*).
- Only **one client** holding a distributed lock for a resource/file.
- Only **one user** registering a given username.

A former leader or lock holder may continue acting as *"the chosen one"* even after the majority has declared it dead and promoted a replacement.

### Figure 8-4: Lease Expiry + GC Pause Causes File Corruption
This bug is **not theoretical**—**Apache HBase** previously suffered from it (*Book p. 302 | PDF p. 324*, refs. [74, 75]):

```mermaid
sequenceDiagram
    participant L as Lock Service
    participant C1 as Client 1
    participant C2 as Client 2
    participant S as Storage Service

    C1->>L: get lease
    L-->>C1: ok (lease held by Client 1)
    Note over C1: Stop-the-world GC pause starts!
    Note over L: Lease expires!
    C2->>L: get lease
    L-->>C2: ok (lease held by Client 2)
    C2->>S: write data
    S-->>C2: ok
    Note over C1: GC pause ends (believes lease still valid!)
    C1->>S: write data (STALE!)
    S-->>S: File CORRUPTED!
```

*Diagram explanation:* Based on **Figure 8-4** (*Book p. 302 | PDF p. 324*). Client 1 legally obtains a lease, pauses in a stop-the-world GC longer than the lease duration, and wakes up unaware the lease expired and was reassigned to Client 2. Both clients write to storage, corrupting the file.

---

## 4. Fencing Tokens

**Fencing** prevents a deluded former lock holder from corrupting shared state (*Book pp. 303–304 | PDF pp. 325–326*, Figure 8-5):

Every time the lock service grants a lock or lease, it also returns a **fencing token**—a strictly monotonically increasing number (e.g., `33`, then `34`, then `35`). Every write sent to the storage server **must carry the client's fencing token**.

```mermaid
sequenceDiagram
    participant L as Lock Service
    participant C1 as Client 1
    participant C2 as Client 2
    participant S as Storage Service (tracks maxToken)

    C1->>L: get lease
    L-->>C1: ok (token = 33)
    Note over C1: Stop-the-world GC pause starts!
    Note over L: Lease expires!
    C2->>L: get lease
    L-->>C2: ok (token = 34)
    C2->>S: write data (token = 34)
    S-->>S: maxToken = 34 (accepts!)
    S-->>C2: ok
    Note over C1: GC pause ends!
    C1->>S: write data (token = 33)
    S-->>S: 33 < maxToken (34) -> REJECTED!
    S-->>C1: Error: old fencing token
```

*Diagram explanation:* Based on **Figure 8-5** (*Book p. 303 | PDF p. 325*). Because the storage server remembers that it already processed token `34`, it actively **rejects Client 1's stale write carrying token `33`**.

Key implementation rules (*Book pp. 303–304 | PDF pp. 325–326*):
- **ZooKeeper tokens:** When using ZooKeeper as a lock service, the transaction ID (`zxid`) or node version (`cversion`) is guaranteed monotonically increasing and serves as a fencing token (*ref. [74]*).
- **The server MUST actively enforce tokens:** It is *never* sufficient for clients to promise to check their own lock status—paused or buggy clients will still send stale writes.
- **Workaround when a resource lacks native support:** e.g., in a file store, embed the fencing token in the filename to distinguish generations.
- **Scope of protection:** Fencing protects against **accidentally abusive clients** (honest nodes delayed by GC/network or written by teams with different priorities, *ref. [76]*). It does **not** stop a malicious client that deliberately fabricates a huge token number!

### Additional Implementation Example — Not in Book: Fencing Token Enforcement (Python)

```python
# Additional implementation example — not in book
# Shows BOTH the lock service issuing monotonic tokens AND the storage server enforcing them.

class LockService:
    def __init__(self):
        self._next_token = 1
        self._owner = None

    def acquire(self, client_id: str) -> int:
        # In production: enforce lease TTL + consensus replication (e.g., Raft/ZooKeeper)
        token = self._next_token
        self._next_token += 1
        self._owner = client_id
        return token


class FencedStorage:
    def __init__(self):
        self._highest_token_by_key: dict[str, int] = {}
        self._data: dict[str, str] = {}

    def write(self, key: str, value: str, fencing_token: int) -> None:
        highest = self._highest_token_by_key.get(key, 0)
        if fencing_token < highest:
            raise ValueError(
                f"Rejected stale write for '{key}': token {fencing_token} < highest seen {highest}"
            )
        # Note: reject strictly less than (<) so same client can perform multiple writes under same token
        # (or use <= if each operation requires a fresh token).
        self._highest_token_by_key[key] = fencing_token
        self._data[key] = value


locks = LockService()
storage = FencedStorage()

t1 = locks.acquire("client-1")   # token 1
# ... client-1 pauses in STW GC; lease expires ...
t2 = locks.acquire("client-2")   # token 2
storage.write("report.csv", "from-client-2", t2)  # OK (highest = 2)

try:
    storage.write("report.csv", "from-client-1", t1)  # Rejected! (1 < 2)
except ValueError as err:
    print(err)
```

*(Extra note: In real-world systems, allowing repeated writes with the same token requires checking `<` — and also handling out-of-order network delivery from the same client carefully, e.g., with sequence numbers or per-op tokens. For single-shot exclusive updates, rejecting `<=` is even safer.)*

---

## 5. Byzantine Faults & the Byzantine Generals Problem

Until this point, DDIA assumes nodes are **unreliable but honest** (*Book p. 304 | PDF p. 326*). What if a node deliberately **lies**—sending arbitrary, corrupted, or contradictory messages?

A **Byzantine fault** occurs when a node behaves arbitrarily, including deceiving other nodes. A system is **Byzantine fault-tolerant (BFT)** if it continues operating correctly even when some nodes disobey the protocol or attackers interfere (*Book pp. 304–305 | PDF pp. 326–327*).

### The Byzantine Generals Problem
Generalization of the **Two Generals Problem** (*ref. [78]*, discussed in *Ch. 9*) formulated by Lamport et al. (*ref. [77]*):
- `n` Byzantine generals surround a city and must coordinate an attack plan via messengers.
- Some unknown subset of generals are **traitors** who send conflicting or forged messages to confuse loyal generals.
- *Naming origin:* "Byzantine" refers to the ancient city of Byzantium (modern Istanbul) in the political sense of excessively complex/devious (*ref. [79]*); Lamport famously chose it to avoid naming it the "Albanian Generals Problem" (*ref. [80]*).

### Where BFT *Is* vs. *Is Not* Used

| Context | Is BFT Used? | Why? |
|---|---|---|
| **Aerospace / Spaceflight** | **Yes** | Cosmic radiation flips bits in memory/registers; requires specialized hardware redundancy (*refs. [81, 82]*) |
| **Multi-org / P2P systems (e.g., Bitcoin)** | **Yes** | No central authority; participants do not trust each other (*ref. [83]*) |
| **Datacenter databases / server apps** | **Rarely** | One organization controls all nodes; radiation negligible; BFT protocols are complex & expensive (*ref. [84]*) |
| **Web apps facing untrusted browsers** | **No** | Server is the central authority—use **input validation, sanitization, escaping** (SQLi/XSS defense), not BFT |
| **Software bugs** | **Poor fit** | BFT needs **`> 2/3` supermajority** (e.g., 4 nodes to tolerate 1 fault). Running the same code on all 4 means the same bug hits all 4—you would need **4 independent implementations**! |
| **Security compromises** | **Poor fit** | Same software → attacker exploiting 1 node can exploit all. Use **authentication, access control, encryption, firewalls** |

---

## 6. Weak Forms of Lying

Even when we skip full BFT, production systems should still protect against **accidental corruption, bugs, and bad configs**—what Kleppmann calls *weak forms of lying* (*Book p. 306 | PDF p. 328*):

1. **Application-level checksums:** Corrupted packets occasionally evade TCP/UDP checksums (*refs. [85–87]*). Adding CRC/hash checksums inside application protocols catches silent wire corruption.
2. **Protocol parsing & input sanity checking:** Validate numeric ranges, field formats, and enforce string/payload length limits to prevent crashes or DoS from huge allocations (*ref. [85]*).
3. **Multiple NTP servers:** NTP queries multiple independent servers and discards outliers via majority agreement (*ref. [37]*).

---

## 7. System Model and Reality

To design and prove distributed algorithms without drowning in hardware details, researchers define a **system model**—a formal abstraction of the assumptions an algorithm may make (*Book pp. 306–308 | PDF pp. 328–330*).

### Timing Models (Three Options)

| Model | Assumptions | Realism |
|---|---|---|
| **Synchronous** | Bounded network delay, bounded process pauses, bounded clock error (*not zero, just a fixed upper bound*, *ref. [88]*) | **Unrealistic** for most practical systems |
| **Partially Synchronous** | Behaves synchronously *most* of the time; occasionally exceeds bounds (*ref. [88]*) | **Most realistic** for real-world systems |
| **Asynchronous** | **No timing assumptions** and no clock (algorithms cannot even use timeouts!) | Very restrictive; simplifies proofs but limits what's solvable |

### Node Fault Models (Three Options)

| Model | Assumptions |
|---|---|
| **Crash-stop** | A node may crash at any moment and is **gone forever** (never comes back) |
| **Crash-recovery** | A node may crash and **restart later**; **stable storage** (nonvolatile disk) survives, in-memory state is lost |
| **Byzantine (arbitrary)** | A node may do absolutely anything—including lying, forging, and sending conflicting messages |

> **Most useful real-world combination:** **Partially synchronous timing + crash-recovery node faults** (*Book p. 308 | PDF p. 330*).

---

## 8. Correctness Properties: Safety vs. Liveness

Once you have a system model, you define what it means for an algorithm to be **correct** via formal properties (*Book pp. 308–309 | PDF pp. 330–331*).

Using the **fencing token generator** as an example:
1. **Uniqueness:** No two requests ever receive the same fencing token. *(Safety)*
2. **Monotonic sequence:** If request `x` completed before request `y` began, then `token(x) < token(y)`. *(Safety)*
3. **Availability:** A non-crashing node that requests a fencing token *eventually* receives a response. *(Liveness)*

### Formal Distinction (*ref. [90]*)

| Property | Informal Slogan | Formal Test | Under Faults |
|---|---|---|---|
| **Safety** | *"Nothing bad happens"* | If violated, you can point to the **exact moment** it broke; the violation is **permanent and irreversible** | **Must ALWAYS hold** in all situations of the system model (*ref. [88]*), even if all nodes crash or the network dies |
| **Liveness** | *"Something good eventually happens"* | May fail to hold *right now* (e.g., request still waiting), but there is always hope it will hold in the future (keyword: **"eventually"**) | **May carry caveats**—e.g., holds only when a majority of nodes are alive and the network eventually heals |

*(Note: Eventual consistency—ref. [89]—is a liveness property.)*

```mermaid
flowchart TD
    Algo["Distributed Algorithm Correctness\n(e.g., Fencing Token Generator)"]
    S["Safety Properties\n('Nothing bad happens')"]
    L["Liveness Properties\n('Something good eventually happens')"]

    S1["Uniqueness: no duplicate tokens"]
    S2["Monotonicity: tx < ty if x precedes y"]
    L1["Availability: non-crashing caller eventually gets token"]

    SNote["MUST ALWAYS hold\n(even during network outage)"]
    LNote["May require caveats\n(majority alive + network heals)"]

    Algo --> S
    Algo --> L
    S --> S1
    S --> S2
    L --> L1
    S1 & S2 --> SNote
    L1 --> LNote
```

*Diagram explanation:* Correctness splits cleanly into safety (permanent invariants that must never break, even mid-outage) and liveness (progress guarantees that hold once conditions recover).

---

## 9. Mapping System Models to the Real World

A system model is a **useful simplification**, not physical law (*Book pp. 309–310 | PDF pp. 331–332*):

- Crash-recovery assumes stable storage survives crashes—yet disks get corrupted, operators accidentally wipe files (*ref. [91]*), and SSD firmware bugs hide drives across reboots (*ref. [92]*).
- A quorum algorithm breaks catastrophically if a restarted node suffers **"amnesia"** (forgets data it previously promised it wrote durably).
- Real implementations must still guard against "impossible" model violations—even if the fallback is failing loudly and paging an operator (Kleppmann quotes a memorable real-world comment: `printf("Sucks to be you"); exit(666)`, *ref. [93]*).

**Theoretical proofs and empirical testing are equally important:** proofs catch subtle timing/ordering flaws that tests miss; fault-injection testing catches real-world gaps where hardware breaks the model (*Book p. 310 | PDF p. 332*).

---

## 10. Key Takeaways

1. **No lone-node truth:** A node cannot trust its own view of health or leadership; **majority quorums (`> n/2`)** define truth (*Book pp. 300–301 | PDF pp. 322–323*).
2. **Leases need fencing tokens:** A GC pause can leave a client acting on an expired lease. Issue monotonically increasing **fencing tokens** and **reject stale tokens on the storage server** (*Book pp. 301–304 | PDF pp. 323–326*).
3. **BFT is rarely the right tool in datacenters:** Use auth, encryption, and input validation against attackers; use **weak-lying defenses** (app checksums, sanity checks, multi-NTP outlier rejection) against accidental corruption (*Book pp. 304–306 | PDF pp. 326–328*).
4. **Pick a realistic system model:** **Partially synchronous + crash-recovery** models real-world servers best (*Book pp. 306–308 | PDF pp. 328–330*).
5. **Separate safety from liveness:** Safety must *never* break; liveness must hold *eventually* when faults subside (*Book pp. 308–309 | PDF pp. 330–331*).
6. **Respect the gap between model and hardware:** Prove inside the model, then test outside it (*Book pp. 309–310 | PDF pp. 331–332*).

---

*Previous:* [03-Unreliable-Clocks.md](./03-Unreliable-Clocks.md) | *Next:* [05-Tradeoffs-and-Summary.md](./05-Tradeoffs-and-Summary.md)
