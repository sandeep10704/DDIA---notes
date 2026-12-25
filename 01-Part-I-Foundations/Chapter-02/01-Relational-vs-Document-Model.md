# 01 — Relational Model vs. Document Model

> **Source Range:** `Book pp. 27–42 | PDF pp. 49–64`

---

## 1. Fundamentals: Layered Data Models

Applications typically compose multiple data models stacked in layers (`Book p. 27 | PDF p. 49`). Each layer abstracts away the mechanics of the layer underneath so engineers can reason cleanly about the domain.

```mermaid
flowchart TD
    L1["Layer 1: Real World -> Application Objects and APIs"]
    L2["Layer 2: General-Purpose Data Model (JSON/XML, Tables, Graphs)"]
    L3["Layer 3: Storage Engine Bytes (Disk, Memory, Network Layout)"]
    L4["Layer 4: Hardware Physics (Currents, Light Pulses, Magnetic Fields)"]

    L1 -->|"Mapped via ORM / serialization"| L2
    L2 -->|"Stored and indexed by DB engine (Ch 3)"| L3
    L3 -->|"Persisted and transmitted"| L4
```

*Explanation:* Chapter 2 focuses on **Layer 2**—how application engineers model entities and relationships for storage and querying. Every Layer 2 model carries strong assumptions about which operations are natural and fast versus awkward and slow (`Book p. 27 | PDF p. 49`). Chapter 3 drops down to Layer 3 (storage engines and indexes).

---

## 2. Historical Dominance of the Relational Model

- **Origin (`Book p. 28 | PDF p. 50`):** Proposed by **Edgar Codd in 1970**. Data is structured into *relations* (SQL *tables*), each an unordered collection of *tuples* (SQL *rows*).
- **Early Skepticism to Dominance:** Initially questioned on efficiency grounds, relational database management systems (RDBMSes) and SQL came to dominate by the mid-1980s and remained the default for roughly 25–30 years.
- **Original Use Case:** 1960s–1970s mainframe business data processing—transaction processing (sales, banking, airline reservations, warehouse inventory) and batch processing (invoicing, payroll, reporting). Codd's core motivation was to hide messy internal storage layouts behind a clean logical interface.
- **Earlier & Later Challengers That Stayed Niche (`Book pp. 28–29 | PDF pp. 50–51`):**
  - 1970s–early 1980s: Network model and hierarchical model.
  - Late 1980s–early 1990s: Object databases.
  - Early 2000s: XML databases.
- **Expansion to the Web:** Despite mainframe roots, relational databases generalized extraordinarily well to publishing, social networking, e-commerce, games, discussion forums, and SaaS.

---

## 3. The Birth of NoSQL (`Book p. 29 | PDF p. 51`)

The term **NoSQL** began in 2009 as a catchy Twitter hashtag for a meetup discussing open-source, distributed, nonrelational databases. It was later retroactively reinterpreted as *"Not Only SQL."*

Four practical pressures drove adoption in the 2010s:
1. **Scalability:** Need for very large datasets or very high write throughput beyond a single relational node.
2. **Open-source preference:** Desire for free, open-source software rather than costly commercial RDBMS licenses.
3. **Specialized queries:** Operations poorly supported by the relational model.
4. **Dynamic/expressive data models:** Frustration with restrictive relational schemas.

**Polyglot persistence** describes running relational databases alongside diverse nonrelational datastores within the same architecture, matching each tool to the workload it fits best (`Book p. 29 | PDF p. 51`).

---

## 4. The Object-Relational Mismatch (`Book pp. 29–30 | PDF pp. 51–52`)

Most modern applications are built in object-oriented languages, creating a friction layer when translating between in-memory object graphs and flat relational rows/tables. This translation overhead is commonly called **impedance mismatch** (borrowed from electronics, where mismatched input/output impedance causes signal reflections and lost power transfer—see footnote `i`, `Book p. 30 | PDF p. 52`).

Object-Relational Mapping (ORM) frameworks such as **ActiveRecord** and **Hibernate** cut boilerplate code, but they cannot eliminate the underlying conceptual divide between nested objects and normalized relations.

### The Bill Gates Résumé Example (`Book pp. 30–32 | PDF pp. 52–54`)

A LinkedIn-style user profile demonstrates the mismatch clearly:
- **Single-valued attributes:** `user_id` (`251`), `first_name` (`Bill`), `last_name` (`Gates`), `summary`, `region_id` (`us:91`), `industry_id` (`131`), `photo_id` (`57817532` in Figure 2-1; `photo_url` in JSON Example 2-1).
- **One-to-many collections:** Multiple `positions`, multiple `education` entries, and multiple `contact_info` entries.

#### Relational Schema Representation (Figure 2-1, `Book p. 31 | PDF p. 53`)

```mermaid
erDiagram
    users ||--o{ positions : "has"
    users ||--o{ education : "has"
    users ||--o{ contact_info : "has"
    regions ||--o{ users : "locates"
    industries ||--o{ users : "classifies"

    users {
        int user_id PK
        string first_name
        string last_name
        string summary
        string region_id FK
        int industry_id FK
        int photo_id
    }
    regions {
        string region_id PK
        string region_name
    }
    industries {
        int industry_id PK
        string industry_name
    }
    positions {
        int position_id PK
        int user_id FK
        string job_title
        string organization
    }
    education {
        int education_id PK
        int user_id FK
        string school_name
        int start_year
        int end_year
    }
    contact_info {
        int contact_info_id PK
        int user_id FK
        string type
        string value
    }
```

*Explanation:* In a normalized relational model, every one-to-many field (`positions`, `education`, `contact_info`) lives in a separate table linked back to `users` via `user_id`. Standardized reference attributes (`region_id`, `industry_id`) point to lookup tables (`regions`, `industries`). Note: exact column names `start_year`, `end_year`, `type`, `value` are adapted for Mermaid ER clarity from Figure 2-1 (`Book p. 31 | PDF p. 53`).

#### Three Ways to Store One-to-Many Data in SQL (`Book pp. 30–31 | PDF pp. 52–53`)
1. **Normalized separate tables (classic pre-SQL:1999):** Foreign keys point back to `users`.
2. **Structured/JSON/XML column types (SQL:1999+):** Supported by Oracle, IBM DB2, MS SQL Server, PostgreSQL (XML/JSON), and MySQL (JSON). The database can query and index fields inside the nested document.
3. **Opaque JSON/XML text blob:** Stored as plain text; application code parses and interprets it, while the database generally cannot query inside.

#### JSON Document Representation (Book-inspired from Example 2-1, `Book pp. 31–32 | PDF pp. 53–54`)

```json
{
  "user_id": 251,
  "first_name": "Bill",
  "last_name": "Gates",
  "summary": "Co-chair of the Bill & Melinda Gates Foundation...",
  "region_id": "us:91",
  "industry_id": 131,
  "photo_url": "/p/7/000/253/05b/308dd6e.jpg",
  "positions": [
    { "job_title": "Co-chair", "organization": "Bill & Melinda Gates Foundation" },
    { "job_title": "Co-founder, Chairman", "organization": "Microsoft" }
  ],
  "education": [
    { "school_name": "Harvard University", "start": 1973, "end": 1975 },
    { "school_name": "Lakeside School, Seattle", "start": null, "end": null }
  ],
  "contact_info": {
    "blog": "http://thegatesnotes.com",
    "twitter": "http://twitter.com/BillGates"
  }
}
```

Document databases (**MongoDB, RethinkDB, CouchDB, Espresso**) embrace JSON because it is simpler than XML and matches the profile's natural **one-to-many tree structure** (Figure 2-2, `Book p. 32 | PDF p. 54`). Reading the entire profile requires fetching one document rather than issuing multiple queries or a multi-table join (**better locality**).

---

## 5. Many-to-One and Many-to-Many Relationships (`Book pp. 33–35 | PDF pp. 55–57`)

Why did Example 2-1 store `"region_id": "us:91"` and `"industry_id": 131` instead of `"Greater Seattle Area"` and `"Philanthropy"`?

### Five Reasons to Normalize with Standardized IDs (`Book p. 33 | PDF p. 55`)
1. **Consistent style and spelling:** Avoids variants like `"Seattle, WA"` vs `"Greater Seattle Area"`.
2. **Avoiding ambiguity:** Disambiguates cities that share the same name.
3. **Ease of updating:** Renaming a place (e.g., due to political changes) updates a single row rather than millions of user profiles.
4. **Localization:** Strings can be translated in one central table and displayed in the viewer's language.
5. **Better search:** Hierarchical metadata lets queries match `"Washington"` even when the profile displays `"Greater Seattle Area"`.

> **Core Tradeoff — IDs vs. Plain Text (`Book p. 33 | PDF p. 55`):**
> An opaque ID carries no human meaning, so it never needs to change even when the human-readable label changes. Duplicating human-readable text across records removes a join on read, **but** creates write overhead and inconsistency risk on updates. (Footnote `ii`, `Book p. 33 | PDF p. 55`: formal normal-form distinctions matter less in practice than this simple rule—if you duplicate data that could live in one place, the schema is not normalized.)

Note: Chapter 2 explicitly defers the full debate on caching, denormalization, and derived data to Part III (`Book p. 34 | PDF p. 56`).

### How Document Trees Evolve Into Interconnected Graphs (`Book pp. 34–35 | PDF pp. 56–57`)

At the time of writing, joins were supported in RethinkDB, not supported in MongoDB, and limited to predeclared views in CouchDB (footnote `iii`, `Book p. 34 | PDF p. 56`). Without database-level joins, applications must emulate joins in code by issuing multiple follow-up queries (or caching small lookup tables like regions/industries in RAM), shifting join complexity from the DB engine into application code.

Even if a résumé starts as a pure tree, product features naturally introduce **many-to-many** links (Figures 2-3 & 2-4, `Book p. 35 | PDF p. 57`):
1. **Organizations and schools as first-class entities:** Instead of storing `"Microsoft"` as plain text, link to an organization entity carrying a logo, description, and news feed.
2. **Recommendations:** One user recommends another; the recommender's current name and photo should stay up to date on every recommendation they wrote, requiring a reference back to their profile rather than copying those fields.

```mermaid
flowchart LR
    subgraph Tree["Initial 1:N Tree (Fits One Document)"]
        U1["User: Bill Gates"] --> P1["Position: Co-chair"]
        U1 --> E1["Education: Harvard"]
        U1 --> C1["Contact Info"]
    end

    subgraph MN["Evolved M:N Relationships (Needs References/Joins)"]
        U2["User: Bill Gates"] -->|"region_id (M:1)"| R["Region: us:91"]
        U2 -->|"industry_id (M:1)"| I["Industry: 131"]
        U2 -->|"org_id (M:N)"| O["Org Entity: Microsoft"]
        U2 -->|"school_id (M:N)"| S["School Entity: Harvard"]
        U3["User: Recommender"] -->|"recommends (M:N)"| Rec["Recommendation"]
        Rec -->|"for"| U2
    end
```

*Explanation:* Purely nested one-to-many records (left) map cleanly to self-contained documents. As soon as entities are shared across users—regions, industries, companies, schools, and user-to-user recommendations (right)—cross-record references and joins become unavoidable.

---

## 6. Are Document Databases Repeating History? (`Book pp. 36–38 | PDF pp. 58–60`)

To evaluate document databases fairly, Kleppmann revisits the 1970s **"great debate"** between hierarchical, network, and relational models.

### IBM IMS and the Hierarchical Model (`Book p. 36 | PDF p. 58`)
- Developed for Apollo space program stock-keeping; commercially launched in **1968** and still maintained on OS/390 mainframes.
- Data is a **tree of nested records**—virtually identical in shape to JSON documents (Figure 2-2).
- Worked well for 1:N records, struggled with M:N relationships, and lacked joins. Developers either duplicated (denormalized) data or manually resolved cross-record references in application code.

### The Network Model — CODASYL (`Book pp. 36–37 | PDF pp. 58–59`)
- Standardized by **CODASYL** (Conference on Data Systems Languages).
- Generalized the hierarchical tree by allowing a record to have **multiple parents**, directly modeling M:1 and M:N relationships.
- Links between records acted like **disk-stored pointers** rather than value-based foreign keys.
- **Access paths:** The only way to retrieve a record was to start at a root record and manually follow a chain of pointers using cursor-based navigation (termed *"navigating around an n-dimensional data space"*).
- *Strength on 1970s hardware:* Sequential/pointer access minimized costly tape-drive seeks.
- *Fatal weakness:* Query and update code was brittle and deeply coupled to current access paths. Changing data access patterns forced painful rewrites of handwritten navigation code.

### How the Relational Model Won (`Book pp. 37–38 | PDF pp. 59–60`)
- Replaced nested hierarchies and manual access paths with flat collections of tuples.
- **Foreign-key joins happen at query time** rather than being wired at insert time via physical pointers (footnote `iv`, `Book p. 37 | PDF p. 59`).
- **Query optimizer:** Automatically determines join order and index usage—creating *automatic access paths*. When a new query pattern emerges, engineers simply add an index without rewriting existing queries. Build the optimizer once, and every application benefits.

### Verdict: Are Document DBs Just IMS/CODASYL Reborn? (`Book p. 38 | PDF p. 60`)
- **Nested 1:N records:** Yes, document databases revived the hierarchical model by nesting child records inside parents rather than splitting them into separate tables.
- **M:1 and M:N relationships:** **No**, they did *not* copy CODASYL's pointer-based access paths. Both relational and document databases reference related records by unique IDs (*foreign keys* in relational DBs; *document references* in document DBs) and resolve them at read time using joins or follow-up queries.

```mermaid
flowchart LR
    H["1968: IBM IMS (Hierarchical Tree, 1:N)"] --> N["1970s: CODASYL Network (Pointers, Manual Access Paths)"]
    H --> R["1970-1980s: Relational (Codd, Flat Tables, Query Optimizer)"]
    N -->|"Lost 1970s debate"| R
    R --> O["1990s-2000s: Object DBs and XML DBs (Niche)"]
    R --> NS["2009+: NoSQL (Document JSON, Graph, Key-Value)"]
    NS --> C["2010s+: Convergence (JSON in RDBMS, Joins in Doc DBs)"]
    R --> C
```

*Explanation:* Document databases borrowed nesting from the hierarchical model only for 1:N child data, while avoiding CODASYL's brittle manual access paths. Today, relational and document engines are steadily borrowing strengths from each other.

---

## 7. Relational vs. Document Databases Today (`Book pp. 38–42 | PDF pp. 60–64`)

### 7.1 Application Code Simplicity (`Book pp. 38–39 | PDF pp. 60–61`)
- If your data is naturally a **tree of 1:N records** loaded together, a document model eliminates relational *shredding* (splitting one object across many tables) and simplifies code.
- **Document caveat:** You generally cannot reference a deeply nested item directly by ID; you need an access-path-like locator (e.g., *"the second position entry for user 251"*).
- **Spectrum of interconnectedness:**
  - Mostly isolated self-contained records (e.g., event logs, self-contained profiles) → **Document DB** shines.
  - Moderate M:1 / M:N relationships → **Relational DB** is strong; document DBs force either error-prone denormalization or slow, complex app-level joins.
  - Highly interconnected M:N networks → **Graph DB** is most natural (see [03-Graph-Like-Data-Models.md](03-Graph-Like-Data-Models.md)).

### 7.2 Schema Flexibility: Schema-on-Read vs. Schema-on-Write (`Book pp. 39–40 | PDF pp. 61–62`)

Calling document databases *"schemaless"* is misleading because reading applications still rely on an implicit structure (`Book p. 39 | PDF p. 61`). More accurate terms:
- **Schema-on-read (document DBs):** Structure is implicit and interpreted only when data is read—analogous to **dynamic (runtime) type checking**.
- **Schema-on-write (relational DBs):** Structure is explicit and enforced on every write—analogous to **static (compile-time) type checking**.

*(Note: Relational XML support typically includes optional schema validation, whereas JSON rarely enforces schemas at the DB level.)*

#### Schema Evolution Example: Splitting `name` into `first_name` and `last_name` (`Book p. 40 | PDF p. 62`)

**Document DB (schema-on-read — handle old docs lazily in app code):**
```javascript
// Book-inspired example (Book p. 40 | PDF p. 62)
if (user && user.name && !user.first_name) {
  // Documents written before Dec 8, 2013 lack first_name
  user.first_name = user.name.split(" ")[0];
}
```

**Relational DB (schema-on-write — explicit migration):**
```sql
-- Book-inspired example (Book p. 40 | PDF p. 62)
ALTER TABLE users ADD COLUMN first_name text;
UPDATE users SET first_name = split_part(name, ' ', 1);        -- PostgreSQL
-- UPDATE users SET first_name = substring_index(name, ' ', 1); -- MySQL
```

**Operational Nuance (`Book p. 40 | PDF p. 62`):**
- Adding a column with a `NULL` default via `ALTER TABLE` executes in milliseconds on most RDBMSes. **MySQL** is the notable historical exception—it copies the entire table on `ALTER TABLE` (taking minutes or hours on large tables; third-party online schema-change tools exist to mitigate this).
- Running `UPDATE` across every row is slow on **any** database. Engineers often avoid full-table rewrites by leaving `first_name` as `NULL` and filling it in lazily at read time—just like schema-on-read.

```mermaid
flowchart TD
    Change["Requirement: Split 'name' into 'first_name' and 'last_name'"]
    Change --> SoR["Schema-on-Read (Document DB)"]
    Change --> SoW["Schema-on-Write (Relational DB)"]

    SoR --> W1["New writes store first_name directly"]
    SoR --> R1["Read path parses old 'name' if first_name missing"]

    SoW --> M1["ALTER TABLE adds column (ms on PG; slow table copy on MySQL)"]
    M1 --> U1["Option A: Backfill UPDATE (slow on huge tables)"]
    M1 --> U2["Option B: Keep NULL default and lazy-fill on read"]
```

*Explanation:* Both approaches must eventually handle legacy records. Schema-on-read excels when data is **heterogeneous** (many distinct object shapes, or structures dictated by external systems outside your control). Schema-on-write shines when records share a uniform shape and explicit documentation/enforcement prevents silent data bugs (`Book p. 40 | PDF p. 62`).

### 7.3 Data Locality for Queries (`Book p. 41 | PDF p. 63`)
- Document databases typically encode each document as a single continuous byte string (JSON, XML, or binary variants like MongoDB's BSON).
- Fetching an entire profile requires a single storage lookup rather than chasing indexes across multiple tables (reduced disk seeks).
- **Important caveats:**
  1. **Read amplification:** Even if you only need two small fields, the database usually loads the whole document.
  2. **Write amplification:** Updating a nested field usually rewrites the entire document (in-place updates typically work only when the encoded size does not grow).
  3. **Guidance:** Keep documents reasonably small and avoid frequent writes that expand document size.
- **Not exclusive to document DBs:** Relational and wide-column engines also offer locality mechanisms:
  - **Google Spanner:** Interleaves child table rows inside parent table storage.
  - **Oracle:** Multi-table index cluster tables.
  - **Bigtable family (Cassandra, HBase):** Column-family storage groups related columns together.

---

## 8. Convergence of Document and Relational Databases (`Book pp. 41–42 | PDF pp. 63–64`)

The line between relational and document databases continues to blur:
- **Relational adding document features:**
  - Footnote `v` (`Book p. 42 | PDF p. 64`): Codd's original relational paper actually permitted *"nonsimple domains"* (nested relations inside rows), conceptually similar to modern JSON/XML columns!
  - XML support with local querying, modification, and indexing arrived in most RDBMSes (except MySQL) in the mid-2000s.
  - Native JSON support: **PostgreSQL ≥ 9.3**, **MySQL ≥ 5.7**, **IBM DB2 ≥ 10.5**.
- **Document adding relational features:**
  - **RethinkDB** supports relational-like joins directly in its query language.
  - Some **MongoDB** drivers automatically resolve database references—though doing client-side joins triggers extra network round-trips and tends to be slower and less optimized than server-side database joins.

> **Additional context — not in book (post-2017 evolution):** Modern MongoDB added server-side `$lookup` joins in its aggregation pipeline, and PostgreSQL's `jsonb` plus GIN indexing made hybrid relational-document schemas a mainstream production pattern.

---

## 9. Engineering Tradeoffs Summary

| Consideration | Lean Toward Document Model | Lean Toward Relational Model |
| :--- | :--- | :--- |
| **Data shape** | Self-contained 1:N trees loaded whole | Normalized entities with M:1 and M:N links |
| **Schema uniformity** | Heterogeneous / externally dictated structures | Uniform record shapes benefiting from strict guarantees |
| **Update pattern** | Whole-document reads/writes, small payloads | Frequent partial updates to individual nested attributes |
| **Join frequency** | Rare or nonexistent (e.g., event logs) | Frequent ad-hoc joins optimized by the query planner |
| **Direct sub-item refs** | Not needed | Needed (each child row has its own primary key) |
