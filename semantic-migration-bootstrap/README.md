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
| 3. Build and validate | Genie Code, Prompts 4-6, after your approval | Metric views reconciled one measure at a time, Pages, Genie Agents with benchmarks, a migration package |

Nothing is created in Unity Catalog (beyond the staging schema and volume) until you approve a wave in the conversation.

### When to use this, and when the built-in import is enough

Genie Code can already [import a single `.pbit` or `.tmdl` file](https://docs.databricks.com/aws/en/dashboards/manage/import-bi/) into metric views and an AI/BI dashboard. This kit builds on the same Genie Code translation skill and adds what an enterprise migration needs on top: a whole-corpus inventory, glossary extraction, steward review gates, join profiling, security mapping, reconciliation and readiness tracking.

| Situation | Use |
| --- | --- |
| One report, quick conversion, no governance review | Built-in import (`/importBI` in Genie Code) |
| Many models and reports, overlapping measures, glossaries in SharePoint, stewards to sign off, RLS to re-home, a readiness bar to hit | This kit |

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
* `visual_refs` counts how many report visuals use each measure or column: the usage signal for prioritising and for picking reconciliation cases.

## Kit layout

```
semantic-migration-bootstrap/
  00_bootstrap                      notebook: stage, parse, inventory, kickoff, install skill
  PLAYBOOK.md                       Genie Code prompts per phase (copied to KICKOFF.md with your names filled in)
  templates/                        kpi_catalog.csv, stewardship_register.csv, reference_questions.csv
  skills/uc-semantic-shape-migration/
    SKILL.md                        migration method, hard rules, quality gates
    references/                     bootstrap-handoff, source-formats, profiling-gate, routing-matrix,
                                    artifact-templates, genie-readiness-practices
```

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| `.pbix` listed under parse issues | Save the file as `.pbit` or PBIP in Power BI Desktop and add it as a source |
| A workspace notebook is "unreadable" | Notebooks are not copied. Export SQL or documentation as files |
| SharePoint read failed | Check the connection grant and scope, the URL type (site, library, folder or file), and that the compute is DBR 17.3 LTS+ or serverless |
| Genie Code does not follow the method | Start the prompt with "Load the uc-semantic-shape-migration skill first", and check the skill folder from widget 13 |
| Readiness baseline "not found" | Run the readiness notebook with its output schema set to the staging schema, then re-run the bootstrap |

## Learn more

* [Unity Catalog metric views](https://docs.databricks.com/aws/en/uc-semantics/metric-views/) and the [YAML reference](https://docs.databricks.com/aws/en/uc-semantics/metric-views/yaml-reference/)
* [Agent metadata in metric views](https://docs.databricks.com/aws/en/uc-semantics/agent-metadata/): synonyms, display names, formats
* [Domains and subdomains](https://docs.databricks.com/aws/en/uc-semantics/domains/) and [Unity Catalog semantics](https://docs.databricks.com/aws/en/uc-semantics/) (Pages, certification)
* [Curate an effective Genie Agent](https://docs.databricks.com/aws/en/genie-agents/best-practices/) and [benchmarks](https://docs.databricks.com/aws/en/genie-agents/monitor/)
* [Import BI files using Genie Code](https://docs.databricks.com/aws/en/dashboards/manage/import-bi/) and [Extend Genie Code with agent skills](https://docs.databricks.com/aws/en/genie-code/skills/)
* [Ingest files from SharePoint](https://docs.databricks.com/aws/en/ingestion/sharepoint/)
