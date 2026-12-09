# Semantic Migration Kickoff: {{PROJECT}}

Paste these prompts into **Genie Code** (Agent mode), one phase at a time. Each phase writes its output to the project folder and ends at a gate: review the output, record decisions in `decisions/DECISIONS.md`, then move on. Nothing is created in Unity Catalog before Phase 4, and only after you approve it in the conversation.

| Setting | Value |
| --- | --- |
| Project folder | `{{PROJECT_DIR}}` |
| Staging schema (inventory tables `smb_*`) | `{{STAGING_SCHEMA}}` |
| Corpus snapshot | `{{CORPUS}}` |
| Data catalogs | {{DATA_CATALOGS}} |
| Target schema for migrated assets | `{{TARGET_SCHEMA}}` |
| SharePoint sources | {{SHAREPOINT}} |
| URN org slug | `{{ORG}}` |

The prompts rely on the `uc-semantic-shape-migration` skill that the bootstrap installed. If Genie Code does not pick it up, add "Load the uc-semantic-shape-migration skill first." to the prompt.

## Before you start: business inputs

The migration is only as good as these inputs. Fill what you can in the project folder; Phase 1 lists what is still missing and who should provide it.

* `kpi_catalog.csv`: the KPIs in scope, with business and technical definitions, domain and subdomain, dimensions, single source of truth, and owners.
* `stewardship_register.csv`: definition owner, steward and custodian per domain or asset.
* `reference_questions.csv`: a handful of real questions per KPI, in business words. These become the Genie benchmarks.
* `reconciliation_cases.csv`: the same questions as machine-checkable cases (metric view measure and slices, and the matching DAX). Golden values come from the live Power BI model in Prompt 4b, so you don't type them in.
* Run the **Genie Ontology Readiness Assessment** notebook (`genie-readiness-notebook/` in this repo) on {{DATA_CATALOGS}} with `output_schema = {{STAGING_SCHEMA}}`, then re-run the bootstrap so the baseline is recorded. Re-run it on the target catalog after each wave (Prompt 6).

---

## Prompt 1: Assess

```
I'm migrating our BI semantic layer to Databricks. Project folder: {{PROJECT_DIR}}.
Read bootstrap_manifest.json and CORPUS_SUMMARY.md there, then the smb_* inventory tables in
{{STAGING_SCHEMA}} (filter project_name = '{{PROJECT}}'). Intent: assessment.

Produce, in {{PROJECT_DIR}}/assessment/:
1. inventory.md - every semantic model, report and document, grouped into candidate data products,
   with object counts and usage (visual references).
2. measure_triage.md - confirm or overturn each bootstrap triage_hint, with the reason and the
   construct class from the routing matrix. Flag security rules separately.
3. source_resolution.md - for each Power BI table, the candidate UC relation from
   smb_source_candidates, confirmed with DESCRIBE, or 'unresolved'. Note tables whose Power Query
   steps need a source view.
4. readiness_gaps.md - the readiness baseline (or say it is missing) and which gaps this migration
   will close.
5. open_requests.md - everything we must supply: unreadable .pbix files, missing owners,
   missing KPI definitions, missing reference answers, each with a suggested owner.
Do not create or change anything in Unity Catalog. End with a short summary and proposed product waves.
```

**Gate 1**: product waves agreed; open requests assigned; `kpi_catalog.csv` and `stewardship_register.csv` filled for wave 1.

## Prompt 2: Map and design (wave 1)

```
Continue the {{PROJECT}} migration (project folder {{PROJECT_DIR}}). Intent: target_design for wave 1:
<list the products from Gate 1>.

In {{PROJECT_DIR}}/design/ write:
1. Wave-1 minimum: semantic_model and stewardship_register, reusing the bootstrap object_urn values
   (vocabulary and product_contract only if I ask). Use kpi_catalog.csv and stewardship_register.csv;
   mark anything missing as unknown with an owner.
2. domains.md - start from the Genie-recommended domains on the Discover page, compare them with a
   business-capability proposal (max two levels), and give inclusion rules, stewards and the taxonomy
   lint findings for the merged set.
3. collisions.md - the collision register across measures and the documents in smb_documents.
4. mapping.md - source construct to UC target for every construct in the wave, with disposition
   (translated, partial, manual, blocked, non_native, deprecated) and evidence.
5. security_mapping.md (in {{PROJECT_DIR}}/security/) - each Power BI role filter mapped to a UC row
   filter, column mask or ABAC policy proposal.
6. conversion_routes.md - per model and measure, the route from conversion-routing.md (/importBI,
   uc-semantics-patterns, hand-built, non_native), in dependency_depth order.
Follow the Genie ontology readiness practices: stated grain per metric view, metric view per KPI group,
Genie Agent per domain/subdomain, names {subdomain}_{kpi_group}. Do not create anything yet.
```

**Gate 2**: domains and collision resolutions approved by stewards (record in `decisions/DECISIONS.md`); security mapping reviewed by the data owner.

## Prompt 3: Profile (blocking gate)

```
For {{PROJECT}} wave 1 (project folder {{PROJECT_DIR}}), run the profiling gate on every source
and join in the mapping: grain and key uniqueness, referential integrity, pre/post-join row counts,
per partition and effective date. Read-only queries, sample first. Every join needs a verdict,
including joins that would use the default many_to_one; choose many_to_one, one_to_many, a bridge,
or separate metric views with UC relationships from the evidence.
Write one profiling record per relationship to {{PROJECT_DIR}}/metric_views/<product>/profiling.md
and update mapping.md: any fail or unprofiled join blocks its metric view.
Then write the metric view design records and YAML candidates (not created) to
{{PROJECT_DIR}}/metric_views/<product>/, partitioned into ready_to_generate, needs_steward_review,
manual_build and blocked.
```

**Gate 3**: every `ready_to_generate` view has passing profiling evidence and an owner; `rely.at_most_one_match` appears only where full-scope evidence passed.

## Prompt 4: Convert (creates assets after your approval)

```
I approve creating the ready_to_generate metric views for {{PROJECT}} wave 1 in {{TARGET_SCHEMA}}.
Follow conversion_routes.md:
- .pbit / .tmdl models: run /importBI (bulk from the corpus volume when there are several), then
  review each result against the design records and profiling evidence and fix what differs;
- PBIP / .bim models that could not be saved as .pbit, and hand-built measures: build from the
  design records; time intelligence and semi-additive measures from uc-semantics-patterns;
- add comments at view, field and measure level, synonyms (smb_synonyms, Authored first) and formats;
- verify one measure at a time with MEASURE() against a direct source query; record SKIPPED
  measures in the view comment.
Write results to {{PROJECT_DIR}}/validation/<product>.md. Propose (do not apply) domain tags,
owners and PK/FK constraints as SQL in {{PROJECT_DIR}}/metric_views/<product>/governance.sql.
Stop and ask before any grant, tag, row filter or mask.
```

## Prompt 4b: Reconcile against Power BI

```
For {{PROJECT}} wave 1, fill {{PROJECT_DIR}}/reconciliation_cases.csv from reference_questions.csv
and the top slices in smb_report_visuals (10-30 cases per product, business_critical marked).
Then, using the Power BI connector, run each case's DAX read-only against the live model and insert
the results into {{STAGING_SCHEMA}}.smb_golden_values (project_name '{{PROJECT}}', one captured_at
per case, group_values in dax_group_by order, source 'genie_code_powerbi_connector').
Then run the 01_reconcile notebook for {{PROJECT}} and explain every failing case.
```

Without the connector, run `01_reconcile` with `05 = powerbi_rest` and a service principal (not for models with RLS or SSO), or enter single values in `expected_value`.

**Gate 4**: `01_reconcile` reports PASS for every business-critical case; governance SQL reviewed and applied by the owner.

## Prompt 5: Pages and Genie Agent

```
For {{PROJECT}} wave 1:
1. Prepare {{PROJECT_DIR}}/pages/bulk_import_input.md: the resolved collision register and the
   glossary sources, per domain. I will run Bulk import pages with it (Discover > Pages > Create page,
   Genie Code pane); check its conflict and duplicate flags against the register. No personal or
   sensitive data in Pages.
2. In {{PROJECT_DIR}}/genie/, one Genie Agent spec per domain/subdomain as serialized_space JSON:
   description, the created metric views only (no base views or raw tables), a focused set of
   objects, instructions as trigger -> action -> example, example SQL from the validated queries,
   and benchmarks with 2-4 phrasings per question and SQL answers verified live. If questions
   span domains, add a parent agent spec with the domain agents as subagents and routing guidance.
After I approve a spec, create the Genie Agent through the API, run its benchmarks, and report accuracy.
```

**Gate 5**: benchmark accuracy meets the bar in the agent spec; Pages approved by stewards.

## Prompt 6: Validate and release

```
For {{PROJECT}} wave 1: re-run all Genie Agent benchmarks, then write the migration package summary
to {{PROJECT_DIR}}/MIGRATION_PACKAGE.md (executive summary, coverage %, mapping, decisions, open
items, deployment plan, rollback). List what I should re-check with the Genie Ontology Readiness
Assessment notebook on the target catalog, and the pilot plan with business users.
```

**Gate 6**: readiness re-run shows the expected movement over the baseline; pilot users named; feedback loop owner named. Start wave 2 from Prompt 2.

---

## Optional: migrate report visuals to AI/BI dashboards

```
For {{PROJECT}}, rebuild the report <report name> as an AI/BI dashboard on the metric views created
in {{TARGET_SCHEMA}}. Use smb_report_visuals (project_name = '{{PROJECT}}') for pages, visuals and
fields. Never re-implement a measure in widget SQL; if a visual needs a measure that was not
migrated, list it. Verify every widget renders.
```

## Optional: keep Power BI on the governed metric views

```
For {{PROJECT}}, propose which reconciled metric views to publish back to Power BI as semantic
models (Beta), in DirectQuery so UC policies keep applying, and which reports to repoint.
```

## Useful follow-ups

* "Show me every measure in {{PROJECT}} that uses CALCULATE with ALLSELECTED, and what we decided for each."
* "Which Power BI measures in {{PROJECT}} are not used by any visual? Propose which to deprecate."
* "Compare the 'Net Sales' definitions across the semantic models and documents and draft the disambiguation Page."
