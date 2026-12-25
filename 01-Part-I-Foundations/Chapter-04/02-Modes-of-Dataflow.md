# 02 — Modes of Dataflow

> Source: *Designing Data-Intensive Applications*, Chapter 4 (**Book pp. 128–139 | PDF pp. 150–161**).
> Related: [README.md](README.md) · [01-Formats-for-Encoding-Data.md](01-Formats-for-Encoding-Data.md) · [03-Compatibility-and-Tradeoffs.md](03-Compatibility-and-Tradeoffs.md)

---

## Overview: Three Modes of Dataflow

Compatibility is always a relationship between two roles: a process that **encodes** data and a process that **decodes** it (Book p. 128 | PDF p. 150). Those two processes usually do not share memory, so data flows between them in one of three primary modes (Book p. 129 | PDF p. 151):

1. **Through databases** (disk/storage)
2. **Through service calls** (synchronous network requests: REST, SOAP, RPC)
3. **Through asynchronous message passing** (message brokers & distributed actor frameworks)

```mermaid
flowchart TB
    subgraph M1["1. Databases"]
        W1["Writer Process"] -->|"encode"| DB[("Database")]
        DB -->|"decode"| R1["Reader Process (future self / other node)"]
    end
    subgraph M2["2. Services (REST / RPC)"]
        C["Client"] -->|"encode request"| S["Server"]
        S -->|"encode response"| C
    end
    subgraph M3["3. Message Passing"]
        P["Producer"] -->|"encode msg"| B["Message Broker / Transport"]
        B -->|"decode msg"| Con["Consumer (async, one-way)"]
    end
```

**Diagram explanation:** The three dataflow modes differ in timing, coupling, and who controls upgrades. Databases decouple writer and reader across *long time spans*; services couple client and server directly across a *synchronous request/response*; message brokers sit in between, buffering encoded messages briefly for *asynchronous, one-way delivery*.

---

## 1. Dataflow Through Databases

When writing to a database, you encode the data; reading decodes it (Book p. 129 | PDF p. 151). Even in a single-process application, writing to storage is like **"sending a message to your future self"** (Book p. 129 | PDF p. 151).

- **Backward compatibility is mandatory** so future code can read older rows.
- **Forward compatibility is frequently required** because multiple processes access the database concurrently during rolling upgrades (new code writes a record; old code reads it).

### The Unknown-Field Preservation Snag (Figure 4-7, Book pp. 129–130 | PDF pp. 151–152)

Even when an encoding format preserves unknown fields at the *byte* level, **application code can silently destroy them** during a read-modify-write cycle:

```mermaid
sequenceDiagram
    participant New as New App Code (v2)
    participant DB as Database
    participant Old as Old App Code (v1)
    New->>DB: Write {userName, favoriteNumber: 1337, interests, photoURL: "http://..."}
    Old->>DB: Read record into Person v1 object (no photoURL field!)
    Note over Old: setFavoriteNumber(42)
    Old->>DB: Write re-encoded Person v1 object
    Note over DB: photoURL is SILENTLY LOST!
```

**Diagram explanation:** Although the underlying format (JSON, Protobuf, Thrift) supports unknown fields, deserializing into a typed model class that lacks `photoURL`, mutating another field, and re-serializing drops `photoURL` permanently. Mitigations include preserving unknown fields in the encoding library (Protobuf's unknown-field bag), copying unrecognized keys when updating documents, or performing read-modify-write safely only on fields you own.

### "Data Outlives Code" & Schema Migrations (Book pp. 130–131 | PDF pp. 152–153)

- Code deploys in minutes; a database can hold rows written **5 milliseconds ago AND 5 years ago** (Book p. 130 | PDF p. 152).
- Rewriting multi-terabyte tables on every schema change is prohibitively expensive, so most relational databases support adding a column with a `null` default **without rewriting existing rows** (Book p. 130 | PDF p. 152).
  - *Exception noted in book:* MySQL historically rewrote an entire table for many schema changes unnecessarily (Book p. 130 fn. v | PDF p. 152).
- **Schema-on-read** stores (and LinkedIn's document store **Espresso**, which uses Avro!) simply carry mixed versions in the same collection; the application fills in missing fields at read time (Book p. 130 | PDF p. 152).

### Archival Storage (Book p. 131 | PDF p. 153)

When taking periodic snapshots for backups or loading into a data warehouse (Ch 3), you typically encode the snapshot using the **latest schema**, even if the live DB contains a mix of historical versions. Because snapshots are written once and immutable, **Avro object container files** fit well—and analytics loads are also the ideal point to convert to columnar formats like **Parquet**.

---

## 2. Dataflow Through Services: REST and RPC

In client/server architectures, servers expose an API (a **service**) and clients send requests over a network (Book p. 131 | PDF p. 153). When a server itself calls another server, the design is called **service-oriented architecture (SOA)** or **microservices architecture** (Book p. 132 | PDF p. 154).

- **Services vs. databases:** Databases allow arbitrary queries; services restrict clients to application-specific operations—enforcing **encapsulation** and fine-grained business rules (Book p. 132 | PDF p. 154).
- **Core microservices goal:** Independent deployability and evolvability by separate teams—meaning old and new clients and servers inevitably coexist (Book p. 132 | PDF p. 154).

### Three Contexts for Web Services (Book p. 132 | PDF p. 154)

Web services use HTTP as their underlying protocol in three scenarios:
1. **Client app (browser/Ajax or native mobile/desktop)** → backend service over the public internet.
2. **Service → service** inside the same organization/datacenter (often called *middleware*).
3. **Service → service** across different organizations over the public internet (payments, OAuth, public APIs).

### REST vs. SOAP (Book p. 133 | PDF p. 155)

| Dimension | REST | SOAP |
|---|---|---|
| **Nature** | Design philosophy built on HTTP principles (not a strict protocol) | XML-based protocol (tries to stay independent of HTTP) |
| **HTTP features** | Embraces URLs, HTTP methods, cache control, auth, content negotiation | Ignores most HTTP features; duplicates them via sprawling `WS-*` specs |
| **Data formats** | Simple formats (commonly JSON) | Verbose XML |
| **API description** | **OpenAPI** (formerly Swagger) | **WSDL** (not human-readable; requires code gen & heavy IDE tooling) |
| **Interoperability** | Excellent across languages, browsers, `curl`, proxies, caches | Vendor incompatibilities; painful without tool support |
| **Adoption** | Dominant for public APIs and modern microservices | Mainly legacy enterprises; fallen out of favor elsewhere |

*(Note: SOAP is **not** required for SOA—SOA is an architectural style, while SOAP is one specific protocol; Book p. 133 fn. vii | PDF p. 155. Also, HATEOAS remains debated even within the REST community; fn. vi.)*

---

## 3. The Problems with RPC

Legacy RPC frameworks—**EJB / Java RMI** (Java only), **DCOM** (Microsoft only), **CORBA** (excessively complex, poor compatibility)—tried to provide **location transparency**: making a remote network call look just like a local function call (Book p. 134 | PDF p. 156).

DDIA argues this abstraction is **fundamentally flawed** for **six reasons** (Book pp. 134–135 | PDF pp. 156–157):

| # | Difference | Local Function Call | Remote Network Request (RPC) |
|---|---|---|---|
| 1 | **Predictability** | Depends only on local parameters under your control; predictable. | Can fail unpredictably due to dropped packets, crashes, or unreachable nodes—callers must anticipate and handle failures. |
| 2 | **Timeouts & unknown outcome** | Either returns, throws, or hangs/crashes locally. | Can **time out with no result**, leaving it completely unknown whether the request was never delivered, succeeded (response lost), or is still executing. |
| 3 | **Idempotence & retries** | Never executed twice by accident. | Retrying after a timeout can **execute the action twice** unless the protocol supports **idempotence** or deduplication. |
| 4 | **Latency** | Fast and consistent (nanoseconds to microseconds). | Much slower and **wildly variable** (under 1 ms to many seconds under congestion or overload). |
| 5 | **Parameter passing** | Efficiently passes pointers/references to in-memory objects. | Everything must be **encoded into bytes** and sent over the network—painful for large payloads. |
| 6 | **Cross-language datatypes** | Same language, exact types. | Must translate types across languages; mismatches occur (e.g., JavaScript cannot represent integers $> 2^{53}$ precisely). |

### Current Directions in RPC (Book p. 135 | PDF p. 157)

Modern RPC frameworks are more honest about remote calls being *different* from local calls:

- **gRPC:** Built on Protocol Buffers and HTTP/2; supports **streams** (sequences of requests and responses over time, not just single req/res).
- **Finagle:** Uses Thrift plus **futures/promises** to model asynchronous operations that may fail and execute in parallel.
- **Rest.li:** Uses JSON over HTTP with futures/promises.
- **Thrift & Avro RPC:** Built-in RPC transports on top of their respective schemas.
- **Service discovery:** Some frameworks integrate lookup mechanisms to map logical service names to IP/port addresses (covered in Ch 6; Book p. 135 | PDF p. 157).

**REST vs. binary RPC:** Custom binary RPC protocols deliver better performance, whereas REST excels at experimentation/debugging (`curl`, web browsers), universal language support, and reusing a massive HTTP ecosystem (caches, load balancers, proxies, firewalls, monitoring) (Book p. 135 | PDF p. 157).

### Data Encoding & Evolution for Services (Book p. 136 | PDF p. 158)

- **Scope:** REST dominates public/cross-org APIs; RPC is mostly used for **intra-organization, same-datacenter** service-to-service calls.
- **Simplifying upgrade rule:** Unlike databases, services can often assume **all servers update first, and clients update second**. Thus you primarily need:
  - **Backward compatibility on requests** (new server reads old client requests).
  - **Forward compatibility on responses** (old client reads new server responses).
- **Public API versioning:** When third-party clients cannot be forced to upgrade, compatibility must hold indefinitely—or multiple API versions must run concurrently. No single standard exists; common approaches include putting the version in the **URL**, in the HTTP **`Accept` header**, or storing the client's API version **server-side** linked to their API key (Book p. 136 | PDF p. 158).

---

## 4. Message-Passing Dataflow

Asynchronous message passing sits **between RPC and databases**: low latency like RPC, yet routed through an intermediary called a **message broker** (message queue / message-oriented middleware) that temporarily stores messages like a database (Book pp. 136–137 | PDF pp. 158–159).

### Five Advantages of Message Brokers Over Direct RPC (Book p. 137 | PDF p. 159)

1. **Buffering:** If a recipient is unavailable or overloaded, the broker buffers messages—improving reliability.
2. **Crash recovery:** Automatically redelivers messages to crashed processes so messages aren't lost.
3. **No address discovery needed:** Sender doesn't need the recipient's IP/port—especially useful when cloud VMs scale up/down.
4. **Fan-out:** A single message can be delivered to multiple recipients simultaneously.
5. **Logical decoupling:** Producers publish without knowing or caring who consumes the messages.

**Key difference vs. RPC:** Communication is normally **one-way** and **asynchronous** (fire-and-forget); if a reply is needed, it travels over a separate channel/queue (Book pp. 137–138 | PDF pp. 159–160).

### Message Brokers & Encoding (Book pp. 137–138 | PDF pp. 159–160)

- **Legacy commercial:** TIBCO, IBM WebSphere, webMethods.
- **Open-source:** RabbitMQ, ActiveMQ, HornetQ, NATS, Apache Kafka (compared in depth in Ch 11).
- Producers send messages to named **queues or topics**; consumers subscribe (many-to-many). Consumers can also chain pipelines by republishing derived messages to another topic.
- Brokers generally impose **no data model**—a message is just a byte payload plus metadata—so any encoding works. Using backward + forward compatible formats lets you deploy producers and consumers in **any order**.
- **Watch out for Figure 4-7 again!** If a consumer decodes a message, modifies it, and republishes it to another topic, it must preserve **unknown fields** so downstream consumers don't lose fields added by newer producers (Book p. 138 | PDF p. 160).

### Distributed Actor Frameworks (Book pp. 138–139 | PDF pp. 160–161)

The **actor model** structures concurrency inside a single process without threads, locks, race conditions, or deadlocks: each **actor** encapsulates private mutable state, processes one message at a time, and communicates exclusively via asynchronous messages whose delivery is **not guaranteed** even locally (Book p. 138 | PDF p. 160).

**Distributed actor frameworks** scale this model across multiple nodes using the *exact same* message-passing API, transparently encoding/decoding messages over the network (Book p. 138 | PDF p. 160).

- **Why location transparency works BETTER for actors than RPC:** Because the actor model *already assumes* messages can be lost or delayed even within a single process, the mismatch between local and remote delivery is much smaller (though network latency is still higher and more variable) (Book p. 138 | PDF p. 160).
- **Compatibility caveats in real actor frameworks (Book p. 139 | PDF p. 161):**

| Framework | Default Encoding | Rolling-Upgrade Compatibility |
|---|---|---|
| **Akka** (JVM) | Java's built-in serialization | ❌ No forward/backward compatibility by default; **can plug in Protobuf** to enable rolling upgrades. |
| **Microsoft Orleans** (.NET) | Custom encoding format | ❌ Does **not** support rolling upgrades by default (requires blue/green cluster cutover); supports custom serialization plugins. |
| **Erlang OTP** | Erlang terms / record tuples | ⚠️ Surprisingly hard to evolve record schemas despite HA features; rolling upgrades need careful planning. Experimental **maps** datatype (Erlang R17, 2014) aims to ease evolution. |

---

## Chapter 4 Summary Takeaway (Book pp. 139–140 | PDF pp. 161–162)

Data encoding choices affect far more than byte counts—they govern whether your organization can run **zero-downtime rolling upgrades**, ship small frequent releases, and evolve systems safely across databases, services, and asynchronous pipelines.

---

> **Navigation:** Previous: [01-Formats-for-Encoding-Data.md](01-Formats-for-Encoding-Data.md) · Next: [03-Compatibility-and-Tradeoffs.md](03-Compatibility-and-Tradeoffs.md)
