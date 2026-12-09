# Genie Ontology Readiness Practices (apply at every build step)

The house method for AI-ready semantics. The migration produces assets that must pass these rules, and the Genie Ontology Readiness Assessment notebook scores them. Load this file at steps 6, 8 and 9, and whenever you write a design or a Genie Agent.

## The five phases and where they land in the migration

| Readiness phase | You end with | Migration steps |
| --- | --- | --- |
| 1. Prepare | Scoped KPI list mapped to one UC source of truth each, owners, ground-truth questions | 0-3 (inventory, IR, profiling) plus `kpi_catalog.csv`, `reference_questions.csv` |
| 2. Build the semantic layer | Governed metric views with a stated grain, profiled joins, metadata at three levels | 6 |
| 3. Organize by domain | Agents per domain/subdomain, metric views per KPI group, domain tags | 4, 7, 8 |
| 4. Test incrementally | Each measure validated, example SQL saved, 2-4 phrasing benchmarks | 9 |
| 5. Validate and release | Regression-tested agents, pilot with real users, feedback loop | 9-10, deployment plan |

## Metric views

* **State the grain of every metric view, and keep each measure at its own grain.** The source is a table, view or metric view at the view's grain. Facts at a different grain either join with `cardinality: one_to_many` (spec 1.1, DBR 18.1+; measured at their own grain, no double counting; bridge tables for many-to-many), or stay in their own fact metric view with a UC relationship (Beta) to a shared dimension metric view, never fact-to-fact. A base view (CTEs, or a subquery in `source:`) is still the right tool for Power Query transforms or heavy pre-joins, but is not required for multi-fact KPIs.
* **Always expose a metric view, not the base view**, even when the base view returns the right numbers. Once the metric view exists, remove the base view and raw tables from the Genie Agent.
* Add **LEFT OUTER** dimension joins only for dimensions a KPI filters or groups by. A base view can expose a join key and the metric view adds the remaining dimension joins.
* **Add and validate one measure at a time** against the trusted number before adding the next.
* Co-locate measures only when they share the same source grain and join path (or a profiled `one_to_many` branch). Compose with `MEASURE()`.
* Prefer **separate metric views per KPI group** over one large view: when a large view breaks, it is hard to tell which measure did it.
* **Comment at all three levels**: view, field, measure. Spell out abbreviations; document value formats (e.g. upper-case codes) in the field comment.
* **Synonyms**: the terms people actually say, up to ten per field or measure. Unqualified synonyms go only to the steward-approved canonical concept.
* **Format specs** on dates, currency and percentages.
* **Name** `{subdomain}_{kpi_group}`, and **tag** metric views with domain and subdomain governed tags.

## Genie Agents

* **One agent per business domain or subdomain**; metric view = KPI group inside it. Keep it focused: the docs recommend five or fewer tables, and the hard limit is 50 tables, views and metric views. Split into subdomain agents well before the limit, and answer cross-domain questions with a parent agent that uses the domain agents as subagents (Beta, Agent mode only; up to 20 subagent runs per question, 5 levels deep).
* Every agent has a **name and a description** (what it answers, for whom, what it does not). Subagent routing depends on them, plus the guidance you write for each subagent; say which agent to prefer when data overlaps.
* Keep the spec as a `serialized_space` JSON (Genie Agents API) in the project folder or Git, so it is reviewed before creation and redeployable.
* **Instructions** follow: trigger condition -> required action -> example.
* **Example SQL**: save each validated query. Keep it simple (prefer `WHERE` over `CASE`).
* Leave **prompt matching** on for categorical columns; add exact-match filter instructions for ambiguous values.
* **Benchmarks**: 2-4 phrasings per question, each with live-verified ground-truth SQL. More phrasings for complex or easily misread questions. Cover every KPI in the group.
* **Re-run all benchmarks after every change** (new measure, new instruction). A newly failing benchmark points at the latest change. Regression is per agent; also test cross-agent routing if agents are combined.
* Pilot with business users; keep conversations reviewable by agent managers so curators see feedback. Feed failures and feedback back into phase 4.

## Governance

* **Certify** canonical assets and **name a steward** per domain. Group or service-principal ownership, not individuals.
* Domains organize discovery; they are never a security boundary. Security is UC grants, row filters, column masks, ABAC.
* Deprecate replaced assets explicitly and name the successor.

## Readiness checks to run on a migration wave before release

Re-run the Genie Ontology Readiness Assessment notebook on the target catalog after each wave, with output to the staging schema, and compare with the baseline in `CORPUS_SUMMARY.md`. A wave should move these signals, and should never lower them:

| Pillar / check | What the wave must show |
| --- | --- |
| Metadata Richness | Every new view, field and measure has a meaningful comment (>= 20 chars for views, >= 8 for fields; not a restated name) |
| Relationships & Modeling | PK/FK constraints declared on the gold tables the metric views use, matching the profiled joins |
| Metrics | New metric views have descriptions and commented measures; no two measures with the same name and different definitions |
| Genie Agents | Agent has a description, instructions, example SQL, benchmarks, uses metric views not raw tables, stays focused (the notebook flags agents with more than 25 tables) |
| Domains & Stewardship | New assets carry domain tags, group owner or steward tag, certification status |
| Semantic quality: description quality | Comments state business meaning, grain, units/currency and caveats |
| Semantic quality: vocabulary | Business terms from the source glossary appear as synonyms or Pages |
