# Routing Matrix and Taxonomy Rules

## Construct taxonomy (classify every IR construct as exactly one)

| Class | Examples |
| --- | --- |
| `source_table` / `row_expression` / `conformed_dimension` | fact/dim tables, calculated columns, date dim |
| `atomic_measure` | SUM, COUNT, MIN/MAX over one column |
| `composed_measure` / `ratio` / `distinct_count` | margin %, AOV, unique customers |
| `window_measure` / `time_measure` | YTD, rolling N, prior period, semi-additive balances |
| `lod_measure` | Tableau FIXED, DAX iterators over a fixed grain, aggregate-of-aggregate |
| `calc_group_operator` | DAX calculation groups, time-intelligence switches |
| `visual_or_context_logic` | ALLSELECTED, ISINSCOPE, table calcs, visual totals |
| `relationship` / `hierarchy` / `temporal_relationship` | joins, drill paths, SCD2 effective dating |
| `concept` / `synonym` / `standard_mapping` | glossary terms, acronyms, FIBO/ISO/NAICS links |
| `procedure` / `diagnostic_workflow` / `canonical_qa` | runbooks, "how we analyze churn", FAQ |
| `security_rule` / `policy_classification` | RLS roles, user attributes, sensitivity labels |
| `product` / `contract` / `sla` / `ownership_assertion` | app/model packaging, freshness promises, owners |

The bootstrap `triage_hint` column maps roughly as: `auto_candidate` -> `atomic_measure` / `composed_measure` / `row_expression`; `needs_review` -> `window_measure`, `lod_measure`, role-playing `relationship`, `CALCULATE` filters; `manual` -> `visual_or_context_logic`, `calc_group_operator`; `security_rule` -> `security_rule`. It is a regex heuristic: confirm every row.

## Baseline construct -> target mapping

| Source construct | Target | Required treatment |
| --- | --- | --- |
| Subject area / capability | Domain or subdomain | Durable business capability; not a source-system or security container |
| Business term, entity, acronym, definition | Page | Description, synonyms, owner/steward, home domain, related links, status |
| Fact/dimension semantic model | Gold table/view + metric view | Explicit source grain and tested joins |
| Atomic measure | Metric view measure | Define first; unit, additivity, filters, lineage |
| Ratio / derived metric | Composed measure over atomic measures | Rebuild from numerator/denominator; keep formula intent |
| Dimension / attribute | Metric view field (dimension) | Explicit list, comment, display name, synonyms, format |
| Relationship | Metric view join + UC PK/FK constraints | Profile cardinality before any reliance/cardinality hint |
| Calendar / hierarchy | Conformed dimension | Reuse across views; never recreate per view |
| Time intelligence | Window measure or curated precomputed table | Explicit time order; fiscal period index where needed |
| LOD / aggregate-of-aggregate | LOD pattern or pre-aggregated table at fixed grain | Preserve fixed grain and filter semantics |
| Calculation group | Separate explicit measures, or window measures | Document combinatorial expansion; `partial` at best |
| Visual-only / context-dependent calc | Example SQL, trusted asset, or dashboard logic | Mark `non_native` |
| Analytical procedure | Genie One skill + example SQL | Inputs, steps, guardrails, completion criteria |
| Canonical question | Certified trusted asset + benchmark question | Expected-answer conditions + golden SQL |
| Report-level security | UC row filter, column mask, grant, or ABAC policy | Bound to data, never to dashboard/agent instructions |
| Fixed-grain report dataset | View or materialized view | Do not use a metric view as a report extract |
| Report page / visual | AI/BI dashboard on the metric views (only if visuals are in scope) | Build on migrated metric views; never re-implement measures in widget SQL |
| Source model / app / cube | Data-product-as-code bundle | Home Page, contract, ports, lifecycle, owner |

Any deviation goes in the exception log: `construct_urn`, `baseline_target`, `chosen_target`, `reason`, `evidence`, `approver`.

## Disposition values

| Value | Meaning |
| --- | --- |
| `translated` | Native equivalent, reconciled or reconcilable |
| `partial` | Native target exists but loses behavior (document loss) |
| `manual` | Needs human design; skeleton + notes provided |
| `blocked` | Unsafe until a named decision/evidence is supplied |
| `non_native` | Kept as example SQL / dashboard logic / metadata only |
| `deprecated` | Not migrated; consumers + successor listed |

## Taxonomy lint (run on the domain proposal)

Flag each as a finding with severity:
* More than 2 levels, or top-level count outside 8-12 without rationale
* Domain named after a source system, tool, team, or org unit
* Domain used (or described) as an access boundary
* Classification values (sensitivity, region, LOB, regulatory) modeled as subdomains
* Analytic hierarchy (product/geo/org/fiscal) modeled as domains
* Domain with no steward, no inclusion/exclusion rule, or < 2 candidate assets
* Overlapping inclusion rules between sibling domains
* Page with zero or multiple home domains
* Unqualified term claimed by more than one domain

## Collision register columns

`term`, `candidate_definitions[] (urn, domain, expression, source_evidence)`, `classification (duplicate|qualified_variant|error)`, `proposed_resolution`, `canonical_urn`, `definition_owner`, `status (open|approved|rejected)`, `decision_date`. Status `open` blocks publication of every asset that uses the term.
