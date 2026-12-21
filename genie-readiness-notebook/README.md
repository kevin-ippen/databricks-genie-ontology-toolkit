# Genie Ontology Readiness Assessment

**How ready is this catalog for Genie, and what should we fix first?** One notebook answers that for one or more Unity Catalog catalogs, in a few minutes, from metadata only. It is the notebook edition of the Genie Ontology Readiness app, for workspaces that can't run Databricks Apps.

> Part of the [Genie Ontology Toolkit](../README.md). Run it **before** a migration to set the baseline, and **after each wave** of the [Semantic Migration Bootstrap](../semantic-migration-bootstrap/) to prove the gaps closed.

It gives two independent scores, because a catalog can have a comment on everything (good coverage) and still not say what a row is, what currency an amount is in, or which of three "revenue" measures to use (poor quality):

| Score | Question it answers | Built from |
| --- | --- | --- |
| **Coverage** | Do the tables people rely on have the foundations Genie needs? | 7 weighted pillars, scored on a focus set of gold and most-used tables |
| **Semantic quality** | Is that documentation good enough for Genie to answer correctly? | 4 checks: description quality, metric consistency, column clarity, business vocabulary |

```mermaid
flowchart LR
    M["Catalog metadata<br/>information_schema, tags,<br/>constraints, metric views"] --> F["Focus set<br/>gold layer +<br/>25 most-used tables"]
    S["Optional signals<br/>system tables,<br/>Genie Agents API"] --> F
    F --> C["<b>Coverage</b><br/>7 pillars"]
    F --> Q["<b>Semantic quality</b><br/>4 checks"]
    C --> R["Report<br/>scores, top gaps,<br/>drill-downs"]
    Q --> R
    R --> O[("Delta tables<br/>and files")]
```

## Quick start

1. Clone or import this folder and attach the notebook to **serverless** or any UC cluster (DBR 13.3+). Nothing to install.
2. **Run all** once. The widgets appear and the run stops, asking for a catalog.
3. Set **01. catalogs** and, to keep results, **12. output_schema**. **Run all** again.

The report renders at the end of the notebook. Most runs take a few minutes; inspecting Genie Agents through the API is the slowest step.

**Planning a migration?** Set `output_schema` to the staging schema you will give the bootstrap (for example `main.semantic_migration`). The bootstrap then records this run as the project baseline and uses its top gaps to prioritise.

## What you get

* **Headline:** coverage score and readiness stage, semantic quality score, and the focus set the scores are based on.
* **Top gaps:** the most important fixes on each axis, in priority order, each tagged with its pillar or check.
* **Detail cards:** one per pillar and check, with the signals behind the score, the gaps, and notes on anything that couldn't be measured.
* **Drill-downs:** the focus tables with their flags, plus per-pillar tables. These include the lowest-rated descriptions with a suggested fix, conflicting measure definitions, unclear columns per table, and uncovered business terms with an example question.
* **Saved outputs** (optional): Delta tables for tracking runs over time, plus JSON, Markdown, HTML and CSV files.

To act on the results, ask Genie Code to read `report.md` (or the `genie_readiness_*` tables) and draft a remediation plan. If the gaps are in metric views, vocabulary or Genie Agents fed by Power BI, the [Semantic Migration Bootstrap](../semantic-migration-bootstrap/) is the next step.

## What it reads, writes and sends

* **Reads:** `<catalog>.information_schema`, tags and constraints, metric-view definitions, and Genie Agent settings. If enabled, it also reads `system.access.audit`, `system.access.table_lineage` and `system.query.history`. It never reads table rows.
* **Writes:** nothing, except to the output target you choose. The blueprint fix pack is a draft file and table; the notebook never runs it.
* **Also reads** (only when `blueprint_path` is set): the blueprint YAML file you point it at.
* **Sends to a model** (only when `use_fmapi = true`): through `ai_query`, to the endpoint in `llm_endpoint`. This means the names and descriptions of sampled tables and metric views, up to 30 column names, types and comments each, and for the vocabulary check, Genie conversation titles plus the words that didn't match. Conversation titles are users' questions and can contain business context. Set `use_fmapi = false` to send nothing to any model.

## Requirements

* Any UC-enabled compute: serverless, or a classic cluster on DBR 13.3+. No libraries to install.
* `BROWSE` (or `USE CATALOG` + `USE SCHEMA`) on each catalog you assess.
* Optional, for the activity signals: `SELECT` on `system.access`. Add `system.query` too if you set `adoption_scope = workspace`.
* Optional, for Genie `api` mode and the vocabulary check: `CAN_EDIT` on the Genie spaces you want inspected. Spaces you can't inspect are counted and reported.

Each part degrades on its own instead of failing the run: a signal you can't read is reported as unavailable and its weight is spread over the pillar's other signals. If a whole coverage pillar can't be read, it scores 0 (as in the app) and the card says why.

| Feature | Permission needed | Without it |
| --- | --- | --- |
| Core scan (required) | `BROWSE`, or `USE CATALOG` + `USE SCHEMA`, on each catalog | That catalog is skipped and listed as unreadable |
| Business-user access check | Visibility of grants (catalog owner or `MANAGE`) | The access signal is skipped and UC Foundation re-weighted |
| Usage, adoption, top-used tables | `SELECT` on `system.access` (add `system.query` for `adoption_scope = workspace`) | Adoption is unavailable; the focus set uses the gold layer only |
| Genie Agents (API) | `CAN_EDIT` on the Genie spaces | Those spaces are counted but not inspected. If the API can't be used at all, `auto` falls back to the audit log |
| Vocabulary check | Ability to list conversations in those spaces | Vocabulary is scored on metric-view synonyms only |
| Description quality | Query access to a Foundation Model API chat endpoint | Not run; the other quality checks are re-weighted |

### Locked-down workspaces

| Situation | Set |
| --- | --- |
| No system tables | `include_system_tables = false`, `genie_source = api` |
| No Foundation Model API, or LLM calls not allowed | `use_fmapi = false` |
| No Genie access | `genie_source = skip` |
| Can't write anywhere | `output_mode = display_only` (the report still renders, and the JSON can be copied) |

## Reading the results

**Coverage stage** (from the coverage score):

| Score | Stage | What it means |
| --- | --- | --- |
| 0-34 | Foundation building | Establish Unity Catalog governance and a curated gold layer as the base for Genie |
| 35-54 | Core foundation in place | Core governance is in place; strengthen metadata and the semantic layer next |
| 55-71 | Semantics and Genie forming | Metadata and a semantic layer are forming; curate and tune Genie Agents |
| 72-84 | Curated and validating | Genie Agents are curated; validate accuracy and onboard business users |
| 85-100 | Ontology-ready | Mature semantics, domains and adoption |

**Level** (for every pillar, check and both headline scores): 0 Absent, 1-39 Initial, 40-64 Developing, 65-84 Established, 85-100 Optimized.

A few reading tips:

* **"Strong score, open gaps"** marks a pillar that scores 65+ but still has gaps worth closing. A high pillar score is not the same as finished.
* **Unavailable or Not run** means a signal couldn't be measured or was switched off; the card and notes say why. Inside a pillar, and for semantic-quality checks, it is left out and the rest re-weighted. A coverage pillar that is entirely unavailable scores 0, so fix access before comparing runs.
* **Start with the top gaps lists.** They are ordered by impact (low score, high weight), and most have a matching drill-down table that names the specific tables, columns or measures.
* **LLM-based results vary slightly between runs** (typically a point or two on description quality). Compare trends across runs rather than single-point differences.

## How coverage is scored

Coverage measures how much of a **focus set** of tables has each capability, not whether it exists somewhere in the catalog. The focus set is:

* the **gold layer**: tables matching `gold_schema_pattern` or `gold_table_pattern`, tables tagged with a layer/tier tag of gold, curated, mart, semantic, presentation or platinum, or certified tables;
* plus the **25 tables used by the most distinct people** over 90 days (when system tables are on).

Schemas matching `exclude_schema_pattern` (scratch, dev, staging, bronze, and so on) are left out and counted as clutter. If no focus tables are found, all in-scope tables are used, and the report says so.

| Pillar | Weight | What is scored |
| --- | --- | --- |
| Unity Catalog Foundation | 15 | Managed share, freshness of focus tables (`stale_days`), clutter (excluded schemas, tmp/backup names, duplicate names), SELECT access for business users |
| Metadata Richness | 22 | Meaningful table and column descriptions on focus tables. Placeholders, comments under 20 (table) or 8 (column) characters, and comments that only repeat the name don't count |
| Relationships & Modeling | 12 | Gold layer present, % of gold tables with a primary key, % taking part in a foreign key (as child or parent) |
| Metrics | 20 | Metric views present and how many, their descriptions, comments on dimensions and measures, % queried by people |
| Genie Agents | 16 | Existence, activity, curation, benchmarks, overly broad agents (over 25 tables), use of gold tables and metric views, thumbs up/down |
| Domains & Stewardship | 10 | % of focus tables in a domain (table, schema or catalog tag), stewarded (group/service-principal owner or steward tag), certified, tagged; deprecated tables still in use |
| Adoption & Activity | 5 | People only (identities with an email); service principals are reported but not scored; % of focus tables read by people |

When a signal can't be read, its weight is spread across that pillar's other signals, and a note says so.

## How semantic quality is scored

| Check | Weight | What it looks for |
| --- | --- | --- |
| Description quality | 30 | An LLM scores up to `llm_sample_size` described focus tables and metric views (most-used first) on business meaning, grain (what one row is), units and currency, caveats, and column comments. Each gets one suggested fix |
| Metric consistency | 25 | From the metric-view definitions: the same measure name defined with a different source or formula, the same formula under different names, and generic names like `value` or `total` |
| Column clarity | 25 | On focus-table columns: cryptic or generic names with no explanation, code/flag/status columns whose values aren't explained, amount/price/duration columns with no unit or currency, and the same column name with different data types across tables |
| Business vocabulary | 20 | Words from Genie conversation titles that don't appear in any table or column name, comment or metric-view synonym; plus the share of metric-view fields with synonyms. IDs, codes and month/day names are set aside by rule; with FMAPI on, an LLM also sets aside other data values and everyday words |

Objects with no description at all are counted on the coverage axis (Metadata Richness), not here, so the two scores don't double-penalize.

## Slice mode and domain blueprint

Two optional widgets narrow the assessment to the objects one team owns and check them against a domain hierarchy you write down. Leave both blank and the notebook behaves exactly as before.

**Slice (widget 21).** A comma-separated list of `catalog.schema.table` or `catalog.schema.*` entries. When set:

* coverage is scored on the slice instead of the focus set (metric views in the slice are still scored by the Metrics pillar, not as focus tables);
* slice objects are scored even if their schema matches `exclude_schema_pattern`, and the notes say which ones;
* every slice catalog must also be in `01. catalogs`, an entry that matches nothing gets a note (usually a typo or missing access), and a slice that matches nothing at all stops the run.

**Domain blueprint (widget 22).** A YAML file, in the workspace or a volume, that describes the hierarchy: enterprise > sub-domain > leaf, to any depth, with an `owner` on every domain and an optional `steward` on a leaf. Start from [templates/blueprint.yaml](templates/blueprint.yaml).

* An object's domain comes from the UC tag named by `tag_key` (default `domain`), resolved table, then schema, then catalog. This is the same tag Discover Domains use.
* A leaf can also list `objects` (same patterns as the slice). A listing says where an object should live: when it disagrees with the tag, the listing wins and the fix pack drafts the tag change.
* Problems in the file itself (a duplicate domain name, a bad pattern, a missing owner) are printed and reported. A blueprint with no leaves stops the run.

The check runs on the slice if one is set, otherwise on the focus set, and gives each object one row with these findings:

| Finding | Meaning |
| --- | --- |
| `no_domain` | Untagged and not listed under any leaf |
| `tag_unknown` | The domain tag names a domain that isn't in the blueprint |
| `tag_not_leaf` | The domain tag names a parent domain, not a leaf |
| `listed_twice` | Listed under more than one leaf |
| `tag_disagrees` | The domain tag differs from the leaf the blueprint lists it under |
| `no_owner` | Owned by a person, with no steward tag (the same test as the Domains & Stewardship pillar) |
| `defined_twice` | The same table name resolves to a different leaf elsewhere in scope |
| `no_keys` | A table with no primary key declared (views are exempt). Skipped if constraints can't be read |

The report shows the count per finding, the share of objects with none, and any leaf with nothing in scope. The blueprint check is a pass/fail list for a steward; it does not change the coverage score.

**Fix pack.** For each finding with a mechanical fix, the notebook drafts SQL for a steward to review, as `fix_pack.sql` and in the `draft_sql` column of `genie_readiness_blueprint`. **Nothing is run.**

| Fix | Drafted when | Form |
| --- | --- | --- |
| Domain tag | The blueprint lists the object under one leaf and its tag is missing or different | `ALTER ... SET TAGS`, ready to review |
| Owner | `no_owner`, and the object has a leaf | `ALTER ... SET OWNER TO` the leaf's steward, else its owner, ready to review |
| Description | The object has no meaningful description | `COMMENT ON` placeholder, commented out: write the text first |
| Primary key | `no_keys` | `ADD CONSTRAINT ... PRIMARY KEY`, commented out: choose the key columns first |

A typical loop: run with the slice and blueprint, have the steward apply the reviewed fix pack, then run again. Both runs land in the same tables, so the before and after can be compared per finding.

## Parameters

**Scope**

| # | Widget | Default | Meaning |
| --- | --- | --- | --- |
| 01 | catalogs | (required) | Comma-separated catalog names |
| 06 | business_principals | (blank) | Business user groups, comma-separated, for the access check. Blank = any non-owner |
| 07 | exclude_schema_pattern | tmp, dev, staging, bronze, ... | Regex for schemas left out of scoring and counted as clutter |
| 08 | gold_schema_pattern | gold, mart, analytics, ... | Regex for gold-layer schema names |
| 09 | gold_table_pattern | `gold_`, `mart_`, `dim_`, `fact_` | Regex for gold-layer table names |
| 10 | stale_days | 90 | Focus tables not changed in this many days count as stale |

**Activity and Genie**

| # | Widget | Default | Meaning |
| --- | --- | --- | --- |
| 02 | include_system_tables | true | Use system tables for usage, adoption and Genie activity |
| 03 | genie_source | auto | `auto` = API (catalog-scoped), falling back to the audit log. `api` = only Genie spaces using this catalog. `audit` = all active spaces in the workspace. `skip` = leave Genie out |
| 04 | adoption_scope | catalog | `catalog` = people and events on this catalog (lineage). `workspace` = workspace-wide audit and query history |
| 05 | lookback_days | 30 | Activity window for Genie and adoption |
| 15 | max_genie_spaces | 200 | Maximum Genie spaces inspected through the API |

**Semantic quality**

| # | Widget | Default | Meaning |
| --- | --- | --- | --- |
| 16 | semantic_quality | true | Run the semantic quality axis |
| 17 | use_fmapi | true | Allow `ai_query` calls. False = no model calls at all |
| 18 | llm_endpoint | databricks-gemini-3-8-flash | Chat endpoint for the LLM checks. If it can't be queried, a few common hosted models are tried |
| 19 | llm_sample_size | 40 | Tables and metric views scored by the description rubric |
| 20 | max_genie_conversations | 300 | Genie conversation titles read for the vocabulary check |

**Slice and blueprint** (see [Slice mode and domain blueprint](#slice-mode-and-domain-blueprint))

| # | Widget | Default | Meaning |
| --- | --- | --- | --- |
| 21 | slice | (blank) | Comma-separated `catalog.schema.table` or `catalog.schema.*`. Blank = whole catalog (focus set) |
| 22 | blueprint_path | (blank) | Domain blueprint YAML: a workspace path or `/Volumes/...` path. Blank = skip the blueprint check |

**Output**

| # | Widget | Default | Meaning |
| --- | --- | --- | --- |
| 11 | output_mode | auto | `auto`, `table`, `volume`, `workspace` or `display_only` |
| 12 | output_schema | (blank) | `catalog.schema` for the Delta tables |
| 13 | output_volume_path | (blank) | `/Volumes/<catalog>/<schema>/<volume>[/subdir]` for the report files |
| 14 | output_workspace_dir | `~/genie_readiness_runs` | Workspace folder for the report files |

In `auto` mode the notebook writes to every target you configured. If none is configured, or all fail, it writes to your workspace home folder. If nothing can be written, it prints the report JSON so it can be copied. Invalid volume paths are rejected rather than written to local disk.

## Outputs

**Delta tables** (appended, one `run_id` per run), in `output_schema`:

| Table | One row per | Use it for |
| --- | --- | --- |
| `genie_readiness_runs` | Run | Coverage and semantic quality scores over time, parameters, and the full report JSON |
| `genie_readiness_pillars` | Pillar or check (`axis` = coverage or quality) | Trends per pillar, signals and gaps |
| `genie_readiness_drilldown` | Drill-down row (JSON) | The specific tables, columns, measures and terms behind each gap |
| `genie_readiness_tables` | Table in scope | Every flag per table: focus, gold, described, keyed, domain, certified, fresh, usage |
| `genie_readiness_blueprint` | Object checked against the blueprint (only when one is set) | Its leaf, tag, listing, findings, `ok`, and the drafted fix SQL; compare runs to see gaps close |

**Files**, under `<target>/<run_id>/`: `report.html` (the visual report, shareable as-is), `report.md`, `report.json`, `drilldown.csv` and `tables.csv`, plus `blueprint.csv` and `fix_pack.sql` when a blueprint is set.

To track progress, [schedule the notebook as a job](https://docs.databricks.com/aws/en/jobs/) with an `output_schema`, then chart `overall_score` and `semantic_quality_score` from `genie_readiness_runs` by `assessed_at`. During a migration, run it on the target catalog after each wave; the migration playbook compares the result with the baseline.

## Customizing

The heuristics are plain constants at the top of two cells, so they can be adapted to a customer's naming conventions without touching the logic:

* **Pillar definitions cell:** domain, steward, certification and layer tag keys; gold tag values; junk-table name pattern; placeholder comments; minimum comment lengths; how many top-used tables join the focus set; the "broad Genie Agent" threshold.
* **Semantic quality cell:** known abbreviations (`KNOWN_ABBR`), generic column and measure names, code/flag and measure column patterns, unit words (`UNIT_TOKENS`), vocabulary stopwords, and the LLM rubric and vocabulary prompts.

## Notebook layout

| Cells | Purpose |
| --- | --- |
| 1-2 | About, widgets |
| 3 | Loads `readiness_lib` (slice and blueprint logic) |
| 4 | Parameter validation, slice and blueprint parsing |
| 5-6 | Pillar definitions and scoring rules; SQL, access and source helpers |
| 7 | Table inventory: focus set (or slice), quality flags, access, ownership, usage |
| 8-10 | Probes: coverage pillars 1-4, pillars 5-7, semantic quality checks |
| 11-12 | Run coverage; run semantic quality |
| 13 | Blueprint check and fix pack |
| 14-15 | Report; drill-downs |
| 16 | Persist outputs |

The slice and blueprint logic lives in [readiness_lib](readiness_lib), with unit tests in [tests/test_readiness_lib](tests/test_readiness_lib) (run it after changing the library; it ends with an assert). You only ever run the main notebook.

## Limitations

* Name and vocabulary heuristics assume English naming. Adjust the word lists for other languages.
* Metric consistency compares metric-view measures only; SQL expressions inside Genie Agents are not yet included.
* The vocabulary check uses conversation titles (usually the opening question), not every follow-up message.
* The business-user access check needs grant visibility (catalog owner or `MANAGE`); otherwise it is skipped.
* In `audit` mode, Genie signals are workspace-wide rather than scoped to the catalog.
* Slice and blueprint patterns support `catalog.schema.table` and `catalog.schema.*` only, with no other wildcards.
* `defined_twice` compares table names only; two different tables that happen to share a name are flagged for a person to judge.
* The fix pack drafts domain-tag changes only for objects the blueprint lists; an object with only a wrong tag is reported, but the right leaf is left to the steward.

## Learn more

* [Unity Catalog semantics](https://docs.databricks.com/aws/en/uc-semantics/) and [metric views](https://docs.databricks.com/aws/en/uc-semantics/metric-views/): what the Metrics and Domains pillars look for
* [Agent metadata in metric views](https://docs.databricks.com/aws/en/uc-semantics/agent-metadata/): synonyms, display names and formats the vocabulary check rewards
* [Curate an effective Genie Agent](https://docs.databricks.com/aws/en/genie-agents/best-practices/) and [Test and monitor a Genie Agent](https://docs.databricks.com/aws/en/genie-agents/monitor/): what the Genie Agents pillar scores
* [Audit log system table](https://docs.databricks.com/aws/en/admin/system-tables/audit-logs/) and [`ai_query`](https://docs.databricks.com/aws/en/large-language-models/ai-query/): the optional signal and model sources
