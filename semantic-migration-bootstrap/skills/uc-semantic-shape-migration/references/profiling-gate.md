# Grain, Join, and Fan-out Profiling Gate

All queries are read-only. Run on a bounded slice first (one partition, recent period, or `TABLESAMPLE`), then full scope only for joins headed to `ready_to_generate`. Replace `<...>` placeholders; never interpolate untrusted strings - use identifiers from the inventory only.

## 1. Grain / key uniqueness

```sql
SELECT COUNT(*) AS rows,
       COUNT(DISTINCT <k1>, <k2>) AS distinct_keys,
       COUNT(*) - COUNT(DISTINCT <k1>, <k2>) AS dup_rows,
       SUM(CASE WHEN <k1> IS NULL OR <k2> IS NULL THEN 1 ELSE 0 END) AS null_key_rows
FROM <catalog>.<schema>.<table>;
```
Pass: `dup_rows = 0` and `null_key_rows = 0` (or nulls explained). Repeat grouped by partition/scenario keys (e.g. `GROUP BY <scenario_col>`) - global uniqueness can hide per-partition duplicates.

SCD2 / effective-dated dims: test uniqueness of `(business_key, effective_from)` and non-overlap:

```sql
SELECT COUNT(*) AS overlapping
FROM <dim> a JOIN <dim> b
  ON a.<bk> = b.<bk> AND a.<sk> <> b.<sk>
 AND a.<eff_from> < COALESCE(b.<eff_to>, '9999-12-31')
 AND b.<eff_from> < COALESCE(a.<eff_to>, '9999-12-31');
```

## 2. Join cardinality and referential integrity

```sql
WITH f AS (SELECT <fk> AS k, COUNT(*) AS n FROM <fact> GROUP BY <fk>),
     d AS (SELECT <pk> AS k, COUNT(*) AS n FROM <dim> GROUP BY <pk>)
SELECT
  MAX(d.n)                                        AS max_dim_rows_per_key,   -- must be 1 for many-to-one
  SUM(CASE WHEN d.k IS NULL THEN f.n ELSE 0 END)  AS orphan_fact_rows,
  SUM(CASE WHEN f.k IS NULL THEN 1 ELSE 0 END)    AS fact_rows_null_fk
FROM f LEFT JOIN d ON f.k = d.k;
```

Fan-out check (pre vs post join):

```sql
SELECT (SELECT COUNT(*) FROM <fact>) AS pre_rows,
       (SELECT COUNT(*) FROM <fact> f LEFT JOIN <dim> d ON f.<fk> = d.<pk>) AS post_rows;
```
Pass for a many-to-one claim: `max_dim_rows_per_key = 1` and `post_rows = pre_rows`, per relevant partition and effective-date condition (include the temporal predicate in the join when SCD2).

Measure sanity: `SUM(<measure>)` before vs after join must match.

## 3. Evidence record (attach to the relationship in the IR)

`relationship_urn`, `left`, `right`, `keys`, `partition_keys`, `declared_cardinality (source)`, `measured_cardinality`, `max_rows_per_key`, `orphan_rate`, `pre_rows`, `post_rows`, `query_ids / run timestamp`, `sample_scope`, `verdict (pass|fail|unprofiled)`.

Every join needs a verdict, whatever its YAML says. Omitting `cardinality` declares `many_to_one` (the default), so an unprofiled join without a hint is exactly as unsafe as one with it. `rely.at_most_one_match: true` is the one assertion the engine does not check at runtime (fan-out gives wrong results): it needs `verdict = pass` on full scope. A `one_to_many` join needs the reverse check: each joined row matches at most one source row.

## 4. Pattern routing

| Pattern detected | Route |
| --- | --- |
| Many-to-one star | Fact as source; dims join `many_to_one` (default) |
| Entity with facts at finer grains (customer -> orders -> lines) | Entity as source; facts join `one_to_many` (nested if needed; all joins in a one-to-many subtree share that cardinality); spec 1.1, DBR 18.1+ |
| Role-playing dimension | One separately named join per role (e.g. `order_date`, `ship_date`) |
| Sibling facts sharing a dimension (constellation) | One `one_to_many` view from the shared entity, or separate fact metric views, each with a MANY TO ONE UC relationship (Beta) to the shared dimension metric view; never a relationship fact-to-fact |
| Many-to-many | Bridge table joined `one_to_many`, each side measured at its own grain; profile the bridge keys |
| Conditional fan-out | `blocked` or `manual_design`; workaround unsafe unless reconciliation covers totals, subtotals, and filter behavior |
| Temporal / SCD2 | Preserve effective-date logic; provide current and as-was access patterns |
| Parent-child / ragged hierarchy | Fixed level columns + closure/bridge table for descendant rollups |
| Aggregate-of-aggregate | LOD pattern or pre-aggregated source at correct grain |
| Bidirectional / symmetric-aggregate source behavior | Treat as hidden fan-out until profiled; document how the source suppressed it |

## 5. Gate outcome

For each candidate metric view report: grain statement, keys, per-join verdict, routing decision, and remaining risks. Any `fail` or `unprofiled` join keeps the view out of `ready_to_generate`.
