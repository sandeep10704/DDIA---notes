# 03 — Scalability

> **Source:** `Book pp. 10–18 | PDF pp. 32–40` (Chapter 1: Scalability)

---

## 1. Fundamentals: Scalability Is Not a One-Dimensional Label

Even if a system runs reliably today, it may break as usage grows—say from 10,000 to 100,000 concurrent users, from 1 million to 10 million, or when processing vastly larger data volumes (`Book p. 10 | PDF p. 32`). **Scalability** describes a system's ability to cope with **increased load**.

Crucially, scalability is **not a binary property**. Saying *"System X is scalable"* or *"System Y doesn't scale"* is meaningless (`Book p. 10 | PDF p. 32`). The meaningful engineering questions are:

1. *"If the system grows in a **particular way**, what are our options for coping with that growth?"*
2. *"How can we **add computing resources** to handle the additional load?"*

To answer these rigorously, Chapter 1 breaks scalability into three steps: **Describing Load**, **Describing Performance**, and **Approaches for Coping with Load**.

---

## 2. Describing Load (`Book pp. 11–13 | PDF pp. 33–35`)

Load is captured with a concise set of numeric **load parameters**, chosen specifically for your system's architecture (`Book p. 11 | PDF p. 33`). Examples include:

- Requests per second (RPS) to a web server
- Ratio of reads to writes in a database
- Number of simultaneously active users in a chat room
- Cache hit rate
- Extreme-case distribution (not just averages!)

### Case Study: Twitter's Home Timeline (Nov 2012 Data)

Kleppmann uses Twitter's architecture (Raffi Krikorian, QCon San Francisco, Nov 2012, Ref [16]) to show why load parameters matter (`Book pp. 11–13 | PDF pp. 33–35`).

#### Baseline Operations & Published Load Numbers (`Book pp. 11–12 | PDF pp. 33–34`)

| Operation | Description | Nov 2012 Load Parameter |
| :--- | :--- | :--- |
| **Post tweet** | User publishes a tweet to their followers | **4.6k req/sec** avg, **>12k req/sec** peak |
| **Home timeline** | User reads tweets posted by everyone they follow | **300k req/sec** |
| **Average read:write ratio** | Home timeline reads per published tweet | **~65.2 : 1** *(derived: 300k / 4.6k)* |
| **Average followers / user** | Mean fan-out factor per tweet | **~75 followers** *(derived from 345k / 4.6k)* |
| **Extreme follower count** | Celebrity accounts | **>30 million** followers *(Fig. 1-3 notes up to 31M)* |
| **Delivery SLA target** | Goal to deliver tweet to follower timelines | **Within 5 seconds** (`Book p. 13 \| PDF p. 35`) |

Notice the real bottleneck is **not** tweet ingestion itself (12k writes/sec peak is manageable); it is **fan-out**—a term borrowed from electrical engineering, meaning the number of requests to other services required to serve one incoming request (`Book p. 11 | PDF p. 33`, footnote ii).

#### Approach 1: Fan-out on Read (Pull Model)

Tweets are simply appended to a global collection (`Book p. 11 | PDF p. 33`). When a user opens their home timeline, the database joins `tweets`, `users`, and `follows` to merge tweets from everyone they follow, sorted by time:

```sql
-- Exact query pattern from Book p. 11 | PDF p. 33
-- (Note: book prose states "sorted by time", though the illustrative SQL omits ORDER BY tweets.timestamp DESC.)
SELECT tweets.*, users.* FROM tweets
  JOIN users   ON tweets.sender_id = users.id
  JOIN follows ON follows.followee_id = users.id
  WHERE follows.follower_id = current_user
```

Schema adapted from **Figure 1-2** (`Book p. 12 | PDF p. 34`):
- `follows(follower_id, followee_id)` — e.g., `(17055506, 12)`
- `users(id, screen_name, profile_image)` — e.g., `(12, "jack", "1234567.jpg")`
- `tweets(id, sender_id, text, timestamp)` — e.g., `(20, 12, "just setting up my twttr", 1142974214)`

```mermaid
flowchart LR
    Post["User Posts Tweet (4.6k/s avg)"] --> GlobalDB[("Global Tweets Table")]
    Reader["User Reads Timeline (300k/s)"] --> Join["Query: Join follows + users + tweets, sort"]
    GlobalDB --> Join
    Join --> Response["Merged Home Timeline"]
```

*Explanation:* In Approach 1 (pull / fan-out on read), writes are cheap (one row insert), but reads are expensive (300k/sec complex joins). Twitter's initial version used this approach and struggled to keep up with home timeline query load (`Book p. 12 | PDF p. 34`).

#### Approach 2: Fan-out on Write (Push Model — Adapted from Figure 1-3)

Maintain a **precomputed mailbox/cache** for every user's home timeline (`Book p. 12 | PDF p. 34`). On publish, look up all followers and insert the tweet into each follower's timeline cache. Reading a home timeline becomes a fast, precomputed lookup.

```mermaid
flowchart LR
    Post["User Posts Tweet (4.6k writes/s)"] --> AllTweets["All Tweets Queue (T8..T1)"]
    AllTweets --> Fanout["Fan-out Service (deliver to each follower)"]
    Fanout -->|"345k writes/s avg (up to 31M/tweet)"| R1["Timeline Cache: User 1 (T7, T5, T3, T1)"]
    Fanout --> R2["Timeline Cache: User 2 (T8, T6, T5)"]
    Fanout --> R3["Timeline Cache: User 3 (T8, T7, T5, T4, T3)"]
    R1 --> Read["Get Home Timeline (300k reads/s)"]
    R2 --> Read
    R3 --> Read
```

*Explanation:* Adapted from **Figure 1-3** (`Book p. 12 | PDF p. 34`). Because tweet publishes (4.6k/s avg) are nearly two orders of magnitude lower than timeline reads (300k/s), Twitter shifted work from read time to write time.

**Write Amplification Math (`Book pp. 12–13 | PDF pp. 34–35`):**

- **Average write amplification:** $4{,}600 \text{ tweets/s} \times 75 \text{ avg followers} = \mathbf{345{,}000 \text{ cache writes/s}}$.
- **Extreme celebrity burst:** One user with $30{,}000{,}000$ followers triggers **$>30{,}000{,}000$ cache writes** from a *single* tweet! Delivering within the 5-second target requires a peak burst exceeding **6 million writes/sec** for that single event alone *(derived: $30\text{M} / 5\text{s}$)*!
- **Crucial lesson:** **Averages hide extreme variance.** The decisive load parameter for Twitter is the **distribution of followers per user** (possibly weighted by how frequently each user tweets) (`Book p. 13 | PDF p. 35`).

#### Approach 3: The Hybrid Approach (Twitter's Solution)

Combine both approaches based on the follower-count distribution (`Book p. 13 | PDF p. 35`; revisited in Chapter 12):

```mermaid
flowchart TD
    Publish["Tweet Published"] --> Check{"Is Author a Celebrity (> threshold followers)?"}
    Check -->|"No (most users)"| Push["Fan-out on Write: Push to followers' timeline caches"]
    Check -->|"Yes (small subset, e.g., >30M followers)"| Store["Write once to global celebrity tweets store"]
    Read["User Opens Home Timeline"] --> FetchPush["Read precomputed timeline cache"]
    Read --> FetchPull["Pull recent tweets from followed celebrities"]
    FetchPush --> Merge["Merge & sort into final Home Timeline"]
    FetchPull --> Merge
```

*Explanation:* Regular users' tweets are pushed to followers' home timeline caches on write (fast reads, bounded write amplification), while a tiny subset of high-follower celebrity accounts skip write-time fan-out and are fetched and merged at read time—eliminating massive write spikes while preserving fast reads.

#### Comparison of Twitter Fan-out Approaches

| Criterion | Pull (Fan-out on Read) | Push (Fan-out on Write) | Hybrid (Twitter Final) |
| :--- | :--- | :--- | :--- |
| **Write cost** | $O(1)$ per tweet | $O(\text{followers})$ per tweet | $O(\text{followers})$ for normal; $O(1)$ for celebrities |
| **Read cost** | High (join + merge + sort across all followees) | Very low ($O(1)$ cache lookup) | Low (cache lookup + merge small celebrity set) |
| **Celebrity tweet impact** | Minimal | Severe (30M+ writes, 5 s target stressed) | Controlled (zero push storm) |
| **Implementation complexity** | Low | Medium (cache consistency, backpressure) | Higher (two code paths + merge logic) |
| **Best for** | Write-heavy or small read:write ratios | Read-heavy with uniform follower counts | Read-heavy with **heavy-tailed** follower distribution |

---

## 3. Describing Performance (`Book pp. 13–17 | PDF pp. 35–39`)

Once load parameters are defined, there are **two ways** to ask what happens when load increases (`Book p. 13 | PDF p. 35`):

1. **Keep resources fixed:** Increase a load parameter (CPU, memory, network unchanged) — how is performance affected?
2. **Keep performance fixed:** Increase a load parameter — how many additional resources are needed to maintain the same performance?

### Throughput vs. Response Time (`Book pp. 13–14 | PDF pp. 35–36`)

- **Batch systems (e.g., Hadoop):** Care primarily about **throughput** (records processed per second, or total job runtime on a fixed dataset). *Footnote iii (`Book p. 13 | PDF p. 35`):* ideally $\text{job time} = \text{dataset size} / \text{throughput}$, though real jobs run slower due to **skew** (uneven data distribution) and waiting for the slowest task.
- **Online systems (web services, APIs):** Care primarily about **response time**—the total time between a client sending a request and receiving a response.

> **Sidebar: Latency vs. Response Time (`Book p. 14 | PDF p. 36`, Ref [17])**
> - **Response time** is what the **client sees**: actual processing time (*service time*) **+** network delays **+** queueing delays.
> - **Latency** is strictly the duration a request sits **waiting** to be handled (*latent*, awaiting service).
> *(Note: People often use the terms loosely in conversation, but keeping the distinction clear matters when diagnosing slowness.)*

### Why Response Time Is a Distribution, Not a Single Number

Even identical repeated requests show random variation (`Book p. 14 | PDF p. 36`) caused by:

- OS context switches to background processes
- Network packet loss and TCP retransmissions
- Garbage collection (GC) pauses
- Memory page faults forcing disk reads
- Physical phenomena such as **mechanical vibrations in a server rack** causing 500 ms disk latency spikes (Sommers, Ref [18] — `Book p. 14 | PDF p. 36`)

### Arithmetic Mean vs. Percentiles (`Book pp. 14–15 | PDF pp. 36–37`)

The **arithmetic mean** ("average") obscures how many users actually experienced a given delay because outliers skew it heavily (`Book p. 14 | PDF p. 36`). **Figure 1-4** (`Book p. 14 | PDF p. 36`) shows 100 sample requests where a handful of slow outliers pull the mean well above the typical request.

**Percentiles** solve this: sort all response times from fastest to slowest:

| Metric | Meaning | Interpretation Example |
| :--- | :--- | :--- |
| **p50 (median)** | 50th percentile | Half of requests are faster, half are slower. *(Note: across multiple requests in a single page load, the odds that at least one exceeds p50 are far higher than 50%!)* |
| **p95** | 95th percentile | If `p95 = 1.5 s`, 95 of 100 requests finish in `< 1.5 s` and 5 take `≥ 1.5 s` (`Book p. 15 \| PDF p. 37`). |
| **p99** | 99th percentile | 1 in 100 requests is slower than this threshold. |
| **p99.9 (p999)** | 99.9th percentile | 1 in 1,000 requests is slower than this threshold. |

High percentiles (`p95`, `p99`, `p999`) are called **tail latencies** (`Book p. 15 | PDF p. 37`).

### Why Tail Latencies Matter: Amazon's Evidence (`Book p. 15 | PDF p. 37`)

- **Internal SLA at p99.9:** Amazon defines internal service response-time requirements at **`p99.9`** (1 in 1,000) because the users experiencing the slowest responses are often the ones with the **most data in their accounts** (most historical purchases)—i.e., **the most valuable customers** (Dynamo paper, DeCandia et al., Ref [19]).
- **Revenue impact:** Every **100 ms increase** in response time reduced Amazon sales by **1%** (Linden, Ref [20]).
- **Satisfaction impact:** Other studies report a **1-second slowdown** cuts a customer satisfaction metric by **16%** (Everts, Ref [21]; Brutlag, Ref [22]).
- **Diminishing returns at p99.99:** Optimizing `p99.99` (1 in 10,000) was judged too expensive because random external events beyond engineering control dominate that slice (`Book p. 15 | PDF p. 37`).

### SLOs and SLAs (`Book p. 15 | PDF p. 37`)

- **SLO (Service Level Objective):** An internal target defining expected performance/availability.
- **SLA (Service Level Agreement):** A formal contract (often with refunds/penalties) specifying uptime and latency targets—for example: *"service is considered 'up' if median response time `< 200 ms` and `p99 < 1 s`, with ≥ 99.9% uptime."*

### Queueing Delays & Head-of-Line Blocking (`Book pp. 15–16 | PDF pp. 37–38`)

High percentiles are frequently dominated by **queueing delays**. Because a server can run only a limited number of operations in parallel (e.g., bounded by CPU cores), a few slow requests tie up resources and hold back subsequent fast requests—a phenomenon called **head-of-line blocking**.

**Measurement Pitfall:** Always measure response times on the **client side** (`Book p. 16 | PDF p. 38`). When running artificial load tests, the generator must send requests **independently of response time** (open-loop load generation); if it waits for each previous response before sending the next (closed-loop), queues stay artificially short and measurements hide tail-latency blowups (Treat, Ref [23] — `Book p. 16 | PDF p. 38`).

---

## 4. Tail Latency Amplification (`Book pp. 16–17 | PDF pp. 38–39`)

When a single end-user request triggers **multiple parallel backend calls**, the overall response cannot finish until the **slowest** backend call completes (Dean & Barroso, *"The Tail at Scale"*, Ref [24]). Even if individual backend calls are rarely slow, the probability that the user waits for *at least one* slow call grows rapidly with fan-out!

```mermaid
flowchart LR
    User["End-User Request (waits for slowest = 487 ms)"]
    Web["Web Application"]
    B1["Backend 1: 92 ms"]
    B2["Backend 2: 76 ms"]
    B3["Backend 3: 103 ms"]
    B4["Backend 4: 143 ms"]
    B5["Backend 5: 86 ms"]
    B6["Backend 6: 487 ms (SLOW OUTLIER)"]
    B7["Backend 7: 133 ms"]

    User --> Web
    Web --> B1
    Web --> B2
    Web --> B3
    Web --> B4
    Web --> B5
    Web --> B6
    Web --> B7
```

*Explanation:* Adapted from **Figure 1-5** (`Book p. 17 | PDF p. 39`). Six of the seven backend calls return between 76 ms and 143 ms, yet the entire end-user request stalls for **487 ms** waiting on Backend 6.

### Technical Depth: Tail Latency Amplification Formula

*Additional formula derivation quantifying the book's concept:*
Assume an end-user request fans out in parallel to $n$ independent backend calls, each with probability $p$ of being "slow" (exceeding target latency $T$):

- Probability all $n$ calls are fast: $(1 - p)^n$
- Probability **at least one** call is slow:

$$P(\text{end-user request slow}) = 1 - (1 - p)^n$$

| Parallel Calls ($n$) | Backend `p95` ($p = 0.05$) | Backend `p99` ($p = 0.01$) | Backend `p99.9` ($p = 0.001$) |
| :--- | :--- | :--- | :--- |
| **1** | 5.00% | 1.00% | 0.10% |
| **5** | 22.62% | 4.90% | 0.50% |
| **7** *(Figure 1-5)* | 30.17% | 6.79% | 0.70% |
| **10** | 40.13% | 9.56% | 1.00% |
| **50** | 92.31% | 39.50% | 4.88% |
| **100** | **99.41%** | **63.40%** | **9.52%** |

*Key insight:* With 100 independent backend calls, even a backend hitting `p99` (99% fast) produces a **63.4% chance** that the user experiences a slow end-user request! (In real clusters, correlated slowdowns across shared switches or services can push this even higher or occasionally cluster slow requests together.)

---

## 5. Computing Percentiles in Practice (`Book p. 16 | PDF p. 38`)

Monitoring dashboards typically track rolling windows (e.g., last 10 minutes) updated every minute (`Book p. 16 | PDF p. 38`).

- **Naïve approach:** Store every response time and sort the entire list each minute (excessive RAM/CPU at scale).
- **Streaming approximation algorithms** (constant/small memory and CPU):
  - **Forward decay** (Cormode et al., Ref [25])
  - **t-digest** (Dunning & Ertl, Ref [26])
  - **HdrHistogram** (Gil Tene, Ref [27])

### Critical Mathematical Pitfall: Never Average Percentiles!

**Averaging percentiles** across machines or across time buckets is **mathematically meaningless** (Schwartz, Ref [28] — `Book p. 16 | PDF p. 38`). The correct way to aggregate latency data is to **merge (add) the underlying histograms**.

*Additional concrete counterexample — not in book:*
- Machine A handles **1 request** taking **1,000 ms** → `p50 = 1,000 ms`.
- Machine B handles **99 requests** taking **10 ms** each → `p50 = 10 ms`.
- Naïve average of medians: $(1{,}000 + 10) / 2 = \mathbf{505 \text{ ms}}$.
- True combined median across all 100 requests: **10 ms** (error factor: **50.5×**!).

### Additional Implementation Example — Not in Book (Python)

```python
import math

def percentile(values: list[float], pct: float) -> float:
    """Exact nearest-rank percentile for educational illustration.
    Statically reviewed, not executed (python3 unavailable in this sandbox).
    """
    if not values:
        raise ValueError("Empty sample")
    if not (0.0 <= pct <= 100.0):
        raise ValueError("pct must be in [0, 100]")
    ordered = sorted(values)
    idx = max(0, math.ceil((pct / 100.0) * len(ordered)) - 1)
    return ordered[idx]

def tail_amplification(p_slow: float, fanout: int) -> float:
    """Probability at least one of `fanout` independent calls is slow."""
    return 1.0 - (1.0 - p_slow) ** fanout

# Demonstration of the averaging-percentiles fallacy
machine_a = [1000.0]
machine_b = [10.0] * 99
naive_avg_p50 = (percentile(machine_a, 50) + percentile(machine_b, 50)) / 2
true_p50 = percentile(machine_a + machine_b, 50)
print(f"Naive avg p50: {naive_avg_p50:.1f} ms | True combined p50: {true_p50:.1f} ms")
print(f"7 calls at p99 -> {tail_amplification(0.01, 7) * 100:.2f}% slow end-user requests")
```

---

## 6. Approaches for Coping with Load (`Book pp. 17–18 | PDF pp. 39–40`)

An architecture tuned for `1×` load is unlikely to survive **`10×` load**. Fast-growing services typically must **rethink their architecture every order of magnitude** (or even more frequently) (`Book p. 17 | PDF p. 39`).

### Scaling Up vs. Scaling Out

| Dimension | Scaling Up (Vertical Scaling) | Scaling Out (Horizontal / Shared-Nothing) |
| :--- | :--- | :--- |
| **Definition** | Move to a more powerful single machine (more CPU/RAM/NVMe) | Distribute load across multiple smaller machines |
| **Operational simplicity** | Much simpler (no network partitions, distributed locks, or rebalancing) | Higher complexity (especially for **stateful** data systems) |
| **Cost curve** | Cheap initially, **very expensive** at the high end | Better price/performance at very large scale |
| **Hard ceiling** | Bounded by largest available hardware | Scales much further (subject to coordination bottlenecks) |
| **Pragmatic reality** | Best default until cost or high availability forces distribution (`Book p. 18 \| PDF p. 40`) | Best combined with vertical sizing: a few beefy nodes beat hundreds of tiny VMs (`Book p. 17 \| PDF p. 39`) |

### Elastic vs. Manual Scaling (`Book p. 17 | PDF p. 39`)

| Mode | How It Works | Best For | Trade-off |
| :--- | :--- | :--- | :--- |
| **Elastic** | Automatically adds computing resources upon detecting load spikes | Highly unpredictable or bursty traffic | More moving parts; potential unexpected churn or cost spikes |
| **Manual** | Humans analyze capacity trends and explicitly add machines | Predictable, steady growth | Simpler; fewer operational surprises (cross-ref Ch. 6 rebalancing, `p. 209`) |

### Stateless vs. Stateful Distribution (`Book p. 18 | PDF p. 40`)

Distributing **stateless services** across machines is straightforward. Distributing **stateful data systems** introduces significant complexity (replication lag, partitioning, consensus, partial failures). Common wisdom until recently: keep databases on a single node (scale up) until cost or high availability forces distribution—though improving abstractions continue lowering the barrier (`Book p. 18 | PDF p. 40`).

### No "Magic Scaling Sauce" — The Throughput Equivalence Trap (`Book p. 18 | PDF p. 40`)

There is **no generic, one-size-fits-all scalable architecture**. Kleppmann contrasts two systems with the **exact same raw byte throughput** of **100 MB/s** (decimal SI):

| Metric | Workload A: High-Frequency Small Requests | Workload B: Low-Frequency Huge Transfers |
| :--- | :--- | :--- |
| **Request profile** | **100,000 req/s × 1 kB** | **3 req/min × 2 GB** |
| **Raw throughput** | $100{,}000 \times 1\text{ kB/s} = \mathbf{100 \text{ MB/s}}$ | $(3 \times 2\text{ GB}) / 60\text{ s} = \mathbf{100 \text{ MB/s}}$ |
| **Primary bottlenecks** *(clarification)* | Connection handling, syscalls, interrupts, metadata lookups, lock contention, p99 latency | Disk/network bandwidth saturation, streaming buffers, memory pressure, long request timeouts |
| **Resulting architecture** | Vastly different from Workload B! | Vastly different from Workload A! |

A scalable architecture is built around **assumptions of which operations are common vs. rare** (the load parameters). If those assumptions are wrong, scaling effort is wasted—and for an **early-stage startup**, premature scaling for hypothetical future load can be actively counterproductive compared to rapid product iteration (`Book p. 18 | PDF p. 40`).

---

## Navigation

- **Previous:** [02-Reliability.md](02-Reliability.md)
- **Next:** [04-Maintainability.md](04-Maintainability.md)
