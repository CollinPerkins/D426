# D426 — One-Page Exam Review

## Architecture
- **Query Processor** = interprets + optimizes queries
- **Storage Manager** = low-level file commands + indexes
- **Transaction Manager** = concurrency + failure recovery
- **DBA** = security + access + availability

## Design Phases
- **Analysis** → entities, relationships, attributes (no specific DB)
- **Logical** → tables, keys, columns (specific DB) + normalization
- **Physical** → indexes, table structures → **data independence** (never affects results)

## SQL Sublanguages
- **DDL** = CREATE, ALTER, DROP | **DQL** = SELECT | **DML** = INSERT, UPDATE, DELETE
- **DCL** = GRANT, REVOKE | **DTL** = COMMIT, ROLLBACK

## Key Statements
- `UPDATE` / `DELETE` without `WHERE` → affects **ALL rows**
- `TRUNCATE` ≈ DELETE without WHERE | `MERGE` = source → target
- `DROP TABLE` = deletes table + all data

## Data Types
- **TINYINT**(1B) → **SMALLINT**(2B) → **MEDIUMINT**(3B) → **INT**(4B) → **BIGINT**(8B)
- **VARCHAR(N)**, **DECIMAL(M,D)**, **DATE**

## Operators
- `BETWEEN min AND max` = inclusive range
- `LIKE`: `%` = any chars, `_` = exactly one char

## Aggregates
- **COUNT, MIN, MAX, SUM, AVG** → work on WHERE-filtered rows
- **GROUP BY** groups → **HAVING** filters groups → **ORDER BY** (+ DESC) sorts

## Keys
- **PK**: stable, simple, meaningless | **Simple** (1 col) vs **Composite** (multi-col)
- **Artificial key** = auto-increment integer when no natural key exists
- **Foreign key** = references a PK (same data type) | **Candidate key** = unique + minimal

## Referential Integrity Actions
- **RESTRICT** = reject | **SET NULL** | **SET DEFAULT** | **CASCADE** = propagate changes

## Joins
- **INNER** = matching only | **LEFT** = all left + matching right | **RIGHT** = all right + matching left
- **FULL** = all rows both sides | **CROSS** = Cartesian product (no ON)
- **Outer join** = LEFT/RIGHT/FULL | **Equijoin** = uses `=` | **Self-join** = table to itself

## Views
- **Materialized view** = stored data, needs refresh | **WITH CHECK OPTION** = rejects invalid inserts/updates

## ER Modeling
- **Entity** → table | **Relationship** → FK | **Attribute** → column
- **Crow's foot**: ○ = zero, | = one, ⋔ = many
- **Supertype/Subtype** linked by **IsA** | **Partition** = mutually exclusive subtypes

## Analysis Steps: 1) Discover entities/rels/attrs → 2) Cardinality → 3) Strong/weak → 4) Supertypes/subtypes
## Logical Steps: 5) Impl entities → 6) Impl relationships → 7) Impl attributes → 8) Normal form

## Normalization
- **3NF**: non-key col A depends on B → B is unique
- **BCNF** ("Gold Standard"): ANY col A depends on B → B is unique (stricter than 3NF)
- BCNF ideal for frequent inserts/updates/deletes
- **Normalization** = decompose to reduce redundancy | **Denormalization** = merge to add redundancy

## Physical Design
- **Heap** = no order, fast inserts | **Sorted** = ordered by sort col | **Hash** = buckets via hash | **Cluster** = interleaved tables
- **Table scan** = no index | **Index scan** = uses index | **Hit ratio** = % rows selected
- **Dense index** = entry/row | **Sparse index** = entry/block
- **Bitmap index** = grid of bits | **Tablespace** = maps tables to file
