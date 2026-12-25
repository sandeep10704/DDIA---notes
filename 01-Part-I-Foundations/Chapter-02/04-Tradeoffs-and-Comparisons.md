# 04 — Tradeoffs and Comparisons

> **Source Scope:** Cross-chapter synthesis of `Book pp. 27–64 | PDF pp. 49–86`

---

## 1. Data Models Compared: SQL vs. Document vs. Graph vs. Hierarchical/Network

| Dimension | Relational (SQL) | Document (JSON/BSON/XML) | Graph (Property / Triple) | Hierarchical (IMS) / Network (CODASYL) |
| :--- | :--- | :--- | :--- | :--- |
| **Era & Origin** | Codd (1970); dominant mid-1980s (`Book p. 28 \| PDF p. 50`) | NoSQL wave (2009+); JSON/XML roots (`Book pp. 29–32 \| PDF pp. 51–54`) | Neo4j, Datomic, RDF/SPARQL, 1980s Datalog (`Book pp. 50–63 \| PDF pp. 72–85`) | IMS (1968), CODASYL (1970s) (`Book p. 36 \| PDF p. 58`) |
| **Core Structure** | Flat tables (*relations*) of unordered rows (*tuples*) | Self-contained nested trees of key-value/array data | Vertices + directed labeled edges (or triples) | Strict trees (IMS) or multi-parent pointer graphs (CODASYL) |
| **1:N Relationships** | Separate child table + FK (or JSON/XML column) | Native nesting; clean tree locality | Vertices connected by edges | Native nested records (IMS) |
| **M:1 & M:N Relationships** | Native foreign keys & optimizer-planned joins | Weak; requires denormalization or app-level joins | **Best-in-class**; edges are first-class citizens | Poor in IMS; pointer-based in CODASYL |
| **Schema Model** | Schema-on-write (explicit, enforced) | Schema-on-read (implicit, flexible) | Usually schema-free / optional constraints | Rigid upfront physical & logical schema |
| **Data Locality** | Split across tables (except Spanner interleaving / Oracle clusters / Bigtable) | High when entire doc is fetched together | Optimized for index-free/indexed local adjacency | Sequential tape-optimized access paths |
| **Query Paradigm** | Declarative (SQL) | Declarative pipelines, CRUD APIs, MapReduce | Declarative (Cypher, SPARQL, Datalog) or imperative (Gremlin) | Imperative cursor navigation (COBOL) |
| **Variable-Length Paths** | Awkward (`WITH RECURSIVE`, 29 lines in Example 2-5) | Very awkward (manual multi-round-trip loops) | Natural (`*0..`, `*`, recursive rules) | Manual pointer-chasing code |
| **Direct Sub-Item Ref** | Easy (every row has its own PK) | Awkward (access-path-like locator) | Easy (every vertex/edge has its own ID) | Access-path dependent |
| **Sweet Spot** | Business data, OLTP, M:N moderate complexity, reporting | Self-contained aggregates, heterogeneous payloads, event logs | Social/knowledge graphs, fraud rings, recommendations, hierarchies | Historical mainframe workloads (legacy IMS) |

---

## 2. Schema-on-Read vs. Schema-on-Write (`Book pp. 39–40 | PDF pp. 61–62`)

| Dimension | Schema-on-Read (Implicit) | Schema-on-Write (Explicit) |
| :--- | :--- | :--- |
| **Programming Analogy** | Dynamic (runtime) type checking | Static (compile-time) type checking |
| **Where Structure Lives** | Inside reading application code | Enforced inside the database engine |
| **Adding a New Field / Splitting `name`** | Start writing new shape; handle legacy docs lazily on read | `ALTER TABLE` (ms on PostgreSQL; slow full copy on legacy MySQL) + optional backfill `UPDATE` |
| **Best For** | Heterogeneous object types; external data formats you don't control | Uniform collections where invalid writes must be rejected early |
| **Risk** | Silent schema drift across services; old bugs lurk until read | Friction on frequent structural migrations; expensive full-table rewrites |
| **Misconception Alert** | *"Schemaless"* is false—readers *always* assume an implicit schema | Neither approach is universally safer; static vs dynamic tradeoffs apply |

---

## 3. Query Languages Compared: Declarative vs. Imperative vs. MapReduce (`Book pp. 42–49 | PDF pp. 64–71`)

| Dimension | Imperative (Loops / DOM JS / COBOL) | MapReduce (`map` / `reduce`) | Declarative (SQL / CSS / Aggregation Pipeline) |
| :--- | :--- | :--- | :--- |
| **What Engineer Writes** | Step-by-step control flow | Two pure functions (`map`, `reduce`) | Desired result pattern / constraints |
| **Execution Order** | Fixed by programmer | Framework controls shuffle/parallelism | Query optimizer chooses freely |
| **Optimization Headroom** | Low — tied to storage order & APIs | Medium — pure functions allow retry & distribution | High — indexes, join reordering, parallelism |
| **State Changes / Reactivity** | Manual re-run needed (DOM JS bug) | Batch re-computation | Automatic (CSS auto-updates; DB views) |
| **Usability** | High verbosity for relational queries | Harder (coordinating 2 separate functions) | Concise and self-documenting |
| **Purity Requirement** | Not enforced | **Strict**: no side effects, no extra DB queries | Pure relational expressions by default |
| **Distributed Execution** | Manual coordination | Built-in model (Ch 10) | Fully compatible (distributed SQL exists) |

---

## 4. Graph Models & Query Languages Compared (`Book pp. 50–63 | PDF pp. 72–85`)

| Dimension | Property Graphs + Cypher | Triple-Stores + SPARQL | Datalog | Relational DB + `WITH RECURSIVE` |
| :--- | :--- | :--- | :--- | :--- |
| **Data Atom** | Vertices & edges with key-value property maps | `(subject, predicate, object)` | `predicate(subject, object)` | Rows in `vertices`/`edges` tables |
| **Metadata Storage** | Properties directly on vertices & edges | Everything is a triple (Datomic adds 2 metadata fields for 5-tuples) | Additional predicates | JSON/relational columns |
| **Global Merging / Namespaces** | Local labels & property names | Built-in via URI namespaces (RDF) | Local predicate names | Schema/table namespaces |
| **Syntax Conciseness (Migration Query)** | 4 lines (Example 2-4) | 6 lines (Example 2-9) | ~9 lines defining reusable rules (Example 2-11) | 29 lines (Example 2-5) |
| **Property vs. Edge Matching** | Distinct syntax (`{name:'...'}` vs `[:WITHIN]`) | Uniform predicate syntax | Uniform predicate syntax | Distinct column vs join syntax |
| **Composability / Reuse** | Inline pattern matching | Inline path expressions | **Superior** — small reusable rules | CTEs inside one query; SQL views |
| **Best Use Case** | Operational graph apps (social, routing, fraud) | Knowledge graphs, cross-org data integration | Complex logical inference, versioned fact stores (Datomic) | Occasional graph queries inside an existing SQL stack |

---

## 5. Practical Data Model Selection Decision Tree

```mermaid
flowchart TD
    Start["Analyze Core Domain Access Patterns"]
    Start --> Q1{"Are relationships mostly self-contained 1:N trees loaded whole?"}
    Q1 -->|"Yes"| Q2{"Do you have heterogeneous shapes or external payloads?"}
    Q2 -->|"Yes"| Doc["Choose Document DB (or JSONB column inside RDBMS)"]
    Q2 -->|"No"| Hyb["Either Document DB or Relational DB with JSONB works well"]

    Q1 -->|"No"| Q3{"Are variable-length multi-hop M:N traversals core to your queries?"}
    Q3 -->|"Yes"| Q4{"Do you need cross-org URI merging or reusable logical rules?"}
    Q4 -->|"URI merging"| RDF["Triple-Store + SPARQL"]
    Q4 -->|"Reusable inference rules"| DL["Datalog Engine (e.g., Datomic)"]
    Q4 -->|"Standard operational graph"| PG["Property Graph + Cypher (e.g., Neo4j)"]

    Q3 -->|"No"| Rel["Choose Relational DB (SQL) — Optimizer, Joins, Strong Integrity"]
```

*Explanation:* Start with **access patterns**, not hype. If records are isolated trees, a document store (or JSONB inside Postgres) excels. If queries center on variable-length interconnected hops, adopt a graph model. For everything in between—moderate M:1 and M:N joins with strong consistency—relational databases remain the most versatile default.
