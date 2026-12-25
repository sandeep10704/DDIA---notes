# Chapter 2: Data Models and Query Languages

> **Source:** *Designing Data-Intensive Applications* by Martin Kleppmann (O'Reilly Media, 1st Edition, 2017)
> **Page Range:** Book pp. 27–68 | PDF pp. 49–90 (`PDF page = Book page + 22`)
> **Note on PDF p. 90 (Book p. 68):** Contains no extractable text; it is the full-page illustrated map facing Chapter 3 (*Sea of Storage & Retrieval*).

> *"The limits of my language mean the limits of my world."* — Ludwig Wittgenstein, *Tractatus Logico-Philosophicus* (1922), quoted as the chapter epigraph (`Book p. 27 | PDF p. 49`).

---

## Why This Chapter Matters

Data models are arguably the most consequential choice in software engineering (`Book p. 27 | PDF p. 49`). They do not merely dictate how bytes are saved on disk; they shape how engineers **think** about the problem domain, which queries are effortless versus painful, and which future requirements will require painful migrations.

Chapter 2 examines **Layer 2** of the data-abstraction stack—general-purpose database data models (relational, document, graph) and their query languages (SQL, CSS/XSL analogies, MapReduce, MongoDB aggregation pipelines, Cypher, SPARQL, Datalog)—while deferring **Layer 3** (physical storage engines and indexes) to Chapter 3.

---

## Navigation & File Guide

| File | Topics Covered | Book / PDF Pages |
| :--- | :--- | :--- |
| [01-Relational-vs-Document-Model.md](01-Relational-vs-Document-Model.md) | Layered data models, Codd's relational model, birth of NoSQL, object-relational mismatch, Bill Gates résumé example, 1:N vs M:1 vs M:N normalization, IMS & CODASYL history, schema-on-read vs schema-on-write, data locality, model convergence | Book pp. 27–42 \| PDF pp. 49–64 |
| [02-Query-Languages-for-Data.md](02-Query-Languages-for-Data.md) | Declarative vs imperative querying, relational algebra & SQL vs JS/COBOL loops, declarative web styling (CSS, XSL, DOM), MapReduce querying, pure functions, MongoDB aggregation pipeline | Book pp. 42–49 \| PDF pp. 64–71 |
| [03-Graph-Like-Data-Models.md](03-Graph-Like-Data-Models.md) | Property graphs, relational graph encoding, Cypher, SQL recursive CTEs (`WITH RECURSIVE`), triple-stores, Turtle/N3, semantic web & RDF/XML, SPARQL, graph DBs vs CODASYL, Datalog rules & fixed-point derivation | Book pp. 49–63 \| PDF pp. 71–85 |
| [04-Tradeoffs-and-Comparisons.md](04-Tradeoffs-and-Comparisons.md) | Cross-model matrices (SQL vs Document vs Graph vs Hierarchical/Network), schema-on-read vs schema-on-write, declarative vs imperative vs MapReduce, property graphs vs triple-stores vs Datalog, decision framework | Cross-chapter synthesis (`Book pp. 27–64 \| PDF pp. 49–86`) |
| [05-Interview-Questions.md](05-Interview-Questions.md) | 10 Beginner, 10 Intermediate, 10 Advanced, and 5 Scenario-Based System Design questions with detailed reasoning answers | Full chapter coverage |
| [06-Revision-Notes.md](06-Revision-Notes.md) | Rapid-review cheatsheet, core definitions, side-by-side query snippets, pitfalls, and pre-interview memory hooks | Full chapter coverage |

---

## Chapter 2 Conceptual Map

```mermaid
flowchart TD
    Root["Chapter 2: Data Models and Query Languages (Book pp. 27-68)"]
    Root --> L1["Data Models (Book pp. 27-42)"]
    Root --> L2["Query Languages (Book pp. 42-49)"]
    Root --> L3["Graph-Like Models (Book pp. 49-63)"]

    L1 --> Rel["Relational Model (Codd 1970)"]
    L1 --> Doc["Document Model (JSON/XML/BSON)"]
    L1 --> Hist["Historical Roots (IMS Hierarchical, CODASYL Network)"]
    L1 --> Schema["Schema-on-Write vs Schema-on-Read"]
    L1 --> Conv["Convergence (JSON in SQL, Joins in Doc DBs)"]

    L2 --> Imp["Imperative (Loops, IMS/CODASYL, DOM JS)"]
    L2 --> Dec["Declarative (SQL, CSS, XSL, Optimizers)"]
    L2 --> MR["MapReduce (Pure map/reduce) and Aggregation Pipelines"]

    L3 --> PG["Property Graphs (Neo4j) and Cypher"]
    L3 --> RSQL["Recursive SQL (WITH RECURSIVE CTEs)"]
    L3 --> TS["Triple-Stores, RDF/Turtle, Semantic Web, SPARQL"]
    L3 --> DL["Datalog (Facts, Rules, Recursion)"]
```

*Explanation:* This map shows the three pillars of Chapter 2. First, how applications model entities and relationships (relational tables vs self-contained documents, framed against historical IMS/CODASYL systems). Second, how query languages range from imperative navigation to declarative specification, with MapReduce sitting in between. Third, how highly interconnected many-to-many data naturally motivates graph models and recursive query languages.

---

## Suggested Study Sequence

1. Read [01-Relational-vs-Document-Model.md](01-Relational-vs-Document-Model.md) to build intuition around impedance mismatch, normalization, locality, and schema flexibility.
2. Read [02-Query-Languages-for-Data.md](02-Query-Languages-for-Data.md) to grasp *why* declarative queries unlock optimizer evolution and parallel execution.
3. Read [03-Graph-Like-Data-Models.md](03-Graph-Like-Data-Models.md) and compare how Cypher, recursive SQL, SPARQL, and Datalog solve the exact same migration query (`Lucy` born in `US`, living in `Europe`).
4. Review [04-Tradeoffs-and-Comparisons.md](04-Tradeoffs-and-Comparisons.md) for engineering decision-making.
5. Test yourself with [05-Interview-Questions.md](05-Interview-Questions.md) and do a final pass through [06-Revision-Notes.md](06-Revision-Notes.md).

---

## Quick Verification Metadata

- **Key Figures in Book:**
  - Figure 2-1 (`Book p. 31 | PDF p. 53`): Normalized relational schema for a LinkedIn-style résumé (Bill Gates).
  - Figure 2-2 (`Book p. 32 | PDF p. 54`): One-to-many tree structure of a résumé document.
  - Figure 2-3 (`Book p. 35 | PDF p. 57`): Organization name linked to an entity record.
  - Figure 2-4 (`Book p. 35 | PDF p. 57`): Extending résumés with many-to-many relationships.
  - Figure 2-5 (`Book p. 50 | PDF p. 72`): Property graph example (Lucy, Alain, locations).
  - Figure 2-6 (`Book p. 62 | PDF p. 84`): Datalog iterative derivation for `within_recursive`.
- **Key Examples in Book:** Examples 2-1 through 2-11 (`Book pp. 31–61 | PDF pp. 53–83`).
- **References Section:** Citations `[1]`–`[49]` (`Book pp. 64–67 | PDF pp. 86–89`).
- **Other Specialized Models Briefly Noted (`Book p. 64 | PDF p. 86`):** Genome sequence similarity search (GenBank), particle physics data storage (Large Hadron Collider, hundreds of petabytes), and full-text search/information retrieval (revisited in Chapter 3 and Part III).
- **Attribution Convention:** Every concept from the book is cited as `Book p. X | PDF p. Y`. Supplemental code or notes beyond the text are explicitly labeled **"Additional implementation example — not in book"** or **"Additional context — not in book"**.

---

## Navigation & Cross-Chapter Links

- **Previous:** [Chapter 1 — Reliable, Scalable, and Maintainable Applications](../Chapter-01/README.md) · **Next:** [Chapter 3 — Storage and Retrieval](../Chapter-03/README.md)
- **Related:** [Ch 7 — Transactions](../../02-Part-II-Distributed-Data/Chapter-07/README.md) (multi-object/join consistency) · [Ch 10 — Batch Processing](../../03-Part-III-Derived-Data/Chapter-10/README.md) (MapReduce querying) · [Ch 11 — Stream Processing](../../03-Part-III-Derived-Data/Chapter-11/README.md) (derived graph/view projections) · [Ch 12 — Future of Data Systems](../../03-Part-III-Derived-Data/Chapter-12/README.md) (unbundling)
