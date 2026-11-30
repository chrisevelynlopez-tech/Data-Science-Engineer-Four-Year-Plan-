# Complete Languages Dictionary: HTML, CSS, SQL & Java (Order, Why, Tabs & Every Code Construct)

---

## 1. The Architectural Order & Why Each Language Exists

In software and data application engineering (`Q4–Q12`), languages are ordered by **abstraction layer**—from what the user sees, to how data is stored, to how business/system logic executes:

1. **HTML (HyperText Markup Language) — *The Skeleton & Meaning (DOM Tree)***
   - **Not a programming language** (no loops, variables, or math). It is a **hierarchical tree of semantic tags** telling the browser *what each piece of content is* (heading, table, form, chart canvas).
2. **CSS (Cascading Style Sheets) — *The Visual Geometry & Layout***
   - **Declarative styling rules** that attach to HTML elements and compute box dimensions, colors, grids, and responsive layouts. Separates *meaning* (HTML) from *appearance* (CSS).
3. **SQL (Structured Query Language) — *The Relational Set & Persistence Engine***
   - **Declarative set-theory language** (from E.F. Codd's Relational Algebra, `Q6`). You describe *what* subset/aggregation of stored data you want; the database engine optimizes *how* to fetch it from disk/indexes.
4. **Java — *The Typed Object-Oriented & JVM Systems Backbone***
   - **Statically typed, compiled-to-bytecode OOP language** (`Q4–Q5`). Teaches strict memory/type discipline, interfaces, data structures, and JVM execution—which directly bridges into **Scala + Apache Spark** (`Q10`, `Q12`) and enterprise backend APIs.

*(Together: **HTML + CSS** render the decision dashboard → **Java / Python** handles API logic & ML → **SQL** persists and queries truth.)*

---

## 2. HTML Complete Dictionary

### 2.1 Anatomy of an HTML Tag
```html
<!-- Comment: ignored by browser, read by humans -->
<a href="https://example.com" class="btn primary" target="_blank">View Report</a>
│  │    │                     │                   │               │          │
│  │    └─ attribute value    └─ multiple classes └─ boolean/enum │          └─ closing tag
│  └─ attribute name (key)                                        └─ inner text / child nodes
└─ opening tag name
```
- **Standard Element:** `<tagname attr="value">content</tagname>`
- **Void (Self-Closing) Element:** Cannot have children or a closing tag: `<meta>`, `<link>`, `<img>`, `<input>`, `<br>`, `<hr>`.
- **Character Entities:** Escaping reserved symbols so the browser renders text instead of parsing a tag: `&lt;` (`<`), `&gt;` (`>`), `&amp;` (`&`), `&quot;` (`"`), `&nbsp;` (non-breaking space).

### 2.2 What Every Tab Placement (Indentation) Means in HTML
In HTML, **tabs/spaces do NOT affect code execution** (unlike Python!), *except* inside `<pre>` or `<code>`. Instead, **each tab level visually maps 1-to-1 to depth in the DOM (Document Object Model) Tree**:

```html
<!DOCTYPE html>               <!-- Level 0: Document type declaration (HTML5 mode) -->
<html lang="en">              <!-- Level 0: Root node of the entire DOM tree -->
  <head>                      <!-- Level 1 (Child of <html>): Metadata container (invisible) -->
    <meta charset="UTF-8">    <!-- Level 2 (Child of <head>): Character encoding -->
    <title>Dashboard</title>  <!-- Level 2 (Sibling of <meta>): Browser tab title -->
  </head>                     <!-- Back to Level 1: Closes <head> -->
  <body>                      <!-- Level 1 (Sibling of <head>): Visible page root -->
    <main>                    <!-- Level 2 (Child of <body>): Primary content -->
      <h1>KPI Report</h1>     <!-- Level 3 (Child of <main>): Heading -->
      <p>Revenue up 12%.</p>  <!-- Level 3 (Sibling of <h1>): Paragraph -->
    </main>                   <!-- Back to Level 2: Closes <main> -->
  </body>                     <!-- Back to Level 1: Closes <body> -->
</html>                       <!-- Back to Level 0: Closes <html> -->
```

**Rules of Tab Placement & Nesting:**
1. **Indent +1 tab** whenever you open a non-void tag that contains children.
2. **Same tab level** = **Siblings** (share the same parent node).
3. **Dedent -1 tab** on the closing tag `</tag>` so opening and closing tags align vertically.
4. **LIFO Nesting Rule (Last-In, First-Out):** Tags must close in reverse order of opening: `<div><p>text</p></div>` is valid; `<div><p>text</div></p>` is broken.
5. **HTML Whitespace Collapsing:** Multiple spaces, tabs, or newlines in text content collapse into a **single space** when rendered (unless styled with CSS `white-space: pre` or placed inside `<pre>`).

---

### 2.3 Dictionary of All Essential HTML Tags & Attributes

#### A. Document & Metadata Tags
| Tag | Meaning & Purpose | Key Attributes |
|---|---|---|
| `<!DOCTYPE html>` | Instructs browser to use **HTML5 Standards Mode** (not legacy Quirks Mode). | None |
| `<html>` | Root container wrapping `<head>` and `<body>`. | `lang="en"` or `"es"` (accessibility & SEO) |
| `<head>` | Non-visual metadata, stylesheets, scripts, page title. | None |
| `<meta>` | Machine-readable metadata (encoding, responsive scaling). | `charset="UTF-8"`, `name="viewport" content="width=device-width, initial-scale=1.0"` |
| `<title>` | Text shown in browser tab and bookmarks. | None |
| `<link>` | Connects external resources (most commonly CSS). | `rel="stylesheet" href="styles.css"` |
| `<style>` | Embeds internal CSS directly inside HTML. | None |
| `<script>` | Embeds or loads JavaScript (e.g., Chart.js / D3 / API fetch). | `src="app.js" defer` (`defer` waits until HTML is parsed) |

#### B. Semantic Layout Tags (Structure Meaning for Screen Readers, SEO & Maintainability)
| Tag | Meaning & Role |
|---|---|
| `<body>` | Container for all rendered visual content. |
| `<header>` | Top banner of a page or section (logo, title, search). |
| `<nav>` | Major navigation links block (sidebar, top navbar). |
| `<main>` | The unique primary content of the page (one visible `<main>` per page). |
| `<section>` | Thematic grouping of content, usually with a heading (`<h2>`). |
| `<article>` | Self-contained, independently distributable item (report card, blog post). |
| `<aside>` | Secondary/tangential content (filter sidebar, glossary callout). |
| `<footer>` | Bottom metadata (copyright, methodology notes, links). |
| `<div>` | **Generic block container** (no semantic meaning; used purely as a CSS layout hook). |
| `<span>` | **Generic inline container** (highlights/styles a phrase inside text without line breaks). |

#### C. Text, Lists, Links & Media (Visualization Surfaces)
| Tag | Meaning & Role | Key Attributes |
|---|---|---|
| `<h1>` – `<h6>` | Heading hierarchy (`h1` = top title, `h2` = major section, etc. Never skip levels). | — |
| `<p>` | Paragraph block of prose. | — |
| `<br>` / `<hr>` | Line break (void) / Horizontal thematic divider (void). | — |
| `<strong>` / `<em>` | Semantic importance (bold) / Semantic stress emphasis (italic). | — |
| `<pre>` / `<code>` | Preformatted whitespace block / Inline code snippet. | — |
| `<ul>` / `<ol>` / `<li>` | Unordered bullet list / Ordered numbered list / List item child. | — |
| `<a>` | Hyperlink (Anchor) to URL, file, or `#section-id`. | `href`, `target="_blank"`, `rel="noopener noreferrer"` |
| `<img>` | Embeds raster image (void). | `src="plot.png" alt="ROC Curve" width height` |
| `<svg>` | **Scalable Vector Graphics** — XML-based vector shapes (`<rect>`, `<circle>`, `<path>`). Used by D3.js & Plotly! | `viewBox="0 0 W H"` |
| `<canvas>` | Pixel-buffer drawing surface controlled via JS (used by Chart.js, WebGL, 3D plots). | `width`, `height` |

#### D. Data Tables (Tabular Reporting)
```html
<table>
  <thead>                        <!-- Header row group -->
    <tr>                           <!-- Table Row -->
      <th scope="col">Model</th>   <!-- Table Header cell (bold/semantic) -->
      <th scope="col">AUC</th>
    </tr>
  </thead>
  <tbody>                        <!-- Body data rows -->
    <tr>
      <td>XGBoost</td>             <!-- Table Data cell -->
      <td>0.94</td>
    </tr>
  </tbody>
  <tfoot>                        <!-- Summary/totals row group -->
    <tr><td>Mean</td><td>0.94</td></tr>
  </tfoot>
</table>
```

#### E. Forms & Interactive Controls (ML Inference Inputs / Filters)
| Tag | Meaning & Role | Key Attributes |
|---|---|---|
| `<form>` | Groups inputs to submit to a server/API or JS handler. | `action="/predict" method="POST"` |
| `<label>` | Accessible text label bound to an input. | `for="input-id"` (must match input's `id`) |
| `<input>` | Single-line interactive control (void). | `type="text|number|email|password|checkbox|radio|date|file|submit"`, `name`, `value`, `placeholder`, `required` |
| `<select>` / `<option>` | Dropdown menu and its selectable choices. | `name`, `value`, `selected` |
| `<textarea>` | Multi-line text input (e.g., NLP prompt box). | `name`, `rows`, `cols` |
| `<button>` | Clickable action trigger. | `type="submit|button|reset"` |

#### F. Global Attributes (Valid on Almost Every Tag)
- `id="unique-name"` — Unique identifier on the page (1 per page; used for CSS `#id`, JS `getElementById`, `<label for="...">`).
- `class="card metric-high"` — Space-separated reusable styling/JS hooks.
- `data-*="value"` — Custom embedded data (e.g., `data-model-id="42"`, read in JS via `el.dataset.modelId`).
- `aria-label="..."` / `role="..."` — Accessibility metadata for assistive tech.

---

## 3. CSS Complete Dictionary

### 3.1 Rule Anatomy, Tab Convention & Specificity
```css
/* Selector targets elements; braces hold property: value; declarations */
.kpi-card > h2 {
  font-size: 1.25rem;     /* 1 tab inside { } for readability */
  color: #1e293b;         /* Semicolon terminates every declaration */
}
```
- **What "Cascading" Means:** When multiple rules target the same element, CSS resolves conflicts by:
  1. **Specificity Score `(inline, ID, class/attr/pseudo-class, tag/pseudo-element)`**:
     - `style="..."` → `(1, 0, 0, 0)` (strongest, avoid in production)
     - `#header` → `(0, 1, 0, 0)`
     - `.btn`, `[type="text"]`, `:hover` → `(0, 0, 1, 0)`
     - `div`, `p`, `::before` → `(0, 0, 0, 1)`
     - `*` (universal selector) → `(0, 0, 0, 0)`
  2. **Source Order:** If specificity ties, **later rules overwrite earlier rules**.
  3. **Inheritance:** Typography properties (`color`, `font-family`, `line-height`) inherit from parent to child; box properties (`border`, `padding`, `margin`) do **not**.

### 3.2 Selectors & Combinators
| Syntax | Meaning | Example |
|---|---|---|
| `p` | All `<p>` elements | `p { line-height: 1.6; }` |
| `.cls` | All elements with `class="cls"` | `.badge { border-radius: 4px; }` |
| `#id` | Single element with `id="id"` | `#sidebar { width: 260px; }` |
| `A B` | **Descendant:** `B` anywhere inside `A` | `.card p { margin: 0; }` |
| `A > B` | **Direct Child:** `B` immediately 1 tab inside `A` | `ul > li { list-style: none; }` |
| `A + B` | **Adjacent Sibling:** `B` immediately after `A` | `h2 + p { margin-top: 0; }` |
| `A:hover` / `:focus` | **Pseudo-class:** interactive state | `button:hover { opacity: 0.9; }` |
| `tr:nth-child(even)` | Structural selection (zebra-striping tables) | `tr:nth-child(even) { background: #f8fafc; }` |
| `p::before` | **Pseudo-element:** virtual child injected via CSS | `.req::after { content: "*"; color: red; }` |

### 3.3 The Box Model (How Every Element Occupies Space)
Every HTML element is a rectangular box composed of 4 concentric layers:
1. **`content`** — Inner text/image (`width`, `height`).
2. **`padding`** — Inner cushion between content and border (shows element background).
3. **`border`** — Perimeter stroke (`border: 1px solid #cbd5e1;`).
4. **`margin`** — Outer transparent spacing pushing neighboring elements away (vertical margins collapse!).
- **Critical Best Practice:** Always set `* { box-sizing: border-box; }` so `width: 300px` includes padding + border instead of expanding beyond `300px`.

### 3.4 Display, Positioning, Flexbox & CSS Grid
- **`display`:**
  - `block`: Starts on new line, fills parent width (`div`, `p`, `h1`).
  - `inline`: Flows inside text, ignores `width`/`height` (`span`, `a`).
  - `inline-block`: Flows inline but respects `width`/`height`.
  - `none`: Removed from layout completely (unlike `visibility: hidden`, which keeps space).
- **`position`:**
  - `static` (default flow) | `relative` (offset from normal spot + anchor for absolute children) | `absolute` (positioned relative to nearest non-static ancestor) | `fixed` (pinned to viewport) | `sticky` (scrolls until threshold, then sticks—great for table headers!).
- **Flexbox (`display: flex`) — 1D Row or Column Alignment:**
  ```css
  .toolbar {
    display: flex;
    flex-direction: row;          /* row | column */
    justify-content: space-between; /* Main axis: flex-start | center | space-between | gap */
    align-items: center;          /* Cross axis: stretch | center | flex-start */
    flex-wrap: wrap;              /* Allow wrapping on narrow screens */
    gap: 1rem;                    /* Space between children */
  }
  .toolbar .grow { flex: 1; }     /* Child expands to fill remaining space */
  ```
- **CSS Grid (`display: grid`) — 2D Dashboard Layouts:**
  ```css
  .dashboard-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); /* Responsive KPI cards */
    gap: 1.5rem;
  }
  ```

### 3.5 Variables, Units & Responsive Queries
- **Custom Properties:** `:root { --brand: #2563eb; }` → `color: var(--brand);`
- **Units:** `px` (fixed pixels), `rem` (relative to root `<html>` font size—best for typography/spacing), `%` (relative to parent), `vw`/`vh` (1% of viewport width/height), `fr` (Grid fraction of remaining space).
- **Responsive Breakpoint:** `@media (max-width: 768px) { .sidebar { display: none; } }`

---

## 4. SQL Complete Dictionary

### 4.1 Why SQL Is Structured Differently (Write Order vs. Execution Order)
SQL is **declarative**, grounded in Relational Algebra (`Q6`). You **write** a query in human-readable order, but the database engine **executes** it in set-pipeline order:

| Step | **Write Order** (Syntax) | **Logical Execution Order** (What the Engine Actually Does) |
|---|---|---|
| 1 | `SELECT` | **`FROM` / `JOIN`** — Load tables and combine rows via join conditions |
| 2 | `FROM` / `JOIN` | **`WHERE`** — Filter individual raw rows (cannot use `SELECT` aliases yet!) |
| 3 | `WHERE` | **`GROUP BY`** — Bucket surviving rows into groups |
| 4 | `GROUP BY` | **`HAVING`** — Filter *groups* after aggregation (e.g., `HAVING COUNT(*) > 5`) |
| 5 | `HAVING` | **`SELECT` + Window Functions** — Compute columns, expressions, `OVER(...)` |
| 6 | `ORDER BY` | **`DISTINCT`** — Deduplicate result rows |
| 7 | `LIMIT / OFFSET` | **`ORDER BY`** — Sort final output (aliases now work!) |
| 8 | — | **`LIMIT / OFFSET`** — Truncate to requested slice |

### 4.2 DDL — Data Definition Language (Schema Structure)
```sql
CREATE TABLE customers (
    customer_id  BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY, -- Unique row ID
    email        VARCHAR(255) NOT NULL UNIQUE,                    -- Constraint: required & unique
    country_code CHAR(2) NOT NULL DEFAULT 'MX',                   -- Fixed 2-char + default
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE orders (
    order_id     BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id  BIGINT NOT NULL REFERENCES customers(customer_id) ON DELETE RESTRICT, -- Foreign Key
    amount_cents INTEGER NOT NULL CHECK (amount_cents >= 0),      -- Domain integrity check
    ordered_at   TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_orders_customer_date ON orders (customer_id, ordered_at DESC); -- B-Tree composite index
```
- `ALTER TABLE ... ADD COLUMN / DROP COLUMN / ADD CONSTRAINT` — Modify schema.
- `DROP TABLE` — Destroy table & schema; `TRUNCATE TABLE` — Fast-wipe all rows while keeping schema.

### 4.3 DML — Data Manipulation Language (Write Operations)
```sql
INSERT INTO customers (email, country_code) VALUES ('ana@example.com', 'MX');

UPDATE orders SET amount_cents = 1500 WHERE order_id = 42; -- ALWAYS check WHERE!

DELETE FROM orders WHERE order_id = 42;

-- Upsert (PostgreSQL): Insert or update if conflict on unique key
INSERT INTO customers (email, country_code)
VALUES ('ana@example.com', 'US')
ON CONFLICT (email) DO UPDATE SET country_code = EXCLUDED.country_code;
```

### 4.4 DQL — Data Query Language (Joins, CTEs & Window Functions)
- **Joins:**
  - `INNER JOIN`: Only matching rows in both tables.
  - `LEFT JOIN`: All rows from left table + matching right rows (`NULL` if no match—vital for finding missing records!).
  - `RIGHT JOIN`: Mirror of `LEFT JOIN`.
  - `FULL OUTER JOIN`: All rows from both sides.
  - `CROSS JOIN`: Cartesian product ($|A| \times |B|$).
- **CTEs (`WITH`) & Window Functions (`OVER`) — Essential for Data Science Feature Engineering:**
  ```sql
  WITH monthly_spend AS (
      SELECT
          customer_id,
          DATE_TRUNC('month', ordered_at) AS month,
          SUM(amount_cents) / 100.0       AS revenue
      FROM orders
      GROUP BY 1, 2
  )
  SELECT
      customer_id,
      month,
      revenue,
      -- Window function preserves rows while computing across partitions!
      LAG(revenue) OVER (PARTITION BY customer_id ORDER BY month)  AS prev_month_rev,
      SUM(revenue) OVER (PARTITION BY customer_id ORDER BY month)  AS cumulative_rev,
      ROW_NUMBER() OVER (PARTITION BY month ORDER BY revenue DESC) AS monthly_rank
  FROM monthly_spend
  ORDER BY month DESC, monthly_rank ASC;
  ```
- **Null & Conditional Helpers:**
  - `COALESCE(col, 0)` — Returns first non-`NULL` value.
  - `NULLIF(denom, 0)` — Prevents division-by-zero (`x / NULLIF(y, 0)`).
  - `CASE WHEN cond THEN val1 ELSE val2 END` — Conditional column logic.
  - **Null Trap:** `col = NULL` is *always* `UNKNOWN` (falsy). Always write `col IS NULL` / `col IS NOT NULL`.
- **TCL (Transactions):** `BEGIN; ... COMMIT;` (atomic all-or-nothing) or `ROLLBACK;` (undo).

---

## 5. Java Complete Dictionary

### 5.1 Why Java Matters in Your Curriculum
Java (`Q4–Q5`) enforces **compile-time static typing**, explicit **memory/object contracts**, and runs on the **JVM (Java Virtual Machine)**—which executes both Java and **Scala / Apache Spark** (`Q10`).

### 5.2 Anatomy of a Java File & Tab/Brace Rules
In Java, **curly braces `{ }` define scope** (unlike Python tabs). Tabs/4-space indents mirror brace nesting depth:
```java
package com.datascience.core;           // Namespace matching folder path

import java.util.List;                    // External class import

public class ModelEvaluator {             // Must match filename: ModelEvaluator.java
    private final double threshold;       // Instance field (encapsulated, immutable)

    public ModelEvaluator(double threshold) { // Constructor (runs on `new`)
        this.threshold = threshold;       // `this` disambiguates field vs parameter
    }

    public boolean isPositive(double prob) {  // Method returning primitive boolean
        return prob >= this.threshold;
    }

    // JVM entry point:
    // public = visible to JVM | static = runs without object instance
    // void = returns nothing  | String[] args = CLI arguments
    public static void main(String[] args) {
        ModelEvaluator eval = new ModelEvaluator(0.5);
        List<Double> scores = List.of(0.2, 0.85, 0.51);
        long positives = scores.stream()
            .filter(eval::isPositive)     // Method reference / Lambda pipeline
            .count();
        System.out.println("Positives: " + positives);
    }
}
```

### 5.3 Complete Java Keyword & Construct Dictionary

#### A. Primitive Types (Stored Directly as Values) vs. Reference Types (Heap Pointers)
| Primitives (lowercase, fixed size, never `null`) | Wrapper / Reference Equivalent (Objects, nullable, usable in Generics) |
|---|---|
| `byte` (8-bit), `short` (16-bit), `int` (32-bit), `long` (64-bit) | `Byte`, `Short`, `Integer`, `Long` |
| `float` (32-bit), `double` (64-bit IEEE 754) | `Float`, `Double` |
| `boolean` (`true`/`false`), `char` (16-bit Unicode) | `Boolean`, `Character`, `String` (immutable text) |
- **Equality Rule:** Use `==` for primitives (`a == b`), **`.equals()`** for objects/Strings (`s1.equals(s2)`, because `==` compares memory addresses!).

#### B. Access & Non-Access Modifiers
- `public` — Accessible everywhere.
- `private` — Accessible only inside the declaring class (core of encapsulation).
- `protected` — Accessible within same package + subclasses.
- `static` — Belongs to the **class**, not individual object instances.
- `final` — On variable: constant reference (cannot reassign); on method: cannot override; on class: cannot subclass.
- `abstract` — Class cannot be instantiated directly; method has no body (subclasses must implement).

#### C. OOP Pillars & Contracts
- **`class` / `new`** — Blueprint and heap instantiation.
- **`extends`** — Single inheritance (`class NeuralNet extends BaseModel`).
- **`interface` / `implements`** — Pure behavioral contract; a class can implement *many* interfaces (`class FastModel implements Trainable, Serializable`).
- **`@Override`** — Compiler-checked annotation ensuring you actually match a parent/interface method signature.

#### D. Core Collections Framework (`java.util.*`, Backed by Q4 Data Structures)
| Interface | Standard Implementation | Underlying Structure & Complexity |
|---|---|---|
| `List<T>` | `ArrayList<T>` | Resizable array: $O(1)$ random access, amortized $O(1)$ append |
| `Map<K, V>` | `HashMap<K, V>` | Hash table: $O(1)$ avg `get`/`put` |
| `Set<T>` | `HashSet<T>` / `TreeSet<T>` | Hash table $O(1)$ / Red-Black BST $O(\log n)$ sorted |
| `Deque<T>` | `ArrayDeque<T>` | Circular array for Stack (`push`/`pop`) & Queue (`offer`/`poll`) |

#### E. Generics, Exceptions & Streams
- **Generics (`<T>`):** Compile-time type parameterization (`List<String>` catches type bugs before runtime).
- **Exceptions:** `try { ... } catch (IOException e) { ... } finally { ... }` — Checked exceptions (`IOException`) force explicit handling or `throws` declaration; unchecked (`NullPointerException`, `IllegalArgumentException`) signal logic bugs.
- **Streams & Lambdas (`->`):** Functional pipeline processing (`list.stream().filter(x -> x > 0).map(x -> x * 2).toList()`)—this exact paradigm evolves into **Scala/Spark** transformations in Year 4!
