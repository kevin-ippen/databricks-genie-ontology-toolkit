# Best practices: data model, semantics, Genie Agents and skills

Lessons from a proof of concept that made a multi-site retail business's commercial playbook answerable by Genie, end to end in Unity Catalog. The playbook was real; the data was a realistic synthetic simulation of it. Use this page as a checklist when you shape your own setup. The numbers quoted come from that POC and are there to show scale, not to set targets.

**Start here:** run the [Genie Ontology Readiness Assessment](genie-readiness-notebook/) to get a baseline. If you have BI semantic models to bring across, use the [Semantic Migration Bootstrap](semantic-migration-bootstrap/). If existing SQL or SSRS reports disagree on a KPI, settle its definition with the [KPI Conflict Reconciler](kpi-reconciler/) before you migrate it. Build in waves, with explicit checks after each wave, and re-assess after every wave. Measure readiness; don't assume it.

## 1. Data model

* **Model the levers, not just the outcomes.** Store what was *configured* (prices, fees, thresholds, targets, with the dates each was in force) separately from what *actually happened* on each transaction. Without both, "what was the setting and did it bind?" can't be answered.
* **Fix the calendar first.** Define the fiscal or trading week. Compare year on year against the date 364 days earlier so weekdays line up. Set like-for-like rules for sites that open, close or split. Every trend answer depends on these.
* **Hold money in one reporting currency** and add a `_local` suffix to any local-currency field. Keep ratios currency-neutral so they can span every region.
* **Model experiments explicitly.** Keep a test register that records the test and control units, the lever moved, the dates and the read window. Test-versus-control impact can't be calculated from metric views alone.
* **Keep dated history of organisational relationships**, such as who owns or manages each site and which region it belongs to. Results then attribute correctly after changes.
* **Measure how many transactions can be linked to a customer.** Some channels (third-party marketplaces, guest checkout) usually can't be linked. Record the linked share by channel and use it to caveat customer metrics.
* **Close the learning loop.** Store each recommendation and prediction alongside what actually happened, so you can measure over time how far to trust the models.
* **Declare keys, and check for orphans before declaring them.** Give every entity and fact table a primary key, and give every dimension a foreign key. Don't declare a foreign key where the key isn't unique (for example, a week start in a daily calendar) or where one column points at different tables depending on a type column. Document why instead.
* **Build metrics on a clean base view** (for example, completed transactions only), not on raw fact tables.
* **Keep the agent's schema clean.** Put answer keys, backups, intermediate tables and restricted data in a separate schema. If Genie can see a table, it may use it.
* **Keep enough history for the questions people ask.** Trend and decline questions need several years, including a baseline from before any major disruption. If detailed history is short, add a weekly history and make sure its band definitions match the detailed data where the two meet.

## 2. Semantics

* **The business definition wins.** Keep a register of terms whose meaning collides between the business's own documents and the data. When they differ, change the data definition. In the POC, this register found a ratio whose denominator covered a different population from its numerator.
* **Settle conflicting KPI definitions before you migrate them.** When several reports compute the same KPI differently, list every definition, name the cause of each difference (source, time window, filter, formula, grain) and, where you can, measure how much each cause moves the number. Then have a steward choose: keep one definition, or split the KPI into two clearly named ones. Record the decision and its rationale, and give each report that changes a reason. The most common definition isn't necessarily the right one, and migrating every variant just moves the argument into the metric views.
* **Comment 100% of what the agent can see**, down to every metric view field and measure. LLM drafts are fine, but a person should review them before they're applied. Put the grain and the units in each object's comment.
* **Certification is a human act.** Name a data steward for each domain. Don't write "CERTIFIED" into comments yourself; use a candidate tag until that steward signs off.
* **Base hints on evidence.** Don't declare cardinality or `RELY` hints until profiling on real data supports them.
* **Use one metric view per grain** (transaction, transaction line, site-week, site-day-daypart, configuration-week, and so on) rather than one wide view. Calculate ratios as a ratio of sums. Don't name a column `source`, because it clashes with the metric view source alias.
* **Tags:** prefix tag keys with your project or domain name so they don't clash with governed tag policies already in the workspace. The governed-tag quota is per account, so check headroom early if you plan to use [domains](https://docs.databricks.com/aws/en/uc-semantics/domains/). Column tags can't be set on views.
* **Keep registers** of assumptions, collisions and decisions. Each decision should list the alternatives you rejected.

## 3. Genie Agent design and grain

* **Use one focused agent with skills and tools, not one agent per audience.** We replaced a four-agent plan with one agent: fewer spaces to govern, and row filters handle the different audiences.
* **Point Genie at metric views and answer each question at its native grain.** Filter weekly measures by whole weeks, not by transaction date. Including part-weeks moved a yearly per-site-per-week KPI by about 2%. Take shares from the transaction-grain view.
* **Write instructions as short, numbered rules, each tied to a failure you observed.** For example: filter to the segment the user named; ratios include every region; caveat customer metrics with linkage coverage; use this view for capacity questions; call this function for what-if questions.
* **Turn on value indexing only for columns people actually name.** We cut it from 48 columns to 27 by switching off flags and codes.
* **Benchmark judgment, not only SQL.** Include trap questions where the obvious answer is wrong, such as a test where volume rose but profit fell, which must be judged a fail. Score signs and verdicts rather than exact values, because values shift when data is refreshed. See [Test and monitor a Genie Agent](https://docs.databricks.com/aws/en/genie-agents/monitor/).
* **Wrap multi-step methods in Unity Catalog functions** (a test readout, a scenario simulator) so Genie returns the same verdict every time. Serve scenarios, not rows: a row-level `ai_query` took 17 minutes and weakened the effects, while one scenario call took 1.5-4.6 seconds.
* **Use a dedicated, small, tagged serverless warehouse** rather than a shared one, so cost and queueing are visible.
* **Use a Knowledge Assistant for documents** (memos, test write-ups, research) and keep Genie for numbers. Convert JSON chat exports to markdown first, and leave restricted volumes out.
* **Version documents and mark which version is final.** Use one file-naming scheme (date, document type, subject, version). Otherwise the assistant quotes whichever version it finds, for example a draft that says a test passed when the final says it failed.
* **When you edit an agent through the API,** sort the lists in the serialized space by id before an update. Re-check sample questions after every edit.

## 4. Skills

* **Skills hold the method; Genie and functions hold the numbers.** Write one skill per business method, such as long-horizon decomposition, root-cause diagnosis, test readout, scorecard gate or scenario. Skills should call the metric views and functions, not copy their logic.
* **Scope every skill's description.** The question must name the project, its schemas or its ID formats, and each description should say "Not for ..." to point at neighbouring skills. Without this, skills from different projects triggered on shared phrases. Routing went from 8 of 12 correct to 15 of 16 once scope clauses were added. See [Extend Genie Code with agent skills](https://docs.databricks.com/aws/en/genie-code/skills/).
* **Run every skill's SQL against the deployed views,** and run it again whenever a view changes. Validate the YAML header (quote descriptions that contain ": ").
* **Decide on purpose** whether to install skills for each user or for the whole workspace.

## 5. Models

* **Prefer deterministic methods your business already defines.** Add learned models only where they backtest well against real tests. Publish where each model is valid, and have tools refuse questions outside that range.
* **Keep simulator or ground-truth parameters out of the tools.** Tools should only take inputs that come from measured results.

## 6. Security and access

* **Decide which audience sees which rows before you build,** and enforce it in Unity Catalog with row filters, masks or ABAC on the shared views. Don't rely on separate agents or on agent instructions for security.
* **Mask customer PII.** Genie and the Knowledge Assistant should never return names, emails or addresses.
* **Rehearse access before go-live.** Sign in as each audience and run the benchmark questions.
* **Grants checklist for each audience group:** `SELECT` on views, `EXECUTE` on functions, `CAN USE` on the warehouse, and access to the agent.

## 7. Running it

* **Check for drift on a schedule.** In the POC, rebuilding a table silently dropped its constraints. A recurring check of keys, comments and the object list catches this. Re-running the readiness assessment does much of this check for you.
* **Refresh model baselines on a fixed cadence** and record which baseline each answer used.
* **Maintain benchmarks along with the tools.** When you add a function, update the expected answers it affects. Otherwise correct answers start being scored as wrong.
* **Review Genie usage every week:** failed or thumbs-down questions become new instruction rules or benchmarks. Watch warehouse and model-serving cost at the same time.

## 8. Re-check on your own data

The POC ran on synthetic data. Re-validate the choices that depend on your data before you rely on them:
* cardinality and `RELY` hints
* each model's backtest and the input range it is valid for
* band boundaries (ticket size, distance, time) and other thresholds the business uses
* which columns are value-indexed, based on how your users actually phrase questions
