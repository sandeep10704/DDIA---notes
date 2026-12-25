# 03 — Compatibility and Trade-offs

> Source: *Designing Data-Intensive Applications*, Chapter 4 (**Book pp. 111–140 | PDF pp. 133–162**).
> Related: [README.md](README.md) · [01-Formats-for-Encoding-Data.md](01-Formats-for-Encoding-Data.md) · [02-Modes-of-Dataflow.md](02-Modes-of-Dataflow.md)

---

## 1. Encoding Formats Comparison Matrix

Sizes below reflect **Example 4-1** (Book pp. 116–123 | PDF pp. 138–145): `{"userName":"Martin","favoriteNumber":1337,"interests":["daydreaming","hacking"]}`.

| Dimension | Language-Specific (`pickle`, Java `Serializable`) | JSON / XML | MessagePack (Binary JSON) | Thrift `BinaryProtocol` | Thrift `CompactProtocol` | Protocol Buffers (Protobuf) | Apache Avro |
|---|---|---|---|---|---|---|---|
| **Example 4-1 size** | Bloated | **81 bytes** (minified JSON) | **66 bytes** | **59 bytes** | **34 bytes** | **33 bytes** | **32 bytes** |
| **Human-readable?** | ❌ No | ✅ Yes | ❌ No | ❌ No | ❌ No | ❌ No | ❌ No (needs schema) |
| **Field identifiers on wire** | Class/field metadata | Full field name strings | Full field name strings | 2-byte numeric tag + 1-byte type | 4-bit tag delta + 4-bit type | Tag + 3-bit wire type | **None** (positional via schema) |
| **Schema required?** | Tied to code classes | Optional (JSON/XML Schema) | ❌ No | ✅ Yes (IDL) | ✅ Yes (IDL) | ✅ Yes (`.proto`) | ✅ Yes (IDL or JSON) |
| **Integer encoding** | Fixed/language-specific | ASCII decimal text (float ambiguity!) | Minimal fixed-width (`uint16`, etc.) | Fixed-width (`i64` = 8 bytes) | Varint + **ZigZag** | Varint (`sint*` uses ZigZag) | Varint + **ZigZag** |
| **Native binary strings?** | Yes | ❌ No (Base64 = +33%) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| **Cross-language?** | ❌ No (lock-in!) | ✅ Universal | ✅ Broad | ✅ Broad | ✅ Broad | ✅ Broad | ✅ Broad |
| **Code generation** | N/A | None needed | None needed | Required | Required | Required | **Optional** |
| **Dynamic languages** | Native only | Excellent | Good | Awkward | Awkward | Awkward | **Strong** (no code gen needed) |
| **Dynamic schema generation** | N/A | Easy | Easy | Hard (tag tracking) | Hard (tag tracking) | Hard (tag tracking) | **Excellent** (no tags!) |
| **Nested lists** | Yes | Yes | Yes | ✅ Yes (`list<list<T>>`) | ✅ Yes | ❌ Not directly (`repeated`) | ✅ Yes |
| **Nullability model** | Language default | `null` | `null` | `optional` | `optional` | `optional` | Explicit `union { null, T }` |
| **Field rename** | Breaks | Breaks unless handled | Breaks unless handled | ✅ Safe | ✅ Safe | ✅ Safe | Backward-only via `aliases` |
| **Security risk on decode** | **High** (arbitrary class instantiation / RCE) | Low (data only) | Low | Low | Low | Low | Low |
| **Best fit** | Transient internal cache only | Public APIs, cross-org interchange, configs | Marginal gain over JSON; rarely beats schema binary | Legacy Thrift ecosystems / nested lists | High-perf internal RPC & storage | gRPC, microservices, typed services | Hadoop/Spark/Kafka batch & stream files, DB exports, schema registries |

*(Book citations: Language-specific pp. 113–114 | PDF pp. 135–136; JSON/XML pp. 114–115 | PDF pp. 136–137; MessagePack pp. 116–117 | PDF pp. 138–139; Thrift/Protobuf pp. 117–121 | PDF pp. 139–143; Avro pp. 122–127 | PDF pp. 144–149.)*

---

## 2. Forward vs. Backward vs. Full Compatibility

DDIA defines **backward** and **forward** compatibility explicitly (Book p. 112 | PDF p. 134).

> **Additional explanation (beyond book detail):** Schema registries (e.g., Confluent Schema Registry, commonly paired with Avro/Protobuf/Kafka) also define **full compatibility** = *both* backward **and** forward compatibility simultaneously—the exact condition needed to deploy readers and writers in **any arbitrary order**!

| Property | Who writes? | Who reads? | Safe deployment order | Typical use case |
|---|---|---|---|---|
| **Backward compatible** | Old schema (`v1`) | New schema (`v2`) | Upgrade **readers/consumers first** | Databases & event logs (replaying historical data); API requests (new server reads old client) |
| **Forward compatible** | New schema (`v2`) | Old schema (`v1`) | Upgrade **writers/producers first** | API responses (old client reads new server); gradual write rollout |
| **Full compatible** | Either `v1` or `v2` | Either `v2` or `v1` | **Any order** (rolling upgrades!) | Multi-node databases, Kafka topics with independent teams, microservices |
| **Breaking (none)** | Only matching versions | Only matching versions | Stop-the-world cutover or parallel versioned endpoints (`/v1`, `/v2`) | Major API redesigns |

### Allowed Schema Changes for Each Compatibility Mode

| Change | Protobuf / Thrift | Avro |
|---|---|---|
| **Add optional field with default** | **Full** (new tag number) | **Full** (must have `"default"`) |
| **Add required field (no default)** | Forward only (breaks backward) | Forward only (breaks backward) |
| **Remove optional field with default** | **Full** (never reuse old tag!) | **Full** (must have `"default"`) |
| **Remove required field (no default)** | Backward only (breaks forward) | Backward only (breaks forward) |
| **Rename field** | **Full** (tags stay identical) | Backward only (using `aliases` on reader) |
| **Reorder fields** | **Full** (tags identify fields) | **Full** (names identify fields; writer schema supplies wire order) |
| **Add branch to union** | N/A | Backward only (old readers don't recognize new branch) |
| **Widen integer (`int32` → `int64`)** | Backward safe; forward truncates large values | Allowed only where Avro promotion rule permits (`int` → `long`) |
| **Protobuf `optional` → `repeated`** | Backward safe; forward reads **last item only** | N/A (use `array<T>`) |

---

## 3. Dataflow Modes Comparison Matrix

| Dimension | Databases | REST (HTTP/JSON) | SOAP (XML) | Binary RPC (gRPC, Thrift, Finagle) | Message Brokers (RabbitMQ, Kafka) | Distributed Actors (Akka, Orleans, Erlang) |
|---|---|---|---|---|---|---|
| **Primary coupling** | Temporal (data outlives code) | Synchronous req/res | Synchronous req/res | Synchronous req/res (or HTTP/2 streams) | Asynchronous, one-way (decoupled) | Asynchronous message passing |
| **Upgrade assumption** | Both directions needed (old & new coexist for years) | Servers first, clients second (public APIs: indefinite!) | Servers first, clients second | Servers first, clients second | Any order (with full compat) | Rolling upgrades **only if** default serializer replaced! |
| **Typical payload format** | Row/doc format, Avro (Espresso), Parquet (archives) | JSON (rarely XML) | XML (`WSDL`, `WS-*`) | Protobuf, Thrift, Avro | Any bytes (often Avro/Protobuf/JSON) | Java serializable (Akka), custom (Orleans), terms (Erlang) — **plug in Protobuf/etc.!** |
| **Human debugging** | Depends on DB/format | Excellent (`curl`, browser) | Poor (verbose XML) | Poor (binary; needs `.proto`/reflection) | Depends on format + UI tools | Poor |
| **Buffering / crash recovery** | Persistent storage | ❌ No (caller handles retry) | ❌ No | ❌ No (caller handles retry) | ✅ Yes (broker buffers & redelivers) | Depends on framework (usually transient unless persisted) |
| **Fan-out / decoupling** | Polling/CDC (Ch 11) | ❌ Point-to-point | ❌ Point-to-point | ❌ Point-to-point | ✅ Built-in (topics/queues) | Point-to-point or pub/sub |
| **Location transparency** | N/A | Honest (HTTP URLs) | Somewhat hidden | ❌ **Flawed** (6 RPC problems!) | Honest (named queue/topic) | ⚠️ Works better (async + loss already assumed locally) |
| **Service discovery needed?** | DB endpoint | DNS / load balancer | DNS / LB | Often integrated (Ch 6) | Broker address only | Cluster membership |
| **Ideal use case** | Durable state, queries, backups | Public APIs, cross-org, web/mobile clients | Legacy enterprise integrations | Low-latency intra-DC microservices | Event pipelines, async jobs, fan-out, burst absorption | High-concurrency stateful distributed compute |

*(Book citations: Databases pp. 129–131 | PDF pp. 151–153; REST/SOAP/RPC pp. 131–136 | PDF pp. 153–158; Message Brokers & Actors pp. 136–139 | PDF pp. 158–161.)*

---

## 4. Engineering Trade-offs & Decision Framework

```mermaid
flowchart TD
    Start["Need to encode or transmit data"] --> Q1{"Cross-organization or browser/public API?"}
    Q1 -->|Yes| REST["Use REST + JSON (OpenAPI); watch 64-bit ints & Base64"]
    Q1 -->|No, internal system| Q2{"Communication pattern?"}
    Q2 -->|"Sync service-to-service"| RPC["Use gRPC (Protobuf) or Thrift; handle timeouts, retries & idempotence"]
    Q2 -->|"Large batch files / DB exports / dynamic schemas"| Avro["Use Avro (object container files or schema registry); Parquet for analytics"]
    Q2 -->|"Async events / buffering / fan-out"| Broker["Use Message Broker + Avro or Protobuf (preserve unknown fields on republish!)"]
    Q2 -->|"Stateful concurrent cluster"| Actor["Use Actor Framework with custom Protobuf/Avro serializer (NOT default!)"]
```

**Diagram explanation:** Choosing a format and transport starts with *who owns both ends*. Across organizational boundaries or browsers, lowest-common-denominator interoperability (REST + JSON) wins over raw byte efficiency. Inside an organization, match the tool to the dataflow pattern: gRPC/Protobuf for synchronous RPC, Avro for batch/export/schema-registry-heavy pipelines, brokers for decoupled async work, and actor frameworks *only* after replacing non-evolvable default serializers.

### Key Architectural Trade-offs

1. **Human readability vs. byte efficiency:** Textual JSON costs ~2.5× more bytes than Avro on Example 4-1 (81 vs 32 bytes), yet can be inspected directly with `curl` and standard logs. At small scale, readability often wins; at terabyte/high-QPS scale, schema-driven binary wins decisively (Book pp. 115–117, 140 | PDF pp. 137–139, 162).
2. **Field tags (Protobuf/Thrift) vs. writer/reader schema resolution (Avro):**
   - Tags avoid needing a separate schema lookup per record/file (great for RPC and standalone messages), but require **manual tag discipline** and never reusing retired tags.
   - Avro removes tags entirely (smallest wire size, effortless **dynamic schema generation**, zero code-gen required), at the cost of requiring a **schema delivery mechanism** (file header, schema version registry, or RPC handshake) (Book pp. 120–127 | PDF pp. 142–149).
3. **Convenience vs. correctness in RPC:** Making network calls look like local calls speeds initial coding, yet hides partial failures, timeouts, duplicate execution, variable latency, serialization overhead, and cross-language datatype bugs (Book pp. 134–135 | PDF pp. 156–157).
4. **Encapsulation (services) vs. query flexibility (databases):** Databases let callers run arbitrary queries; services hide storage behind business-logic APIs that can evolve independently—at the cost of network hops and maintaining API contracts (Book p. 132 | PDF p. 154).
5. **Rewriting stored data vs. lazy schema evolution:** Rewriting huge tables is slow and risky; carrying mixed historical versions with backward/forward-compatible readers is fast and safe, though application code must preserve **unknown fields** on read-modify-write (Book pp. 129–130 | PDF pp. 151–152).

---

> **Navigation:** Previous: [02-Modes-of-Dataflow.md](02-Modes-of-Dataflow.md) · Next: [04-Interview-Questions.md](04-Interview-Questions.md)
