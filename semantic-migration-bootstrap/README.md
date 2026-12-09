# Semantic Migration Bootstrap

Move a Power BI semantic layer (models, measures, reports) and the business documents that define it into Databricks-native semantics: **metric views, Pages, domains, Genie Agents and Unity Catalog security**. The kit does the mechanical part (collect, stage, parse, inventory) in one notebook, then hands off to **Genie Code** with a phase-by-phase playbook for the judgment part: assess, map, profile, convert, validate.

It follows the Genie Ontology Readiness method: one source per metric view, metadata at every level, one Genie Agent per domain, one measure validated at a time, benchmarks re-run after every change. Progress is measured with the **Genie Ontology Readiness Assessment** notebook in this toolkit.

## How it works

| Step | Who | You end with |
| --- | --- | --- |
| 1. Bootstrap | `00_bootstrap` notebook (about 5 minutes) | A staged, read-only snapshot of every source file, inventory tables in a staging schema, a project folder, and the Genie Code skill installed |
| 2. Assess and map | Genie Code, Prompts 1-3 of `KICKOFF.md` | Inventory, triage, source resolution, domain proposal, collision register, mapping, profiling evidence. Proposals only |
| 3. Convert and validate | Genie Code, Prompts 4-6, after your approval | Metric views created and reconciled one measure at a time, Pages and Genie Agent drafts, benchmarks, migration package |

Nothing is created in Unity Catalog (other than the staging schema and volume) until you approve a wave in the conversation.

## Quick start

1. Clone or import this folder into the workspace. Attach `00_bootstrap` to **serverless** or a UC cluster (DBR 17.3 LTS+ if you use SharePoint; DBR 13.3+ otherwise).
2. **Run all** once. The widgets appear and the run stops with a list of what is missing.
3. Fill in widgets 01-03 and at least one source (05, or 06 + 07). Optionally 08-09. **Run all** again.
4. Open `KICKOFF.md` in the project folder (linked at the end of the run), open Genie Code, and paste **Prompt 1**.

Recommended before step 4: run the Genie Ontology Readiness Assessment notebook on your data catalogs with output to the same staging schema, then re-run the bootstrap. The baseline is then recorded in the project folder and used to prioritise.

## Providing sources

Mix any of these in one run; each becomes a numbered source (`src_01`, `src_02`, ...).

| Where your files are | What to do |
| --- | --- |
| A Unity Catalog volume | Put the path in **05**, e.g. `/Volumes/main/bi/exports/finance` |
| A workspace or Git folder | Put the path in **05**, e.g. `/Workspace/Shared/powerbi/Finance` |
| SharePoint (site, library, folder or file URL) | Put the URLs in **06** and a Unity Catalog SharePoint connection in **07**. The notebook reads them through the connection (`binaryFile` reader) and stages copies |
| SharePoint, no connection yet | Either ask an admin to create one (see [Ingest files from SharePoint](https://docs.databricks.com/aws/en/ingestion/sharepoint/)), download the files into a volume, or enable the **Microsoft 365** connector in Genie Code (Customizations > Connectors) so Genie Code can read the documents directly during the assessment |

### Power BI formats

| Format | Model (tables, measures, relationships, RLS) | Report (pages, visuals, fields used) |
| --- | --- | --- |
| Power BI Project (PBIP) with TMDL (`*.SemanticModel/definition/*.tmdl`) | Yes | Yes (PBIR `*.Report/definition/pages/...`) |
| PBIP with `model.bim`, or a standalone `.bim` | Yes | Yes (legacy `report.json`) |
| `.pbit` template | Yes | Yes |
| `.pbix` | **No**: the model is compressed. Save as `.pbit` or PBIP in Power BI Desktop | Yes |

Tableau (`.twb`, `.tds`), LookML (`.lkml`), dbt semantic YAML and SQL files are staged and classified; Genie Code reads them directly during the assessment. Documents (`.md`, `.txt`, `.html`, `.csv`, SharePoint pages) are extracted as text; `.pdf`, `.docx` and `.pptx` are extracted when **12** is `ai_parse`.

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
