# 04 — Chapter 4 Interview Questions

> Source: *Designing Data-Intensive Applications*, Chapter 4 (**Book pp. 111–140 | PDF pp. 133–162**).
> Covers: **10 Beginner**, **10 Intermediate**, **10 Advanced**, and **5 Scenario-Based System Design** questions—all with detailed reasoning answers.
> Related: [README.md](README.md) · [01-Formats-for-Encoding-Data.md](01-Formats-for-Encoding-Data.md) · [02-Modes-of-Dataflow.md](02-Modes-of-Dataflow.md) · [03-Compatibility-and-Tradeoffs.md](03-Compatibility-and-Tradeoffs.md)

---

## Beginner Questions (1–10)

### B1. What is the difference between encoding and encryption?
**Answer:** Encoding (serialization/marshalling) translates an in-memory data structure into a self-contained sequence of bytes for storage or network transfer, purely for interoperability and representation (Book pp. 112–113 | PDF pp. 134–135). Encryption scrambles data using cryptographic keys to protect confidentiality against eavesdroppers. Anyone with the format specification (or schema) can decode encoded bytes; they cannot read encrypted bytes without the key (Book p. 113 fn. ii | PDF p. 135).

### B2. Why does DDIA prefer the term "encoding" over "serialization"?
**Answer:** Because "serialization" suffers from a terminology clash: in database transactions (Chapter 7), *serializability* refers to the strongest isolation level ensuring transactions behave as if run sequentially (Book p. 113 | PDF p. 135). Using "encoding/decoding" removes ambiguity when discussing both topics in the same system.

### B3. Define backward compatibility and forward compatibility.
**Answer:** **Backward compatibility** means *newer code* can read data written by *older code*. **Forward compatibility** means *older code* can read data written by *newer code* (Book p. 112 | PDF p. 134). Backward compatibility is usually easier because the newer author knows the old format; forward compatibility is harder because older code must gracefully ignore additions that didn't exist when it was written.

### B4. What is a rolling upgrade, and why does it require both compatibility directions?
**Answer:** A rolling upgrade (staged rollout) deploys a new service version to a few nodes at a time, checks health, and gradually replaces the remaining nodes for zero downtime and lower risk (Book p. 112 | PDF p. 134). During the rollout, old and new nodes simultaneously read and write shared databases, call each other, and consume the same queues—so new nodes must read old data (backward) and old nodes must read new data (forward).

### B5. Give three reasons to avoid language-specific serialization formats like Python `pickle` or Java `Serializable`.
**Answer:** (1) **Language lock-in**—hard or impossible to decode from other languages, blocking multi-language services or cross-org sharing. (2) **Security vulnerabilities**—decoding can instantiate arbitrary classes, enabling remote code execution (RCE) from untrusted bytes. (3) **Poor versioning**—forward/backward compatibility are afterthoughts. (4) **Inefficiency**—often slow CPU and bloated byte sizes (Book pp. 113–114 | PDF pp. 135–136).

### B6. Why did Twitter's JSON API include tweet IDs twice—once as a number and once as a string?
**Answer:** JSON does not distinguish integers from floating-point numbers or specify numeric precision (Book p. 114 | PDF p. 136). Languages using IEEE 754 double-precision floats (such as JavaScript) cannot accurately represent integers larger than $2^{53}$. Twitter's 64-bit Snowflake IDs would lose precision when parsed as JS numbers, so the string copy preserves all 64 bits accurately (Book pp. 114–115 | PDF pp. 136–137).

### B7. Why is binary data awkward to embed inside JSON or XML?
**Answer:** JSON and XML support Unicode character strings, not raw binary byte sequences (Book p. 115 | PDF p. 137). Teams typically Base64-encode binary payloads into text, which increases size by **33%** and still requires an external schema or agreement telling decoders to Base64-decode that field.

### B8. Why is CSV considered a fragile data interchange format?
**Answer:** CSV has no schema, no distinction between numbers and numeric strings, no standard way to signal added/removed columns, and inconsistent escaping of commas and newlines across parsers despite RFC 4180 (Book p. 115 | PDF p. 137).

### B9. What are the three main modes of dataflow covered in Chapter 4?
**Answer:** (1) **Through databases** (disk/storage—data outlives code), (2) **through service calls** (synchronous network requests like REST, SOAP, and RPC), and (3) **through asynchronous message passing** (message brokers and distributed actor frameworks) (Book p. 129 | PDF p. 151).

### B10. What does "data outlives code" mean?
**Answer:** Application code deploys in minutes, whereas databases retain rows written 5 milliseconds ago alongside rows written 5 years ago (Book p. 130 | PDF p. 152). Unless you run an expensive full-table rewrite, older records stay in their historical encoding format long after the code that wrote them is gone.

---

## Intermediate Questions (11–20)

### I1. Why does MessagePack only shrink Example 4-1 from 81 bytes to 66 bytes, while Thrift CompactProtocol/Protobuf/Avro shrink it to 32–34 bytes?
**Answer:** Because MessagePack preserves JSON's schemaless model, it must still encode **every field name string** (`"userName"`, `"favoriteNumber"`, `"interests"` = 31 bytes of raw ASCII plus 3 length bytes) inside every single record (Book pp. 116–117 | PDF pp. 138–139). Schema-driven formats omit field names completely, replacing them with 1-byte numeric tags/deltas (Thrift CompactProtocol, Protobuf) or nothing at all (Avro) (Book pp. 119–123 | PDF pp. 141–145).

### I2. Compare Thrift `BinaryProtocol` (59 bytes) with Thrift `CompactProtocol` (34 bytes). What accounts for the savings?
**Answer:** `BinaryProtocol` uses fixed-width fields (e.g., 8 bytes for `i64`, 2 bytes for field tag, 1 byte for type, 4-byte string lengths) (Book p. 118 | PDF p. 140). `CompactProtocol` packs the field type and tag **delta** into a single byte, packs small list counts and element types together, and encodes integers and lengths using **variable-length ZigZag varints**—for example, `1337` takes 2 bytes instead of 8 (Book p. 119 | PDF p. 141).

### I3. In Protocol Buffers, what is the difference on the wire between a `required` field and an `optional` field?
**Answer:** **None.** Neither `required` nor `optional` produces any marker bit in the encoded binary bytes (Book p. 120 | PDF p. 142). The only difference is a runtime check that throws an error if a `required` field is missing during encoding or decoding—which is why adding or removing a `required` field breaks compatibility.

### I4. Why is renaming a field safe in Protobuf/Thrift, while changing its tag number is catastrophic?
**Answer:** Encoded Protobuf and Thrift records contain **only numeric field tags**, never human-readable field names (Book p. 120 | PDF p. 142). Renaming changes only the generated code/schema label while keeping the wire tag identical. Changing a tag number causes existing stored bytes to be either misread as a different field or skipped as unknown.

### I5. Why can you never reuse a deleted field's tag number in Protobuf or Thrift?
**Answer:** Even after removing an optional field from the current schema, older records stored in databases or logs may still contain bytes tagged with that old number (Book p. 121 | PDF p. 143). Reusing the tag for a *different* new field causes new code reading old data to silently interpret the old bytes under the new field's type and meaning, causing corruption or decoding failures.

### I6. How does Protobuf encode lists differently from Thrift, and how does that affect schema evolution?
**Answer:** Protobuf has no `list` type; it uses a `repeated` marker that simply emits the same field tag multiple times in the record (Book p. 121 | PDF p. 143). As a result, evolving `optional` → `repeated` is compatible: new code reads old single values as a 0- or 1-item list, while old code reading new multi-item lists sees only the **last element**. Thrift has a dedicated `list<T>` type, so it *cannot* evolve `optional` → `list`, though it uniquely supports **nested lists** (`list<list<T>>`).

### I7. How do writer's schema and reader's schema work in Apache Avro?
**Answer:** Avro omits tags and type markers from bytes, so decoding requires the exact **writer's schema** used when writing (Book p. 123 | PDF p. 145). The reader specifies its own **reader's schema**. The two schemas do not need to match—only be compatible. On read, the Avro library resolves them side by side, matching fields by **name**, skipping extra writer fields, and filling defaults for missing reader fields (Book pp. 123–124 | PDF pp. 145–146).

### I8. List three ways an Avro reader obtains the writer's schema without embedding it in every record.
**Answer:** (1) **Large files (e.g., Hadoop):** embed the schema once at the start of an Avro object container file. (2) **Databases with individual records (e.g., LinkedIn Espresso):** prepend a short version number/hash to each record and look up the schema in a schema registry/DB. (3) **Network connections (Avro RPC):** negotiate the schema version once during connection setup (Book pp. 125–126 | PDF pp. 147–148).

### I9. How does REST differ from SOAP? Is SOAP required for SOA?
**Answer:** REST is a design philosophy embracing HTTP features (URLs, methods, caching, auth, content negotiation), simple formats like JSON, and OpenAPI descriptions (Book p. 133 | PDF p. 155). SOAP is a rigid XML-based protocol that ignores most HTTP features in favor of `WS-*` specs and WSDL code generation. **No**—SOA is a general architectural approach of decomposing systems into services; SOAP is just one specific (mostly legacy) technology (Book p. 133 fn. vii | PDF p. 155).

### I10. Name four advantages of message brokers over direct synchronous RPC.
**Answer:** (1) **Buffering** when recipients are down or overloaded; (2) **Automatic redelivery** if a consumer crashes; (3) **No IP/port discovery** required by senders; (4) **Fan-out** of one message to many recipients; (5) **Logical decoupling** between producers and consumers (Book p. 137 | PDF p. 159).

---

## Advanced Questions (21–30)

### A1. Explain ZigZag encoding and why negative integers would bloat standard base-128 varints without it.
**Answer:** Standard two's-complement negative integers (like `-1` = `0xFFFFFFFFFFFFFFFF`) have all high bits set to `1`. Encoded directly as unsigned base-128 varints (7 bits/byte), `-1` takes **10 bytes** instead of 1. ZigZag interleaves signed integers into unsigned ones by magnitude: `0→0, -1→1, 1→2, -2→3, ..., 63→126, -64→127` using `(n << 1) ^ (n >> 63)` (decoded by `(z >> 1) ^ -(z & 1)`). Thus `[-64, 63]` fits in 1 byte and `[-8192, 8191]` in 2 bytes (Book p. 119 | PDF p. 141; additional bit-math explanation).

### A2. Explain the unknown-field preservation bug (Figure 4-7) in both databases and message-passing pipelines.
**Answer:** Suppose v2 code writes a record with a new field `photoURL`. Next, v1 code reads that record into an in-memory object that lacks `photoURL`, updates another field (`favoriteNumber = 42`), and writes the re-encoded object back to the database (or republishes it to a downstream broker topic) (Book pp. 129–130, 138 | PDF pp. 151–152, 160). Even though the *wire format* allows unknown fields, application-level deserialization/re-serialization silently strips `photoURL`. Mitigation: preserve unknown fields inside the serialization envelope (e.g., Protobuf unknown fields) or merge partial updates rather than overwriting the full object.

### A3. Why is changing a field name in Avro backward-compatible via `aliases` but NOT forward-compatible?
**Answer:** When a new reader (`v2`) defines `"name": "user_name", "aliases": ["userName"]`, it explicitly instructs Avro to map `userName` from old writer (`v1`) payloads into `user_name` → **backward compatible** (Book p. 125 | PDF p. 147). However, when `v2` *writes* `user_name` and an old `v1` reader reads it, `v1` has no alias pointing back to `user_name`—so `v1` cannot find `userName` → **not forward compatible**!

### A4. Why does Avro require unions with the default matching the first branch for nullability?
**Answer:** Avro omits implicit nulls (avoiding Tony Hoare's "billion-dollar mistake", ref. `[22]` Book p. 141 | PDF p. 163) and omits `optional`/`required` flags. Nullable fields use a union like `["null", "long"]` with `"default": null` (Book p. 125 | PDF p. 147). By Avro specification rule, a field's default value must match the type of the **first branch** of the union (Book p. 125 fn. iv | PDF p. 147).

### A5. Why is Avro uniquely well-suited for dynamically generated schemas (like exporting relational DB tables) and dynamic languages?
**Answer:** Because Avro uses **no numeric field tags**, regenerating a schema whenever a table column is added/dropped requires zero manual tag assignment or collision tracking—fields map directly by column name (Book p. 126 | PDF p. 148). And because Avro container files embed the writer's schema, they are **self-describing** and need **no code generation**, fitting dynamic processing languages like Apache Pig (Book p. 127 | PDF p. 149).

### A6. A payment client sends `POST /charge` over RPC, receives a timeout after 5 s, retries immediately, and the customer gets billed twice. Diagnose using RPC's fundamental differences from local function calls.
**Answer:** Location transparency breaks down because RPC differs from local calls in six critical ways (`Book pp. 134–135 | PDF pp. 156–157`): here, **(1) unpredictable network failure** and **(2) ambiguous timeouts** meant the client could not tell whether the request was dropped before reaching the server or executed before the response was lost; **(3) retrying without idempotency/deduplication** triggered a second real charge. The other three differences—**(4) wildly variable latency**, **(5) byte encoding instead of pointers**, and **(6) cross-language datatype mismatches** (e.g., 64-bit ints in JS)—compound debugging. Fix: send a **client-generated idempotency key** stored uniquely with the charge record (preview of Ch 12.3), enforce timeouts with bounded backoff, and never treat remote calls as reliable local calls.

### A7. Why does location transparency work *better* in distributed actor frameworks than in traditional RPC?
**Answer:** In the actor model, even *local* intra-process message passing is asynchronous and explicitly **does not guarantee message delivery** (Book p. 138 | PDF p. 160). Thus developers already design actors assuming lost, delayed, or reordered messages—removing the biggest conceptual lie of RPC (pretending remote calls behave like synchronous, reliable local calls). Only the latency disparity remains.

### A8. You inherit a live Akka cluster using default Java serialization and need to migrate to Protobuf with zero downtime during rolling upgrades. What pitfalls hit Akka, Orleans, and Erlang OTP by default?
**Answer:** **Akka** defaults to Java's built-in serialization (no forward/backward compatibility), **Orleans** defaults to a custom non-rolling-upgrade format, and **Erlang OTP** makes record schema upgrades surprisingly delicate despite HA tooling (R17 maps help) (`Book p. 139 | PDF p. 161`). **Zero-downtime Akka cutover:** (1) Deploy **dual-decoder** nodes that *read* both Java serialization and Protobuf while continuing to *write* Java (backward compat); (2) Once every node understands Protobuf, flip a config flag to *write* Protobuf (forward step); (3) Retire the Java deserializer only after confirming zero in-flight/persisted legacy messages remain.

### A9. How does changing an `int32` field to `int64` behave differently during backward vs. forward reads in Protobuf?
**Answer:** **Backward read (new `int64` reading old `int32`):** safe—missing upper bits are zero-filled (Book p. 121 | PDF p. 143). **Forward read (old `int32` reading new `int64`):** risky—if the new value exceeds 32 bits, the old decoder silently **truncates** it to fit in 32 bits, corrupting data!

### A10. An architect proposes encoding internal microservice events with strict validation schemas (XSD/ASN.1-style constraints) instead of minimal evolution schemas (Protobuf/Avro). Trade-offs?
**Answer:** **ASN.1** (1984, used in SSL/X.509 DER) pioneered tag-based binary encoding and schema evolution, yet its notorious spec complexity and poor documentation caused interoperability bugs and heavy maintenance costs (`Book p. 128 | PDF p. 150`). By contrast, **Protobuf, Thrift, and Avro** intentionally stay minimal—focused purely on compact wire encoding and forward/backward **evolution**, leaving domain validation (regexes, ranges, business rules) to application code. Keeping validation decoupled lets services evolve independently at boundaries without rigid shared specs breaking unrelated consumers.

---

## Scenario-Based System Design Questions (S1–S5)

### S1. Zero-Downtime Protobuf Field Rename & Type Split on a High-QPS Payment Service
**Scenario:** Your payment microservice serves 50k RPS via gRPC/Protobuf (`proto2`) and stores serialized records in a database with 4 years of history. Product wants to rename `amount_cents` (tag `2`, `int32`) to `amount_minor_units` and support currencies requiring `int64` values (amounts > $21M). How do you execute this with zero downtime and zero data corruption?

**Reasoning Answer:**
1. **Do NOT just change tag `2` from `int32` to `int64` immediately.** Old readers/writers still running during rollout would **truncate** values > `INT32_MAX` (Book p. 121 | PDF p. 143).
2. **Renaming alone is free:** If only renaming, you could rename tag `2` safely because bytes carry only tag `2` (Book p. 120 | PDF p. 142).
3. **For the widening (`int32` → `int64`) safely:**
   - Add a *new* `optional int64 amount_minor_units = 7` (new tag, never reusing old ones).
   - Deploy **readers first** that read tag `7` if present, falling back to tag `2`.
   - Deploy **dual-writers** that write both tag `7` (full `int64`) and tag `2` (only when value fits in `int32`, or reject oversize writes until old readers are gone).
   - Once all old readers are retired and backfill/migration completes, stop writing tag `2`, remove it from the schema, and mark `reserved 2;` so nobody ever reuses tag `2`.
   - Verify unknown-field preservation on every read-modify-write service touching the DB (Figure 4-7, Book p. 130 | PDF p. 152).

### S2. Exporting 200 Evolving Relational Tables to a Data Lake Nightly
**Scenario:** Your company runs 200 PostgreSQL tables whose columns change weekly across 30 teams. Data engineering needs a compact nightly snapshot exported to object storage for analytics in Spark/Pig/Python and archival backups. Which encoding format and file layout do you recommend, and why?

**Reasoning Answer:**
- **Avoid Protobuf/Thrift** for direct table dumps: every column addition/removal would require manually assigning/tracking numeric tag IDs across 200 changing schemas and avoiding tag reuse (Book p. 126 | PDF p. 148).
- **Avoid JSON/CSV**: huge storage footprint, no reliable types (int vs float, binary), escaping bugs in CSV (Book pp. 114–115 | PDF pp. 136–137).
- **Recommended:** **Apache Avro object container files** for raw archival snapshots (schema embedded once per file, compact ZigZag/varint binary, **dynamic schema generation** straight from `information_schema` by column name, zero code-gen needed for Python/Pig), and **Parquet** (column-oriented) for analytical query layers in the data warehouse (Book pp. 125–127, 131 | PDF pp. 147–149, 153).

### S3. Debugging Silent Data Loss in a Kafka Enrichment Pipeline
**Scenario:** Service A (upgraded to `v2`) emits `OrderCreated` JSON events with a new field `promoCode`. Service B (still on `v1`) consumes `OrderCreated`, looks up tax info, adds `taxAmount`, and republishes `OrderEnriched` to a second Kafka topic. Service C (`v2`) reads `OrderEnriched` and finds `promoCode` is missing on every event! Explain the root cause and fix.

**Reasoning Answer:**
- **Root cause:** Classic **Figure 4-7 unknown-field loss** extended to message passing (Book pp. 130, 138 | PDF pp. 152, 160). Service B decoded the JSON into a `v1` typed struct/DTO lacking `promoCode`, added `taxAmount`, and re-encoded the DTO—silently dropping `promoCode` before republishing.
- **Fixes:**
  1. **Envelope/passthrough:** Treat unknown fields as preserved raw metadata (or pass original JSON/map forward and attach `taxAmount` without reconstructing from a narrow DTO).
  2. **Separate delta events:** Have Service B emit an enrichment record keyed by `orderId` rather than rewriting the whole order event.
  3. **Schema governance:** Adopt Avro/Protobuf with a Schema Registry and test full compatibility + unknown-field retention in CI before deploying.

### S4. Designing a Public API for Mobile + Browser + Third-Party Enterprise Clients
**Scenario:** You are building a global payments API consumed by web browsers (JavaScript), native mobile apps (users update slowly), and third-party enterprise servers (Java/Go). Should you pick gRPC/Protobuf, SOAP, or REST/JSON? How do you handle 64-bit IDs, breaking changes, and retries?

**Reasoning Answer:**
- **Protocol:** **REST + JSON** (with OpenAPI spec), because cross-organization clients and browsers require universal tooling, easy debugging (`curl`), HTTP caching/proxies, and low adoption friction (Book pp. 133, 135–136 | PDF pp. 155, 157–158). SOAP's `WS-*`/WSDL overhead hurts developer adoption. Internal intra-DC services behind the API gateway can still use **gRPC/Protobuf** for low latency.
- **64-bit IDs:** Serialize 64-bit integer IDs as **strings** (or both number + string, like Twitter Snowflake) to prevent IEEE 754 precision loss above $2^{53}$ in JS clients (Book pp. 114–115 | PDF pp. 136–137).
- **Versioning/breaking changes:** Third-party clients cannot be forced to upgrade quickly, so compatibility must last indefinitely. Add only optional fields inside a version; for breaking changes, run versions side by side using URL versioning, `Accept` header, or per-API-key pinned versions stored server-side (Book p. 136 | PDF p. 158).
- **Retries/timeouts:** Require **idempotency keys** on payment-mutating requests so network timeouts followed by client retries never double-charge (Book p. 134 | PDF p. 156).

### S5. Choosing Between RPC, Message Broker, and Actor Cluster for an Order-Processing Workflow
**Scenario:** When a user clicks "Place Order", your system must: (a) charge the card synchronously and return confirmation to the user, (b) send an email receipt, update analytics, and notify warehouse fulfillment (even if fulfillment is down for 15 minutes), and (c) coordinate millions of stateful IoT smart-locker sessions with high concurrency. Which dataflow mode fits each step?

**Reasoning Answer:**
- **(a) Charge card (synchronous):** **Service call (REST or gRPC)**—caller needs an immediate success/failure response. Enforce strict timeouts, retry only with idempotency keys, and handle unknown timeout outcomes explicitly (Book pp. 134–135 | PDF pp. 156–157).
- **(b) Receipt, analytics, fulfillment (async fan-out + buffering):** **Message broker** (e.g., Kafka or RabbitMQ)—decouples checkout from slow/unavailable downstream services, buffers messages during the 15-minute outage, redelivers after crashes, and fans one event out to three independent consumers (Book p. 137 | PDF p. 159). Use Avro/Protobuf with full compatibility so teams deploy independently.
- **(c) Millions of stateful IoT locker sessions:** **Distributed actor framework** (e.g., Akka or Orleans)—avoids lock contention by encapsulating each locker's state inside an actor communicating via async messages—**and explicitly replace the default serializer with Protobuf/Avro** so rolling upgrades don't require full cluster downtime (Book pp. 138–139 | PDF pp. 160–161).

---

> **Navigation:** Previous: [03-Compatibility-and-Tradeoffs.md](03-Compatibility-and-Tradeoffs.md) · Next: [05-Revision-Notes.md](05-Revision-Notes.md)
