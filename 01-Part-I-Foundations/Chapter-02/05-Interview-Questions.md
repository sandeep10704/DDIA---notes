# 05 — Interview Questions & Detailed Answers

> **Coverage:** 10 Beginner · 10 Intermediate · 10 Advanced · 5 Scenario-Based System Design Questions
> **Source Alignment:** DDIA Chapter 2 (`Book pp. 27–68 | PDF pp. 49–90`)

---

## Part A: Beginner Questions (1–10)

### 1. What is a data model, and why does Kleppmann call it the most important part of software development?
**Answer:** A data model defines how real-world concepts are represented inside software and stored in databases (`Book p. 27 | PDF p. 49`). It is foundational because applications stack multiple data-model layers (domain objects → JSON/tables/graphs → storage bytes → hardware physics). Each layer shapes how engineers *think* about the problem, determining which features and queries are effortless versus painfully awkward—a point echoed by Wittgenstein's quote on the limits of language.

### 2. What is the "impedance mismatch" between object-oriented code and relational databases?
**Answer:** OOP languages organize data as nested, interconnected object graphs with collections, whereas relational databases store flat tables of rows and columns (`Book pp. 29–30 | PDF pp. 51–52`). Translating between the two requires an awkward mapping layer. Even ORMs (Hibernate, ActiveRecord) only reduce boilerplate—they cannot fully erase the structural mismatch. (The term comes from electronics, where mismatched input/output impedances cause signal reflections.)

### 3. Why did the term "NoSQL" emerge in 2009, and what are the four main drivers behind it?
**Answer:** It began as a Twitter hashtag for a meetup on open-source, distributed, nonrelational databases and was retroactively interpreted as *"Not Only SQL"* (`Book p. 29 | PDF p. 51`). The four drivers were: (1) need for greater scalability (dataset size or write throughput), (2) preference for free/open-source software over commercial RDBMSes, (3) specialized query operations poorly supported by SQL, and (4) desire for more dynamic, expressive data models.

### 4. What is "polyglot persistence"?
**Answer:** Polyglot persistence is the practice of combining relational databases with diverse nonrelational datastores within a single application architecture, using each database for the workload it handles best rather than forcing everything into one engine (`Book p. 29 | PDF p. 51`).

### 5. What is a document database, and what data shape fits it best?
**Answer:** A document database (e.g., MongoDB, CouchDB, RethinkDB, Espresso) stores self-contained JSON, BSON, or XML records (`Book pp. 31–32 | PDF pp. 53–54`). It fits **one-to-many tree-structured data** where the entire aggregate (like a user résumé or event payload) is typically read and written as one unit, with few cross-document relationships.

### 6. Why is storing `region_id: "us:91"` better than storing `"Greater Seattle Area"` as plain text inside every user profile?
**Answer:** Normalizing to an opaque ID gives five benefits (`Book p. 33 | PDF p. 55`): (1) consistent style and spelling, (2) no ambiguity between duplicate city names, (3) updating a renamed city touches only one row, (4) clean localization into multiple languages, and (5) better search (e.g., matching all profiles in Washington state). Because an ID has no human meaning, it never needs to change.

### 7. Why is the term "schemaless" misleading for document databases?
**Answer:** Reading applications still rely on an implicit structure—e.g., expecting `user.first_name` to be a string (`Book p. 39 | PDF p. 61`). Therefore, Kleppmann recommends **schema-on-read** (implicit, interpreted on read, like dynamic typing) instead of *"schemaless,"* contrasted with **schema-on-write** (explicit, enforced on write, like static typing).

### 8. What is the difference between declarative and imperative query languages?
**Answer:** An **imperative** language tells the engine *how* to compute a result step-by-step (e.g., COBOL/JS loops), whereas a **declarative** language specifies *what* pattern or condition the desired data must satisfy (e.g., SQL, CSS, Cypher, SPARQL), leaving execution strategy to the engine's optimizer (`Book pp. 42–43 | PDF pp. 64–65`).

### 9. Name the components of a vertex and an edge in a property graph.
**Answer:** (`Book pp. 50–51 | PDF pp. 72–73`)
- **Vertex:** unique ID, outgoing edge set, incoming edge set, key-value properties.
- **Edge:** unique ID, tail vertex (start), head vertex (end), label (relationship type), key-value properties.

### 10. What is a triple in a triple-store?
**Answer:** A three-part statement `(subject, predicate, object)` (`Book p. 55 | PDF p. 77`). The subject is a vertex; if the object is a primitive value, `(predicate, object)` represents a property (e.g., `(lucy, age, 33)`). If the object is another vertex, the predicate acts as a directed edge label (e.g., `(lucy, marriedTo, alain)`).

---

## Part B: Intermediate Questions (11–20)

### 11. What are the three ways to represent one-to-many relationships inside a relational database?
**Answer:** (`Book pp. 30–31 | PDF pp. 52–53`)
1. **Normalized separate tables** with foreign keys pointing to the parent row (classic pre-SQL:1999).
2. **Structured/JSON/XML column types** (SQL:1999+), allowing the DB to query and index nested fields (PostgreSQL, MySQL, Oracle, DB2, SQL Server).
3. **Opaque text blobs** storing JSON/XML strings that only application code parses (no native DB querying inside).

### 12. Explain "data locality" in document databases and list two key caveats.
**Answer:** Document engines usually store each document as a contiguous encoded string (JSON/BSON/XML), so fetching the entire profile takes a single lookup instead of multiple index lookups across shredded tables (`Book p. 41 | PDF p. 63`). **Caveats:** (1) *Read amplification*—even fetching one subfield often loads the entire document; (2) *Write amplification*—updating any field usually rewrites the entire document (in-place updates typically work only if encoded size stays unchanged). Hence documents should remain relatively small.

### 13. Is data locality exclusive to document databases? Give counterexamples.
**Answer:** No (`Book p. 41 | PDF p. 63`). **Google Spanner** interleaves child table rows inside parent table storage, **Oracle** provides multi-table index cluster tables, and **Bigtable-family** stores (Cassandra, HBase) group related columns inside column families.

### 14. Compare IBM IMS's hierarchical model and CODASYL's network model. What fundamental flaw caused CODASYL to lose to the relational model?
**Answer:** IMS (1968) modeled strict trees of nested records (good for 1:N, poor for M:N). CODASYL generalized trees so records could have multiple parents using disk-stored pointers (`Book pp. 36–37 | PDF pp. 58–59`). CODASYL's fatal flaw was manual **access paths**: applications had to navigate pointers step-by-step from a root record. Whenever access patterns changed, large amounts of imperative query code had to be rewritten. Relational databases won by replacing manual pointers with flat tables, query-time joins, and an automatic **query optimizer**.

### 15. Are document databases repeating the mistakes of CODASYL?
**Answer:** Only partially resembling IMS, *not* CODASYL (`Book p. 38 | PDF p. 60`). Document databases adopted hierarchical nesting strictly for 1:N child records inside a parent. For M:1 and M:N links, they use unique ID references (*document references*) resolved at read time via joins or follow-up queries—exactly like relational foreign keys, avoiding CODASYL's brittle pointer access paths.

### 16. Walk through how you would split a `name` field into `first_name` and `last_name` under schema-on-read vs. schema-on-write, including the MySQL caveat.
**Answer:** (`Book p. 40 | PDF p. 62`)
- **Schema-on-read (document DB):** Write `first_name` for new documents, and add a read-time fallback in app code that splits `user.name` whenever `first_name` is missing.
- **Schema-on-write (relational DB):** Run `ALTER TABLE users ADD COLUMN first_name text;` followed by an `UPDATE` migration (`split_part` in PostgreSQL, `substring_index` in MySQL).
- **Caveats:** `ALTER TABLE` takes milliseconds on most RDBMSes, *except* historically in **MySQL**, which copies the whole table (taking minutes/hours; mitigated by online schema-change tools). Full-table `UPDATE`s are slow everywhere, so teams often leave `NULL` defaults and backfill lazily on read.

### 17. Using CSS vs. imperative DOM JavaScript, give two concrete reasons declarative languages age better.
**Answer:** (`Book pp. 44–46 | PDF pp. 66–68`)
1. **Automatic reactivity/correctness:** If the `selected` class is later removed, CSS automatically removes the blue background. Imperative JS leaves stale styling behind unless explicitly re-executed.
2. **Transparent performance upgrades:** When browsers added faster APIs (`getElementsByClassName`, `document.evaluate`), existing CSS benefited automatically without rewriting app code, whereas imperative loops stayed stuck on older APIs.

### 18. Why must `map` and `reduce` functions in MapReduce be pure functions?
**Answer:** Pure functions rely only on their input arguments, perform zero extra database queries, and trigger no side effects (`Book p. 48 | PDF p. 70`). Purity allows the database engine to run them on any machine, execute them in arbitrary order, and safely retry failed workers without causing duplicate mutations or inconsistent output.

### 19. What is the MongoDB aggregation pipeline, and why did it get added alongside MapReduce?
**Answer:** Introduced in MongoDB 2.2, the aggregation pipeline uses declarative JSON stages (like `$match` and `$group`) to filter and aggregate documents (`Book p. 48 | PDF p. 70`). Raw MapReduce forced users to coordinate two opaque JavaScript functions, hurting usability and blocking optimizer improvements. Kleppmann notes this effectively *"reinvented SQL, albeit in disguise."*

### 20. Is the triple-store model tied to the semantic web? Explain RDF's URI design.
**Answer:** No—Datomic, for example, is a triple-store (technically 5-tuples with versioning metadata) completely independent of the semantic web (`Book p. 57 | PDF p. 79`). RDF uses **URIs** (often looking like URLs, though they need not resolve on the web) purely as globally unique namespaces so datasets created by separate organizations can be merged without predicate name collisions (`Book p. 58 | PDF p. 80`).

---

## Part C: Advanced Questions (21–30)

### 21. Explain how modern relational and document databases are converging—and how Codd's 1970 paper anticipated this.
**Answer:** RDBMSes added rich XML support (mid-2000s) and native queryable/indexable JSON types (PostgreSQL ≥ 9.3, MySQL ≥ 5.7, IBM DB2 ≥ 10.5), while document engines added relational-style joins (RethinkDB) or client-side reference resolution in MongoDB drivers (`Book pp. 41–42 | PDF pp. 63–64`). Notably, footnote `v` highlights that Codd's original 1970 paper actually permitted **nonsimple domains**—nested relations inside rows—meaning relational databases took over 30 years to embrace an idea already present at the start.

### 22. Why are client-side joins performed by application code or document DB drivers usually worse than server-side database joins?
**Answer:** First, each level of reference resolution triggers extra **network round-trips** (N+1 style latency spikes), whereas a database server reads local memory/disk. Second, the application lacks the DB's **query optimizer**, statistics, and index-aware join algorithms (hash join, merge join, nested-loop with index pushdown), forcing naive iteration. Third, without transactional snapshots across round-trips, concurrent edits can yield inconsistent joined views (`Book pp. 34, 39, 42 | PDF pp. 56, 61, 64`).

### 23. Explain the misconception that "MapReduce is distributed while SQL is single-node."
**Answer:** That conflates *query language paradigm* with *execution engine architecture* (`Book p. 48 | PDF p. 70`). SQL is a declarative specification; it does not prescribe single-node execution. SQL queries can be compiled down into MapReduce pipelines (Chapter 10) or executed natively by massively parallel distributed SQL engines. Conversely, MapReduce inside MongoDB/CouchDB is just a programming interface for custom batch aggregation.

### 24. How can a Cypher query like `MATCH (p)-[:BORN_IN]->()-[:WITHIN*0..]->(us:Location {name:'United States'})` be executed in two opposite directions, and what determines which plan is faster?
**Answer:** (`Book p. 53 | PDF p. 75`)
- **Plan A (forward):** Scan every `Person`, follow outgoing `BORN_IN`/`LIVES_IN`, and traverse outgoing `WITHIN*0..` upward until hitting US or Europe.
- **Plan B (backward):** Use an index to jump directly to the `United States` and `Europe` vertices, traverse incoming `WITHIN*0..` downward to collect all contained locations, then walk incoming `BORN_IN`/`LIVES_IN` edges to find matching people.
- **Selection:** Depends on cardinality and selectivity. If the database holds 100M people worldwide and only a tiny subgraph of European locations matters, or if US/Europe subgraphs are smaller than scanning everyone (or vice versa—if 95% of all locations are in the US, backward traversal visits almost the whole graph), the optimizer chooses the branch with the smallest intermediate frontier.

### 25. Walk through the exact mechanics of PostgreSQL's `WITH RECURSIVE` CTE for graph traversal (Example 2-5). Why does it terminate even on cycles?
**Answer:** Each `WITH RECURSIVE` term has a **base query** (seed set, e.g., `name = 'United States'`) combined via `UNION` with a **recursive query** that joins `edges.head_vertex` against previously discovered `vertex_id`s (`Book pp. 54–55 | PDF pp. 76–77`). PostgreSQL executes iteratively, feeding newly discovered rows from iteration $k$ into iteration $k+1$. Because `UNION` (unlike `UNION ALL`) **deduplicates** rows, vertices already visited are discarded, guaranteeing termination even if the `within` graph contains a cycle. *(Additional implementation note — not in book: using `UNION ALL` on a cyclic graph causes infinite recursion unless guarded by a visited-path array or depth limit.)*

### 26. Compare property graphs vs. triple-stores for modeling complex application data. When is each preferable?
**Answer:** Both encode equivalent graph information (`Book pp. 55–59 | PDF pp. 77–81`).
- **Property graphs (Cypher):** First-class key-value maps on vertices *and* edges avoid creating extra triples for every attribute, making modeling intuitive and concise for operational apps (social networks, fraud detection, routing).
- **Triple-stores (SPARQL):** Uniform `(subject, predicate, object)` model simplifies query syntax (matching properties and edges identically) and pairs naturally with **URI namespaces** for federating/merging graphs across organizations, plus metadata extensions like Datomic's 5-tuples (entity, attribute, value, transaction, added/retracted).

### 27. You inherit a legacy CODASYL-like hierarchical schema with fixed parent-child access paths and ordered sibling lists. What breaks when product asks for an ad-hoc reverse lookup, and how does a modern graph DB solve it?
**Answer:** (`Book p. 60 | PDF p. 82`) In a CODASYL model, reverse or cross-entity lookups fail because (1) adjacency is restricted to pre-declared parent-child types, (2) entry requires walking down from a root access path instead of jumping straight to a vertex by ID/index, (3) child sets are ordered, forcing fragile manual insertion maintenance, and (4) queries are imperative code rewritten for every new question. A modern **graph database** lets any vertex connect to any other, indexes vertices for direct random entry, treats adjacency as unordered sets (sorted only at query time), and answers ad-hoc reversals declaratively via Cypher, SPARQL, or Datalog.

### 28. Explain how Datalog's fixed-point evaluation computes `within_recursive(idaho, 'North America')` in Example 2-11 / Figure 2-6.
**Answer:** (`Book pp. 61–62 | PDF pp. 83–84`)
1. **Rule 1 (base case):** Matches `name(Location, Name)` facts, generating `(namerica, 'North America')`, `(usa, 'United States')`, and `(idaho, 'Idaho')`.
2. **Rule 2, pass 1:** Joins `within(usa, namerica)` with `(namerica, 'North America')` → derives `(usa, 'North America')`; joins `within(idaho, usa)` with `(usa, 'United States')` → derives `(idaho, 'United States')`.
3. **Rule 2, pass 2:** Joins `within(idaho, usa)` with newly derived `(usa, 'North America')` → derives `(idaho, 'North America')`.
4. **Termination:** When a pass yields zero new facts, the fixed point is reached, and Rule 3 (`migrated`) matches `Who = 'Lucy'`.

### 29. A compliance team runs 15 separate queries that each repeat the same transitive ownership and delegation logic. Why does Datalog simplify refactoring this compared to standalone Cypher or SPARQL queries?
**Answer:** Datalog treats derived predicates (like `within_recursive/2` and `migrated/3`) as **small, composable, reusable building blocks** (`Book p. 63 | PDF p. 85`). Instead of duplicating long path patterns across all 15 Cypher/SPARQL queries—where one policy change risks inconsistent updates—you define a single recursive rule once (e.g., `can_access(User, Doc)`) and compose higher-level queries directly on top of it, trading slightly more verbose one-off syntax for long-term maintainability and fewer logic bugs.

### 30. What are the subtle drawbacks of storing deeply nested documents when other entities later need to point directly to an item inside the document?
**Answer:** In a relational model, every child row (e.g., a specific job `position_id = 458`) has its own independent primary key, making foreign-key references trivial (`Book pp. 31, 39 | PDF pp. 53, 61`). In a document database, you generally **cannot reference a nested sub-object directly**; you must encode a brittle positional/access-path reference like *"user 251's second position element."* If array elements are reordered or deleted, such references break.

---

## Part D: Scenario-Based System Design Questions (31–35)

### 31. Scenario: E-Commerce Product Catalog with Wildly Heterogeneous Attributes
*Prompt:* You are designing a marketplace catalog selling laptops (RAM, CPU, screen size), apparel (size, fabric, fit), and books (ISBN, author, page count). Traffic is 95% product-page reads (whole item) and 5% updates. How do you model this?

**Detailed Reasoning:**
- **Core access pattern:** Whole-item reads with **heterogeneous** per-category schemas (`Book p. 40 | PDF p. 62`).
- **Naive relational trap:** Creating one giant table with 500 nullable columns wastes maintainability; creating 200 category tables complicates cross-category search; using Entity-Attribute-Value (EAV) turns simple reads into painful multi-way self-joins.
- **Recommended architecture (Hybrid):** Use either a **document store** or **PostgreSQL with core relational columns + a `jsonb` `attributes` column** (`Book pp. 41–42 | PDF pp. 63–64`). Store universal, frequently joined/updated data (SKU, price, inventory count, seller_id, category_id) in normalized relational columns (preserving transactions and foreign keys to orders/sellers), while storing heterogeneous category-specific attributes inside the document/JSON payload for **data locality** and **schema-on-read** flexibility.
- **Tradeoff:** If inventory updates happen hundreds of times per second on a popular item, keeping inventory out of the large JSON document avoids document-level write amplification (`Book p. 41 | PDF p. 63`).

### 32. Scenario: LinkedIn-Style Profile Evolution
*Prompt:* Your startup launched with a document database storing user résumés (skills, jobs, schools, summary). Now product wants (a) company pages with logos/news feeds, (b) user-to-user endorsements where the endorser's photo/name stays current, and (c) *"people who worked with people you know"* recommendations. How should your architecture evolve?

**Detailed Reasoning:**
- This mirrors DDIA's exact evolution (Figures 2-3 & 2-4, `Book pp. 34–35 | PDF pp. 56–57`).
- **Problem:** Pure nesting breaks down on M:N links. Duplicating company names/logos or endorser avatars across millions of docs causes massive write amplification and stale inconsistencies. Computing 2-hop coworker recommendations inside a doc DB forces slow app-level joins and excessive network round-trips.
- **Migration path:**
  1. **Normalize core entities:** Promote `companies`, `schools`, and `endorsements` to first-class entities referenced by opaque IDs (`company_id`, `author_user_id`).
  2. **For company pages & endorsements (moderate M:N):** Move source-of-truth profiles/entities to a **relational database** (PostgreSQL) so joins, constraints, and optimizer plans run server-side.
  3. **For multi-hop recommendations (deep M:N traversal):** Maintain a **derived graph projection** (e.g., Neo4j / property graph fed asynchronously via events) dedicated to variable-length coworker/mutual-connection queries (polyglot persistence, `Book p. 29 | PDF p. 51`).

### 33. Scenario: Global Multi-Tenant Permission System (ABAC / Nested Groups)
*Prompt:* An enterprise SaaS platform manages nested organizational units, teams, roles, resource folders, and shared documents (arbitrary depth). Every API call must answer: *"Does User X have `edit` access to Document Y through any chain of group memberships or folder inheritances?"*

**Detailed Reasoning:**
- **Why flat SQL hurts:** Answering arbitrary-depth reachability requires recursive CTEs (`WITH RECURSIVE`, `Book pp. 54–55 | PDF pp. 76–77`), which become verbose and hard to maintain once multiple edge types (`member_of`, `inherits_from`, `delegated_to`) interact.
- **Why document DBs hurt:** Checking transitive membership requires N+1 application-level round-trips and manual cycle detection.
- **Recommended models:**
  - **Primary option A — Property Graph or Datalog engine:** Datalog excels here because authorization rules (`can_edit(User, Doc)`) decompose into small, auditable, **reusable recursive rules** (`Book pp. 61–63 | PDF pp. 83–85`)—conceptually identical to Google Zanzibar-style graph authorization.
  - **Primary option B — PostgreSQL `WITH RECURSIVE` (when graph is small/medium):** Feasible if depth is bounded, teams want zero new infrastructure, and `UNION` deduplication handles cycles cleanly. Add materialized closure caches if read latency is tight.
- **Operational note:** Always index both `tail_vertex` and `head_vertex` (`edges_tails` and `edges_heads`, `Book p. 51 | PDF p. 73`) so queries can traverse either forward from `User` or backward from `Document`, whichever yields a smaller frontier.

### 34. Scenario: Zero-Downtime Schema Refactor on a 500M-Row User Table
*Prompt:* A legacy MySQL service stores a single `full_name` column on a 500M-row `users` table. Product requires splitting it into `first_name` and `last_name` with zero downtime and minimal read/write impact.

**Detailed Reasoning:**
- **Trap (`Book p. 40 | PDF p. 62`):** Running a naive `ALTER TABLE users ADD COLUMN ...` on legacy MySQL copies the entire 500M-row table, locking writes or exhausting IOPS for hours. Running a single `UPDATE users SET ...` across 500M rows triggers massive replication lag, undo-log bloat, and lock contention.
- **Safe expand-and-contract strategy (combining schema-on-write with schema-on-read pragmatism):**
  1. **Add nullable columns online:** Use an online schema-change tool (e.g., `pt-online-schema-change` / `gh-ost` — *additional implementation note beyond the book's citation of MySQL online schema tools*).
  2. **Dual-write & read-time fallback (schema-on-read pattern):** Deploy app code that writes `first_name`, `last_name`, *and* `full_name` on updates; on reads, fall back to splitting `full_name` whenever `first_name IS NULL`.
  3. **Throttled background backfill:** Batch-update historical rows in small chunks (e.g., 1,000 rows per batch, sleeping briefly between batches to protect replicas).
  4. **Verify & tighten:** Once zero `NULL`s remain, switch reads exclusively to the new columns and drop `full_name` only in a later cleanup cycle.

### 35. Scenario: Migrating Analytics Off Imperative MapReduce Jobs
*Prompt:* A marine-research platform runs nightly MongoDB `mapReduce` jobs written by interns using JavaScript callbacks that occasionally mutate a shared counter or query a lookup collection. Jobs take 6 hours, randomly produce inconsistent totals on node retries, and break whenever field names shift. Diagnose and redesign.

**Detailed Reasoning:**
- **Root-cause diagnosis (`Book pp. 46–49 | PDF pp. 68–71`):**
  1. **Impurity bug:** MapReduce **requires pure functions** (`Book p. 48 | PDF p. 70`). Querying lookup collections or mutating external state violates purity, so worker retries and out-of-order execution corrupt totals.
  2. **Optimizer blindness:** Opaque JavaScript `map`/`reduce` functions prevent the engine from pushing filters down to indexes or reordering stages.
  3. **Cognitive load:** Splitting logic across two JS callbacks invites subtle bugs.
- **Redesign:**
  1. Replace JavaScript `mapReduce` with the **declarative MongoDB Aggregation Pipeline** (`$match` → `$group` → `$sort`, `Book p. 48 | PDF p. 70`), pushing `$match` to the front so indexes eliminate irrelevant documents immediately.
  2. For complex cross-entity joins (species metadata, sensor locations), replicate observation events into a **columnar/SQL analytical store** (previewing Ch 3 OLAP & Ch 10 batch processing) so analysts write concise, optimizer-friendly SQL instead of JS callbacks.
  3. Normalize lookup IDs (`species_id`, `region_id`) so species renames don't break historical reports (`Book p. 33 | PDF p. 55`).
