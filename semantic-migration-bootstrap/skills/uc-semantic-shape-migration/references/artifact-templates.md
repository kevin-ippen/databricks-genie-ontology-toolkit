# Artifact Templates

Use these shapes; drop fields that genuinely do not apply, but mark unknowns as `unknown` rather than omitting them. URN form: `urn:<org>:<artifact>:<domain>:<name>:<version>`. The bootstrap already assigns source URNs (`urn:<org>:source:powerbi:<model>:<table.object>:<type>`) in `smb_semantic_objects.object_urn`; reuse them as `source_id`.

## 1. Inventory row

```yaml
source_id: <tool-native id or path#object>
location: <file/url/repo path + line>
asset_type: measure | table | relationship | report | term | role | ...
parent: <container id>
name: ...
description: ...
labels: []
synonyms: []
usage_signal: {reports: n, visuals: n, queries_90d: n, consumers: [], note: unknown}
upstream: [<table>]
grain: <business statement + keys> | unknown
security_constructs: []
owners_declared: []
status: auto_candidate | needs_review | manual | deprecated_candidate | out_of_scope
candidate_product: <product urn>
```

## 2. IR artifacts

```yaml
semantic_model:
  urn: urn:<org>:semantic_model:<domain>:<name>:v1
  datasets:
    - urn: ...
      relation: <catalog.schema.table>
      grain: {statement: "one row per order line", keys: [order_id, line_no]}
  relationships:
    - urn: ...
      left: <dataset urn>
      right: <dataset urn>
      keys: [[fk, pk]]
      declared_cardinality: many_to_one
      measured_cardinality: many_to_one | unprofiled
      evidence_ref: <profiling record id>
  dimensions: [{urn, dataset, expr, display_name, synonyms, format, concept_urn}]
  measures:
    - urn: ...
      kind: atomic | composed | ratio | distinct | window | lod
      source_expression: "<verbatim source syntax>"
      normalized_expression: "SUM(net_amount)"
      depends_on: [<measure urns>]
      additivity: additive | semi_additive | non_additive
      unit: USD
      filter_context: "<how the source evaluated filters>"
      confidence: translated | partial | manual | blocked
      loss_notes: ...
      concept_urn: ...
vocabulary:
  concepts:
    - urn: ...
      pref_label: ...
      qualified_label: "Net Revenue (Finance)"
      alt_labels: []
      deprecated_labels: []
      broader: []
      narrower: []
      related: []
      standard_mappings: [{scheme, code, match: exact|close|broad}]
      home_domain: ...
product_contract:
  urn: urn:<org>:product:<domain>:<name>:v1   # see manifest below
stewardship_register:
  - asset_urn: ...
    definition_owner: <group/person> | unknown
    steward: ...
    custodian: ...
    consumers: []
```

## 3. Metric view YAML skeleton

For hand-built views only; `/importBI` output is reviewed against the same rules. Verify field names and features against the current metric view YAML reference and the target runtime before marking `ready_to_generate`. `display_name`, `synonyms`, `format`, `comment`, join `cardinality`, window `offset`, and `inclusive`/`exclusive` require spec 1.1+; `cardinality: one_to_many` also needs DBR 18.1+. Name the view `{subdomain}_{kpi_group}`. `;` and `$$` must not appear anywhere in the YAML.

```yaml
version: 1.1
comment: "<purpose>. Grain: one row per <grain> (<keys>). Product: <urn>."
source: <catalog>.<schema>.<table at the view's grain, or v_ source view>
filter: <deterministic row filter, if the business definition requires one>
joins:
  - name: customer            # one join per role for role-playing dims
    source: <catalog>.<schema>.dim_customer
    on: source.customer_id = customer.customer_id
    # cardinality omitted = many_to_one (the default) - still needs a passing profiling verdict
    # rely: {at_most_one_match: true}   # ONLY with a passing full-scope evidence_ref; not validated at runtime
  # - name: orders                    # fact at a finer grain, measured at its own grain (spec 1.1, DBR 18.1+)
  #   source: <catalog>.<schema>.fact_orders
  #   on: orders.customer_id = source.customer_id
  #   cardinality: one_to_many        # usable in measures only, not in fields
fields:                       # current spec keyword; `dimensions:` is accepted as a synonym
  - name: order_date
    expr: source.order_date
    comment: "..."
    display_name: "Order Date"
    format: {type: date, date_format: year_month_day}
  - name: customer_segment
    expr: customer.segment
    comment: "Values are upper-case codes, e.g. SMB, ENT"
    synonyms: ["segment"]
measures:
  - name: gross_revenue                # atomic
    expr: SUM(source.gross_amount)
    comment: "Additive. Unit USD. Source: <source_id>."
    synonyms: ["gross sales"]
  - name: order_count                  # atomic
    expr: COUNT(DISTINCT source.order_id)
  - name: avg_order_value              # composed from atomic measures
    expr: try_divide(MEASURE(gross_revenue), MEASURE(order_count))
  - name: revenue_trailing_7d          # window: explicit order + range
    expr: SUM(source.gross_amount)
    window:
      - order: order_date
        range: trailing 7 day
        semiadditive: last
```

Design record per view: `purpose`, `grain`, `keys`, `joins[] + evidence_ref`, `dimensions[]`, `atomic[]`, `composed[] + depends_on`, `time_behavior`, `unsupported_constructs[] + disposition`, `status`. Write skipped source measures into the view's top-level `comment:` as `SKIPPED: <name> | <reason>`.

## 4. Data product manifest

```yaml
urn: urn:<org>:product:<domain>:<name>:v1
name: ...
type: source_aligned | aggregate | consumer_aligned
version: 1.0.0
status: draft | reviewed | certified | deprecated
owning_domain: ...
roles: {owner: ..., steward: ..., custodian: ...}
input_ports:
  - {product_urn: ..., contract_version: ..., compatibility: backward}
output_ports:
  schemas: []
  tables: []
  metric_views: []
  pages: []
  genie_agent: ...
  dashboards: []
  functions: []
  sharing: []
management_ports:
  freshness_monitor: ...
  quality_monitors: []
  usage_cost: ...
  incident: {on_call: ..., channel: ...}
  home_page: <page urn>
contract:
  schema_compatibility: backward | full | none
  freshness_sla: "<= 6h after source close"
  quality_checks: [{name, expectation, severity}]
  security_classification: <governed tag value>
  deprecation_policy: "90 days notice, successor named"
lifecycle: {created, reviewed, certified, deprecated, end_of_life, successor}
tags: {product_urn: ..., product_version: ..., classification: ..., domain: ..., subdomain: ...}
```

## 5. Page draft

```markdown
# <Title> [(<Qualifier>)]
Qualified name: <domain>.<concept>   Status: draft | reviewed | certified   Review by: <date>
Home domain: <domain/subdomain>

## Definition
<1-3 sentences: what it is, scope, what it excludes>

## Calculation (metrics only)
Atomic inputs: <measure urns>  Formula intent: <...>  Grain: <...>  Unit: <...>

## Synonyms
Preferred: ...  Accepted: ...  Discouraged/deprecated: ...

## Linked assets
Metric views / tables / products / related Pages

## Ownership
Definition owner / steward / custodian

## Lineage and standards
<source evidence, external standard mappings>

## Decision log
| Date | Decision | Alternatives | Approver |
```

## 6. Genie agent spec

```yaml
name: ...                      # required: routing depends on it
description: ...               # required: what it answers, for whom, what it does not cover
product_urn: ...
domain: ...                    # one agent per domain or subdomain
audience: ...
business_questions: []
in_scope: {metric_views: [], tables: [], pages: [], example_sql: []}   # certified only, <= 30 items total
excluded_raw_assets: []        # base views/tables replaced by a metric view - not exposed
exclusions: []
instructions:                  # each: trigger -> required action -> example
  - {trigger: "When the user asks about <X>", action: "always <Y>", example: "<question> -> <expected behavior>"}
ambiguity_handling: "Ask which <term> when ...; default to <canonical urn> only if approved"
escalation: <owner/channel>
owner: ...
quality_gate: "benchmark accuracy >= <x>% on set <id>"
benchmarks: [{question, phrasings: [2-4], golden_sql_ref, expected_conditions}]
genie_one_routing: {description, keywords, domains, not_for: []}
```

## 7. Genie One skill spec

```markdown
---
name: <procedure-name>
description: <trigger: when to use>
---
## Inputs and preconditions
## Method (numbered steps)
## Approved assets and example SQL patterns
## Guardrails (terms to disambiguate, source caveats, things never to do)
## Output format and evidence required
## Completion checks
## Escalation / handoff
```

## 8. Validation pack

```yaml
migration_unit: <product or view urn>
reference_outputs:          # 10-30
  - id: ref_01
    description: "Total gross revenue FY2025"
    source_query: "<source tool query/visual + filters>"
    target_query: "SELECT MEASURE(gross_revenue) FROM <mv> WHERE ..."
    grain: ...
    expected: <value or file>
    tolerance: {abs: 0.01, rel: 0.0001}
    coverage: total | high_use_slice | top_dim | boundary_period | subtotal | filter_behavior
comparison: row_order_insensitive
structural_tests: [grain_unique, join_no_fanout, ri_orphans_le_threshold]
semantic_completeness: [description, synonyms, owner, steward]
agent_benchmarks: [{question, phrasings, golden_sql (live-verified), expected_conditions}]
confidence: [{asset_urn, level, explanation}]
ci_admission: ["all reference_outputs pass", "no blocked gates", "steward approval recorded", "all agent benchmarks re-run after the last change"]
```
