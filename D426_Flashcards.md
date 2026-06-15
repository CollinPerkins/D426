# D426 Database Management — Flashcards

> Cover the **A (Answer)** column and test yourself on each **Q (Question)**.

---

## Database Fundamentals

| # | Q | A |
|---|---|---|
| 1 | What does a Database Administrator (DBA) do? | Secures the database against unauthorized users; enforces access procedures and system availability |
| 2 | What is authorization in a database context? | Limiting specific users' access to specific tables, columns, or rows |
| 3 | What does the Query Processor do? | Interprets queries, creates execution plans, performs query optimization, returns results |
| 4 | What does the Storage Manager do? | Translates query processor instructions into low-level file-system commands; uses indexes for fast lookups |
| 5 | What does the Transaction Manager do? | Ensures proper transaction execution, prevents conflicts between concurrent transactions, restores DB on failure |
| 6 | What is a database application? | Software that helps business users interact with database systems |
| 7 | What is an API in the database context? | An Application Programming Interface that simplifies using SQL with a general-purpose language |
| 8 | What is MongoDB? | A NoSQL, open-source database |

---

## Relational Model

| # | Q | A |
|---|---|---|
| 9 | What are three synonyms for Table? | Table, File, Relation |
| 10 | What are three synonyms for Row? | Row, Record, Tuple |
| 11 | What are three synonyms for Column? | Column, Field, Attribute |
| 12 | What is a tuple? | An ordered collection of elements enclosed in parentheses — order matters |
| 13 | What is a cell? | A single column of a single row |
| 14 | Do rows in a table have inherent order? | No — a table is a set of rows with no inherent order |
| 15 | What is an empty table? | A table with columns but zero rows |
| 16 | What are business rules? | Rules based on business policy, specific to a particular database |

---

## SQL Basics

| # | Q | A |
|---|---|---|
| 17 | Name the 5 SQL sublanguages | DDL (definition), DQL (query), DML (manipulation), DCL (control), DTL (transaction) |
| 18 | What does DDL do? | Defines database structure (CREATE, ALTER, DROP) |
| 19 | What does DQL do? | Retrieves data (SELECT) |
| 20 | What does DML do? | Manipulates stored data (INSERT, UPDATE, DELETE) |
| 21 | What does DCL do? | Controls user access (GRANT, REVOKE) |
| 22 | What does DTL do? | Manages transactions (COMMIT, ROLLBACK) |
| 23 | What are the four types of SQL elements? | Literals, Keywords, Identifiers, Comments |
| 24 | How do you write a single-line comment in SQL? | `-- comment text` |
| 25 | How do you write a multi-line comment in SQL? | `/* comment text */` |
| 26 | What is the difference between DELETE and TRUNCATE? | Both delete all rows (without WHERE), but TRUNCATE has minor system-dependent differences |

---

## CRUD & Key Statements

| # | Q | A |
|---|---|---|
| 27 | What SQL statement inserts rows? | INSERT |
| 28 | What SQL statement retrieves data? | SELECT |
| 29 | What SQL statement modifies existing data? | UPDATE |
| 30 | What SQL statement removes rows? | DELETE |
| 31 | What happens if you omit WHERE in an UPDATE? | ALL rows in the table are updated |
| 32 | What happens if you omit WHERE in a DELETE? | ALL rows in the table are deleted |
| 33 | What does DROP TABLE do? | Deletes the entire table and all its data |
| 34 | What does ALTER TABLE do? | Adds, deletes, or modifies columns on an existing table |
| 35 | What does MERGE do? | Selects data from a source table and inserts into a target table; optionally updates or deletes existing target rows |

---

## Data Types

| # | Q | A |
|---|---|---|
| 36 | How much storage does INT use? | 4 bytes |
| 37 | How much storage does SMALLINT use? | 2 bytes |
| 38 | How much storage does TINYINT use? | 1 byte |
| 39 | How much storage does BIGINT use? | 8 bytes |
| 40 | What does VARCHAR(N) store? | Variable-length string of 0 to N characters |
| 41 | What does DECIMAL(M, D) mean? | M total digits, D digits after the decimal point |
| 42 | What does DATE store? | Year, month, and day |

---

## Operators & Functions

| # | Q | A |
|---|---|---|
| 43 | What does the `%` (modulo) operator return? | The integer remainder of division (e.g., 5 % 2 = 1) |
| 44 | What is BETWEEN equivalent to? | `value >= min AND value <= max` |
| 45 | In LIKE, what does `%` match? | Any number of characters (including zero) |
| 46 | In LIKE, what does `_` match? | Exactly one character |
| 47 | What does ABS() do? | Returns the absolute value |
| 48 | What does TRIM() do? | Removes leading and trailing spaces |
| 49 | Name the 5 aggregate functions | COUNT, MIN, MAX, SUM, AVG |
| 50 | What does HAVING do? | Filters groups after GROUP BY (like WHERE but for groups) |
| 51 | What does ORDER BY DESC do? | Sorts results in descending order |

---

## Keys & Constraints

| # | Q | A |
|---|---|---|
| 52 | What is a primary key? | A column (or group of columns) used to uniquely identify a row |
| 53 | Simple vs. composite primary key? | Simple = single column; Composite = multiple columns |
| 54 | What is an auto-increment column? | A numeric column that automatically gets an incrementing value on insert |
| 55 | What three properties make a good primary key? | Stable, Simple, Meaningless |
| 56 | What is an artificial key? | A designer-created single-column PK (usually auto-increment integer) when no natural key exists |
| 57 | What is a foreign key? | A column (or group) that refers to a primary key in another table |
| 58 | What is a candidate key? | A simple or composite column that is unique AND minimal |
| 59 | What is a non-key column? | A column not contained in any candidate key |
| 60 | What does RESTRICT do on referential integrity violation? | Rejects the operation |
| 61 | What does SET NULL do? | Sets invalid foreign keys to NULL |
| 62 | What does CASCADE do? | Propagates primary key changes to all matching foreign keys |
| 63 | What does SET DEFAULT do? | Sets invalid foreign keys to the column's default value |

---

## Joins

| # | Q | A |
|---|---|---|
| 64 | What does INNER JOIN return? | Only rows that match in both tables |
| 65 | What does LEFT JOIN return? | All left table rows + matching right rows (NULLs for unmatched right) |
| 66 | What does RIGHT JOIN return? | All right table rows + matching left rows (NULLs for unmatched left) |
| 67 | What does FULL JOIN return? | All rows from both tables (NULLs where no match on either side) |
| 68 | What does CROSS JOIN return? | Cartesian product — all possible combinations (no ON clause) |
| 69 | What is an outer join? | Any join that includes unmatched rows (LEFT, RIGHT, or FULL) |
| 70 | What is an equijoin? | A join that compares columns using `=` |
| 71 | What is a self-join? | A table joined to itself |
| 72 | What does UNION do? | Combines two result sets into one table |
| 73 | What is an alias? | A temporary name for a column or table, created with the AS keyword |
| 74 | What is a subquery? | A query nested inside another SQL query |

---

## Views

| # | Q | A |
|---|---|---|
| 75 | What is a materialized view? | A view where data is physically stored; must be refreshed when base tables change |
| 76 | What does WITH CHECK OPTION do? | Rejects inserts/updates that don't satisfy the view's WHERE clause |

---

## ER Modeling

| # | Q | A |
|---|---|---|
| 77 | What are the three objects in an ER model? | Entity, Relationship, Attribute |
| 78 | What is an entity? | A person, place, product, concept, or activity |
| 79 | What does an entity become in logical design? | A table |
| 80 | What does a relationship become in logical design? | A foreign key |
| 81 | What does an attribute become in logical design? | A column |
| 82 | What is a reflexive relationship? | An entity that relates to itself |
| 83 | What is crow's foot notation? | Circle = zero, short line = one, three short lines = many |
| 84 | What is a supertype entity? | An entity that has subtype entities as subsets (e.g., Employee) |
| 85 | What is a subtype entity? | A subset of a supertype (e.g., Manager is a subtype of Employee) |
| 86 | What is an IsA relationship? | The identifying relationship between supertype and subtype |
| 87 | What is a partition? | A group of mutually exclusive subtype entities |
| 88 | What is an intangible entity? | Documented in the model but not tracked with data in the database |
| 89 | What is relationship maximum? | Greatest number of instances of one entity that can relate to one instance of another |
| 90 | What is relationship minimum? | Least number of instances of one entity that can relate to one instance of another |

---

## Design Steps

| # | Q | A |
|---|---|---|
| 91 | What are the 4 analysis steps (in order)? | 1) Discover entities/relationships/attributes, 2) Determine cardinality, 3) Distinguish strong/weak entities, 4) Create supertype/subtype entities |
| 92 | What are the 4 logical design steps (in order)? | 5) Implement entities, 6) Implement relationships, 7) Implement attributes, 8) Apply normal form |
| 93 | What is data independence? | Physical design never affects query results |

---

## Normalization

| # | Q | A |
|---|---|---|
| 94 | What is functional dependence? | When one column's value is determined by another column |
| 95 | What is redundancy? | Repetition of related values in a table |
| 96 | What is Third Normal Form (3NF)? | Whenever a non-key column A depends on column B, then B is unique |
| 97 | What is Boyce-Codd Normal Form (BCNF)? | Whenever ANY column A depends on column B, then B is unique (the "Gold Standard") |
| 98 | How does BCNF differ from 3NF? | BCNF removes the "non-key" restriction — it applies to ALL columns, making it stricter |
| 99 | When is BCNF ideal? | Tables with frequent inserts, updates, and deletes |
| 100 | What is a trivial dependency? | When columns of A are a subset of B — A always depends on B |
| 101 | What is normalization? | Decomposing a table into higher normal form to eliminate redundancy |
| 102 | What is denormalization? | Intentionally introducing redundancy by merging tables |

---

## Physical Design

| # | Q | A |
|---|---|---|
| 103 | What is a heap table? | No row order; optimized for fast inserts and bulk loading |
| 104 | What is a sorted table? | Rows physically ordered by a sort column |
| 105 | What is a hash table? | Rows assigned to buckets via a hash function (e.g., modulo) |
| 106 | What is a table cluster? | Interleaves rows of 2+ tables in the same storage area |
| 107 | Table scan vs. index scan? | Table scan reads blocks directly; index scan reads index blocks to locate table blocks |
| 108 | What is hit ratio (filter factor / selectivity)? | Percentage of table rows selected by a query |
| 109 | Dense index vs. sparse index? | Dense = entry for every row; Sparse = entry for every block |
| 110 | What is a bitmap index? | A grid of bits (ones and zeros) |
| 111 | What is a tablespace? | A database object that maps one or more tables to a single file |
| 112 | What does a storage engine do? | Translates query processor instructions into low-level storage commands |
