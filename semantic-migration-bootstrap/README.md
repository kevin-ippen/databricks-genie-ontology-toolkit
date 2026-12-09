# Semantic Migration Bootstrap

**Turn a Power BI semantic layer, and the documents that define it, into Databricks-native semantics**: [metric views](https://docs.databricks.com/aws/en/uc-semantics/metric-views/), [Pages and domains](https://docs.databricks.com/aws/en/uc-semantics/), [Genie Agents](https://docs.databricks.com/aws/en/genie-agents/) and Unity Catalog security. One notebook does the mechanical part (collect, stage, parse, inventory). [Genie Code](https://docs.databricks.com/aws/en/genie-code/skills/) does the judgment part with a phase-by-phase playbook: assess, map, profile, build, reconcile.

> Part of the [Genie Ontology Toolkit](../README.md). The [Genie Ontology Readiness Assessment](../genie-readiness-notebook/) sets the baseline before you start and measures each migration wave after it.

```mermaid
flowchart LR
    subgraph SRC["Your sources"]
        V["UC volumes"]
        W["Workspace /<br/>Git folders"]
        SP["SharePoint"]
    end
    SRC --> B["<b>00_bootstrap</b><br/>stage, parse,<br/>inventory"]
    RA[("Readiness<br/>baseline")] -.-> B
    B --> T[("smb_* inventory tables<br/>+ corpus snapshot")]
    B --> K["Project folder<br/>KICKOFF.md"]
    T --> G["<b>Genie Code</b><br/>6-phase playbook"]
    K --> G
    G -->|after your approval| U["Metric views, Pages,<br/>domains, Genie Agents,<br/>row filters and masks"]
    U -.->|re-assess| RA
```

| Step | Who | You end with |
| --- | --- | --- |
| 1. Bootstrap | `00_bootstrap` notebook, about 5 minutes | A read-only snapshot of every source file, inventory tables in a staging schema, a project folder, and the Genie Code skill installed |
| 2. Assess and map | Genie Code, Prompts 1-3 of `KICKOFF.md` | Inventory, triage, source resolution, domains, collision register, mapping, profiling evidence. **Proposals only** |
| 3. Convert and reconcile | Genie Code (Prompts 4-4b, after your approval), `/importBI`, `01_reconcile` | Metric views converted, reviewed and reconciled against Power BI, slice by slice |
| 4. Publish and release | Genie Code, Prompts 5-6 | Pages (bulk import), Genie Agents with benchmarks, a migration package |

Nothing is created in Unity Catalog (beyond the staging schema and volume) until you approve a wave in the conversation.

### How it works with Databricks' built-in tools

Databricks already converts BI files: Genie Code [`/importBI`](https://docs.databricks.com/aws/en/dashboards/manage/import-bi/) turns a Power BI or Tableau file into metric views and a dashboard. This kit doesn't redo that. It wraps the conversion with what a governed, many-report migration needs: deciding what to convert and in what order, checking the result is safe, and proving the numbers match Power BI.

**Databricks does the building:**

* `/importBI` converts `.pbit` and `.tmdl` files, one at a time or in bulk.
* [Bulk import Pages](https://docs.databricks.com/aws/en/uc-semantics/pages/) creates Pages from your glossaries.
* The Discover page suggests [Genie-recommended domains](https://docs.databricks.com/aws/en/discover/discover-page/).
* [uc-semantics-patterns](https://github.com/databricks-solutions/uc-semantics-patterns) has tested YAML for time intelligence and balances (community, not covered by Databricks Support).

**This kit does the checking:**

* Reads PBIP folders and `.bim` files, which `/importBI` doesn't accept.
* Inventories every model, report and document, and triages each measure, including the measures it depends on.
* Profiles every join before it is used, and keeps a register of conflicting definitions for stewards to resolve.
* Maps Power BI security roles to Unity Catalog row filters and masks.
* Reconciles each metric view against the live Power BI model, with a pass/fail release gate (`01_reconcile`).
* Measures readiness before and after, with the [readiness notebook](../genie-readiness-notebook/).

Converting one report with no governance review? `/importBI` on its own is enough.

## Quick start

1. **Baseline (recommended).** Run the [Genie Ontology Readiness Assessment](../genie-readiness-notebook/) on the catalogs your reports read from, with `output_schema` set to your staging schema (for example `main.semantic_migration`).
2. **Attach** `00_bootstrap` to **serverless** or a UC cluster (DBR 17.3 LTS+ for SharePoint, 13.3+ otherwise) and **Run all** once. The widgets appear and the run stops with a list of what is missing.
3. **Fill in** widgets 01-03 (same staging catalog and schema as step 1) and at least one source (05, or 06 + 07). Optionally 08-09. **Run all** again.
4. **Open** `KICKOFF.md` in the project folder (linked at the end of the run), open Genie Code, and paste **Prompt 1**. Work through one wave of data products at a time; re-run the assessment on the target catalog after each wave.

## Providing sources

Mix any of these in one run; each becomes a numbered source (`src_01`, `src_02`, ...).

| Where your files are | What to do |
| --- | --- |
| A Unity Catalog volume | Put the path in **05**, e.g. `/Volumes/main/bi/exports/finance` |
| A workspace or Git folder | Put the path in **05**, e.g. `/Workspace/Shared/powerbi/Finance` |
| SharePoint (site, library, folder or file URL) | Put the URLs in **06** and a Unity Catalog SharePoint connection in **07**. The notebook reads them through the connection (`binaryFile` reader) and stages copies |
| SharePoint, no connection yet | Ask an admin to create one ([Ingest files from SharePoint](https://docs.databricks.com/aws/en/ingestion/sharepoint/)), download the files into a volume, or enable the **Microsoft 365** connector in Genie Code (Customizations > Connectors) so Genie Code can read the documents directly during the assessment |

### Power BI formats

| Format | Model (tables, measures, relationships, RLS) | Report (pages, visuals, fields used) |
| --- | --- | --- |
| [Power BI Project (PBIP)](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview) with [TMDL](https://learn.microsoft.com/en-us/analysis-services/tmdl/tmdl-overview) (`*.SemanticModel/definition/*.tmdl`) | Yes | Yes ([PBIR](https://learn.microsoft.com/en-us/power-bi/developer/embedded/projects-enhanced-report-format) `*.Report/definition/pages/...`) |
| PBIP with `model.bim`, or a standalone `.bim` | Yes | Yes (legacy `report.json`) |
| `.pbit` template | Yes | Yes |
| `.pbix` | **No**: the model is compressed. Save as `.pbit` or PBIP in Power BI Desktop | Yes |

Tableau (`.twb`, `.tds`), LookML (`.lkml`), dbt semantic YAML and SQL files are staged and classified; Genie Code reads them directly during the assessment. Documents (`.md`, `.txt`, `.html`, `.csv`, SharePoint pages) are extracted as text; `.pdf`, `.docx` and `.pptx` are extracted with [`ai_parse_document`](https://docs.databricks.com/aws/en/sql/language-manual/functions/ai_parse_document/) when **12** is `ai_parse`.

## Widgets

| # | Widget | Notes |
| --- | --- | --- |
| 01 | Project name | Lowercase, used in paths and as the row key in every table. Re-running replaces that project's rows |
| 02-04 | Staging catalog, schema, volume | Created if missing when **15** is `true` |
| 05 | Volume or workspace paths | Comma separated; folders are read recursively (`.git` and similar are skipped) |
| 06-07 | SharePoint URLs and connection | Both needed for SharePoint |
| 08 | Data catalogs | Where the Power BI source data lives in Unity Catalog. Used to snapshot tables and suggest matches |
| 09 | Target `catalog.schema` | Where migrated metric views will be created (Phase 4). Recorded only |
| 10 | Org slug | Prefix for stable URNs, e.g. `acme` |
| 11 | Project folder | Default `/Workspace/Users/<you>/semantic-migration/<project>` |
| 12 | Document parsing | `text_only` (default), `ai_parse` (adds PDF/Office via `ai_parse_document`), `none` |
| 13-14 | Install Genie Code skill | `user` (your `.assistant/skills`, default), `workspace` (admin, shared), `skip`. Existing installs are kept unless **14** is `true` |
| 16-17 | Max files, max file size | Guards for very large shares |

## What it reads, writes and sends

* **Reads:** the paths and SharePoint URLs you give, and `<catalog>.information_schema.tables` for the catalogs in 08-09. It never reads table rows.
* **Writes:** a staging schema and volume (if allowed), the project folder, and the skill folder you choose. Nothing else.
  * Volume: `/Volumes/<catalog>/<schema>/<volume>/<project>/corpus/<run_id>/<source_id>/...` - an immutable snapshot per run, so evidence paths stay valid. Delete old run folders when no longer needed.
  * Tables (rows keyed by `project_name`): `smb_sources`, `smb_files`, `smb_semantic_objects`, `smb_relationships`, `smb_report_visuals`, `smb_parse_log`, `smb_documents`, `smb_uc_objects`, `smb_source_candidates`.
  * Project folder: `bootstrap_manifest.json`, `CORPUS_SUMMARY.md`, `KICKOFF.md`, `kpi_catalog.csv`, `stewardship_register.csv`, `reference_questions.csv`, and output folders for Genie Code.
* **Sends to a model:** only when **12** is `ai_parse`, PDF and Office documents go to `ai_parse_document`, which runs on Databricks-hosted models. Genie Code later reads the staged content as part of the conversation.
* **Never:** creates metric views, Genie Agents, Pages, grants, tags, row filters or masks. Credentials in Power Query sources are not extracted; only connector type, server, database and object names.

## Permissions

| Needed for | Permission | Without it |
| --- | --- | --- |
| Staging | `USE CATALOG` + `CREATE SCHEMA` on the staging catalog (or an existing schema with `CREATE TABLE`, `CREATE VOLUME` / `WRITE VOLUME`) | Set **15** = `false` and point 02-04 at a schema you can write to |
| Volume and workspace sources | `READ VOLUME` / read access on the folders | That source is listed as unreadable |
| SharePoint | `USE CONNECTION` (standard access mode) or `MANAGE CONNECTION` (dedicated) on the connection; the connection needs `Sites.Read.All` or `Sites.Selected` | Use the volume or Microsoft 365 connector route |
| UC snapshot | `BROWSE` or `USE CATALOG` + `USE SCHEMA` on 08-09 | Source matching is skipped; Genie Code resolves tables later |
| Document AI | Access to `ai_parse_document` | Use `text_only` |
| Workspace-wide skill | Workspace admin | Use `user` |
| Phase 4 onward (in Genie Code) | `CREATE TABLE` / `CREATE VIEW` on the target schema; Genie space create rights | Genie Code stops at the design records |

## Reading the inventory

* `triage_hint` on measures is a regex heuristic, not a decision: `auto_candidate` (plain aggregates and ratios), `needs_review` (`CALCULATE`, time intelligence, iterators, `USERELATIONSHIP`), `manual` (`ALLSELECTED`, `SELECTEDVALUE`/`ISINSCOPE`, calculation items), `security_rule` (role filters). Genie Code confirms every row in Prompt 1.
* `smb_relationships` holds **declared** cardinality. It is never treated as proof; Prompt 3 profiles every join.
* `smb_source_candidates` matches Power BI tables to UC relations by name only. Genie Code confirms them with `DESCRIBE`.
* `triage_hint` also inherits from the measures a measure references (`depends_on`, `inherited_flags`); `own_triage_hint` is the measure on its own. `dependency_depth` orders conversion: base measures first.
* `visual_refs` counts report visuals per measure or column **within the report's own model**. It is design-time usage, not consumption.
* `smb_synonyms` holds Power BI Q&A terms from linguistic metadata (`Authored` by a person, `Generated` by Power BI): the best synonym source for metric views.

## Reconciliation (`01_reconcile`)

Fill `reconciliation_cases.csv` in the project folder (Prompt 4b drafts it): per case, the metric view measure and slices, and the matching DAX. Golden values come from the live model:

* **Genie Code with the Power BI connector** (recommended): read-only DAX with your permissions and RLS, written to `smb_golden_values`.
* **Power BI REST** (`05 = powerbi_rest`): [Execute Queries](https://learn.microsoft.com/en-us/rest/api/power-bi/datasets/execute-queries) with a service principal from a secret scope (`pbi_tenant_id`, `pbi_client_id`, `pbi_client_secret`). Needs the tenant setting for the API; service principals can't query models with RLS or SSO.
* **`expected_value`** in the file, for single numbers.

The notebook runs each `MEASURE()` query, compares slice by slice within tolerance, appends `smb_reconciliation` and `smb_reconciliation_detail`, and prints the **Gate 4** verdict: PASS only when every `business_critical` case passes.

## Kit layout

```
semantic-migration-bootstrap/
  00_bootstrap                      notebook: stage, parse, inventory, kickoff, install skill
  01_reconcile                      notebook: metric views vs Power BI, slice by slice (Gate 4)
  PLAYBOOK.md                       Genie Code prompts per phase (copied to KICKOFF.md with your names filled in)
  templates/                        kpi_catalog.csv, stewardship_register.csv, reference_questions.csv,
                                    reconciliation_cases.csv
  skills/uc-semantic-shape-migration/
    SKILL.md                        migration method, hard rules, quality gates
    references/                     bootstrap-handoff, source-formats, conversion-routing, profiling-gate,
                                    routing-matrix, artifact-templates, genie-readiness-practices
```

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| `.pbix` listed under parse issues | Save the file as `.pbit` or PBIP in Power BI Desktop and add it as a source |
| A workspace notebook is "unreadable" | Notebooks are not copied. Export SQL or documentation as files |
| SharePoint read failed | Check the connection grant and scope, the URL type (site, library, folder or file), and that the compute is DBR 17.3 LTS+ or serverless |
| SharePoint Site Pages (`.aspx`) missing | Reading Site Pages needs DBR 19+; the preflight warns on older runtimes |
| Genie Code does not follow the method | Start the prompt with "Load the uc-semantic-shape-migration skill first", and check the skill folder from widget 13 |
| Readiness baseline "not found" | Run the readiness notebook with its output schema set to the staging schema, then re-run the bootstrap |

## Limitations and roadmap

* **Parsed formats:** Power BI only. Tableau, LookML and dbt files are staged and read by Genie Code directly; dedicated parsers (for example `lkml` for LookML) are planned.
* **Collection:** files only. Tenant-wide collection through the Power BI Scanner API and Fabric Git integration is planned; `.pbix` models stay unreadable.
* **Usage:** visual counts, not consumption. Power BI activity data and Databricks query history from Power BI would rank by real use.
* **Reconciliation:** the Power BI REST path is untested against a live tenant in this release; the comparison logic is tested.
* **Automation:** Genie Agent specs are `serialized_space` JSON, created by API after approval; redeploying metric views and re-running benchmarks from Git in a job is planned.
* **Sensitive data:** staged files are not screened for PII. Review the corpus before staging, and keep personal data out of Pages and domains (their metadata can be replicated globally).

## Learn more

* [Unity Catalog metric views](https://docs.databricks.com/aws/en/uc-semantics/metric-views/) and the [YAML reference](https://docs.databricks.com/aws/en/uc-semantics/metric-views/yaml-reference/)
* [Agent metadata in metric views](https://docs.databricks.com/aws/en/uc-semantics/agent-metadata/): synonyms, display names, formats
* [Domains and subdomains](https://docs.databricks.com/aws/en/uc-semantics/domains/) and [Unity Catalog semantics](https://docs.databricks.com/aws/en/uc-semantics/) (Pages, certification)
* [Curate an effective Genie Agent](https://docs.databricks.com/aws/en/genie-agents/best-practices/) and [benchmarks](https://docs.databricks.com/aws/en/genie-agents/monitor/)
* [Import BI files using Genie Code](https://docs.databricks.com/aws/en/dashboards/manage/import-bi/) and [Extend Genie Code with agent skills](https://docs.databricks.com/aws/en/genie-code/skills/)
* [Ingest files from SharePoint](https://docs.databricks.com/aws/en/ingestion/sharepoint/)
* [Joins in metric views](https://docs.databricks.com/aws/en/uc-semantics/metric-views/joins/) and [Relationships between metric views](https://docs.databricks.com/aws/en/uc-semantics/metric-views/relationships/)
* [Use the Genie Agents API](https://docs.databricks.com/aws/en/genie-agents/conversation-api/) and [Connect metric views to Power BI](https://docs.databricks.com/aws/en/partners/bi/power-bi/publish-metric-views/)
