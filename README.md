# Databricks Genie Ontology Toolkit

Two notebooks and a Genie Code skill for making Unity Catalog data **answerable by Genie**: measure how ready your semantics are, move your BI semantic layer into Databricks-native semantics, and prove the move worked.

| Solution | Answers | You run it | You get |
| --- | --- | --- | --- |
| [**Genie Ontology Readiness Assessment**](genie-readiness-notebook/) | *How ready is this catalog for Genie, and what do we fix first?* | Before you start, and after every change | Coverage and semantic-quality scores, ranked gaps, drill-downs, trend tables |
| [**Semantic Migration Bootstrap**](semantic-migration-bootstrap/) | *How do we move our Power BI models, reports and glossaries to metric views, Pages, domains and Genie Agents safely?* | Once per migration project | An inventory of everything in scope, a Genie Code playbook that converts with `/importBI` behind steward approval gates, and a pass/fail check of your key numbers against Power BI |

## How they fit together

The two solutions form one loop. The assessment sets the baseline and the priorities, the migration closes the gaps, and the assessment measures the result.

```mermaid
flowchart LR
    A["<b>1. Assess</b><br/>Readiness notebook<br/>on the data catalogs"] -->|baseline + top gaps| B["<b>2. Bootstrap</b><br/>Stage and inventory<br/>Power BI + documents"]
    B -->|KICKOFF.md| C["<b>3. Migrate</b><br/>Genie Code:<br/>assess, map, profile, build"]
    C -->|metric views, Pages,<br/>domains, Genie Agents| D["<b>4. Re-assess</b><br/>Readiness notebook<br/>on the target catalog"]
    D -->|next wave| C
```

The handoff is a shared **staging schema**. Point the readiness notebook's `output_schema` at the same schema the bootstrap uses, and the bootstrap picks up the latest baseline automatically:

```mermaid
flowchart TB
    R["Readiness notebook"] -- writes --> T[("staging schema<br/>genie_readiness_runs<br/>genie_readiness_pillars ...")]
    S["Bootstrap notebook"] -- writes --> I[("staging schema<br/>smb_semantic_objects<br/>smb_relationships ...")]
    T -- baseline score + top gaps --> S
    I --> G["Genie Code<br/>uc-semantic-shape-migration skill"]
    T --> G
    G -- builds --> U[("target schema<br/>metric views, Pages,<br/>Genie Agents")]
    U -. re-assessed by .-> R
```

## Quick start

1. **Clone this repo** into your workspace as a [Git folder](https://docs.databricks.com/aws/en/repos/git-operations-with-repos/), or import the two folders.
2. **Assess.** Open `genie-readiness-notebook/`, set `catalogs` to the catalogs your BI reports read from and `output_schema` to a staging schema (for example `main.semantic_migration`), and **Run all**.
3. **Bootstrap.** Open `semantic-migration-bootstrap/00_bootstrap`, set the same staging catalog and schema, point it at your Power BI files and documents (volume, workspace folder or SharePoint), and **Run all**.
4. **Migrate.** Open the generated `KICKOFF.md`, open [Genie Code](https://docs.databricks.com/aws/en/genie-code/skills/), and paste Prompt 1. Work through the six phases, one wave of data products at a time.
5. **Re-assess** the target catalog after each wave and compare with the baseline.

Each solution also works on its own: the assessment needs no migration, and the bootstrap runs without a baseline (it tells you it is missing).

## The method behind both

Both solutions apply the same Genie ontology readiness practices. The assessment scores them; the migration builds to them.

| Practice | Scored by the assessment | Enforced by the migration |
| --- | --- | --- |
| Curated gold layer with keys and documented tables | Metadata Richness, Relationships & Modeling | Source resolution and profiling gate before any join |
| KPIs as governed [metric views](https://docs.databricks.com/aws/en/uc-semantics/metric-views/), stated grain, profiled joins, commented at view, field and measure level | Metrics, description quality, metric consistency | Profiling gate, `/importBI` output review, reconciliation against Power BI (`01_reconcile`) |
| Business vocabulary as synonyms and [Pages](https://docs.databricks.com/aws/en/uc-semantics/) | Business vocabulary | Glossary extraction, collision register, Page drafts |
| Business-aligned [domains](https://docs.databricks.com/aws/en/uc-semantics/domains/) with stewards and certification | Domains & Stewardship | Domain proposal and taxonomy lint |
| Focused [Genie Agents](https://docs.databricks.com/aws/en/genie-agents/best-practices/) on metric views, with [benchmarks](https://docs.databricks.com/aws/en/genie-agents/monitor/) | Genie Agents | Agent specs, 2-4 phrasings per benchmark, re-run after every change |
| Security in Unity Catalog, never in reports or agent instructions | UC Foundation (access) | Power BI roles mapped to row filters, masks and ABAC |

## Safe by default

* Both notebooks **read metadata and files, never table rows**, and write only to the locations you choose.
* Nothing is created in Unity Catalog (beyond the staging schema) until you approve a migration wave in Genie Code.
* Model calls are optional, can be switched off, and go only to Databricks model endpoints (`ai_query`, `ai_parse_document`). Each README lists exactly what is read, written and sent.

## Learn more

* [Best practices](BEST_PRACTICES.md): lessons from an end-to-end POC on the data model, semantics, Genie Agents, skills, security and operations
* [Unity Catalog semantics](https://docs.databricks.com/aws/en/uc-semantics/): metric views, domains, Pages, certification
* [Agent metadata in metric views](https://docs.databricks.com/aws/en/uc-semantics/agent-metadata/): display names, synonyms, formats
* [Curate an effective Genie Agent](https://docs.databricks.com/aws/en/genie-agents/best-practices/) and [Test and monitor a Genie Agent](https://docs.databricks.com/aws/en/genie-agents/monitor/)
* [Extend Genie Code with agent skills](https://docs.databricks.com/aws/en/genie-code/skills/)
