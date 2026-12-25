# 05 — Chapter 4 Revision Notes (Cheat Sheet)

> Source: *Designing Data-Intensive Applications*, Chapter 4 (**Book pp. 111–140 | PDF pp. 133–162**).
> Use this page for rapid exam and system-design interview review.

---

## 1. Core Thesis in 3 Bullets

1. **Rolling upgrades** (servers) + **slow user updates** (clients) + **"data outlives code"** (databases) ⇒ old and new code/data always coexist (Book pp. 112, 130 | PDF pp. 134, 152).
2. Safe evolution demands **backward compatibility** (*new code reads old data*) and **forward compatibility** (*old code reads new data*) (Book p. 112 | PDF p. 134).
3. Encoding choices determine far more than payload size—they govern **deployment velocity, reliability, security, and cross-team independence** (Book pp. 139–140 | PDF pp. 161–162).

---

## 2. Example 4-1 Byte-Size Ladder (Book pp. 116–123 | PDF pp. 138–145)

| Format | Size | Why? |
|---|---|---|
| Minified JSON | **81 B** | Textual keys + quotes + decimal digits |
| MessagePack | **66 B** | Binary headers, **still includes all 3 field name strings** |
| Thrift `BinaryProtocol` | **59 B** | Drops field names (uses 2B tags), fixed-width `i64` (8B) & lengths (4B) |
| Thrift `CompactProtocol` | **34 B** | 1B packed tag-delta + type, ZigZag varints, packed list header |
| Protocol Buffers | **33 B** | 1B tag + wire type, varints, `repeated` tag (no list header/stop byte) |
| Apache Avro | **32 B** | **Zero tags, zero types** — pure ZigZag/varint values + schema resolution |

---

## 3. Varint & ZigZag Quick Reference

- **Base-128 varint:** 7 data bits/byte (little-endian); MSB (`0x80`) = `1` means more bytes follow (Book p. 119 | PDF p. 141).
- **ZigZag mapping:** `0→0, -1→1, 1→2, -2→3, ..., 63→126, -64→127`
  - Encode: `(n << 1) ^ (n >> 63)` *(64-bit arithmetic right shift)*
  - Decode: `(z >> 1) ^ -(z & 1)`
  - **`[-64, 63]` = 1 byte** | **`[-8192, 8191]` = 2 bytes** (Book p. 119 | PDF p. 141).
- Check on `1337`: Protobuf `int64` = `b9 0a`; Thrift Compact / Avro ZigZag = `f2 14` (`2674`).

---

## 4. Schema Evolution Golden Rules

| Action | Thrift / Protobuf | Avro |
|---|---|---|
| Rename field | ✅ Safe (tags don't change) | Backward only (`aliases` on reader) |
| Change tag number | ❌ Never! | N/A (no tags) |
| Add field w/ default *(optional in PB/Thrift)* | ✅ Full (new tag) | ✅ Full (no `optional` keyword; must have `default`) |
| Add field w/o default *(required in PB/Thrift)* | ❌ Breaks backward | ❌ Breaks backward (no `default`) |
| Remove field w/ default *(optional in PB/Thrift)* | ✅ Full (**never reuse old tag!**) | ✅ Full (no `optional` keyword; must have `default`) |
| Remove field w/o default *(required in PB/Thrift)* | ❌ Breaks forward | ❌ Breaks forward (no `default`) |
| Change nullability | `optional` | Explicit `union { null, T }` (default = **first branch!**) |
| `optional` → `repeated` | Protobuf: ✅ (old reads **last** item); Thrift: ❌ | N/A (use `array<T>`) |
| Dynamic schema gen | Hard (manual tag tracking) | ✅ Excellent (no tags, name-based) |

---

## 5. Avro Writer Schema Delivery (3 Contexts)

1. **Large batch files (Hadoop):** Embedded once in header (**object container files**) (Book p. 125 | PDF p. 147).
2. **DB with individual rows (LinkedIn Espresso):** Short version ID/hash prepended to row → lookup in **schema registry/DB** (Book p. 126 | PDF p. 148).
3. **Network (Avro RPC):** Negotiated once at connection setup (Book p. 126 | PDF p. 148).

---

## 6. Three Dataflow Modes — One-Line Recall

1. **Databases:** *"Sending a message to your future self."* Backward + forward both required. Watch **Figure 4-7 unknown-field loss** on read-modify-write. Snapshots/archival → latest schema (Avro container / Parquet) (Book pp. 129–131 | PDF pp. 151–153).
2. **Services (REST / SOAP / RPC):** Servers updated first → backward reqs, forward responses. Public APIs need indefinite compat or versioning (URL / `Accept` / API-key setting). **RPC's 6 flaws:** unpredictable failure, timeout/unknown outcome, retries/idempotence, variable latency, parameter encoding, cross-language datatypes (Book pp. 131–136 | PDF pp. 153–158).
3. **Message Passing:**
   - **Brokers** (RabbitMQ, ActiveMQ, HornetQ, NATS, Kafka): buffer, crash-redeliver, no IP discovery, fan-out, decoupling. Watch Figure 4-7 when republishing! (Book pp. 136–138 | PDF pp. 158–160).
   - **Distributed actors** (Akka, Orleans, Erlang OTP): location transparency works *better* than RPC (async + unreliable delivery already assumed locally), **but replace default serializers** for rolling upgrades! (Book pp. 138–139 | PDF pp. 160–161).

---

## 7. Top 6 Classic Pitfalls to Remember

1. **Using `pickle` / Java `Serializable`:** language lock-in + **RCE security holes** + poor versioning + bloat.
2. **64-bit ints in JSON/JS:** IEEE 754 loses precision above $2^{53}$ (Twitter Snowflake fix: send number + string).
3. **Base64 binary in JSON/XML:** +33% bloat + still needs external schema.
4. **Reusing deleted Protobuf/Thrift field tags:** corrupts historical data silently.
5. **Dropping unknown fields on read-modify-write (Figure 4-7):** happens in DBs *and* broker republishing.
6. **Treating RPC like a local function call:** forgets timeouts, retries, idempotence, and partial failures.

---

## 8. Page-Indexed Mini-Glossary

- **Aliases (Avro):** Reader-schema mapping of old writer field names → new name (`Book p. 125 | PDF p. 147`).
- **ASN.1:** 1984 binary schema standard (SSL/X.509 DER); too complex for new apps (`Book p. 128 | PDF p. 150`).
- **Backward compatibility:** Newer code reads data written by older code (`Book p. 112 | PDF p. 134`).
- **Encoding / Decoding:** In-memory ↔ byte sequence (`Book p. 113 | PDF p. 135`).
- **Forward compatibility:** Older code reads data written by newer code (`Book p. 112 | PDF p. 134`).
- **Idempotence:** Safe to retry an operation multiple times without duplicate effects (`Book p. 134 | PDF p. 156`).
- **Location transparency:** Pretending remote calls look identical to local calls (`Book pp. 134, 138 | PDF pp. 156, 160`).
- **Object container file (Avro):** File format storing writer's schema once at start (`Book p. 125 | PDF p. 147`).
- **Reader's / Writer's schema (Avro):** Schema expected on read vs. used on write (`Book p. 123 | PDF p. 145`).
- **Rolling upgrade:** Gradual staged rollout to a few nodes at a time (`Book p. 112 | PDF p. 134`).
- **Varint / ZigZag:** Variable-length integer encoding using MSB continuation bits and signed→unsigned folding (`Book p. 119 | PDF p. 141`).

---

> **Navigation:** Previous: [04-Interview-Questions.md](04-Interview-Questions.md) · Next chapter: [Chapter 5: Replication](../../02-Part-II-Distributed-Data/Chapter-05/README.md)
