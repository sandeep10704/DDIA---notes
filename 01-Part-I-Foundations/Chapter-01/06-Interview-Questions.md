# 06 — Interview Questions (35 Questions with Detailed Answers)

> **Coverage:** Complete Chapter 1 (`Book pp. 3–25 | PDF pp. 25–47`).
> **Structure:** 10 Beginner · 10 Intermediate · 10 Advanced · 5 Scenario-Based System Design Questions.
> All answers emphasize **first-principles reasoning** and cite relevant book pages where concepts appear.

---

## Part A: Beginner Questions (1–10)

### Q1. What is the difference between a data-intensive application and a compute-intensive application?
**Answer:** A compute-intensive application is primarily bottlenecked by raw CPU cycles (e.g., cryptographic hashing, 3D rendering, physics simulations). A data-intensive application is bottlenecked by the **amount of data**, the **complexity of data**, and the **speed at which data changes** (`Book p. 3 | PDF p. 25`). Most modern web, SaaS, e-commerce, and social applications are data-intensive—CPU speed is rarely the main constraint; storage, indexing, consistency, caching, and reliable delivery dominate.

### Q2. What are the five standard building blocks of data-intensive applications?
**Answer:** (`Book p. 3 | PDF p. 25`)
1. **Databases** — persist data so it can be retrieved later.
2. **Caches** — remember results of expensive operations to speed up reads.
3. **Search indexes** — support keyword searches and multi-field filtering.
4. **Stream processing** — send messages asynchronously to other processes.
5. **Batch processing** — periodically crunch large volumes of accumulated data.

### Q3. What is the difference between functional and nonfunctional requirements?
**Answer:** **Functional requirements** specify *what* the system should do (e.g., store a tweet, search products, send an email). **Nonfunctional requirements** specify general quality attributes *under which* the system operates—such as security, **reliability**, compliance, **scalability**, compatibility, and **maintainability** (`Book p. 22 | PDF p. 44`). Functional requirements drive APIs and business logic; nonfunctional requirements drive architecture, failure handling, and operational design.

### Q4. How do reliability, scalability, and maintainability differ?
**Answer:** (`Book p. 6 | PDF p. 28`)
- **Reliability:** Continuing to work correctly (accurate function, acceptable performance, security) even when faults occur.
- **Scalability:** Having reasonable strategies to handle growth in data volume, traffic volume, or complexity without breaking performance.
- **Maintainability:** Making it easy for engineering and operations teams to operate, understand, and adapt the system over time.

### Q5. What is the difference between a fault and a failure?
**Answer:** A **fault** is a single component deviating from its specification (e.g., one dead hard drive or a crashed worker container). A **failure** is when the **system as a whole** stops providing the required service to the user (`Book pp. 6–7 | PDF pp. 28–29`). Because faults cannot be prevented 100% of the time, reliable architectures use fault-tolerance mechanisms to stop faults from escalating into failures.

### Q6. Name the three main sources of faults in software systems.
**Answer:** (`Book pp. 7–10 | PDF pp. 29–32`)
1. **Hardware faults** (crashing disks, faulty RAM, power outages, unplugged cables).
2. **Software errors** (systematic bugs, runaway resource consumption, cascading failures, broken assumptions).
3. **Human errors** (misconfigurations, operator mistakes, faulty deployments—the leading cause of real outages).

### Q7. Why is saying "System X is scalable" meaningless by itself?
**Answer:** Scalability is **not a one-dimensional label** (`Book p. 10 | PDF p. 32`). A system might scale effortlessly along one dimension (e.g., read traffic) while collapsing along another (e.g., hot-key writes or celebrity fan-out). Meaningful statements specify **load parameters**: *"If the system grows in this particular way, how do we cope, and how can we add resources to handle it?"*

### Q8. What is the difference between latency and response time?
**Answer:** Per Kleppmann's sidebar (`Book p. 14 | PDF p. 36`):
- **Response time** is the total duration seen by the **client**—actual processing (*service time*) + network delays + queueing delays.
- **Latency** is strictly the duration a request sits **waiting** to be handled (*latent*, awaiting service).

### Q9. What is the difference between throughput and response time, and which systems prioritize each?
**Answer:** **Throughput** measures volume processed per unit time (e.g., records/sec or total job runtime on a fixed dataset) and is the primary metric for **batch systems** like Hadoop (`Book p. 13 | PDF p. 35`). **Response time** measures end-to-end wait time for an individual request and is the primary metric for **online interactive systems** (web apps, APIs).

### Q10. What are the three core pillars of maintainability?
**Answer:** (`Book p. 19 | PDF p. 41`)
1. **Operability:** Make it easy for operations teams to keep the system running smoothly.
2. **Simplicity:** Make it easy for new engineers to understand the system by removing accidental complexity (not necessarily simplifying the UI).
3. **Evolvability:** Make it easy to adapt the system for unanticipated future requirements (extensibility, modifiability, plasticity).

---

## Part B: Intermediate Questions (11–20)

### Q11. Why does Kleppmann group databases, caches, and message queues together under "data systems"?
**Answer:** Two reasons (`Book p. 4 | PDF p. 26`): (1) **Product boundaries are blurring**—Redis is an in-memory store commonly used as a message queue, and Kafka is a message queue with database-like durability. (2) **Composite architectures are now standard**—a single tool rarely satisfies all requirements, so application code stitches together specialized components (e.g., primary DB + Memcached + Elasticsearch) behind one API, effectively creating a bespoke data system.

### Q12. Why does a hard disk MTTF of 10–50 years still produce daily disk failures in large clusters?
**Answer:** Failure rate scales linearly with cluster size: $\lambda = N / \text{MTTF}$ (`Book p. 7 | PDF p. 29`). With $N = 10{,}000$ disks and an average MTTF around 27.4 years (10,000 days), expected failures are $10{,}000 / 10{,}000 = 1$ disk/day (between ~0.55/day at 50 yr and ~2.74/day at 10 yr). At scale, hardware faults are routine daily events, not rare accidents.

### Q13. Why are software errors typically more dangerous than hardware faults?
**Answer:** Hardware faults are usually **random and uncorrelated** across machines—two independent disks rarely die at the exact same second (`Book p. 8 | PDF p. 30`). Software errors are **systematic and correlated**: a bug triggered by a specific bad input or edge condition (like the June 30, 2012 leap second Linux kernel bug) can crash or hang *every* node running that code simultaneously, defeating node-level redundancy.

### Q14. What is the advantage of deliberately inducing faults in production (e.g., Netflix Chaos Monkey)?
**Answer:** Error-handling code is rarely exercised during normal operation, and empirical studies show many critical failures stem from broken error handling (`Book p. 7 | PDF p. 29`). Randomly terminating instances continuously tests recovery mechanisms under realistic conditions, exposing fragile assumptions before a genuine outage occurs.

### Q15. Explain the trade-off between Twitter's fan-out on read (pull) and fan-out on write (push).
**Answer:** (`Book pp. 11–13 | PDF pp. 33–35`)
- **Pull (Approach 1):** Posting a tweet is $O(1)$, but reading a home timeline (300k req/sec) requires joining `tweets`, `users`, and `follows` and sorting—expensive at read time.
- **Push (Approach 2):** Reading a home timeline is a cheap precomputed cache lookup, but posting a tweet (4.6k/sec avg) fans out across followers (~75 avg → **345k cache writes/sec**). This wins for average users because reads are ~65× writes, **but fails catastrophically for extreme celebrities** (>30M followers → >30M writes per tweet).

### Q16. Why did the average follower count (~75) mislead architects in the Twitter example?
**Answer:** Averages conceal **extreme skew / heavy-tailed distributions** (`Book pp. 12–13 | PDF pp. 34–35`). While 4.6k tweets/sec × 75 avg followers yields 345k writes/sec, a single celebrity with >30 million followers posting one tweet generates **>30 million writes**—over 6 million writes/sec if delivered within Twitter's 5-second target. The *distribution* of followers per user (not the mean) is the real load parameter.

### Q17. Why is the arithmetic mean a poor metric for web-service response times compared to percentiles?
**Answer:** The arithmetic mean blurs together fast typical requests with slow outliers and never tells you *how many* users experienced a given delay (`Book p. 14 | PDF p. 36`). Percentiles (`p50`, `p95`, `p99`, `p99.9`) expose the actual distribution: `p50` describes the typical request, while `p95`/`p99`/`p99.9` expose the tail affecting real users.

### Q18. Why did Amazon specify internal SLA targets at `p99.9` instead of `p99.99` or `p50`?
**Answer:** Customers experiencing the slowest `p99.9` requests are often the ones with the **most data in their accounts** (longest purchase history)—i.e., **Amazon's most valuable customers** (`Book p. 15 | PDF p. 37`). Even +100 ms cost ~1% of sales. However, pushing to `p99.99` (1 in 10,000) was deemed too expensive with diminishing returns because random uncontrollable events dominate that tail.

### Q19. Why can two systems with identical raw throughput (100 MB/s) require completely different architectures?
**Answer:** `Book p. 18 | PDF p. 40`: **100,000 req/s × 1 kB** and **3 req/min × 2 GB** both equal **100 MB/s** (SI). Yet the first is dominated by per-request overhead (syscalls, connection concurrency, locks, interrupts, tail latency), while the second is dominated by streaming I/O, disk/network saturation, buffer memory, and long timeouts. Raw throughput alone hides the true operational bottleneck.

### Q20. What is the difference between essential complexity and accidental complexity?
**Answer:** **Essential complexity** is inherent in the problem domain seen by users (e.g., tax laws, banking invariants). **Accidental complexity** arises solely from the implementation choices (e.g., tangled dependencies, ad-hoc cache races, boilerplate) (`Book p. 21 | PDF p. 43`). Simplicity means stripping away accidental complexity—often via clean **abstractions**—without reducing user-facing functionality.

---

## Part C: Advanced Questions (21–30)

### Q21. Why is averaging percentiles across machines or time windows mathematically wrong, and what should you do instead?
**Answer:** Percentiles are non-linear order statistics that discard sample counts and underlying value distributions (`Book p. 16 | PDF p. 38`). Counterexample: Machine A handles 1 request of 1,000 ms (`p50 = 1,000 ms`); Machine B handles 99 requests of 10 ms (`p50 = 10 ms`). Averaging gives `505 ms`, whereas the true combined median is **`10 ms`** (50.5× error!). Instead, **merge (add) the underlying histograms** or merge streaming sketches like **t-digest** or **HdrHistogram**.

### Q22. Derive the tail latency amplification formula and compute the impact for 50 parallel calls to a `p99` backend.
**Answer:** Assuming $n$ independent parallel backend calls, each exceeding latency threshold $T$ with probability $p$:
- Probability a single call is fast: $1 - p$.
- Probability all $n$ calls are fast: $(1 - p)^n$.
- Probability **at least one** call is slow (stalling the end-user request): $P(\text{slow}) = 1 - (1 - p)^n$.

For $n = 50$ and $p = 0.01$ (`p99`):
$$P(\text{slow}) = 1 - (0.99)^{50} \approx 1 - 0.6050 = \mathbf{39.50\%}$$
Nearly 4 in 10 end-user requests will wait on a slow outlier even though every backend meets its `p99` target individually!

### Q23. Why can closed-loop synthetic load generators hide severe tail latency problems?
**Answer:** In a closed-loop generator, each virtual client waits for the previous response before sending its next request (`Book p. 16 | PDF p. 38`, Ref [23]). When the server slows down, the client naturally throttles itself, keeping the server queue artificially short (*coordinated omission*). Real users keep arriving independently of server slowness—so load tests must use **open-loop** generation that fires requests independently of response times and measures latency on the **client side**.

### Q24. Explain how head-of-line blocking amplifies tail latency even for fast requests.
**Answer:** A server can process only a bounded number of concurrent operations (e.g., CPU cores, worker threads). When a few slow requests tie up those workers, subsequent **fast** requests sit in a queue waiting for them to finish (`Book pp. 15–16 | PDF pp. 37–38`). Thus, queueing delay—not service time—frequently dominates `p99`/`p99.9`, even for trivial operations.

### Q25. You are performing a zero-downtime rolling upgrade on a 5-node replicated database cluster. How do software fault tolerance, quorum capacity, and schema compatibility interact during the rollout?
**Answer:** Cloud/cluster software fault tolerance lets operators drain, patch, and restart nodes one by one without scheduled downtime (`Book p. 8 | PDF p. 30`). However, two subtle failure modes emerge during rollouts: (1) **Quorum/capacity margin** — draining node `k` temporarily drops available replicas (e.g., 5 → 4 leaves a 3-node majority with only 1 spare failure before stalling, foreshadowing Ch 9); and (2) **Mixed-version compatibility** — old and new binaries run side by side, exchanging RPCs and reading shared rows, so encoded schemas must stay both **backward and forward compatible** (foreshadowing Ch 4).

### Q26. Why do single-machine vertical scaling and manual scaling often beat horizontal elastic scaling initially?
**Answer:** Stateless services distribute easily, but distributing **stateful data systems** introduces replication lag, partitioning, rebalancing, and partial-failure complexity (`Book pp. 17–18 | PDF pp. 39–40`). High-end single machines remove distributed coordination entirely, and manual scaling avoids unexpected autoscaler churn/cost spikes when load growth is predictable. A pragmatic blend (several beefy nodes) often beats hundreds of tiny VMs.

### Q27. Design the human-error safety model for a production database CLI: how do you balance blast-radius guardrails against incident-response speed?
**Answer:** Kleppmann warns that overly restrictive guardrails backfire (`Book p. 9 | PDF p. 31`): under outage pressure, engineers bypass rigid tools via undocumented hacks, eliminating audit trails and increasing risk. A balanced design combines (a) **safe defaults & easy rollback** (dry-run previews, non-destructive soft deletes, decoupled sandbox), (b) **fast break-glass access** that explicitly logs who bypassed a safeguard and why, and (c) **automated telemetry** that catches bad state rapidly so humans can reverse mistakes cleanly.

### Q28. What distinguishes a "good abstraction" in data systems, and why is finding them harder in distributed systems?
**Answer:** A good abstraction hides massive implementation detail behind a clean, reusable façade (e.g., SQL hiding B-trees, locks, and crash recovery) so improvements benefit *all* callers (`Book p. 21 | PDF p. 43`). In distributed systems, partial failures, network delays, clock skew, and consistency trade-offs interact subtly—algorithms exist, but packaging them into leak-free, simple abstractions remains fundamentally hard.

### Q29. How does "data-system evolvability" differ from Agile code refactoring?
**Answer:** Traditional Agile techniques (TDD, refactoring) target local scope—a few files within a single application (`Book p. 22 | PDF p. 44`). Data-system evolvability applies agility at the **macro architecture level**: safely evolving pipelines, schemas, and multiple coordinated services (like migrating Twitter's home timeline from pull to push) while preserving live traffic and historical data.

### Q30. Compare the reliability budget and SLO trade-offs for (a) an early-stage consumer photo prototype vs. (b) a regulated payroll/tax-filing service. When is reducing reliability justified?
**Answer:** Deliberately reducing reliability is justified only when economics demand it **and the trade-off is conscious** (`Book p. 10 | PDF p. 32`). For **(a) an unproven prototype**, spending months on multi-region failover wastes runway when product-market fit is unknown—*except* if it holds irreplaceable user photos, where durable backups remain non-negotiable. For **(b) a payroll/tax service**, legal obligations, financial loss, and reputation damage make downtime or silent data corruption unacceptable, justifying higher engineering and infrastructure investment in redundancy, auditing, and rollback safety.

---

## Part D: Scenario-Based System Design Questions (31–35)

### Q31. Scenario: Social Feed App with Extreme Skew
**Prompt:** You're designing a microblogging platform with 500k timeline reads/sec, 8k posts/sec average, average 100 followers/user, and top influencers with 20M followers. Delivery SLA: within 5 seconds. Which fan-out strategy do you choose, and what are the exact numbers?

**Reasoning:**
- **Pure Pull (Approach 1):** Cheap writes (8k/s), but 500k timeline joins/sec at read time will crush the DB.
- **Pure Push (Approach 2):** Average write load = $8{,}000 \times 100 = 800{,}000$ cache writes/sec. However, **one** influencer post = 20,000,000 cache writes; delivering within 5 s demands **4,000,000+ writes/sec** for that single event—creating massive queue backpressure and tail-latency spikes (`Book pp. 12–13 | PDF pp. 34–35`).
- **Recommended: Hybrid Approach:** Define a follower threshold (e.g., 10k–100k followers, tuned by post frequency). Normal users push to followers' Redis/timeline caches on write; influencers write once to an authoritative celebrity tweet store. On timeline read, fetch precomputed cache + pull recent tweets from the small subset of followed influencers, then merge and sort.
- **Trade-off acknowledged:** Adds merge logic and two code paths (slightly lower simplicity/evolvability) in exchange for bounded write amplification and consistently fast reads.
- **Load parameter to monitor:** Follower-count distribution **weighted by tweet frequency** (an active mid-tier account can cause more total writes than a dormant celebrity).

### Q32. Scenario: E-Commerce Checkout Calling 12 Parallel Microservices
**Prompt:** A checkout page fans out to 12 independent backend microservices in parallel. Each service guarantees `p99 = 120 ms` (1% of calls exceed 120 ms). Leadership is baffled why checkout frequently misses its 120 ms target. Diagnose and propose fixes.

**Reasoning:**
- **Root cause (Tail Latency Amplification, `Book pp. 16–17 | PDF pp. 38–39`):**
  $$P(\text{checkout} > 120\text{ ms}) = 1 - (1 - 0.01)^{12} = 1 - 0.8864 = \mathbf{11.36\%}$$
  More than **1 in 9 checkouts** stalls past 120 ms even though *every* service hits its `p99` SLA! And if any calls share a bottleneck (DB lock, network switch), correlation worsens it.
- **Concrete mitigations:**
  1. **Tighten per-service SLOs** (e.g., `p99.9`, following Amazon's model, `Book p. 15 | PDF p. 37`) for the most valuable customers.
  2. **Reduce fan-out count:** Collapse overly chatty services or pre-aggregate read models/caches so checkout hits fewer dependencies.
  3. **Graceful degradation / optional calls:** Separate critical path (inventory, payment) from non-critical widgets (recommendations, loyalty banner) with short timeouts + cached fallbacks.
  4. **Hedged requests** *(beyond book, from Dean & Barroso Ref [24]):* Send a duplicate read after `p95` delay to a replica (only for idempotent reads).
  5. **Measure properly:** Client-side latency using **HDR histograms / t-digest**, never averaged percentiles (`Book p. 16 | PDF p. 38`).

### Q33. Scenario: Diagnosing a Composite Data System Going Out of Sync
**Prompt:** Your app writes orders to PostgreSQL, updates a Memcached cache, and indexes orders in Elasticsearch (`Book pp. 4–5 | PDF pp. 26–27`). Users occasionally report searching for an order they just placed and getting zero results, or seeing stale cached data after a retry. Why is this happening and how do you improve reliability & operability?

**Reasoning:**
- **Root cause:** Application-level dual writes lack atomicity. A crash, network timeout, or out-of-order retry between PostgreSQL, Memcached, and Elasticsearch leaves derived systems silently diverged.
- **Architectural fix:** Treat **PostgreSQL as the single source of truth** and use **change data capture (CDC)** (as depicted in Figure 1-1, `Book p. 5 | PDF p. 27`) or a durable event log (e.g., Kafka) to asynchronously apply idempotent updates to Elasticsearch and cache invalidations.
- **Reliability & operability additions:**
  - Add a **self-checking invariant job** comparing recent order IDs/counts between PostgreSQL and Elasticsearch (`Book p. 9 | PDF p. 31`).
  - Monitor **CDC lag** as a first-class SLO telemetry metric (`Book p. 10 | PDF p. 32`).
  - Build a **recompute/reindex tool** so operators can safely rebuild the search index or cache after any bug (`Book p. 10 | PDF p. 32`).

### Q34. Scenario: Early-Stage Startup Wants Multi-Region Sharded Microservices on Day 1
**Prompt:** A 4-person startup with 50 beta users proposes launching on sharded multi-region NoSQL + Kafka + 15 microservices to be "web-scale." Push back using Chapter 1 principles.

**Reasoning:**
- **Scalability misconception (`Book pp. 10, 18 | PDF pp. 32, 40`):** You do not yet have real **load parameters**—every scaling optimization rests on assumptions about common vs. rare operations. Wrong assumptions waste months building the wrong architecture.
- **Accidental complexity (`Book p. 21 | PDF p. 43`):** Distributing stateful services early introduces replication lag, partial failures, distributed debugging, and operational overhead—crushing **simplicity** and **evolvability** when the product needs rapid pivots.
- **Human error & operability (`Book pp. 9, 19–20 | PDF pp. 31, 41–42`):** A 4-person team cannot safely operate 15 microservices + distributed DBs; complex configs invite operator outages.
- **Recommended path:** Start with a **single vertically scaled relational database** (e.g., PostgreSQL), simple modular monolith, automated backups, clean abstractions, and client-side latency/error telemetry. Re-evaluate architecture at **each 10× order-of-magnitude jump** (`Book p. 17 | PDF p. 39`).

### Q35. Scenario: Preventing Human-Error Outages After a Major Config Mistake
**Prompt:** An on-call engineer accidentally pushed a bad routing config flag straight to production, causing a 2-hour outage. Management wants to "lock down production and require 5 approvals." Design a better socio-technical response using Chapter 1.

**Reasoning:**
- **Why locking down fails (`Book p. 9 | PDF p. 31`):** Overly restrictive processes encourage workarounds and slow emergency recovery without eliminating human error. Operator config errors are the #1 cause of internet outages (Ref [13]).
- **Layered Chapter 1 mitigations (`Book pp. 9–10 | PDF pp. 31–32`):**
  1. **Error-minimizing interfaces:** Schema-validated declarative configs with dry-run diffs that make safe edits easy and catch typos before apply.
  2. **Non-production sandbox:** Realistic staging environment replicating production topology to test routing changes safely.
  3. **Gradual rollout + blast-radius control:** Canary rollout (1% → 10% → 100%) with automatic error-rate gates.
  4. **Fast one-click rollback:** Restore prior known-good config in seconds instead of debugging forward.
  5. **Clear telemetry & alerts:** Real-time error-rate, latency (`p95`/`p99`), and invariant alerts detecting misbehavior in seconds, not hours.
  6. **Automated tests:** Pre-deploy integration checks verifying core routing invariants.

---

## Navigation

- **Previous:** [05-Tradeoffs-and-Summary.md](05-Tradeoffs-and-Summary.md)
- **Next:** [07-Revision-Notes.md](07-Revision-Notes.md)
