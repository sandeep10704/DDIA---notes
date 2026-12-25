# 01 — Batch Processing with Unix Tools

> **Source Range:** Book pp. 389–397 | PDF pp. 411–419
> **Key Idea:** Before studying Hadoop, Spark, or Flink, you can learn nearly every core design principle of batch processing—immutability, sorting for larger-than-RAM data, loose coupling, and debuggability—from a single-machine Unix pipeline.

---

## 1. Three Types of Data Systems

Kleppmann opens Chapter 10 with a Donald Knuth epigraph highlighting how everyday engineering ideas repeat across eras, then classifies data systems into three archetypes (**Book pp. 389–390 | PDF pp. 411–412**):

| Archetype | Alternative Name | Interaction Model | Latency Scale | Primary Performance Metric |
| :--- | :--- | :--- | :--- | :--- |
| **Services** | Online systems | Waits for a client request, handles it quickly, returns a response. | Milliseconds to seconds | **Response time** (and **availability**) |
| **Batch processing** | Offline systems | Consumes a large, fixed (bounded) input dataset, runs a job, produces output data. No user waits synchronously; often scheduled periodically (e.g., daily). | Minutes to days | **Throughput** (time to process a dataset of a given size) |
| **Stream processing** | Near-real-time / nearline | Consumes unbounded events shortly after they occur and produces outputs continuously without a request/response cycle. | Sub-second to seconds/minutes | **Latency & throughput** *(covered in Ch 11)* |

```mermaid
flowchart LR
    subgraph Online["Services (Online)"]
        C["Client"] -->|"Request"| S["Service"]
        S -->|"Fast response (ms-s)"| C
    end

    subgraph Batch["Batch Processing (Offline)"]
        B1["Bounded Input (Snapshot / Logs)"] --> B2["Batch Job (min-days)"]
        B2 --> B3["Derived Output Dataset"]
    end

    subgraph Stream["Stream Processing (Nearline)"]
        ST1["Unbounded Event Stream"] --> ST2["Continuous Processor"]
        ST2 --> ST3["Output Stream / Updated View"]
    end
```

**Diagram explanation:** Services optimize for low response time because a user is actively waiting. Batch jobs optimize for throughput over large, fixed inputs (such as a day's logs or a database snapshot). Stream processors sit between the two: like batch jobs they transform inputs into outputs without a request/response loop, but they operate continuously on incoming events shortly after arrival rather than waiting for a fixed batch boundary.

### Historical Context (**Book p. 390 | PDF p. 412**)

- **MapReduce** was published by Google in 2004 and gained huge attention as the engine behind Google's web-scale indexing; open-source implementations followed in Hadoop, CouchDB, and MongoDB.
- Database researchers criticized MapReduce as low-level compared to decades-old parallel data warehouse systems, yet it was a breakthrough in running general-purpose computation reliably on commodity hardware at unprecedented scale.
- Even as MapReduce itself has declined in direct usage, its architectural lessons underpin modern batch and stream engines.
- Batch processing predates electronic computers: **Hollerith punch-card tabulating machines** (1890 US Census) and **IBM 82/83/84 card-sorting machines** (1940s–1950s) physically sorted and counted records in bulk.

---

## 2. Simple Log Analysis Example (**Book pp. 391–392 | PDF pp. 413–414**)

Consider an nginx web server access log with this format:

```text
$remote_addr - $remote_user [$time_local] "$request" $status $body_bytes_sent "$http_referer" "$http_user_agent"
```

Example line (**Book p. 391 | PDF p. 413**):

```text
216.58.210.78 - - [27/Feb/2015:17:55:11 +0000] "GET /css/typography.css HTTP/1.1" 200 3377 "http://martin.kleppmann.com/" "Mozilla/5.0 ..."
```

Goal: **Find the 5 most popular URLs** on the site.

```sh
cat /var/log/nginx/access.log |
  awk '{print $7}' |
  sort |
  uniq -c |
  sort -r -n |
  head -n 5
```

*(Book footnote i notes `cat` is technically unnecessary—`awk` can read the file directly—but keeping it clarifies the linear left-to-right flow.)*

### Step-by-Step Pipeline Execution (**Book p. 392 | PDF p. 414**)

| Stage | Command | Purpose |
| :--- | :--- | :--- |
| 1 | `awk '{print $7}'` | Splits each log line on whitespace and outputs the 7th field—the request URL (e.g., `/css/typography.css`). |
| 2 | `sort` | Arranges identical URLs alphabetically so duplicates are adjacent. |
| 3 | `uniq -c` | Collapses consecutive identical lines, prefixing each unique URL with its occurrence count. |
| 4 | `sort -r -n` | Sorts the counted lines numerically (`-n`) in reverse/descending order (`-r`). |
| 5 | `head -n 5` | Outputs only the top 5 lines and stops. |

Example output:

```text
   4189 /favicon.ico
   3631 /2013/05/24/improving-security-of-ssh-private-keys.html
   2124 /2012/12/05/schema-evolution-in-avro-protocol-buffers-thrift.html
   1369 /
    915 /css/typography.css
```

Why this matters:
- **Rapid adaptability:** Exclude CSS files with `awk '$7 !~ /\.css$/ {print $7}'`, or find top client IPs by changing `$7` to `$1`.
- **Surprising performance:** Standard Unix tools (`awk`, `sed`, `grep`, `sort`, `uniq`, `xargs`) routinely process gigabytes in seconds and can vastly outperform naive application scripts (citing Adam Drake's benchmark, *Command-Line Tools Can Be 235x Faster Than Your Hadoop Cluster*).

---

## 3. Chain of Commands vs. Custom Program (**Book pp. 392–393 | PDF pp. 414–415**)

You could solve the same problem with a short imperative script (the book uses Ruby):

```ruby
counts = Hash.new(0)

File.open('/var/log/nginx/access.log') do |file|
  file.each do |line|
    url = line.split[6]
    counts[url] += 1
  end
end

top5 = counts.map { |url, count| [count, url] }.sort.reverse[0...5]
top5.each { |count, url| puts "#{count}\t#{url}" }
```

*(Paraphrased from **Book pp. 392–393 | PDF pp. 414–415**.)*

The two approaches behave very differently when data grows beyond available memory—because of **how they manage the working set**.

---

## 4. Sorting vs. In-Memory Aggregation (**Book pp. 393–394 | PDF pp. 415–416**)

- The **working set** is the portion of data that requires **random access in memory** during processing.
- For URL counting, the working set depends on the number of **distinct URLs**, *not* the total number of log lines.
  - Millions of hits to 10,000 pages → tiny working set → **in-memory hash table** (`Hash.new(0)`) is fast and fits comfortably in RAM.
  - A massive crawl or user-ID cardinality exceeding RAM (e.g., >1 GB working set on a tight host) → an in-memory hash table overflows RAM, thrashes swap, or crashes with out-of-memory.

### Why Sorting Scales Better Than Hash Tables for Larger-Than-RAM Data

```mermaid
flowchart TD
    IN["Input Log File (e.g., 50 GB)"] --> SPLIT{"Working set fits in RAM?"}
    SPLIT -->|"Yes"| HASH["In-Memory Hash Table (Random Access)"]
    HASH --> HSORT["Sort Unique Counts in RAM"]
    HSORT --> OUT["Top 5 URLs"]

    SPLIT -->|"No"| CHUNK["Sort Chunks in RAM"]
    CHUNK --> SEG["Write Sorted Segment Files to Disk (Sequential I/O)"]
    SEG --> MERGE["External Mergesort Across Segments (Sequential I/O)"]
    MERGE --> UNIQ["Stream Through uniq -c (O(1) RAM)"]
    UNIQ --> OUT2["Sort Counts & Take Top 5"]
```

**Diagram explanation:** When all distinct keys fit in RAM, a hash table aggregates in a single pass. When distinct keys exceed RAM, external mergesort breaks input into RAM-sized sorted runs written sequentially to disk, then merges those sorted runs sequentially. This is the exact same sequential-I/O principle used in **SSTables and LSM-trees** (Chapter 3, Book p. 76). After sorting, `uniq -c` only needs to remember the *previous* line—O(1) memory!

Key properties of **GNU Coreutils `sort`** (**Book p. 394 | PDF p. 416**):
1. **Automatic disk spilling** when input exceeds memory limits (no manual out-of-core coding required).
2. **Automatic multithreading** across multiple CPU cores.
3. Because mergesort relies on **sequential reads and writes** instead of random disk seeks, the bottleneck becomes raw **disk read throughput**.

---

## 5. The Unix Philosophy (**Book pp. 394–395 | PDF pp. 416–417**)

Doug McIlroy proposed Unix pipes in 1964 with a "garden hose" metaphor: programs should connect smoothly so data flows through them. In 1978, McIlroy, Pinson, and Tague articulated four enduring design principles (**Book pp. 394–395 | PDF pp. 416–417**):

1. **Make each program do one thing well.** To do a new job, build a fresh tool rather than bloating old ones with complex options.
2. **Expect every program's output to become the input to another, unknown program.** Avoid cluttering output with extraneous prose, rigid binary/columnar headers, or interactive prompts.
3. **Design and build software to be tried early (ideally within weeks).** Don't hesitate to throw away clumsy parts and rebuild.
4. **Use tools in preference to unskilled help**, even if you detour to build tools and discard them afterward.

**Connection to modern engineering:** This mirrors Agile/DevOps automation—build small, composable, reusable pieces and iterate quickly. GNU `sort` is far better engineered than most standard-library sorts (disk spill + parallelism), yet its real power comes from composing cleanly with `uniq`, `awk`, and `head`.

---

## 6. Three Architectural Properties Enabled by Unix Tools

### 6.1 Uniform Interface (**Book pp. 395–396 | PDF pp. 417–418**)

- In Unix, the **file** (and **file descriptor**) is an ordered sequence of bytes. That single abstraction represents on-disk files, pipes (`stdin`/`stdout`), Unix sockets, hardware devices (`/dev/audio`, `/dev/lp0`), and TCP sockets.
- *(Book footnote ii draws an analogy to URLs and HTTP replacing disparate BBS phone numbers and baud rates.)*
- By convention, Unix text tools treat data as ASCII records separated by `\n` (`0x0A`). *(Kleppmann notes ASCII `0x1E`—record separator—would have avoided newline-escaping headaches.)*
- **Trade-offs / limitations:**
  - Field parsing within a line is inconsistent across tools (whitespace, tabs, CSV, pipes; `xargs` needs ~6 flags for quoting edge cases).
  - Positional selectors like `awk '{print $7}'` are less readable and more brittle than named fields like `$request_url`.
  - Databases, by contrast, rarely share a uniform wire/file interface, causing **"Balkanization of data"**—data trapped inside siloed engines that cannot easily be composed.

### 6.2 Separation of Logic and Wiring (**Book pp. 396–397 | PDF pp. 418–419**)

- Standard input (`stdin`) and standard output (`stdout`) decouple what a program *computes* from where its data *comes from* or *goes to*.
- Pipes connect `stdout` of one process to `stdin` of the next through a **small in-memory buffer**, streaming incrementally without writing full intermediate files to disk.
- This is **loose coupling**, **late binding**, and **inversion of control** in operating-system form: your custom Ruby/Python script plugs directly into the same pipeline as `awk` or `sort`.
- **Limitations:**
  - Handling **multiple inputs or outputs** with plain `stdin`/`stdout` is awkward.
  - Pipes cannot directly target a network socket *(footnote iii: BSD sockets broke the file-descriptor uniformity; Plan 9 and Inferno kept `/net/tcp` files, whereas Linux/macOS require adapters like `netcat` or `curl`)*.

### 6.3 Transparency and Experimentation (**Book p. 397 | PDF pp. 419**)

- Input files are typically treated as **immutable**, so you can rerun pipelines endlessly without corrupting source data.
- You can pause and inspect any intermediate stage by piping into `less`.
- You can checkpoint any stage's output to a file and iterate on downstream stages without recomputing earlier ones.
- **Biggest limitation:** Unix tools run on a **single machine**. When a dataset outgrows one host's disk, CPU, or RAM, you need distributed batch processing—which leads directly to **MapReduce and HDFS**.

---

## 7. Additional Implementation Example — Python Script vs. Unix Pipeline

> **Additional implementation example — not in book:** The book shows a Ruby script (`Hash.new(0)`). Below is an equivalent Python 3 example illustrating the exact same memory-vs-streaming trade-off.

```python
import sys
from collections import Counter

# In-memory hash table approach: O(distinct URLs) RAM
def top_urls_in_memory(log_path: str, k: int = 5):
    counts = Counter()
    with open(log_path, "r", encoding="utf-8", errors="replace") as f:
        for line in f:
            parts = line.split()
            if len(parts) > 6:
                counts[parts[6]] += 1
    return counts.most_common(k)

# Streaming reducer stage for: awk '{print $7}' | sort | python3 count_sorted.py
# Assumes stdin is ALREADY sorted; uses O(1) RAM regardless of distinct URL count!
def count_sorted_stream(stream):
    prev, count = None, 0
    for line in stream:
        url = line.rstrip("\n")
        if url == prev:
            count += 1
        else:
            if prev is not None:
                print(f"{count}\t{prev}")
            prev, count = url, 1
    if prev is not None:
        print(f"{count}\t{prev}")
```

**Notice how `count_sorted_stream` mirrors a MapReduce reducer:** sorting upstream guarantees all identical keys arrive consecutively, allowing constant-memory streaming aggregation.

---

## Cross-References

- **Ch 3 (Book p. 76):** SSTables & LSM-trees use the same sorted-segment + sequential-merge technique as GNU `sort`.
- **Ch 10 §2 ([02-MapReduce-and-Distributed-Filesystems.md](02-MapReduce-and-Distributed-Filesystems.md)):** Scaling the single-machine Unix pipeline across thousands of commodity servers.
- **Ch 10 §3 ([03-Beyond-MapReduce.md](03-Beyond-MapReduce.md)):** How dataflow engines recover the streaming pipelining of Unix pipes across a cluster.
