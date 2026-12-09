# Conversion Routing (step 6)

The kit decides *what* to convert and *whether it is safe*; native tools do the conversion where they can. Route every model and measure, record the route in `mapping.md`, and review every converter output against the design rules and the profiling evidence before accepting it.

## By file

| Source file | Route |
| --- | --- |
| `.pbit` (report template) | Genie Code `/importBI`: metric views + AI/BI dashboard. Several files: bulk import from a UC volume (runs in the background) |
| `.tmdl` file | `/importBI` into an empty UC metric view: metric views only |
| PBIP folder (`*.SemanticModel` + `*.Report`) or `.bim` | Not accepted by `/importBI`. Ask the owner to open it in Power BI Desktop and save as `.pbit`, then use `/importBI`. If that is not possible, build from the bootstrap inventory (`smb_semantic_objects`) with the YAML skeleton |
| `.pbix` | Model unreadable. Request `.pbit` or PBIP (open request, Prompt 1) |
| Tableau `.twb/.twbx/.tds/.tdsx` | `/importBI`; ask for UC metric views explicitly (Tableau imports default to local metric views) |
| LookML, dbt MetricFlow, SSAS, other | No native converter: read the files directly and hand-build from the design records |

When the user has the Databricks-provided **Power BI connector** in Genie Code, `/importBI` can check measures against the live model with read-only DAX (Public Preview). Use the same connection to capture golden values for `01_reconcile`.

## By measure (after triage)

| Triage / construct | Route |
| --- | --- |
| `auto_candidate` (incl. inherited triage) | Accept the `/importBI` output after review; reconcile |
| Time intelligence (YTD, prior period, rolling) and semi-additive balances | Use the tested patterns in `databricks-solutions/uc-semantics-patterns` (public, community-maintained, not covered by Databricks Support) rather than inventing window YAML |
| `needs_review` (CALCULATE filters, TREATAS, CROSSFILTER, iterators, USERELATIONSHIP, dynamic formats) | Review the `/importBI` output line by line against the DAX; rebuild by hand where it differs |
| `manual` (ALLSELECTED, ISINSCOPE/SELECTEDVALUE, calculation groups, field parameters) | Hand-design or `non_native` (example SQL, dashboard logic); never ship a look-alike |
| `security_rule` | Never in a metric view or agent instructions: UC row filter, column mask or ABAC (security mapping) |

Convert in `dependency_depth` order: base measures (depth 0) first, so composed measures reuse already-reconciled atomic measures.

## After conversion

* Optional coexistence: publish the reconciled metric views back to Power BI as a semantic model (Beta, Catalog Explorer or a Power BI job task). **DirectQuery** keeps UC access controls and policies in force; **Import** copies the data, so UC policies do not apply to it and the model needs a refresh.
* Promote local metric views created by a dashboard import to Unity Catalog before they are reused.
