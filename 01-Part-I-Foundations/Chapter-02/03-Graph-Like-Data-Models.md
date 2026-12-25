# 03 — Graph-Like Data Models

> **Source Range:** `Book pp. 49–63 | PDF pp. 71–85`

---

## 1. Fundamentals: When Graphs Beat Tables and Documents

When many-to-many relationships are **occasional**, relational databases handle them gracefully. When many-to-many relationships are the **central feature**—where virtually anything can connect to anything else—a **graph data model** is the most natural representation (`Book p. 49 | PDF p. 71`).

A graph consists of two primitives:
- **Vertices** (also called *nodes* or *entities*).
- **Edges** (also called *relationships* or *arcs*).

### Homogeneous vs. Heterogeneous Graphs (`Book pp. 49–50 | PDF pp. 71–72`)
- **Homogeneous graphs** (one vertex type):
  - Social graphs (people; *"knows"* edges)
  - Web graph (web pages; hyperlink edges — e.g., PageRank)
  - Road or rail networks (junctions; segments — shortest-path routing)
- **Heterogeneous graphs** (multiple vertex/edge types in one graph):
  - **Facebook** maintains a single graph combining people, locations, events, check-ins, and comments (`Book p. 50 | PDF p. 72`).

### Running Example: Lucy and Alain (Figure 2-5, `Book p. 50 | PDF p. 72`)

```mermaid
flowchart TB
    NA["North America (type: continent)"]
    EU["Europe (type: continent)"]
    US["United States (type: country)"]
    UK["United Kingdom (type: country)"]
    FR["France (type: country)"]
    ID["Idaho (type: state, abbr: ID)"]
    EN["England (type: country)"]
    BG["Bourgogne / Burgundy (type: region)"]
    LO["London (type: city)"]
    CO["Cote-d'Or (type: departement)"]
    BE["Beaune (type: city)"]
    Lucy["Lucy (type: person)"]
    Alain["Alain (type: person)"]

    ID -->|"within"| US
    US -->|"within"| NA
    LO -->|"within"| EN
    EN -->|"within"| UK
    UK -->|"within"| EU
    BE -->|"within"| CO
    CO -->|"within"| BG
    BG -->|"within"| FR
    FR -->|"within"| EU

    Lucy -->|"born_in"| ID
    Lucy -->|"lives_in"| LO
    Lucy -->|"married"| Alain
    Alain -->|"lives_in"| LO
    Alain -->|"born_in"| BE
```

*Explanation:* Faithful diagram of Figure 2-5 (`Book p. 50 | PDF p. 72`). Note how heterogeneous regional hierarchies coexist seamlessly: the US uses *state → country → continent*, the UK uses *city → England → United Kingdom → Europe*, and France uses *city → département → région → country → Europe*. Furthermore, Lucy's birthplace is tracked at **state** granularity (`Idaho`), while her residence is tracked at **city** granularity (`London`).

Chapter 2 explores:
- **Two graph data models:** Property graphs (Neo4j, Titan, InfiniteGraph) and Triple-stores (Datomic, AllegroGraph, etc.).
- **Three declarative query languages:** Cypher, SPARQL, and Datalog (also noting imperative graph query languages like **Gremlin** and batch frameworks like **Pregel** in Chapter 10).

---

## 2. Property Graphs (`Book pp. 50–52 | PDF pp. 72–74`)

### Formal Structure

| Element | Required Components |
| :--- | :--- |
| **Vertex** | (1) Unique identifier, (2) Set of outgoing edges, (3) Set of incoming edges, (4) Collection of properties (key-value pairs) |
| **Edge** | (1) Unique identifier, (2) Tail vertex (start), (3) Head vertex (end), (4) Label (relationship type), (5) Collection of properties (key-value pairs) |

### Relational Encoding in PostgreSQL (Book-inspired, Example 2-2, `Book p. 51 | PDF p. 73`)

A property graph can be stored inside just two relational tables plus two edge indexes:

```sql
CREATE TABLE vertices (
  vertex_id  integer PRIMARY KEY,
  properties json
);

CREATE TABLE edges (
  edge_id     integer PRIMARY KEY,
  tail_vertex integer REFERENCES vertices (vertex_id),
  head_vertex integer REFERENCES vertices (vertex_id),
  label       text,
  properties  json
);

CREATE INDEX edges_tails ON edges (tail_vertex);
CREATE INDEX edges_heads ON edges (head_vertex);
```

### Three Defining Strengths (`Book pp. 51–52 | PDF pp. 73–74`)
1. **Unrestricted connectivity:** Any vertex can connect to any other vertex; no schema enforces which entity types may relate.
2. **Efficient bidirectional traversal:** Indexing both incoming and outgoing edges lets you walk forward or backward cheaply from any vertex.
3. **Clean heterogeneity & evolvability:** Edge labels allow completely different relationship types to coexist in a single graph without cluttering schemas. For example, adding food-allergy tracking only requires inserting allergen vertices, allergy edges, and food-contains edges—immediately enabling queries for safe meals without migrating existing tables (`Book p. 52 | PDF p. 74`).

---

## 3. The Cypher Query Language (`Book pp. 52–53 | PDF pp. 74–75`)

**Cypher** is the declarative query language created for **Neo4j** (named after the character in *The Matrix*, *not* cryptography — `Book p. 52 | PDF p. 74`).

### Creating Vertices and Edges (Example 2-3, `Book p. 52 | PDF p. 74`)

```cypher
CREATE
  (NAmerica:Location {name:'North America', type:'continent'}),
  (USA:Location      {name:'United States', type:'country'  }),
  (Idaho:Location    {name:'Idaho',         type:'state'    }),
  (Lucy:Person       {name:'Lucy' }),
  (Idaho) -[:WITHIN]->  (USA)  -[:WITHIN]-> (NAmerica),
  (Lucy)  -[:BORN_IN]-> (Idaho)
```

### Query: People Who Emigrated from the US to Europe (Example 2-4, `Book p. 53 | PDF p. 75`)

```cypher
MATCH
  (person) -[:BORN_IN]-> () -[:WITHIN*0..]-> (us:Location {name:'United States'}),
  (person) -[:LIVES_IN]-> () -[:WITHIN*0..]-> (eu:Location {name:'Europe'})
RETURN person.name
```

- Arrows mirror the ASCII art of edges: `(a) -[:LABEL]-> (b)`.
- `[:WITHIN*0..]` means **zero or more** `WITHIN` hops (like `*` in regular expressions). Zero hops covers someone born directly inside a vertex labeled `"United States"`.

### Query Optimizer Flexibility (`Book p. 53 | PDF p. 75`)

Because Cypher is declarative, you do *not* dictate traversal direction. The optimizer can pick between plans:

```mermaid
flowchart LR
    subgraph Plan1["Plan A: Forward from People"]
        P["Scan all Person vertices"] --> B["Follow outgoing BORN_IN / LIVES_IN"]
        B --> W["Follow outgoing WITHIN*0.. to US / Europe"]
    end

    subgraph Plan2["Plan B: Backward from Target Locations"]
        Loc["Index lookup: US and Europe vertices"] --> WI["Follow incoming WITHIN*0.. backward"]
        WI --> BI["Follow incoming BORN_IN / LIVES_IN to Person"]
    end
```

*Explanation:* Depending on graph selectivity (e.g., millions of people vs. a few target locations, or vice versa), a graph query optimizer can start from either end of the pattern without changing a character of Cypher.

---

## 4. Graph Queries in SQL (`Book pp. 53–55 | PDF pp. 75–77`)

Standard SQL struggles with graph queries because relational schemas assume you know in advance how many joins a query requires. In `Lucy`'s location hierarchy, the number of `within` hops is **variable** (`Idaho → US` is 1 hop; `Beaune → Côte-d'Or → Bourgogne → France → Europe` is 4 hops).

**SQL:1999** addressed variable-length traversal with **recursive Common Table Expressions (`WITH RECURSIVE`)**, supported in PostgreSQL, IBM DB2, Oracle, and SQL Server.

### Same Migration Query in PostgreSQL (Example 2-5, `Book pp. 54–55 | PDF pp. 76–77`)

```sql
WITH RECURSIVE
  in_usa(vertex_id) AS (
    SELECT vertex_id FROM vertices WHERE properties->>'name' = 'United States'
    UNION
    SELECT edges.tail_vertex FROM edges
      JOIN in_usa ON edges.head_vertex = in_usa.vertex_id
      WHERE edges.label = 'within'
  ),
  in_europe(vertex_id) AS (
    SELECT vertex_id FROM vertices WHERE properties->>'name' = 'Europe'
    UNION
    SELECT edges.tail_vertex FROM edges
      JOIN in_europe ON edges.head_vertex = in_europe.vertex_id
      WHERE edges.label = 'within'
  ),
  born_in_usa(vertex_id) AS (
    SELECT edges.tail_vertex FROM edges
      JOIN in_usa ON edges.head_vertex = in_usa.vertex_id
      WHERE edges.label = 'born_in'
  ),
  lives_in_europe(vertex_id) AS (
    SELECT edges.tail_vertex FROM edges
      JOIN in_europe ON edges.head_vertex = in_europe.vertex_id
      WHERE edges.label = 'lives_in'
  )
SELECT vertices.properties->>'name'
FROM vertices
JOIN born_in_usa     ON vertices.vertex_id = born_in_usa.vertex_id
JOIN lives_in_europe ON vertices.vertex_id = lives_in_europe.vertex_id;
```

### Technical Insight: 4 Lines vs. 29 Lines (`Book p. 55 | PDF p. 77`)
- Both queries express the exact same computation against the same logical graph.
- **Recursive CTE mechanics:** Each recursive CTE pairs a **base case** (seed rows: the US/Europe vertex) with a **recursive step** joined against the CTE itself via `UNION` (deduplicating rows and terminating when no new vertices are discovered).
- **Takeaway:** Different data models exist to make specific workloads natural. When graph traversals dominate your application, SQL's verbosity is a clear friction signal.

---

## 5. Triple-Stores and SPARQL (`Book pp. 55–59 | PDF pp. 77–81`)

The **triple-store** model is conceptually nearly identical to property graphs, expressed as three-part statements:

$$(\text{subject},\ \text{predicate},\ \text{object})$$

For example: `(Jim, likes, bananas)`.

- **Subject** is always a vertex.
- **Object** is either:
  1. A **primitive value** (string, number) → `(predicate, object)` acts as a vertex property, e.g., `(lucy, age, 33)`.
  2. Another **vertex** → `predicate` acts as an edge label from `subject` (tail) to `object` (head), e.g., `(lucy, marriedTo, alain)`.

### Turtle / N3 Representation (Examples 2-6 & 2-7, `Book pp. 56–57 | PDF pp. 78–79`)

**Turtle** (a human-readable subset of Notation3 / N3) avoids repeating the same subject by separating predicate-object pairs with semicolons (`;`):

```turtle
@prefix : <urn:example:>.

_:lucy     a       :Person;   :name "Lucy";          :bornIn _:idaho.
_:idaho    a       :Location; :name "Idaho";         :type "state";   :within _:usa.
_:usa      a       :Location; :name "United States"; :type "country"; :within _:namerica.
_:namerica a       :Location; :name "North America"; :type "continent".
```

- `_:lucy` is a **blank node** identifier scoped locally to the file.
- `a` is shorthand for `rdf:type`.

### The Semantic Web & RDF (`Book pp. 57–58 | PDF pp. 79–80`)

> **Important distinction (`Book p. 57 | PDF p. 79`):** The triple-store data model is **completely independent** of the semantic web. For example, **Datomic** is a triple-store (technically a *5-tuple* store adding two metadata fields for versioning — footnote `vii`, `Book p. 57 | PDF p. 79`) built for general application data, not the semantic web.

- **Semantic web vision:** Annotate web pages with machine-readable **RDF (Resource Description Framework)** statements to create a global *"database of everything."*
- **Why people became cynical:** Early 2000s hype, dense acronym soup, overly complex standards, and hubris. Still, it left behind practical tools and formats.
- **RDF serialization formats:** Turtle/N3 (concise) vs **RDF/XML** (verbose XML encoding, Example 2-8, `Book p. 58 | PDF p. 80`). Libraries like **Apache Jena** convert seamlessly between them.
- **Why URIs?** RDF uses URI namespaces (like `<http://my-company.com/namespace#within>` — they *do not* need to resolve on the web) so datasets published by independent organizations can be merged without predicate name collisions.

### The SPARQL Query Language (`Book p. 59 | PDF p. 81`)

**SPARQL** (*SPARQL Protocol and RDF Query Language*, pronounced *"sparkle"*) **predates Cypher**, and Cypher borrowed its graph pattern-matching style directly from SPARQL.

**Same Migration Query in SPARQL (Example 2-9, `Book p. 59 | PDF p. 81`):**
```sparql
PREFIX : <urn:example:>

SELECT ?personName WHERE {
  ?person :name ?personName.
  ?person :bornIn  / :within* / :name "United States".
  ?person :livesIn / :within* / :name "Europe".
}
```

- Variables begin with `?`.
- `/` chains predicates; `*` matches zero or more hops (identical to Cypher `:WITHIN*0..`).
- **Property-edge uniformity:** Because RDF uses predicates uniformly for both properties and edges, `:name "United States"` uses the exact same matching syntax as `:bornIn`, making SPARQL slightly more concise than Cypher's `{name: 'United States'}` brace syntax.

---

## 6. Sidebar: Graph Databases Compared to CODASYL Network Model (`Book p. 60 | PDF p. 82`)

At first glance, graph databases resemble 1970s CODASYL databases because both allow arbitrary multi-parent links. However, four fundamental differences separate them:

| Dimension | CODASYL Network Model (1970s) | Modern Graph Databases |
| :--- | :--- | :--- |
| **Schema constraints** | Strictly specified which record types could nest inside which | Any vertex can connect to any other vertex via any edge |
| **Record lookup** | Only reachable by following an access path from a root | Direct lookup by unique vertex ID or secondary index |
| **Child ordering** | Children formed ordered sets (app managed insert position & storage layout) | Vertices/edges are unordered; sort only at query time |
| **Query paradigm** | Imperative pointer navigation (brittle when schema/paths change) | Imperative (Gremlin) *or* declarative (Cypher, SPARQL, Datalog) |

---

## 7. The Foundation: Datalog (`Book pp. 60–63 | PDF pp. 82–85`)

**Datalog** is an older language (studied academically in the 1980s, subset of Prolog) that provides the logical foundation on which languages like Cypher and SPARQL build. It is used directly in **Datomic** and **Cascalog** (Hadoop). *(Footnote `viii`, `Book p. 60 | PDF p. 82`: Datomic and Cascalog use Clojure S-expression syntax; DDIA presents equivalent Prolog syntax.)*

### Data Model
Datalog generalizes triples `(subject, predicate, object)` into predicates: `predicate(subject, object)`.

**Facts (Example 2-10, `Book p. 61 | PDF p. 83`):**
```prolog
name(namerica, 'North America').
type(namerica, continent).
name(usa, 'United States').
type(usa, country).
within(usa, namerica).
name(idaho, 'Idaho').
type(idaho, state).
within(idaho, usa).
name(lucy, 'Lucy').
born_in(lucy, idaho).
```

*(Note: Example 2-10 shows only the **US hierarchy subset** (`Book p. 61 | PDF p. 83`). To execute Example 2-11 standalone, you must also add Lucy's `lives_in(lucy, london)` fact and the UK/European `within(...)` facts.)*

### Composable Rules & Recursion (Example 2-11, `Book p. 61 | PDF p. 83`)

Words starting with an **uppercase letter** are variables. Read `:-` as *"if all predicates on the right match, the left predicate is derived."*

```prolog
within_recursive(Location, Name) :- name(Location, Name).               /* Rule 1 */
within_recursive(Location, Name) :- within(Location, Via),              /* Rule 2 */
                                    within_recursive(Via, Name).

migrated(Name, BornIn, LivingIn) :- name(Person, Name),                 /* Rule 3 */
                                    born_in(Person, BornLoc),
                                    within_recursive(BornLoc, BornIn),
                                    lives_in(Person, LivingLoc),
                                    within_recursive(LivingLoc, LivingIn).

?- migrated(Who, 'United States', 'Europe').
/* Who = 'Lucy'. */
```

### Step-by-Step Fixed-Point Derivation (Figure 2-6, `Book p. 62 | PDF p. 84`)

```mermaid
flowchart LR
    S1["Step 1: Apply Rule 1 (Base Facts) -> (namerica, North America), (usa, United States), (idaho, Idaho)"]
    S2["Step 2: Apply Rule 2 Once -> Adds (usa, North America) and (idaho, United States)"]
    S3["Step 3: Apply Rule 2 Twice -> Adds (idaho, North America)"]
    S4["Step 4: Apply Rule 3 (migrated) -> Matches Who = 'Lucy'"]

    S1 -->|"Join with within(usa, namerica) and within(idaho, usa)"| S2
    S2 -->|"Join with within(idaho, usa)"| S3
    S3 -->|"Fixed point reached"| S4
```

*Explanation:* Faithfully traces Figure 2-6 (`Book p. 62 | PDF p. 84`). Starting from base facts (`name/2`), Rule 1 derives the direct labels. Applying Rule 2 joins existing `within_recursive` tuples with `within/2` edges to propagate ancestor names down the hierarchy until no new facts appear (a **fixed point**). Rule 3 then composes `within_recursive` twice to find everyone born in `'United States'` and living in `'Europe'`.

### Why Datalog Matters (`Book p. 63 | PDF p. 85`)
- **Tradeoff:** Less convenient for quick, one-off queries than Cypher or SPARQL.
- **Strength:** Rules are **small, composable, and reusable** across many different queries—making complex recursive domains dramatically easier to reason about and extend.

---

## 8. Engineering Tradeoffs Summary

| Aspect | Property Graph (Cypher) | Triple-Store (SPARQL) | Datalog | Recursive SQL (`WITH RECURSIVE`) |
| :--- | :--- | :--- | :--- | :--- |
| **Core abstraction** | Labeled vertices & edges with k-v maps | `(subject, predicate, object)` triples | `predicate(subject, object)` facts + rules | Tables, foreign keys, CTEs |
| **Variable-length paths** | Built-in (`[:WITHIN*0..]`) | Built-in (`:within*`) | Recursive rules (`within_recursive/2`) | Verbose `WITH RECURSIVE` + `UNION` |
| **Schema & interop** | App-centric, minimal boilerplate | Strong global interop via URI namespaces | Clean logical composition | Strict relational schema |
| **Rule reuse** | Limited (repeat match patterns) | Limited (repeat path patterns) | Excellent (first-class reusable rules) | Moderate (views / CTEs) |
| **Operational overhead** | Dedicated graph engine | Dedicated triple-store | Specialized engine (Datomic/Cascalog) | Reuses existing RDBMS |
