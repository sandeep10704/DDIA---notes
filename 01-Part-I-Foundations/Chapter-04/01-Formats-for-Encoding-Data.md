# 01 — Formats for Encoding Data

> Source: *Designing Data-Intensive Applications*, Chapter 4 (**Book pp. 111–128 | PDF pp. 133–150**).
> Related: [README.md](README.md) · [02-Modes-of-Dataflow.md](02-Modes-of-Dataflow.md) · [03-Compatibility-and-Tradeoffs.md](03-Compatibility-and-Tradeoffs.md)

---

## 1. Why Encoding Matters: Change and Compatibility

Chapter 4 opens with Heraclitus's epigraph: *"Everything changes and nothing stands still"* (Book p. 111 | PDF p. 133). Whenever a data model or application feature changes, its in-memory objects and stored/transmitted records change too.

- **Relational databases** generally assume one schema is active at any instant; changing it requires an explicit schema migration (Book p. 111 | PDF p. 133).
- **Schema-on-read ("schemaless") databases** do not enforce a single schema, so old and new record structures coexist side by side (Book p. 111 | PDF p. 133).

Even when you *do* change code, updates rarely happen atomically across all nodes:

- **Server-side rolling upgrades (staged rollouts):** A new version is deployed to a subset of servers, verified, and gradually rolled out to the rest—enabling zero-downtime releases and reducing deployment risk (Book p. 112 | PDF p. 134).
- **Client-side lag:** Mobile or desktop users may stay on older app versions for long periods after a server changes (Book p. 112 | PDF p. 134).

Therefore, old and new versions of code and data coexist simultaneously. Systems must maintain two directions of compatibility (Book p. 112 | PDF p. 134):

| Direction | Definition | Relative Difficulty |
|---|---|---|
| **Backward compatibility** | **Newer code** can read data written by **older code**. | Usually easier: the author of the newer code knows the old format and can explicitly handle it. |
| **Forward compatibility** | **Older code** can read data written by **newer code**. | Trickier: older code must gracefully ignore fields or additions introduced by newer code that didn't exist when the old code was written. |

```mermaid
flowchart LR
    subgraph OldCode["Version 1 (Older Code)"]
        O1["Writes Data v1"]
        O2["Reads Data v2 (ignores new fields)"]
    end
    subgraph NewCode["Version 2 (Newer Code)"]
        N1["Writes Data v2"]
        N2["Reads Data v1 (uses defaults)"]
    end
    O1 -->|"Backward Compatible"| N2
    N1 -->|"Forward Compatible"| O2
```

**Diagram explanation:** During a rolling upgrade, v1 and v2 nodes coexist. Backward compatibility guarantees v2 can read v1's output (typically by filling defaults for missing new fields), while forward compatibility guarantees v1 can still read v2's output (by skipping unknown fields safely).

---

## 2. Two Representations & Terminology

Programs work with data in two fundamentally different forms (Book pp. 112–113 | PDF pp. 134–135):

1. **In-memory representation:** Objects, structs, lists, arrays, hash tables, and trees connected by pointers—optimized for fast CPU manipulation.
2. **Self-contained byte sequence:** Needed to write data to disk/files or transmit it over a network, because memory pointers are meaningless to another process. (Exceptions include memory-mapped files and operating directly on compressed formats; Book p. 113 fn. i | PDF p. 135.)

- **Encoding** (also called *serialization* or *marshalling*): translating in-memory structures → byte sequence.
- **Decoding** (also called *parsing*, *deserialization*, or *unmarshalling*): translating byte sequence → in-memory structures.

> **Terminology clash (Book p. 113 | PDF p. 135):** "Serialization" is also used in database transactions (Chapter 7, *serializability*) with a completely unrelated meaning. To avoid confusion, DDIA uses **encoding** instead. Also note that encoding is *not* encryption—it hides nothing from an eavesdropper (Book p. 113 fn. ii | PDF p. 135).

---

## 3. Language-Specific Formats (and Why to Avoid Them)

Many languages include built-in serialization libraries—Java's `java.io.Serializable`, Ruby's `Marshal`, Python's `pickle`, or third-party Java libraries like Kryo (Book p. 113 | PDF p. 135).

DDIA identifies **four deep problems** with language-specific formats (Book pp. 113–114 | PDF pp. 135–136):

1. **Language lock-in:** Decoding data in a different language is very difficult or impossible, preventing multi-language architectures and cross-organization sharing.
2. **Security vulnerabilities:** Restoring objects often allows instantiating arbitrary classes. If an attacker supplies crafted bytes, deserialization can trigger **remote code execution (RCE)** (e.g., CWE-502).
3. **Weak versioning:** Forward and backward compatibility are usually afterthoughts; evolving classes easily breaks older persisted payloads.
4. **Poor efficiency:** CPU cost and encoded byte size are frequently bad—Java's built-in serialization in particular is notorious for slow performance and bloated output.

**Takeaway:** Avoid language-specific encodings for anything beyond very transient internal purposes (Book p. 114 | PDF p. 136).

---

## 4. Textual Formats: JSON, XML, and CSV

JSON, XML, and CSV are standardized, human-readable, language-independent **data interchange formats** (Book pp. 114–115 | PDF pp. 136–137). JSON became dominant largely because of native browser support (subset of JavaScript) and lower verbosity than XML.

### Subtle Pitfalls (Book pp. 114–115 | PDF pp. 136–137)

| Issue | Details |
|---|---|
| **Number ambiguity** | XML and CSV cannot distinguish a number from a digit string without an external schema. JSON separates numbers from strings, **but** does not distinguish integers from floating-point numbers and specifies no precision. |
| **IEEE 754 precision loss** | Languages using 64-bit IEEE 754 floats (like JavaScript) cannot accurately represent integers larger than $2^{53}$. **Book example:** Twitter's 64-bit tweet IDs (Snowflake) are returned **twice** in Twitter's JSON API—once as a JSON number and once as a decimal string—so JS clients don't corrupt the ID. |
| **No native binary strings** | JSON and XML support Unicode text strings, not raw byte sequences. The workaround is **Base64 encoding**, which adds **33% size overhead** and still requires an external schema/convention so decoders know to Base64-decode it. |
| **Optional/complex schemas** | XML Schema and JSON Schema are powerful but complex; many JSON libraries omit schema enforcement, pushing parsing/validation logic into application code. |
| **CSV fragility** | CSV has no schema, no standard escaping behavior across parsers (despite RFC 4180) for commas/newlines inside values, and adding a column or row requires ad-hoc application handling. |

Despite these flaws, JSON/XML/CSV remain indispensable for **cross-organization data interchange**: getting two independent companies to agree on *any* shared format is often harder than tolerating JSON's inefficiencies (Book p. 115 | PDF p. 137).

---

## 5. Binary Encoding Variants of JSON and XML

When data stays *inside* your organization, there is less need for lowest-common-denominator textual formats. At terabyte scale, compact encodings yield major savings in storage and network bandwidth (Book p. 115 | PDF p. 137).

- **Binary JSON variants:** MessagePack, BSON, BJSON, UBJSON, BISON, Smile.
- **Binary XML variants:** WBXML, Fast Infoset.

Some extend the datatype set (e.g., separating integers vs floats, supporting raw binary strings), while preserving the JSON/XML data model. Crucially, because they **do not prescribe a schema**, they must embed **every field name string** inside every encoded record (Book p. 116 | PDF p. 138).

### Running Benchmark Record — Example 4-1 (Book p. 116 | PDF p. 138)

All binary formats in Chapter 4 encode this exact record:

```json
{
  "userName": "Martin",
  "favoriteNumber": 1337,
  "interests": ["daydreaming", "hacking"]
}
```

Minified textual JSON size: **81 bytes** (whitespace stripped) (Book p. 117 | PDF p. 139).

### MessagePack Byte-by-Byte Layout (Figure 4-1, Book p. 117 | PDF p. 139) — **66 bytes**

| Hex Bytes | Meaning | Size |
|---|---|---|
| `83` | Object (`0x80`) with 3 fields (`0x03`) | 1 byte |
| `a8` | String (`0xa0`) of length 8 (`0x08`) | 1 byte |
| `75 73 65 72 4e 61 6d 65` | `"userName"` (length-prefixed; no quotes or delimiter) | 8 bytes |
| `a6` | String of length 6 | 1 byte |
| `4d 61 72 74 69 6e` | `"Martin"` | 6 bytes |
| `ae` | String of length 14 (`0x0e`) | 1 byte |
| `66 61 76 6f 72 69 74 65 4e 75 6d 62 65 72` | `"favoriteNumber"` | 14 bytes |
| `cd` | Unsigned 16-bit integer marker (`uint16`) | 1 byte |
| `05 39` | `1337` ($5 \times 256 + 57 = 1337$) | 2 bytes |
| `a9` | String of length 9 | 1 byte |
| `69 6e 74 65 72 65 73 74 73` | `"interests"` | 9 bytes |
| `92` | Array (`0x90`) with 2 elements (`0x02`) | 1 byte |
| `ab` | String of length 11 (`0x0b`) | 1 byte |
| `64 61 79 64 72 65 61 6d 69 6e 67` | `"daydreaming"` | 11 bytes |
| `a7` | String of length 7 | 1 byte |
| `68 61 63 6b 69 6e 67` | `"hacking"` | 7 bytes |
| **Total** | **Includes all 3 field name strings (31 bytes just for keys!)** | **66 bytes** |

Notice that shrinking 81 bytes → 66 bytes (18.5% reduction) often does **not** justify giving up human readability (Book p. 117 | PDF p. 139). Schema-driven formats cut this in **half** by dropping field names entirely.

---

## 6. Thrift and Protocol Buffers

Apache **Thrift** (Facebook) and **Protocol Buffers / Protobuf** (Google) are schema-based binary encoding libraries, both open-sourced in 2007–2008 (Book p. 117 | PDF p. 139). Both use an Interface Definition Language (IDL) schema and ship code generators that emit typed classes in multiple languages (Book pp. 117–118 | PDF pp. 139–140).

### Schema Definitions for Example 4-1 (Book pp. 117–118 | PDF pp. 139–140)

**Thrift IDL:**
```thrift
struct Person {
  1: required string userName,
  2: optional i64 favoriteNumber,
  3: optional list<string> interests
}
```

**Protocol Buffers IDL (proto2 syntax shown in book):**
```protobuf
message Person {
  required string user_name = 1;
  optional int64 favorite_number = 2;
  repeated string interests = 3;
}
```

> **Additional explanation (beyond book detail):** In **proto3** (released after DDIA's writing baseline), the `required` keyword was removed specifically because of the backward-compatibility hazards discussed below; fields are optional by default with zero-value defaults.

### Byte-by-Byte Comparison of Thrift & Protobuf

Thrift actually ships three binary encodings—`BinaryProtocol`, `CompactProtocol`, and C++-only `DenseProtocol`—plus two JSON-based encodings (Book p. 118 fn. iii | PDF p. 140).

#### A. Thrift `BinaryProtocol` (Figure 4-2, Book p. 118 | PDF p. 140) — **59 bytes**

| Hex Bytes | Meaning | Size |
|---|---|---|
| `0b` \| `00 01` | Field type `11` (string) \| field tag `1` | 3 bytes |
| `00 00 00 06` \| `4d 61 72 74 69 6e` | Length `6` (int32) \| `"Martin"` | 10 bytes |
| `0a` \| `00 02` | Field type `10` (i64) \| field tag `2` | 3 bytes |
| `00 00 00 00 00 00 05 39` | Fixed 64-bit integer `1337` | 8 bytes |
| `0f` \| `00 03` | Field type `15` (list) \| field tag `3` | 3 bytes |
| `0b` \| `00 00 00 02` | List element type `11` (string) \| count `2` | 5 bytes |
| `00 00 00 0b` \| `daydreaming` | Length `11` \| string bytes | 15 bytes |
| `00 00 00 07` \| `hacking` | Length `7` \| string bytes | 11 bytes |
| `00` | End-of-struct stop byte | 1 byte |
| **Total** | No field names! Uses numeric **field tags** (`1`, `2`, `3`) | **59 bytes** |

#### B. Thrift `CompactProtocol` (Figure 4-3, Book p. 119 | PDF p. 141) — **34 bytes**

Packs field type + **tag delta** into a single byte and encodes integers with **variable-length ZigZag varints**:

| Hex Bytes | Meaning | Size |
|---|---|---|
| `18` (`0001 1000`) | Tag delta `+1` (tag `1`), type `8` (string) | 1 byte |
| `06` \| `4d 61 72 74 69 6e` | Varint length `6` \| `"Martin"` | 7 bytes |
| `16` (`0001 0110`) | Tag delta `+1` (tag `2`), type `6` (i64) | 1 byte |
| `f2 14` | **ZigZag + varint** for `1337` (`zigzag(1337) = 2674`) | 2 bytes |
| `19` (`0001 1001`) | Tag delta `+1` (tag `3`), type `9` (list) | 1 byte |
| `28` (`0010 1000`) | List size `2` (upper 4 bits), element type `8` string (lower 4 bits) | 1 byte |
| `0b` \| `daydreaming` | Varint length `11` \| string bytes | 12 bytes |
| `07` \| `hacking` | Varint length `7` \| string bytes | 8 bytes |
| `00` | End-of-struct stop byte | 1 byte |
| **Total** | Saves 25 bytes vs `BinaryProtocol` via bit-packing + varints | **34 bytes** |

#### C. Protocol Buffers (Figure 4-4, Book p. 120 | PDF p. 142) — **33 bytes**

Very similar to Thrift `CompactProtocol`, packing tag + wire type differently and repeating the field tag for list items instead of writing a list header or stop byte:

| Hex Bytes | Meaning | Size |
|---|---|---|
| `0a` (`00001 010`) | Field tag `1` (upper 5 bits), wire type `2` length-delimited (lower 3 bits) | 1 byte |
| `06` \| `4d 61 72 74 69 6e` | Varint length `6` \| `"Martin"` | 7 bytes |
| `10` (`00010 000`) | Field tag `2`, wire type `0` varint | 1 byte |
| `b9 0a` | **Unsigned base-128 varint** for `1337` (little-endian 7-bit groups) | 2 bytes |
| `1a` (`00011 010`) | Field tag `3`, wire type `2` (1st occurrence of `repeated`) | 1 byte |
| `0b` \| `daydreaming` | Varint length `11` \| string bytes | 12 bytes |
| `1a` (`00011 010`) | Field tag `3`, wire type `2` (2nd occurrence of `repeated`) | 1 byte |
| `07` \| `hacking` | Varint length `7` \| string bytes | 8 bytes |
| **Total** | No stop byte; no `required`/`optional` bits on the wire | **33 bytes** |

> **Critical Protobuf insight (Book p. 120 | PDF p. 142):** `required` vs `optional` makes **zero difference** to the encoded bytes. The only effect of `required` is a runtime check that fails if the field is missing when encoding or decoding.

---

## 7. Deep Dive: Varints and ZigZag Encoding

Book p. 119 | PDF p. 141 explains that Thrift `CompactProtocol` (and Avro, Book p. 122 | PDF p. 144) encodes integers in a variable number of bytes using the **MSB (top bit)** as a continuation flag:

- Numbers in **`[-64, 63]`** fit in **1 byte**.
- Numbers in **`[-8192, 8191]`** fit in **2 bytes**.
- Larger numbers need more bytes (up to 10 bytes for a full 64-bit integer, since $10 \times 7 = 70 \ge 64$ payload bits).

> **Additional explanation (beyond book detail) — Why ZigZag?**
> Standard two's-complement negative integers (like `-1` = `0xFFFFFFFFFFFFFFFF`) have all leading bits set to `1`. If fed straight into an unsigned base-128 varint, `-1` would consume **10 bytes** instead of 1 byte!
> **ZigZag encoding** maps signed integers to unsigned integers so small-magnitude numbers of *either* sign map to small unsigned values:
> `0 → 0`, `-1 → 1`, `1 → 2`, `-2 → 3`, `2 → 4`, ..., `63 → 126`, `-64 → 127`.
>
> **Formulas:**
> - Encode (64-bit signed `n`): `z = (n << 1) ^ (n >> 63)` *(using arithmetic right shift)*
> - Decode (unsigned `z`): `n = (z >> 1) ^ -(z & 1)`
>
> **Verification on `1337` (matching Figures 4-3, 4-4, 4-5):**
> - **Protobuf `int64` (no ZigZag):** `1337` = `0b0001010_0111001` → byte 1: `1_0111001` (`0xb9`), byte 2: `0_0001010` (`0x0a`). Check: $10 \times 128 + 57 = 1337$. *(Note: Protobuf uses ZigZag only for `sint32`/`sint64`, whereas Thrift CompactProtocol and Avro apply ZigZag to signed integers.)*
> - **Thrift `CompactProtocol` / Avro (with ZigZag):** `zigzag(1337)` = `2674` = `0b0010100_1110010` → byte 1: `1_1110010` (`0xf2`), byte 2: `0_0010100` (`0x14`). Check: $20 \times 128 + 114 = 2674 = 2 \times 1337$.

> **Additional implementation example — not in book** (Python varint & ZigZag encoder/decoder verifying the exact hex bytes in Figures 4-3, 4-4, and 4-5):

```python
def zigzag_encode(n: int) -> int:
    # Arbitrary-precision equivalent of (n << 1) ^ (n >> 63) for 64-bit signed ints
    return (n << 1) if n >= 0 else ((-n << 1) - 1)

def zigzag_decode(z: int) -> int:
    return (z >> 1) ^ -(z & 1)

def varint_encode(u: int) -> bytes:
    """Base-128 unsigned varint (little-endian 7-bit groups, MSB = continuation)."""
    assert u >= 0
    out = bytearray()
    while True:
        byte = u & 0x7F
        u >>= 7
        if u:
            out.append(byte | 0x80)
        else:
            out.append(byte)
            return bytes(out)

def varint_decode(data: bytes) -> tuple[int, int]:
    result = shift = 0
    for i, byte in enumerate(data):
        result |= (byte & 0x7F) << shift
        if (byte & 0x80) == 0:
            return result, i + 1
        shift += 7
    raise ValueError("Truncated varint")

# Verify against Figure 4-4 (Protobuf int64 1337) and Figure 4-3/4-5 (Thrift/Avro 1337)
assert varint_encode(1337).hex() == "b90a"
assert varint_encode(zigzag_encode(1337)).hex() == "f214"
assert zigzag_encode(-64) == 127 and len(varint_encode(127)) == 1
assert zigzag_encode(-65) == 129 and len(varint_encode(129)) == 2
assert zigzag_decode(varint_decode(bytes.fromhex("f214"))[0]) == 1337
```

---

## 8. Field Tags and Schema Evolution in Thrift & Protobuf

Because encoded records are simply concatenations of `(tag, type, value)` fields and unset fields are omitted, schema evolution obeys strict rules (Book pp. 120–121 | PDF pp. 142–143):

| Schema Change | Backward Compatible? | Forward Compatible? | Rule / Reason |
|---|---|---|---|
| **Rename a field** | ✅ Yes | ✅ Yes | Encoded bytes contain **tag numbers**, never field names. |
| **Change a field's tag** | ❌ No | ❌ No | Breaks every previously encoded record using the old tag. |
| **Add an `optional` field (or default) with new tag** | ✅ Yes | ✅ Yes | Old code reads unknown tag + type annotation, skips its bytes (forward); new code treats missing field as unset/default (backward). |
| **Add a `required` field** | ❌ No | ✅ Yes | New code fails runtime check reading old records lacking that tag. |
| **Remove an `optional` field** | ✅ Yes | ✅ Yes | Must **never reuse** the removed field's tag number, since old data may still carry it. |
| **Remove a `required` field** | ✅ Yes | ❌ No | Old code reading new records fails its `required` check. |
| **Change `int32` → `int64`** | ✅ Yes | ⚠️ Risky | New code zero-extends 32-bit values safely; old code truncates values that overflow 32 bits. |
| **Change `optional` → `repeated` (Protobuf only)** | ✅ Yes | ✅ Yes (with caveat) | New code sees list of 0 or 1 items. Old code reads **only the last element** of a multi-item list! |
| **Change `optional T` → `list<T>` (Thrift)** | ❌ No | ❌ No | Thrift has a distinct `list<T>` wire type (unlike Protobuf's `repeated` marker), though Thrift supports nested lists while Protobuf does not. |

> **Additional implementation example — not in book** (safe Protobuf v1 → v2 schema evolution):

```protobuf
// v1 schema
syntax = "proto2";
message UserProfile {
  required string user_name = 1;
  optional int64 favorite_number = 2;
  repeated string interests = 3;
}

// v2 schema (fully forward & backward compatible with v1)
message UserProfile {
  reserved 2;                    // Prevent accidental tag reuse after removal!
  reserved "favorite_number";
  required string full_name = 1; // Safe: renamed, same tag 1
  repeated string interests = 3; // Safe: unchanged
  optional string photo_url = 4; // Safe: new tag, optional
}
```

---

## 9. Apache Avro

Apache **Avro** started in 2009 as a Hadoop subproject because Thrift was a poor fit for Hadoop's batch-processing needs (Book p. 122 | PDF p. 144). It defines schemas in two equivalent languages: human-friendly **Avro IDL** and machine-readable **JSON** (Book p. 122 | PDF p. 144).

```text
// Avro IDL (Book p. 122 | PDF p. 144)
record Person {
  string userName;
  union { null, long } favoriteNumber = null;
  array<string> interests;
}
```

```json
// Equivalent Avro JSON schema (Book p. 122 | PDF p. 144)
{
  "type": "record",
  "name": "Person",
  "fields": [
    {"name": "userName", "type": "string"},
    {"name": "favoriteNumber", "type": ["null", "long"], "default": null},
    {"name": "interests", "type": {"type": "array", "items": "string"}}
  ]
}
```

### Byte-by-Byte Layout (Figure 4-5, Book p. 123 | PDF p. 145) — **32 bytes**

Notice **there are NO tag numbers and NO type annotations**—just concatenated raw values! Every integer—including string lengths, union branch indexes, and array counts—uses ZigZag + varint:

| Hex Bytes | Meaning | Size |
|---|---|---|
| `0c` | String length `6` (`zigzag(6) = 12 = 0x0c`) | 1 byte |
| `4d 61 72 74 69 6e` | `"Martin"` | 6 bytes |
| `02` | Union branch index `1` (`zigzag(1) = 2`), selecting `long` over `null` | 1 byte |
| `f2 14` | `1337` (`zigzag(1337) = 2674`) | 2 bytes |
| `04` | Array block count `2` (`zigzag(2) = 4`) | 1 byte |
| `16` \| `daydreaming` | String length `11` (`zigzag(11) = 22 = 0x16`) \| bytes | 12 bytes |
| `0e` \| `hacking` | String length `7` (`zigzag(7) = 14 = 0x0e`) \| bytes | 8 bytes |
| `00` | End-of-array marker (zero-length block) | 1 byte |
| **Total** | **Smallest encoding in Chapter 4 (zero metadata overhead)** | **32 bytes** |

---

## 10. Writer's Schema vs. Reader's Schema & Resolution

Because Avro bytes contain no tags or type identifiers, decoding is impossible unless the reader has the **exact writer's schema** used when writing those bytes (Book p. 123 | PDF p. 145).

- **Writer's schema:** Schema used by the process that encoded the data.
- **Reader's schema:** Schema expected by the process decoding the data.

**Key Avro idea:** Writer's and reader's schemas **do not need to be identical**—only **compatible** (Book p. 123 | PDF p. 145). On read, the Avro library walks both schemas side by side and translates writer data into the reader's layout (Figure 4-6, Book p. 124 | PDF p. 146).

```mermaid
flowchart LR
    subgraph Writer["Writer's Schema (Encoded Bytes)"]
        W1["1. string userName"]
        W2["2. union{null, long} favoriteNumber"]
        W3["3. array of string interests"]
        W4["4. string photoURL"]
    end
    subgraph Reader["Reader's Schema (Target Object)"]
        R1["1. long userID (uses default!)"]
        R2["2. union{null, long} favoriteNumber"]
        R3["3. string userName (reordered!)"]
        R4["4. array of string interests (reordered!)"]
    end
    W1 -->|"Matched by name"| R3
    W2 -->|"Matched by name"| R2
    W3 -->|"Matched by name"| R4
    W4 -->|"Ignored (not in reader)"| X["Dropped on read"]
    D["Default value in reader schema"] --> R1
```

**Diagram explanation:** Avro resolves differences by **field name**, not position or tag number. Fields can appear in completely different orders between writer and reader schemas. Extra fields written by the writer (`photoURL`) are skipped; missing fields expected by the reader (`userID`) are populated from the reader schema's default value. *(Accuracy note: Figure 4-6 on Book p. 124 | PDF p. 146 depicts `favoriteNumber` changing from `union { null, long }` to `union { null, int }`; in the strict Apache Avro specification, `int` widens to `long`, while narrowing `long` to `int` is not a valid promotion rule.)*

### Avro Schema Evolution Rules (Book pp. 124–125 | PDF pp. 146–147)

| Change | Forward Compatible? | Backward Compatible? | Rule / Reason |
|---|---|---|---|
| **Reorder fields** | ✅ Yes | ✅ Yes | Matched by **field name**, though the reader still needs the writer's exact field order to parse the raw bytes. |
| **Add a field WITH a default** | ✅ Yes | ✅ Yes | Old readers ignore it; new readers fill in the default when reading old records. |
| **Add a field WITHOUT a default** | ✅ Yes | ❌ No | New readers fail when reading old records missing that field. |
| **Remove a field WITH a default** | ✅ Yes | ✅ Yes | Old readers fill in their default; new readers skip it. |
| **Remove a field WITHOUT a default** | ❌ No | ✅ Yes | Old readers cannot supply a value when reading new records. |
| **Rename field using `aliases`** | ❌ No | ✅ Yes | Reader schema maps old writer name → new reader name via `aliases`; old readers don't know the new name. |
| **Add a branch to a `union` type** | ❌ No | ✅ Yes | New readers handle all old union branches; old readers fail on the new branch. |
| **Change datatype (convertible)** | Depends | Depends | Allowed only if Avro supports conversion (e.g., `int` → `long`). |

**Nullability nuance (Book p. 125 & fn. iv | PDF p. 147):** Avro has no `optional`/`required` keywords and no implicit `null`. To make a field nullable, declare a **union type** like `["null", "long"]` with `"default": null`. **Gotcha:** the default value in Avro must match the **first type in the union**!

> **Additional implementation example — not in book** (Avro schema evolution with `aliases` and nullable union):

```json
// v1 writer schema
{
  "type": "record", "name": "Person",
  "fields": [
    {"name": "userName", "type": "string"},
    {"name": "favoriteNumber", "type": ["null", "long"], "default": null}
  ]
}

// v2 reader schema (backward compatible with v1; alias breaks forward compat unless v1 already knew user_name)
{
  "type": "record", "name": "Person",
  "fields": [
    {"name": "user_name", "type": "string", "aliases": ["userName"]},
    {"name": "favoriteNumber", "type": ["null", "long"], "default": null},
    {"name": "email", "type": ["null", "string"], "default": null}
  ]
}
```

### How Does the Reader Know the Writer's Schema? (Book pp. 125–126 | PDF pp. 147–148)

Embedding the full schema inside every record would erase all binary compactness. Instead, Avro uses three context-dependent mechanisms:

1. **Large files with many records (e.g., Hadoop):** Embed the writer's schema once in the file header (**Avro object container files**).
2. **Databases with individually written records (e.g., LinkedIn Espresso):** Prepend a short **schema version number** (integer or hash) to every record and store all schema versions in a **schema registry/database**. Readers fetch the record, extract the version ID, retrieve the writer's schema, and resolve it against their reader schema.
3. **Network connections (Avro RPC):** Client and server negotiate the schema version once at connection setup and reuse it for the connection's lifetime.

### Dynamically Generated Schemas (Book p. 126 | PDF p. 148)

Because Avro does **not** use numeric field tags, it excels when schemas are generated programmatically—for example, exporting a relational database table to an Avro container file. Each column becomes a field matched by column name. When a column is added or dropped, you simply regenerate the schema and export again with no manual tag-number mapping. In Thrift or Protobuf, you would have to maintain a tag mapping manually (and guarantee old tags are never reused).

### Code Generation & Dynamically Typed Languages (Book p. 127 | PDF p. 149)

- **Thrift & Protobuf** rely heavily on code generation—great for statically typed languages (Java, C++, C#) for compile-time checking and IDE autocomplete, but awkward in dynamically typed languages (Python, Ruby, JavaScript) that avoid build/compile steps and lack static type checkers.
- **Avro** offers *optional* code generation for statically typed languages, yet works seamlessly *without* code generation: an Avro object container file is **self-describing** (like JSON) and easy to consume in dynamic tools like **Apache Pig**.

---

## 11. The Merits of Schemas

Protobuf, Thrift, and Avro schemas are far simpler than XML Schema or JSON Schema (no regex/range validation rules), making them easier to implement and widely supported across languages (Book pp. 127–128 | PDF pp. 149–150).

**Historical precedent — ASN.1 (Book p. 128 | PDF p. 150):** Standardized in 1984 (its DER encoding still powers SSL/X.509 certificates), ASN.1 supported tag-based evolution long before Protobuf/Thrift, but its extreme complexity and poor documentation make it unsuitable for new applications. (Relational DB wire protocols are another category—typically proprietary binary formats decoded by ODBC/JDBC drivers.)

DDIA highlights **four concrete merits** of schema-driven binary encodings (Book p. 128 | PDF p. 150):

1. **Compactness:** Field names are omitted, cutting payloads to roughly half the size of binary JSON.
2. **Always-current documentation:** Because decoding *requires* the schema, it cannot drift out of sync with reality.
3. **Automated compatibility checks:** Storing schema versions in a registry lets teams test forward and backward compatibility **before deployment**.
4. **Static type safety:** Code generation enables compile-time type checks in statically typed languages.

In short, schema evolution achieves the same agility as schema-on-read JSON stores, while delivering stronger guarantees and tooling.

---

> **Navigation:** Previous: [README.md](README.md) · Next: [02-Modes-of-Dataflow.md](02-Modes-of-Dataflow.md)
