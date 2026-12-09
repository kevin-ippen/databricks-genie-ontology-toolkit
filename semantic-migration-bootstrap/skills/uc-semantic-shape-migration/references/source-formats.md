# Source Format Notes

What to extract, where it lives, and the traps that make a naive translation wrong. Treat every trap as a reason to mark the construct `partial`, `manual`, or `blocked` until reconciled.

When the bootstrap has run, Power BI models are already extracted into `smb_semantic_objects`, `smb_relationships`, `smb_report_visuals` and `smb_synonyms` (see [bootstrap-handoff.md](bootstrap-handoff.md)). Read those tables instead of re-parsing files, and open the staged file only to cite evidence or check something the parser flagged. The bootstrap parses **Power BI only**; Tableau, LookML, dbt and SQL files are staged and classified, and you read them directly.

## Power BI (TMDL / BIM / PBIP / PBIT / DAX)
* **Read**: `definition/tables/*.tmdl`, `relationships.tmdl`, `roles/*.tmdl`, `cultures/*` (synonyms/linguistic schema), `perspectives`; or `model.bim` JSON; or the `DataModelSchema` entry of a `.pbit`. A `.pbix` model is compressed and unreadable - ask for `.pbit` or PBIP.
* **Extract**: tables/partitions (M or SQL source), columns, calculated columns, measures + `formatString` + `displayFolder`, relationships (`crossFilteringBehavior`, `isActive`, cardinality), hierarchies, calculation groups, RLS role filters, OLS.
* **Traps**: `CALCULATE` filter modification and context transition; `ALL/ALLEXCEPT/ALLSELECTED/REMOVEFILTERS` (often `visual_or_context_logic`); `USERELATIONSHIP` on inactive relationships (= role-playing join); bidirectional filtering hides M:N fan-out; iterators (`SUMX`) over a table = LOD at that table's grain; `DIVIDE` -> NULL-safe ratio; time intelligence assumes a marked date table; calculation groups multiply measures; `USERPRINCIPALNAME()` RLS -> UC row filter/ABAC; Power Query steps (`Table.SelectRows`, `Table.AddColumn`, renames) mean the metric view needs a `v_<table>` source view, not the raw table.
* **Also trap**: `TREATAS` / `CROSSFILTER` / `KEEPFILTERS` change filter propagation; `FILTER` over a table and table functions (`SUMMARIZE`, `ADDCOLUMNS`) build virtual tables at their own grain; field parameters (`NAMEOF`) and dynamic format strings are user-facing switches with no metric view equivalent; a measure that references other measures inherits their context behavior (check `depends_on`).
* **Translation**: route through [conversion-routing.md](conversion-routing.md) (`/importBI` first). This skill decides *what* to build and *whether* it is safe.

## Looker (LookML)
* **Read**: `*.model.lkml`, `*.view.lkml`, `*.explore.lkml`, `manifest.lkml`, refinements (`+view`), extends.
* **Extract**: `sql_table_name`/derived tables, dimensions, dimension_groups (timeframes), measures (`type`, `sql`, `filters`), `primary_key`, explore joins (`relationship`, `type`, `sql_on`), `always_filter`, `sql_always_where`, `access_filter`, `required_access_grants`, labels/descriptions/`group_label`.
* **Traps**: symmetric aggregates silently fix fan-out - the raw join may not be safe; `relationship:` is declared, not proven; `type: number` measures are post-aggregate composed measures; `filters:` on measures = `FILTER (WHERE ...)`; PDT/derived tables may need gold tables; Liquid templating and `parameter` fields are context-dependent; `access_filter` -> row filter.

## Tableau (TWB / TDS / TDSX / Hyper)
* **Read**: XML `datasource`, `connection`, `relation`, `object-graph` (relationships), `column` with `calculation formula`, `group`, `set`, `parameter`.
* **Extract**: logical vs physical layer, relationship fields, calculated fields, LODs, sets/groups/bins, parameters, user filters, data source filters, extract filters.
* **Traps**: relationships (noodles) aggregate per table and change join behavior by viz context - treat as conditional fan-out; `FIXED/INCLUDE/EXCLUDE` LOD semantics differ in filter order (context filters vs dimension filters); table calcs (`WINDOW_*`, `RUNNING_*`, `LOOKUP`) are viz-scoped -> `non_native` or window measure only with explicit order; `USERNAME()`/`ISMEMBEROF()` -> UC security; extract filters change totals.

## dbt MetricFlow / semantic YAML
* **Read**: `semantic_models:`, `metrics:`, `saved_queries:`, `time_spine`, model SQL + `schema.yml` tests.
* **Extract**: entities (primary/foreign/unique/natural), dimensions (categorical/time + granularity), measures (`agg`, `expr`, `agg_time_dimension`, `non_additive_dimension`), metrics (`simple`, `ratio`, `derived`, `cumulative`, `conversion`), filters, dbt tests as quality evidence.
* **Traps**: closest structural match - still profile; `non_additive_dimension` = semi-additive window measure; `cumulative` window/grain_to_date semantics; `conversion` metrics usually `manual`; `unique`/`relationships` tests are evidence but only at test time.

## SSAS (Tabular / Multidimensional)
* **Tabular**: same as Power BI (TMSL/BIM).
* **Multidimensional**: cubes, measure groups (one per fact grain -> separate metric views), dimension usage matrix (regular/referenced/many-to-many/fact), attribute relationships, MDX calculated members and scope assignments.
* **Traps**: MDX `SCOPE` assignments and calculated members are context-dependent (`manual`); many-to-many dimension usage = bridge pattern; parent-child dims = ragged hierarchy pattern; `LastNonEmpty` and other semi-additive aggregations = window measures with `semiadditive`.

## Glossaries / docs (SharePoint, Confluence, Google Docs, spreadsheets, strategy decks)
* **Read**: `smb_documents` (text already extracted by the bootstrap). For files it could not parse, read the staged copy, or the original through the Microsoft 365 connector if the user has enabled it.
* **Extract**: terms, definitions, acronyms, owners, formulas in prose, examples, related terms, policies, decisions.
* **Traps**: prose formulas are ambiguous - capture verbatim and mark `needs_review`; same term defined differently across docs -> collision register; documents assert authority ("approved by X") - record as `claimed`, not verified; stale pages - record last-modified.

## SQL / dbt projects (no semantic layer)
* **Extract**: model DAG, final-layer models (likely report datasets), `GROUP BY` grains, repeated aggregate expressions (metric candidates), `CASE` buckets (dimension candidates), `WHERE` business filters, `COMMENT`s, constraints.
* **Traps**: the same metric re-implemented with different filters across models (collision); fixed-grain report tables should become views/MVs, not metric views; window functions in final models may encode report-specific logic.

## Dashboard inventories (any BI tool)
* **Extract**: dashboards, tiles, underlying queries/datasets, filters, usage, owners. For Power BI, `smb_report_visuals` lists every field each visual uses.
* **Use**: usage signal and reference outputs for reconciliation; canonical questions for benchmarks. Do not migrate visuals as semantics. Measures no visual uses are still in scope unless the user narrows it, but rank lower.

## Mixed corpora
Inventory each format separately, then merge in the vocabulary step. Prefer the format with executable logic (DAX/LookML/MetricFlow) as the expression source and docs as the definition source; a disagreement between them is a collision, not a tie-break.
