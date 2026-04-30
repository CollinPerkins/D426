# D426 Database Management — Cheat Sheet

---

## 1. Database Fundamentals

### Key Roles

- **Database Administrator (DBA)** — Secures the database; enforces user access procedures and system availability
- **Authorization** — Limits user access to specific tables, columns, or rows
- **Business Rules** — Policies specific to a particular database that ensure data consistency

### Database Architecture

| Component | Purpose |
|---|---|
| **Query Processor** | Interprets queries, creates execution plans, performs **query optimization**, returns results |
| **Storage Manager** | Translates query instructions into low-level file-system commands; uses **indexes** for fast lookups |
| **Transaction Manager** | Ensures proper transaction execution; prevents conflicts between concurrent transactions; restores DB to consistent state on failure |

### Design Phases

| Phase | Focus | Key Concept |
|---|---|---|
| **Analysis** (Conceptual Design) | Entities, relationships, attributes — no specific DB system | Also called ER modeling or requirements definition |
| **Logical Design** | Convert ER model to tables, keys, columns for a specific DB system | Includes normalization |
| **Physical Design** | Indexes, table organization on storage media | **Data independence**: physical design never affects query results |

---

## 2. Relational Model Terminology

| Formal Term | Also Called | Also Called |
|---|---|---|
| **Relation** | Table | File |
| **Tuple** | Row | Record |
| **Attribute** | Column | Field |

- A **tuple** is an ordered collection of elements: `(a, b, c) != (c, b, a)`
- A **table** has a name, a fixed sequence of columns, and a varying set of rows
- A **cell** is a single column of a single row
- Rows have **no inherent order** (a table is a set of rows)
- An **empty table** has columns but zero rows

---

## 3. SQL Basics

### SQL Element Types

| Type | Description | Examples |
|---|---|---|
| **Literals** | Explicit string, numeric, or binary values | `'Hello'`, `123`, `x'0fa2'` |
| **Keywords** | Reserved words with special meaning | `SELECT`, `FROM`, `WHERE` |
| **Identifiers** | Database object names | `City`, `Name`, `Population` |
| **Comments** | Ignored by parser | `-- single line` / `/* multi-line */` |

### Five SQL Sublanguages

| Sublanguage | Full Name | Purpose |
|---|---|---|
| **DDL** | Data Definition Language | Define structure (CREATE, ALTER, DROP) |
| **DQL** | Data Query Language | Retrieve data (SELECT) |
| **DML** | Data Manipulation Language | Manipulate data (INSERT, UPDATE, DELETE) |
| **DCL** | Data Control Language | Control user access (GRANT, REVOKE) |
| **DTL** | Data Transaction Language | Manage transactions (COMMIT, ROLLBACK) |

### CRUD Operations

| Operation | SQL Statement |
|---|---|
| **Create** | `INSERT` — inserts rows into a table |
| **Read** | `SELECT` — retrieves data from a table |
| **Update** | `UPDATE` — modifies data in a table |
| **Delete** | `DELETE` — deletes rows from a table |

---

## 4. Data Types

### Integer Types

| Type | Storage | Signed Range |
|---|---|---|
| **TINYINT** | 1 byte | -128 to 127 |
| **SMALLINT** | 2 bytes | -32,768 to 32,767 |
| **MEDIUMINT** | 3 bytes | -8,388,608 to 8,388,607 |
| **INT / INTEGER** | 4 bytes | -2,147,483,648 to 2,147,483,647 |
| **BIGINT** | 8 bytes | -2^63 to 2^63 - 1 |

### Other Common Types

| Type | Description |
|---|---|
| **VARCHAR(N)** | Variable-length string, 0 to N characters |
| **DECIMAL(M, D)** | Numeric with M total digits, D after decimal |
| **DATE** | Stores year, month, day |

---

## 5. Key SQL Statements

### DDL — Table Management

```sql
-- Create a table
CREATE TABLE TableName (
  Column1 INT,
  Column2 VARCHAR(50),
  Column3 DATE
);

-- Drop (delete) a table and all its data
DROP TABLE TableName;

-- Alter a table (add/drop/modify columns)
ALTER TABLE TableName ADD ColumnName DataType;
ALTER TABLE TableName DROP COLUMN ColumnName;
```

### DML — Data Manipulation

```sql
-- Insert
INSERT INTO TableName (Col1, Col2) VALUES (val1, val2);

-- Update (omitting WHERE updates ALL rows)
UPDATE TableName SET Col1 = value WHERE condition;

-- Delete (omitting WHERE deletes ALL rows)
DELETE FROM TableName WHERE condition;

-- Truncate (delete all rows, similar to DELETE without WHERE)
TRUNCATE TABLE TableName;

-- Merge (select from source, insert into target)
MERGE INTO target USING source ON condition ...;
```

---

## 6. Operators

### Arithmetic Operators

| Operator | Description | Example | Result |
|---|---|---|---|
| `+` | Add | `4 + 3` | `7` |
| `- (unary)` | Negate | `-(-2)` | `2` |
| `- (binary)` | Subtract | `11 - 5` | `6` |
| `*` | Multiply | `3 * 5` | `15` |
| `/` | Divide | `4 / 2` | `2` |
| `%` | Modulo | `5 % 2` | `1` |
| `^` | Power | `5^2` | `25` |

### Comparison Operators

| Operator | Meaning |
|---|---|
| `=` | Equal |
| `!=` | Not equal |
| `<` | Less than |
| `<=` | Less than or equal |
| `>` | Greater than |
| `>=` | Greater than or equal |

### Special Operators

- **BETWEEN**: `value BETWEEN min AND max` (equivalent to `value >= min AND value <= max`)
- **LIKE**: Pattern matching with wildcards
  - `%` matches **any number** of characters — `'L%t'` matches "Lt", "Lot", "Lift"
  - `_` matches **exactly one** character — `'L_t'` matches "Lot", "Lit" but not "Lt" or "Loot"

---

## 7. Built-in Functions

### Scalar Functions

| Function | Description | Example | Result |
|---|---|---|---|
| `ABS(n)` | Absolute value | `ABS(-5)` | `5` |
| `LOWER(s)` | Lowercase string | `LOWER('MySQL')` | `'mysql'` |
| `TRIM(s)` | Remove leading/trailing spaces | `TRIM('  test  ')` | `'test'` |
| `HOUR(t)` | Extract hour | `HOUR('22:11:45')` | `22` |
| `MINUTE(t)` | Extract minute | `MINUTE('22:11:45')` | `11` |
| `SECOND(t)` | Extract second | `SECOND('22:11:45')` | `45` |

### Aggregate Functions

| Function | Description |
|---|---|
| `COUNT()` | Number of rows |
| `MIN()` | Minimum value |
| `MAX()` | Maximum value |
| `SUM()` | Sum of all values |
| `AVG()` | Arithmetic mean |

- Aggregates process all rows matching the `WHERE` clause (or all rows if no `WHERE`)
- **GROUP BY** groups rows; **HAVING** filters groups (comes after GROUP BY, before ORDER BY)
- **ORDER BY** sorts results; add **DESC** for descending order

---

## 8. Keys & Constraints

### Primary Keys

- **Primary Key** — Column(s) that uniquely identify a row
- **Simple PK** — Single column
- **Composite PK** — Multiple columns
- **Auto-increment** — Numeric column with automatically incrementing values on insert

**Good primary key properties**: **Stable** (doesn't change), **Simple** (small/easy to store), **Meaningless** (no descriptive info)

- **Artificial Key** — Designer-created single-column PK (usually auto-increment integer) when no natural key exists; inherently stable, simple, meaningless

### Foreign Keys & Referential Integrity

- **Foreign Key** — Column(s) referring to a primary key (same data type, names can differ)
- **Foreign Key Constraint** — Uses `FOREIGN KEY` + `REFERENCES` keywords; rejects violations

### Referential Integrity Actions

| Action | Behavior |
|---|---|
| **RESTRICT** | Reject the violating operation |
| **SET NULL** | Set invalid foreign keys to `NULL` |
| **SET DEFAULT** | Set invalid foreign keys to default value |
| **CASCADE** | Propagate primary key changes to foreign keys |

### Other Constraints

- Constraints are rules enforced via `CREATE TABLE`
- Add/drop with `ALTER TABLE ... ADD/DROP/CHANGE`

---

## 9. Joins

| Join Type | Behavior |
|---|---|
| **INNER JOIN** | Only matching rows from both tables |
| **LEFT JOIN** | All left rows + matching right rows (NULLs for unmatched) |
| **RIGHT JOIN** | All right rows + matching left rows (NULLs for unmatched) |
| **FULL JOIN** | All rows from both tables (NULLs for unmatched on either side) |
| **CROSS JOIN** | All combinations of rows (no ON clause) — Cartesian product |

- **Outer join** = any join that includes unmatched rows (LEFT, RIGHT, FULL)
- **Equijoin** — Compares with `=` (most joins are equijoins)
- **Non-equijoin** — Compares with `<`, `>`, etc.
- **Self-join** — A table joined to itself
- **UNION** — Combines two result sets into one table

### Aliases & Subqueries

- **Alias** — Temporary name for a column or table using `AS` keyword
- **Subquery** (nested/inner query) — A query within another SQL query

---

## 10. Views

- **View** — A virtual table defined by a SELECT query
- **Materialized View** — A view where data is physically stored; must be **refreshed** when base tables change
- **WITH CHECK OPTION** — Rejects inserts/updates that don't satisfy the view's WHERE clause

---

## 11. Entity-Relationship (ER) Modeling

### Core Objects

| Object | Definition | Becomes in Logical Design |
|---|---|---|
| **Entity** | Person, place, product, concept, or activity | Table |
| **Relationship** | Statement linking two entities | Foreign key |
| **Attribute** | Descriptive property of an entity | Column |

### Types vs. Instances

| Concept | Type (set) | Instance (element) |
|---|---|---|
| Entity | All employees | Employee "Sam Snead" |
| Relationship | Employee-Manages-Dept | "Maria Rodriguez manages Sales" |
| Attribute | All salaries | $35,000 |

### Cardinality

- **Relationship maximum** — Greatest number of instances of one entity that can relate to one instance of another
- **Relationship minimum** — Least number of instances
- **Crow's foot notation**: Circle = zero, short line = one, three short lines = many

### Special Entity Types

- **Reflexive relationship** — Entity relates to itself
- **Supertype / Subtype** — Subtype is a subset of supertype (e.g., Manager is a subtype of Employee)
- **IsA relationship** — The identifying relationship for subtypes
- **Partition** — Group of mutually exclusive subtype entities
- **Intangible entity** — Documented in the model but not tracked with data

### Analysis Steps (1-4)

1. Discover entities, relationships, and attributes
2. Determine cardinality
3. Distinguish strong and weak entities
4. Create supertype and subtype entities

### Logical Design Steps (5-8)

5. Implement entities
6. Implement relationships
7. Implement attributes
8. Apply normal form

---

## 12. Normalization

- **Functional dependence** — Column A depends on column B
- **Redundancy** — Repetition of related values in a table
- **Normal forms** — Rules for designing tables with less redundancy
- **Candidate key** — Simple or composite column that is **unique and minimal**
- **Non-key column** — Not contained in any candidate key

### Normal Forms

| Form | Rule |
|---|---|
| **Third Normal Form (3NF)** | Whenever a **non-key** column A depends on column B, then B is unique |
| **Boyce-Codd Normal Form (BCNF)** | Whenever **any** column A depends on column B, then B is unique ("Gold Standard") |

- **BCNF** = 3NF but without the "non-key" restriction — it's stricter
- BCNF is ideal for tables with **frequent inserts, updates, and deletes**
- **Trivial dependency** — When columns of A are a subset of B, A always depends on B
- **Normalization** — Decomposing a table into higher normal form to eliminate redundancy (last step of logical design)
- **Denormalization** — Intentionally introducing redundancy by merging tables

---

## 13. Physical Design

### Table Structures

| Structure | Description | Best For |
|---|---|---|
| **Heap Table** | No row order imposed | Fast inserts / bulk loading |
| **Sorted Table** | Rows ordered by a sort column | Range queries |
| **Hash Table** | Rows assigned to buckets via hash function (e.g., modulo) | Exact-match lookups |
| **Table Cluster** | Interleaves rows of 2+ tables in same storage area | Joins on clustered tables |

### Indexes

- **Table scan** — Reads table blocks directly without an index
- **Index scan** — Reads index blocks sequentially to locate needed table blocks
- **Hit ratio** (filter factor / selectivity) — % of table rows selected by a query
- **Binary search** — Repeatedly splits the index in two to find the search value

| Index Property | Description |
|---|---|
| **Dense index** | Entry for every table **row** |
| **Sparse index** | Entry for every table **block** |

### Index Types

| Type | Description |
|---|---|
| **Hash index** | Entries assigned to buckets |
| **Bitmap index** | Grid of bits (ones and zeros) |
| **Logical index** | Index on logical expressions |
| **Function index** | Index on function results |

### Storage

- **Tablespace** — Maps one or more tables to a single file (`CREATE TABLESPACE`)
- **Storage engine / storage manager** — Translates query processor instructions into low-level storage commands

```sql
-- Create an index
CREATE INDEX IndexName ON TableName (Column1, Column2, ..., ColumnN);
```

---

## Key Reminders

- **Data independence** — Physical design never affects query results
- **MongoDB** — NoSQL, open source database
- **API** — Application programming interface; simplifies SQL usage with general-purpose languages
- **MySQL Command-Line Client** — Text interface included with MySQL Server; returns error codes for invalid SQL
