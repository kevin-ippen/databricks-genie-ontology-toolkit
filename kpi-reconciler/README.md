# KPI Conflict Reconciler

**Why do three reports show three different numbers for the same KPI, and which one is right?** Four notebooks read the SQL and SSRS reports you already have, find every KPI that is defined more than one way, explain each difference (source, time window, filter, formula and so on), optionally measure how much each difference moves the number, and turn a data steward's decision into drafts: a KPI catalog row, a metric view YAML and a Page.

> Part of the [Genie Ontology Toolkit](../README.md). The drafts feed the [Semantic Migration Bootstrap](../semantic-migration-bootstrap/) (`kpi_catalog.csv`) and Unity Catalog metric views.

The tool finds and explains conflicts. **It does not decide which definition is right, and it applies nothing.** The reference definition is the one most reports use: the most common, not necessarily the correct one.

```mermaid
flowchart LR
    R["Report files<br/>.sql, .rdl,<br/>stored procedures"] --> E["00_extract<br/>kpi_versions"]
    E --> C["01_compare<br/>kpi_groups, kpi_conflicts,<br/>kpi_synonyms"]
    C --> M["02_measure (optional)<br/>kpi_gaps, kpi_gap_steps"]
    C --> D["03_decide<br/>kpi_decisions"]
    M --> D
    D --> O["Drafts<br/>catalog rows, metric view YAML,<br/>Pages, report changes"]
```

## Quick start

1. Put the report files in a Unity Catalog Volume folder: `.sql` files, SSRS `.rdl` files, and exported stored-procedure definitions (a report that calls a procedure you did not export is recorded as opaque).
2. Attach each notebook to **serverless** or a UC cluster. Each one installs its single dependency, `sqlglot==30.41.0`.
3. In each notebook, **Run all** once: the widgets appear and the run stops, asking for a catalog and schema. Set them and run again.

| Step | Notebook | Set | Writes (append-only) |
| --- | --- | --- | --- |
| 1 | `00_extract` | `01_source_dir`, `02_catalog`, `03_schema`, `04_dialect` (default `tsql`) | `kpi_versions`: one row per KPI found in a report |
| 2 | `01_compare` | `01_catalog`, `02_schema`, `03_run_id` (blank = latest), `04_synonyms_csv` (optional) | `kpi_groups`, `kpi_conflicts` (ranked, with causes), `kpi_synonyms` |
| 3 | `02_measure` (optional) | as above, plus `04_allow_row_reads`, `05_table_map_csv`, `06_param_values_json`, `07_slice_where`, `08_max_queries` | `kpi_gaps`, `kpi_gap_steps` |
| 4 | `03_decide` | `01_catalog`, `02_schema`, `03_run_id`, `04_decisions_csv`, `05_output_dir`, `06_table_map_csv`, `07_record` | `kpi_decisions`, plus draft files |

Every run gets a `run_id` and is stamped with `recon_lib_version`, so earlier runs stay comparable.

## What each step does

### 00_extract: find the KPIs

Parses every report into KPI versions: name, canonical formula, tables, filters, time basis, grain and unit. SQL is parsed with sqlglot in the dialect you choose; SSRS datasets, filters and textbox expressions are read with Python's standard XML parser. A report that can't be read is kept with its reason, not dropped.

### 01_compare: explain the conflicts

Groups versions by normalised KPI name (plus any synonyms you supply), picks the reference definition in each group, and compares every other definition to it. Each conflict lists its causes in a fixed order:

`source`, `time_basis`, `time_window`, `filter`, `aggregation`, `numerator`, `denominator`, `unit`, `null_handling`, `formula`, `grain`

It also lists one definition used under several names (`kpi_synonyms`). This step reads definitions only.

### 02_measure: how much each difference matters (optional)

Rebuilds the reference and the variant as queries on your Unity Catalog tables, then swaps the variant's parts for the reference's one at a time (source, then date filters, then other filters, then formula). That splits the gap into one contribution per cause; contributions plus `unexplained` equal the total gap.

* **Row reads are off by default.** With `04_allow_row_reads = no` it only plans and shows the queries.
* Report tables are mapped to Unity Catalog tables with a CSV of `source_table,uc_table`. A conflict on an unmapped table is `not_runnable`, with the reason.
* Report parameters (`@Start`) are bound from `06_param_values_json`; an unbound one makes the conflict `not_runnable`.
* `07_slice_where` adds one condition (for example one month) to every query; it is checked to be a single condition before anything runs.
* Statuses: `measured`, `values_agree` (different definitions, same value on this data), `no_value`, `failed`, `not_runnable`, `planned`.

### 03_decide: steward decisions and drafts

1. **No decisions file yet:** writes `decisions_template_<run_id>.csv` to `05_output_dir`, one row per KPI. Every decision is blank; hint columns show the definitions, causes, reports and measured gaps.
2. **Filled-in file:** validates every row and stops on any error. Nothing is recorded until the whole file is valid.
3. **Preview** (`07_record = no`, the default): shows the drafts, writes nothing.
4. **Record** (`07_record = yes`): appends to `kpi_decisions` and writes the drafts to a new `decisions_<timestamp>/` folder (never overwritten).

| decision | meaning |
| --- | --- |
| `reference` | adopt the reference definition |
| `variant` | adopt the variant named by `chosen_fp` |
| `split` | keep the reference as `canonical_name`, and the variant `chosen_fp` as a separate KPI named `rename_variant_to` |
| `defer` | no decision yet; recorded, nothing drafted |

Every decision needs `decided_by`; every decision except `defer` needs `rationale`. Optional: `description`, `unit`, `business_owner`, `technical_owner`.

Drafts in each decision folder:

* `kpi_catalog_draft.csv`: rows in the `kpi_catalog.csv` shape (`kpi_name`, `business_description`, `technical_definition`, `unit`, ... `notes`).
* `metric_views/<kpi>.yaml`: metric view YAML (version 1.1, one source table, one measure, report grains as dimensions, report names as synonyms). Report date filters are left out of the view and listed as YAML comments, because they are report windows, not part of the KPI. A definition with a join, an unmapped table or a parameterised row filter gets no YAML; the reason is given instead.
* `pages/<kpi>.md`: Page text with the definition, owners, decision and the reports that must change.
* `report_changes.csv`: every report whose KPI must change or be renamed, with why and the measured gap.

To use a draft, review it, then create the metric view yourself (`CREATE VIEW ... WITH METRICS LANGUAGE YAML AS $$ ... $$`), add the catalog rows to the bootstrap's `kpi_catalog.csv`, and publish the Page.

## What it reads, writes and sends

* **Reads:** the report files you point it at, the reconciler's own tables, and the optional CSV files (synonyms, table map, decisions). `02_measure` reads table rows only when `04_allow_row_reads = yes`, and only the mapped tables, with aggregate queries capped by `08_max_queries`.
* **Writes:** append-only Delta tables in the schema you choose (`kpi_versions`, `kpi_groups`, `kpi_conflicts`, `kpi_synonyms`, `kpi_gaps`, `kpi_gap_steps`, `kpi_decisions`) and draft files in the Volume folder you choose. It never creates views, edits reports or publishes Pages.
* **Sends:** nothing to any model or external service.

## Requirements

* Serverless or a UC cluster (tested on serverless, Python 3.12); `sqlglot==30.41.0` is installed by each notebook.
* `USE CATALOG`, `USE SCHEMA` and `CREATE TABLE` on the output schema; `READ VOLUME` on the report folder and `WRITE VOLUME` on the output folder.
* For `02_measure` with row reads on: `SELECT` on the mapped tables.

## Known limits

* `UNION` and `UNION ALL`: each branch is compared as its own KPI version (CTEs written before the UNION reach every branch). `INTERSECT`, `EXCEPT` and a UNION that mixes `UNION` with `UNION ALL` are recorded as unsupported.
* Lineage stops at temporary tables (`#t`); map the temp table itself if you want to measure it.
* `02_measure` rebuilds a definition that reads one CTE or derived table when that is a plain SELECT over base tables and the KPI uses its columns unchanged (or its aggregates directly). It does not measure a chain of CTEs, a CTE joined to other tables, one that renames or computes the columns the KPI uses, a KPI that re-aggregates an aggregate or counts grouped rows, a body with `DISTINCT`, `TOP`/`LIMIT` or a window, or any `HAVING` filter. Those are compared but not measured, with the reason.
* SSRS: `ReportItems`, `RunningValue`, `Code`, `Globals` and `Lookup` expressions and expression-based or stored-procedure datasets are not read. Group-level filters are read as applying to the whole data region (exact for a single-group table, approximate otherwise); a filter on an aggregate is a `HAVING` and is not measured. Headers that span columns are matched approximately.
* A filter on a run-time date parameter is reported as `time_window`.
* `values_agree` holds for the data and slice you measured, not in general.

## Tests

`tests/test_recon_lib` runs the library against a 25-report synthetic corpus and an in-memory SQLite copy of a small orders table, with expected values worked out in plain Python. Run it after any change to `recon_lib`; it ends with `recon_lib <version>, sqlglot <version>: N of N checks pass`.
