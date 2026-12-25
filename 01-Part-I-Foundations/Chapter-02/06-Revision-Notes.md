# 06 — Revision Notes (Rapid Review Cheatsheet)

> **Source:** DDIA Chapter 2 (`Book pp. 27–68 | PDF pp. 49–90`)

---

## One-Page Chapter 2 Concept Map

```mermaid
flowchart TD
    C2["Ch 2: Data Models and Query Languages"]
    C2 --> DM["Data Models"]
    C2 --> QL["Query Languages"]
    C2 --> GR["Graph Models"]

    DM --> R["Relational: Tables, FKs, Optimizer (Codd 1970)"]
    DM --> D["Document: JSON Trees, Locality, Schema-on-Read"]
    DM --> H["History: IMS Tree (1968), CODASYL Pointers (1970s)"]
    DM --> V["Convergence: JSONB in SQL, Joins in Doc DBs"]

    QL --> DEC["Declarative (SQL, CSS, XSL) -> Optimizer + Parallel"]
    QL --> IMP["Imperative (Loops, DOM JS, COBOL) -> Brittle"]
    QL --> MR["MapReduce (Pure map/reduce) -> Agg Pipeline"]

    GR --> PG["Property Graph + Cypher (4 lines)"]
    GR --> RS["SQL WITH RECURSIVE (29 lines)"]
    GR --> TS["Triple-Store + RDF/Turtle + SPARQL"]
    GR --> DL["Datalog (Facts + Reusable Recursive Rules)"]
```

*Explanation:* High-level memory map linking all core themes of Chapter 2 on a single screen.

---

## Core Definitions at a Glance

| Term | Crisp Definition | Ref |
| :--- | :--- | :--- |
| **Impedance mismatch** | Friction translating between OOP object graphs and flat relational tables | `Book p. 30 \| PDF p. 52` |
| **Polyglot persistence** | Using relational + multiple specialized NoSQL DBs together | `Book p. 29 \| PDF p. 51` |
| **Normalization** | Storing shared data once referenced by opaque IDs (avoids update anomalies) | `Book p. 33 \| PDF p. 55` |
| **Access path** | Manual chain of disk pointers traversed from a root (CODASYL) | `Book p. 37 \| PDF p. 59` |
| **Query optimizer** | Engine component that automatically picks indexes & join order | `Book p. 37 \| PDF p. 59` |
| **Schema-on-read** | Implicit schema interpreted by app on read (dynamic typing) | `Book p. 39 \| PDF p. 61` |
| **Schema-on-write** | Explicit schema enforced by DB on write (static typing) | `Book p. 39 \| PDF p. 61` |
| **Data locality** | Storing related data contiguously to cut disk seeks on full reads | `Book p. 41 \| PDF p. 63` |
| **Declarative query** | Specifies *what* pattern to return; engine decides *how* | `Book p. 43 \| PDF p. 65` |
| **Pure function** | No side effects, no extra DB queries — enables safe parallel retry | `Book p. 48 \| PDF p. 70` |
| **Property graph** | Vertices & labeled directed edges, each with key-value properties | `Book p. 50 \| PDF p. 72` |
| **Triple-store** | Facts as `(subject, predicate, object)` (e.g., RDF/Turtle; Datomic 5-tuples) | `Book p. 55 \| PDF p. 77` |
| **Datalog** | Subset of Prolog; `predicate(subj, obj)` facts + composable recursive rules | `Book p. 60 \| PDF p. 82` |

---

## Side-by-Side Query Cheatsheet (Same Problem, Four Languages)

**Problem:** Find people born in the US who currently live in Europe (`Lucy`).

- **Cypher (4 lines, `Book p. 53 | PDF p. 75`):**
  `MATCH (p)-[:BORN_IN]->()-[:WITHIN*0..]->(:Location {name:'United States'}), (p)-[:LIVES_IN]->()-[:WITHIN*0..]->(:Location {name:'Europe'}) RETURN p.name`
- **SPARQL (6 lines, `Book p. 59 | PDF p. 81`):**
  `?person :name ?personName. ?person :bornIn / :within* / :name "United States". ?person :livesIn / :within* / :name "Europe".`
- **Datalog (reusable rules, `Book p. 61 | PDF p. 83`):**
  `within_recursive(L, N) :- name(L, N).` + `within_recursive(L, N) :- within(L, V), within_recursive(V, N).` + `?- migrated(Who, 'United States', 'Europe').`
- **PostgreSQL `WITH RECURSIVE` (29 lines, `Book pp. 54–55 | PDF pp. 76–77`):**
  Seed US/Europe vertices, recursively `UNION` incoming `within` edges, join `born_in_usa` ∩ `lives_in_europe`.

---

## Five High-Yield Memory Hooks

1. **Five reasons to normalize with IDs (`Book p. 33 | PDF p. 55`):** Style/spelling · Disambiguation · Single-place updates · Localization · Better search.
2. **Three declarative wins (`Book p. 43 | PDF p. 65`):** Concise · Hides engine internals (free index/layout upgrades) · Parallelizable across cores/nodes.
3. **IMS vs. CODASYL vs. Docs (`Book pp. 36–38 | PDF pp. 58–60`):** Docs copied IMS only for 1:N nesting; they *avoided* CODASYL's brittle manual access paths.
4. **Four Graph vs. CODASYL diffs (`Book p. 60 | PDF p. 82`):** No nesting restriction · Direct ID/index lookup · Unordered edges · Declarative queries.
5. **Quote to remember:** *"Accidentally reinventing SQL, albeit in disguise"* — MongoDB aggregation pipeline (`Book p. 49 | PDF p. 71`).

---

## Common Pitfalls to Avoid in Exams & Interviews

- ❌ Saying document DBs are *"schemaless"* → Say **schema-on-read**.
- ❌ Assuming MapReduce = distributed and SQL = single-node → Confuses *language* with *execution engine*.
- ❌ Claiming data locality belongs only to document DBs → Forget **Spanner** (interleaved tables), **Oracle** (index clusters), **Bigtable/Cassandra/HBase** (column families).
- ❌ Confusing triple-stores with the semantic web → **Datomic** uses triples (5-tuples) completely independently of RDF/semantic web.
- ❌ Saying Cypher is named after cryptography → Named after Cypher in *The Matrix* (`Book p. 52 | PDF p. 74`).
- ❌ Putting large, frequently mutated arrays inside one document → Triggers **read/write amplification** and lacks direct IDs for sub-items.
