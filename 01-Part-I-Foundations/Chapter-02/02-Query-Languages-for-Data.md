# 02 — Query Languages for Data

> **Source Range:** `Book pp. 42–49 | PDF pp. 64–71`

---

## 1. Fundamentals: Declarative vs. Imperative Querying

When the relational model superseded IMS and CODASYL, it brought a new style of querying (`Book p. 42 | PDF p. 64`):

| Paradigm | What You Specify | Examples |
| :--- | :--- | :--- |
| **Imperative** | Exact sequence of steps the computer must perform (*how*) | COBOL loops in IMS/CODASYL (footnote `vi`, `Book p. 46 | PDF p. 68`), JavaScript loops, DOM manipulation scripts, Gremlin graph traversals |
| **Declarative** | Pattern of data and conditions you want (*what*), leaving execution details to the engine | SQL, relational algebra, CSS, XSL/XPath, Cypher, SPARQL, Datalog |

---

## 2. Comparing SQL vs. Imperative Code (`Book pp. 42–43 | PDF pp. 64–65`)

Suppose we want all animal species belonging to the `"Sharks"` family.

**Imperative JavaScript (book-inspired, `Book p. 42 | PDF p. 64`):**
```javascript
function getSharks() {
  var sharks = [];
  for (var i = 0; i < animals.length; i++) {
    if (animals[i].family === "Sharks") {
      sharks.push(animals[i]);
    }
  }
  return sharks;
}
```

**Relational Algebra (`Book p. 43 | PDF p. 65`):**
$$\text{sharks} = \sigma_{\text{family} = \text{"Sharks"}}(\text{animals})$$
Here $\sigma$ is the selection operator filtering tuples that satisfy the predicate.

**Declarative SQL (`Book p. 43 | PDF p. 65`):**
```sql
SELECT * FROM animals WHERE family = 'Sharks';
```

### Why Declarative Wins in Databases (`Book p. 43 | PDF p. 65`)

1. **Concise and easier to maintain:** Communicates intent without loop plumbing.
2. **Decouples queries from engine internals:** Database engines can reorder rows, reclaim disk space, change storage layouts, or adopt newly added indexes *without altering a single query*. By contrast, imperative code that iterates through records in sequence may silently depend on physical ordering, making internal engine upgrades dangerous.
3. **Unlocks parallel execution:** As hardware scaling shifted from faster single CPU cores to higher core counts (Moore's law reality, `Book p. 43 | PDF p. 65`), imperative loops force sequential execution order. Declarative queries specify *what* result is needed, leaving the engine free to partition work across CPU cores or cluster nodes.

```mermaid
flowchart LR
    subgraph Imp["Imperative Approach"]
        IC["App Code: Exact Loop and Index Logic"] --> Fix["Locked Execution Order"]
        Fix --> Hard["Hard to Parallelize or Re-optimize"]
    end

    subgraph Dec["Declarative Approach"]
        DQ["SQL: What Data Matches Condition"] --> Opt["Query Optimizer"]
        Opt --> PlanA["Index Scan Plan"]
        Opt --> PlanB["Parallel Multi-Core / Distributed Plan"]
        Opt --> PlanC["Reordered Storage Plan"]
    end
```

*Explanation:* Declarative queries interpose a **query optimizer** between the programmer and physical storage. The optimizer can evolve execution strategies automatically as data grows, hardware adds cores, or new indexes are declared.

---

## 3. Declarative Queries on the Web (`Book pp. 44–46 | PDF pp. 66–68`)

Kleppmann uses web browsers—familiar to almost every engineer—to make the declarative vs. imperative contrast unmistakable.

Given an HTML list where the active animal family carries `class="selected"` (`Book p. 44 | PDF p. 66`):
```html
<ul>
  <li class="selected">
    <p>Sharks</p>
    <ul>
      <li>Great White Shark</li>
      <li>Tiger Shark</li>
      <li>Hammerhead Shark</li>
    </ul>
  </li>
  <li>
    <p>Whales</p>
    <ul>
      <li>Blue Whale</li>
      <li>Humpback Whale</li>
      <li>Fin Whale</li>
    </ul>
  </li>
</ul>
```

### CSS (Declarative, `Book p. 44 | PDF p. 66`)
```css
li.selected > p {
  background-color: blue;
}
```

### XSL / XPath (Declarative, `Book p. 45 | PDF p. 67`)
```xml
<xsl:template match="li[@class='selected']/p">
  <fo:block background-color="blue">
    <xsl:apply-templates/>
  </fo:block>
</xsl:template>
```

### Imperative JavaScript DOM Manipulation (book-inspired, `Book p. 45 | PDF p. 67`)
```javascript
var liElements = document.getElementsByTagName("li");
for (var i = 0; i < liElements.length; i++) {
  if (liElements[i].className === "selected") {
    var children = liElements[i].childNodes;
    for (var j = 0; j < children.length; j++) {
      var child = children[j];
      if (child.nodeType === Node.ELEMENT_NODE && child.tagName === "P") {
        child.setAttribute("style", "background-color: blue");
      }
    }
  }
}
```

### Two Major Failures of the Imperative DOM Approach (`Book pp. 45–46 | PDF pp. 67–68`)
1. **No automatic state maintenance:** If `selected` is later removed from the `<li>`, the blue background *stays stuck* until the code runs again or the page reloads. CSS automatically updates styling when DOM state changes.
2. **Cannot benefit from faster browser APIs transparently:** When browsers introduced faster selectors such as `document.getElementsByClassName("selected")` or XPath-based `document.evaluate()`, existing CSS stylesheets sped up automatically, whereas imperative JS loops had to be rewritten by hand.

---

## 4. MapReduce Querying (`Book pp. 46–49 | PDF pp. 68–71`)

Popularized by Google for batch processing across many machines (covered in full in Chapter 10), **MapReduce** is also offered in a limited read-only form by document stores like **MongoDB** and **CouchDB** (`Book p. 46 | PDF p. 68`).

Conceptually, MapReduce sits **between declarative and imperative**:
- You do not write the outer loop or cluster coordination logic.
- Instead, you supply two small functions—`map` (like functional *collect*) and `reduce` (like functional *fold* or *inject*)—that the framework invokes repeatedly across the dataset.

### Marine Biologist Shark-Sightings Example (`Book pp. 46–48 | PDF pp. 68–70`)

Sample documents (e.g., `Carcharodon carcharias` with 3 animals on Dec 25, 1995; `Carcharias taurus` with 4 animals on Dec 12, 1995):

**PostgreSQL (Declarative SQL, `Book p. 46 | PDF p. 68`):**
```sql
SELECT date_trunc('month', observation_timestamp) AS observation_month,
       sum(num_animals) AS total_animals
FROM observations
WHERE family = 'Sharks'
GROUP BY observation_month;
```

**MongoDB MapReduce (book-inspired, `Book pp. 47–48 | PDF pp. 69–70`):**
```javascript
db.observations.mapReduce(
  function map() {
    var year  = this.observationTimestamp.getFullYear();
    var month = this.observationTimestamp.getMonth() + 1;
    emit(year + "-" + month, this.numAnimals);
  },
  function reduce(key, values) {
    return Array.sum(values);
  },
  {
    query: { family: "Sharks" },      // Declarative MongoDB extension
    out: "monthlySharkReport"
  }
);
```

```mermaid
flowchart LR
    D1["Doc 1: Dec 25, 1995 (numAnimals: 3)"] --> M1["map()"]
    D2["Doc 2: Dec 12, 1995 (numAnimals: 4)"] --> M2["map()"]
    D3["Doc 3: Blue Whale (family: Whales)"] --> Filter["query filter skips"]

    M1 -->|"emit('1995-12', 3)"| Shuffle["Group by Key ('1995-12')"]
    M2 -->|"emit('1995-12', 4)"| Shuffle

    Shuffle -->|"values: [3, 4]"| Red["reduce() -> Array.sum([3, 4])"]
    Red --> Out["monthlySharkReport: {'1995-12': 7}"]
```

*Explanation:* MongoDB's declarative `query` option filters down to shark observations before calling `map()`. Each `map()` emits a `"year-month"` key paired with its count. The engine groups all values sharing a key and invokes `reduce()`, summing `[3, 4]` into `7`.

### Crucial Technical Constraint: Pure Functions (`Book p. 48 | PDF p. 70`)
Both `map` and `reduce` must be **pure functions**:
- Use *only* the inputs passed to them.
- Perform *no* extra database queries.
- Produce *no* side effects.

**Why purity matters:** It allows the database engine to run functions on any machine, in any order, and safely re-execute failed tasks without corrupting state.

### Misconception Clarified: SQL vs. MapReduce and Distribution (`Book p. 48 | PDF p. 70`)
- MapReduce is **not** uniquely distributed, and SQL is **not** confined to a single machine.
- SQL queries can be compiled into MapReduce jobs (as covered in Chapter 10) *or* executed by distributed SQL engines that bypass MapReduce entirely.
- Some SQL databases also let you embed custom JavaScript functions directly inside queries when pure SQL feels too rigid.

### Usability Problem & The MongoDB Aggregation Pipeline (`Book pp. 48–49 | PDF pp. 70–71`)
Coordinating two separate JavaScript functions (`map` and `reduce`) is more error-prone than writing a single query, and opaque JS functions limit what a query optimizer can optimize.

Consequently, **MongoDB 2.2** introduced the JSON-based **aggregation pipeline** (`Book p. 48 | PDF p. 70`):

```javascript
db.observations.aggregate([
  { $match: { family: "Sharks" } },
  {
    $group: {
      _id: {
        year:  { $year:  "$observationTimestamp" },
        month: { $month: "$observationTimestamp" }
      },
      totalAnimals: { $sum: "$numAnimals" }
    }
  }
]);
```

```mermaid
flowchart LR
    Col["observations collection"] --> Stage1["$match (family: 'Sharks')"]
    Stage1 --> Stage2["$group (_id: year/month, $sum: numAnimals)"]
    Stage2 --> Res["Aggregated Monthly Shark Totals"]
```

*Explanation:* Each pipeline stage transforms a stream of documents declaratively. As Kleppmann wryly observes, NoSQL databases that started by rejecting SQL ended up ***"accidentally reinventing SQL, albeit in disguise"*** (`Book p. 48 | PDF p. 70`)—because a declarative query language gives the optimizer far more leverage than raw MapReduce callbacks.

> **Additional implementation example — not in book:** In MongoDB, adding a third stage `{ $sort: { "_id.year": 1, "_id.month": 1 } }` orders the output chronologically, mirroring SQL's `ORDER BY observation_month`.

---

## 5. Engineering Tradeoffs Summary

| Aspect | Imperative Code | MapReduce (`map`/`reduce`) | Declarative Query (SQL / Aggregation Pipeline) |
| :--- | :--- | :--- | :--- |
| **Control vs. Abstraction** | Total step-by-step control | Custom pure transforms; engine handles distribution | Engine owns execution plan completely |
| **Optimization Potential** | Minimal (coupled to order/API) | Moderate (pure functions enable parallel retry) | High (optimizer chooses indexes, join order, parallelism) |
| **Readability** | Verbose, mixes *what* with *how* | Two coordinated functions required | Concise, intent-focused |
| **Best Fit** | Specialized custom traversals (e.g., Gremlin) | Heavy custom parsing/analytics logic across big batches | General-purpose querying, filtering, joins, grouping |
