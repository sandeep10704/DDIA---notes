# 02 — Problems with Replication Lag

> Source: *Designing Data-Intensive Applications*, Chapter 5 (**Book pp. 161–167 | PDF pp. 183–189**).

---

## 1. Read Scaling and Eventual Consistency

In a **read-scaling architecture**, an application with mostly reads (and a small percentage of writes) adds many followers to distribute read queries across machines (Book pp. 161–162 | PDF pp. 183–184). However, this architecture only works practically with **asynchronous replication**—requiring synchronous confirmation from dozens of followers would mean any single node failure or network hiccup halts all writes.

With asynchronous replication, if a user reads from a lagging follower, they may see **outdated information** compared to the leader. The database temporarily shows inconsistent views, though if writes stop and we wait, followers will eventually catch up. This guarantee is known as **eventual consistency** (Book p. 162 | PDF p. 184; fn. iii notes the term was coined by Terry et al. `[24]` and popularized by Werner Vogels `[22]`, and applies equally to async relational followers as well as NoSQL systems).

> **Why "eventual" is dangerous:** The word *"eventually"* is deliberately vague—there is no bound on how far behind a replica may fall. Under normal conditions replication lag might be fractions of a second, but under heavy write load or network issues, lag can spike to **several seconds or even minutes** (Book p. 162 | PDF p. 184).

When lag is large, applications experience three classic anomalies—and require three correspondingly stronger consistency guarantees.

---

## 2. Anomaly 1: Read-Your-Own-Writes (Read-After-Write Consistency)

Consider a user who submits a comment and immediately reloads the page. If the write went to the leader and the reload hits a lagging follower, the user's comment appears to have **vanished**, frustrating the user into resubmitting it (Book pp. 162–163 | PDF pp. 184–185).

```mermaid
sequenceDiagram
    participant U as "User 1234"
    participant L as Leader
    participant F1 as "Follower 1"
    participant F2 as "Follower 2 (Lagging)"

    U->>L: INSERT comment ("Sounds good!")
    L-->>U: OK
    L->>F1: Replicate insert
    U->>F2: SELECT comments WHERE reply_to = 55555
    F2-->>U: No results! (insert not yet arrived)
    Note over L,F2: Replication message arrives at F2 too late
```

**Diagram explanation:** Based on Figure 5-3 (Book p. 163 | PDF p. 185), User 1234 writes a comment to the leader and receives confirmation. When they immediately read from lagging Follower 2, the comment is missing—violating user expectations.

### The Guarantee
**Read-after-write consistency** (also called **read-your-writes consistency**, ref `[24]`) guarantees that if a user reloads a page after submitting an update, **they will always see their own writes**. It makes **no** promise about seeing *other users'* updates immediately (Book p. 163 | PDF p. 185).

### Implementation Techniques (Book pp. 163–164 | PDF pp. 185–186)

1. **Read user-modifiable data from the leader; everything else from followers:**
   - Example: On a social network, a user typically only edits *their own* profile. Rule: always read your own profile from the leader; read other users' profiles from a follower.
   - Works only if you can tell *without querying* whether something may have been modified by the user.

2. **Time-windowed reads from the leader:**
   - If most items are editable by the user, reading all editable items from the leader destroys read scaling.
   - Alternative: track the time of the user's **last update** and, for e.g. **1 minute** afterward, route all reads for that user to the leader.
   - Also monitor follower replication lag and exclude any follower more than 1 minute behind.

3. **Client-supplied write timestamp (logical or physical):**
   - The client remembers the **timestamp of its most recent write** (preferring a **logical timestamp** such as a log sequence number rather than a physical system clock, since clock sync is fragile—Ch 8, Book p. 287).
   - Any replica serving that user's reads must have applied updates up to at least that timestamp. If a replica is behind, either reroute to a fresher replica or wait until it catches up.

4. **Multi-datacenter routing:**
   - If replicas span multiple datacenters, any request that must be served by the leader must be routed to the **datacenter containing the leader**.

### Cross-Device Read-After-Write Complication
If a user edits data on their **desktop** and immediately opens the app on their **mobile phone**, two extra problems arise (Book p. 164 | PDF p. 186):
- A timestamp stored in one device's memory is unknown to the other device → **metadata must be centralized**.
- Desktop (broadband) and mobile (cellular) may hit **different datacenters** → requests from all devices belonging to the same user may need to be routed to the **same datacenter**.

*(Additional implementation example — not in book)*: A clean Python routing helper illustrating the time-window + logical-LSN strategy:
```python
from time import monotonic

class ReadRouter:
    def __init__(self, leader, followers, window_sec=60.0):
        self.leader = leader
        self.followers = followers
        self.window_sec = window_sec
        # Single-process demo only — in production, store in a shared session store
        # (with TTL eviction) so cross-device / multi-server requests see the write LSN.
        self.last_write_by_user = {}  # user_id -> (monotonic_ts, min_lsn)
        self.max_follower_lag_sec = 60

    def record_write(self, user_id, write_lsn):
        prev = self.last_write_by_user.get(user_id)
        min_lsn = max(prev[1], write_lsn) if prev is not None else write_lsn
        self.last_write_by_user[user_id] = (monotonic(), min_lsn)

    def _healthy_fresh_followers(self):
        return [
            f for f in self.followers.all_healthy()
            if f.lag_sec <= self.max_follower_lag_sec
        ]

    def pick_replica(self, user_id, require_own_writes=True):
        state = self.last_write_by_user.get(user_id)
        candidates = self._healthy_fresh_followers()
        if not require_own_writes or state is None:
            return candidates[0] if candidates else self.leader

        ts, min_lsn = state
        if monotonic() - ts <= self.window_sec:
            # Prefer a follower already caught up to min_lsn; fallback to leader
            fresh = [f for f in candidates if f.replay_lsn >= min_lsn]
            return fresh[0] if fresh else self.leader
        return candidates[0] if candidates else self.leader
```

*(Code status: statically reviewed, not executed — `python3` unavailable in this sandbox.)*

---

## 3. Anomaly 2: Monotonic Reads

When a user makes several reads in sequence, each request may hit a *different* follower. If the first read hits a fresh follower and the second read hits a lagging follower, the user sees **time appear to go backward**—data they already saw suddenly disappears (Book pp. 164–165 | PDF pp. 186–187).

```mermaid
sequenceDiagram
    participant U1 as "User 1234"
    participant U2 as "User 2345"
    participant L as Leader
    participant F1 as "Follower 1 (Fresh)"
    participant F2 as "Follower 2 (Lagging)"

    U1->>L: INSERT comment
    L->>F1: Replicate (fast)
    L->>F2: Replicate (slow lag)
    U2->>F1: 1st READ (refresh)
    F1-->>U2: Sees User 1234's comment!
    U2->>F2: 2nd READ (refresh)
    F2-->>U2: Comment disappeared!
    Note over F2: Comment arrives at F2 later
```

**Diagram explanation:** Based on Figure 5-4 (Book p. 165 | PDF p. 187), User 2345 first reads from Follower 1 and sees a new comment posted by User 1234. On the next refresh, the load balancer routes User 2345 to lagging Follower 2, causing the comment to vanish—violating monotonic reads.

### The Guarantee
**Monotonic reads** (ref `[23]`) guarantees that if one user makes several reads in sequence, **they will never see older data after having previously read newer data**. It is stronger than eventual consistency, though weaker than strong consistency (Book p. 164 | PDF p. 186).

### Implementation
Route each user's reads to the **same replica**—for example, by choosing the replica via a **hash of the user ID** (rather than randomly per request) (Book p. 165 | PDF p. 187). If that replica fails, reroute the user to another replica.

---

## 4. Anomaly 3: Consistent Prefix Reads

Imagine a third-party observer watching a conversation between Mr. Poons and Mrs. Cake (a reference to Terry Pratchett's *Reaper Man*, ref `[25]`):
- **Mr. Poons:** *"How far into the future can you see, Mrs. Cake?"*
- **Mrs. Cake:** *"About ten seconds usually, Mr. Poons."*

If the two messages are replicated over links with different delays—especially when Mr. Poons's partition replicates **slower** than Mrs. Cake's partition—the observer hears the **answer before the question** (Book pp. 165–166 | PDF pp. 187–188):

```mermaid
sequenceDiagram
    participant P as "Mr. Poons (Leader, P1)"
    participant C as "Mrs. Cake (Leader, P2)"
    participant F as "Observer's Follower"

    P->>C: Question: "How far into the future...?"
    Note over P,F: Partition 1 link is SLOW
    C->>F: Answer: "About ten seconds usually."
    F-->>F: Observer reads ANSWER first!
    P->>F: Question arrives LATE
    Note over F: Causality violated (effect seen before cause)
```

**Diagram explanation:** Based on Figure 5-5 (Book p. 166 | PDF p. 188), Mrs. Cake's reply arrives at the observer's follower before Mr. Poons's question because the two writes live in different partitions (or travel over links with different replication lag). To the observer, causality appears reversed.

### The Guarantee
**Consistent prefix reads** (ref `[23]`) guarantees that **if a sequence of writes happens in a certain order, anyone reading those writes will see them appear in the same order** (Book p. 165 | PDF p. 187).

### Why This Happens & How to Fix It
- In **partitioned (sharded)** databases (Chapter 6), different partitions operate independently with **no global ordering** of writes across partitions (Book p. 166 | PDF p. 188).
- **Solution 1:** Ensure any **causally related writes** are written to the **same partition** (not always efficient or easy to know upfront) (Book p. 167 | PDF p. 189).
- **Solution 2:** Use algorithms that explicitly track **causal dependencies** (the *happens-before* relation, covered in [04-Leaderless-Replication.md](04-Leaderless-Replication.md); Book p. 186 | PDF p. 208).

---

## 5. Solutions for Replication Lag (Big-Picture Advice)

Kleppmann concludes this section with pragmatic guidance (Book p. 167 | PDF p. 189):

1. **Test your assumptions under realistic lag:** Always ask: *"What happens if replication lag grows to several minutes or hours?"* If the user experience breaks down, you must design a stronger guarantee (such as read-after-write). **Pretending that asynchronous replication is synchronous is a recipe for bugs.**
2. **Don't push complexity endlessly into application code:** Implementing read-after-write, monotonic reads, and consistent prefix reads manually in every service is fragile and error-prone.
3. **Why transactions exist:** Strong guarantees provided by databases directly simplify application development. Although distributed databases often weaken guarantees for scale, Kleppmann cautions that claiming eventual consistency is *"inevitable"* in large systems is overly simplistic—**transactions** (Chapter 7) and **consensus/linearizability** (Chapter 9) exist specifically to give applications stronger guarantees when needed.

---

> **Navigation:** Previous: [01-Leaders-and-Followers.md](01-Leaders-and-Followers.md) · Next: [03-Multi-Leader-Replication.md](03-Multi-Leader-Replication.md)
