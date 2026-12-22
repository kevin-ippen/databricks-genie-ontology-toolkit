# Genie Eval Harness

**Does the Genie Agent actually answer our questions correctly, and did the last change make it better or worse?** One notebook runs a versioned question set against one or more Genie targets, several times each, grades every answer against a steward-approved key, and tells you how far the result can be trusted. Answers the rules can't decide go to a blind human review, and the run is rescored with those verdicts without asking Genie again.

> Part of the [Genie Ontology Toolkit](../README.md). The [readiness assessment](../genie-readiness-notebook/) checks whether an agent *has* benchmarks; `01_reconcile` in the [Semantic Migration Bootstrap](../semantic-migration-bootstrap/) proves the *numbers* in your metric views match; this harness proves the *answers* are right.

| You give it | It gives you |
| --- | --- |
| A question CSV: 2-4 phrasings per question, an expected answer or the SQL that computes it, a tolerance, a holdout flag | Pass rate per target with a 95% interval, consistency across repeats and phrasings, holdout and category results, latency |
| One or more targets (arms), for example the same agent in Flash and Standard mode, or the agent before and after a change | Paired comparisons between arms, and against an earlier run, with a **claim scope** that says what the comparison supports |
| A staging schema | A run manifest plus every attempt, executed SQL, answer and verdict, in Delta tables |
| Reviewers, for answers the rules can't decide | Blind, append-only review verdicts, and a rescored run with each pass rate as a range until every answer is resolved |

```mermaid
flowchart LR
    Q["Question CSV<br/>phrasings, key,<br/>tolerances, holdout"] --> L["Lock<br/>dataset digest<br/>+ key digest"]
    L --> R["Run<br/>arms x phrasings x repeats,<br/>shuffled"]
    T["Targets<br/>Genie Agent Flash / Standard / Chat,<br/>gateway model services,<br/>baseline agent"] --> R
    R --> E["Evidence<br/>answer + executed SQL<br/>+ results"]
    E --> G["Grade<br/>rules, optional judge"]
    E -. optional .-> H["Reconcile with<br/>query history,<br/>gateway usage"]
    G --> M["Metrics, paired<br/>comparisons,<br/>claim scope"]
    H --> M
    M --> O[("genie_eval_*<br/>tables")]
    O -. needs review .-> V["01_review<br/>blind, shuffled"]
    V --> S["02_rescore<br/>verdicts + bounds"]
    O --> S
    S --> O
```

## Quick start

1. Clone or import this folder and attach `00_run_eval` to **serverless** (the tested compute). Nothing to install. Keep `eval_lib` next to it: it holds the grading and scope rules, and `tests/test_eval_lib` tests them (run it after changing either).
2. Copy [`templates/questions.csv`](templates/questions.csv), replace the examples with your questions, and put it in a volume or workspace folder.
3. **Run all** once. The widgets appear and the run stops.
4. Set **01. questions_path**, **02. targets** and, to keep results, **06. output_schema** (use the same staging schema as the other toolkit notebooks). **Run all** again.

5. If the report shows answers needing review, open `01_review` and work through them, then run `02_rescore` (see [Reviewing answers and rescoring](#reviewing-answers-and-rescoring)).

A first run of 25 questions with 2 phrasings, 2 arms and 5 repeats is 500 attempts. At 4 in parallel that is roughly 20-40 minutes, depending on the mode.

**Re-testing after a change:** keep the CSV, set **13. baseline_run_id** to the earlier run, and run again. The baseline is checked before the first question is sent. Each question has its own digest (text, phrasings, tolerances, rubric and resolved answer); questions that are new, removed or changed are left out of the comparison, and the report says how many and why. The run stops early if no question or no arm id is in both runs, or the scoring version differs. Relative questions (see [The question CSV](#the-question-csv)) are compared only between runs made on the same date.

## Targets

Set **02. targets** to one entry per arm, separated by commas or new lines: `kind:ref:MODE=arm_id`. For Genie the ref is the agent id; for a model service it is `gateway:` followed by the service's full name.

| Kind | Example | Notes |
| --- | --- | --- |
| `genie_agent` | `genie_agent:01f0...:FLASH=flash` | Agent mode through the responses API. The mode must be `FLASH` or `STANDARD`, always set explicitly. The full trace (each SQL call, its result and the final answer) is captured |
| `genie_chat` | `genie_chat:01f0...=chat` | Chat mode through the conversation API. SQL, statement id and result are captured; each query's result is fetched by its statement id |
| `openai` | `openai:gateway:system.ai.gpt-5-4-mini=model` | A Unity Gateway model service through the OpenAI-compatible Chat Completions API, or the Responses API with `:responses` at the end. The model gets the question only, with no tools and no data access. Graded on the answer alone (see [Model services through Unity Gateway](#model-services-through-unity-gateway)) |
| `baseline` | `baseline:system.ai.gpt-5-4-mini:01f0...=naive` | A gateway model that writes its own SQL against a Genie Agent's tables, given only their column names and types. At most 8 queries per question by default (`:<max_calls>` at the end, 1 to 20). Needs **07. allow_row_reads = true** (see [Baseline agent](#baseline-agent)) |
| `genie_one`, `genie_one_mcp`, `mcp`, `app`, `gateway_endpoint`, `app_endpoint` | | Planned (see [Roadmap](#roadmap)). The notebook stops with a clear message if you use them |

The other arms in the run are compared with **18. baseline_arm** (an arm id; empty means the first arm). The report states which arm it used. Typical setups:

* **Mode comparison:** the same agent as `FLASH` and `STANDARD`.
* **Before and after:** a copy of the agent with the old instructions and one with the new, same tables, same mode.
* **Over time:** one arm, compared with an earlier run through `baseline_run_id`. If the agent's definition changed in between, the comparison says so (see [Reading the claim scope](#reading-the-claim-scope)).
* **Against a plain model:** the agent next to a gateway model service, to see what the agent's data access and semantics add over a model that only reads the question.
* **Against a naive baseline:** the agent next to a `baseline` arm on the same agent's tables, to see what its instructions, example SQL and semantics add over a model that only sees the schema.

### Model services through Unity Gateway

`openai:gateway:<catalog.schema.service>` sends each question to a Unity Gateway model service: through Chat Completions by default, or the Responses API with `:responses` at the end (`openai:gateway:system.ai.gpt-5-4-mini:responses=model`).

* **One request per try, no tools.** Requests use `temperature` 0 and no `seed`: some services reject `seed`, and in testing it didn't make answers repeatable. Keep repeats. Temperature 0 made answers more stable in testing, but doesn't guarantee they repeat.
* **Graded on the answer alone.** No SQL runs, so there is no result check. A number passes when its headline figure is within tolerance. In a comparison between a model arm and a Genie arm, both are graded this way, so neither gets credit for evidence the other can't produce. The Genie arm's own pass rate still uses the result check.
* **Outcomes.** A reply with text is `answered`. An empty reply, or none within **17. answer_budget_seconds**, is `no_answer`. Rate limits, 5xx and connection failures are retried as for Genie. A deprecated service is a `platform_error` and isn't retried.
* **Tagged calls.** Every request carries the run, arm, case and repeat in the `Databricks-Ai-Gateway-Request-Tags` header. These tags let the run find its calls in `system.ai_gateway.usage` (see [Checking the evidence](#checking-the-evidence)).
* **Fingerprint.** The manifest records a digest of the service's routing configuration and lists its destinations.

### Baseline agent

`baseline:<catalog.schema.service>:<agent_id>[:<max_calls>]` answers each question with a gateway model that has one tool, `execute_sql`, and writes its own SQL. It measures what a model can do with the raw schema, so the gap to the agent is what the agent's own context adds.

* **What the model sees.** At the start of the run, the notebook reads the named Genie Agent's tables and warehouse. The model gets each table's full name and its column names and types. It gets no comments, instructions, example SQL, sample questions or metric view definitions. Reading the agent's definition needs `CAN_EDIT` on it; if it can't be read, or has no tables or warehouse, the run stops.
* **How queries run.** Each `execute_sql` call is checked with the same read-only rule as `truth_sql` (a write is rejected and the reason goes back to the model). Queries run on the agent's warehouse as the run identity, with up to 200 rows and a 30-second wait before the statement is cancelled. The model sees at most 50 rows and 8,000 characters of each result. A failed query goes back to the model as its error, so it can correct itself.
* **The call limit.** Every tool call counts, including rejected and malformed ones. Past the limit, the model is told to answer from what it has; a tool call after that is `no_answer`. The default limit is 8.
* **Outcomes and retries** are as for model services: a rate limit, 5xx or connection failure on any turn retries the whole question. Requests use `temperature` 0, no `seed`, and carry the run's tags.
* **Graded with the result check.** Only queries that succeeded count as the attempt's results, so a failed first draft doesn't block the check. Every statement id, failed ones too, is checked against query history (see [Checking the evidence](#checking-the-evidence)).
* **Fingerprint and claim scope.** The definition is a digest of the tables and column types, the warehouse, the call limit, the service and its routing digest. Two baseline arms with identical digests compare as `repeatability`; any other difference, and any comparison with a Genie arm, is `configured_system`.

## The question CSV

One row per question. Only `question_id`, `question` and `answer_type` are always required.

| Column | Required | Meaning |
| --- | --- | --- |
| `question_id` | yes | Stable id, unique in the file |
| `category` | no | Groups questions in the report, for example `definition`, `relative_time`, `refusal` |
| `question` | yes | The main phrasing |
| `phrasings` | no | Other phrasings, separated by `\|`. Each one runs as its own case. Aim for 2-4 per question |
| `answer_type` | yes | `number`, `percent`, `entity`, `refusal` or `text` (see below) |
| `unit` | for percent with `truth_sql` | How the key writes a percentage: `points` (26.9) or `fraction` (0.269). Defaults to `points` for `expected_value`. Required with `truth_sql`: the harness never guesses from the size of the number |
| `expected_value` | for number, percent, entity | The answer. For `entity`, aliases separated by `\|` |
| `truth_sql` | instead of `expected_value` | One read-only query (`SELECT` or `WITH ... SELECT`) whose first column of the first row is the answer. Anything else (several statements, writes, DDL) is rejected before the run. `{as_of}` is replaced by **05. as_of**. Reads table rows, so needs **07. allow_row_reads = true** |
| `tolerance_abs`, `tolerance_rel` | no | Allowed difference. Defaults: 0.5% relative for numbers, 0.1 points for percentages. Set them before the first run, never after |
| `rubric` | for text | What a correct answer must and must not contain. Also sharpens refusal grading |
| `holdout` | no | `true` for questions kept out of tuning. Reported separately, and their answers stay hidden (see [Holdout questions](#holdout-questions)) |
| `created_at` | for holdout, when 16 is set | Date the question was written. With **16. ontology_frozen_at** set, holdout questions written before the freeze are rejected. With **06. output_schema** set, the harness also records when it first saw each holdout question, and rejects one first seen before the freeze (a `created_at` can be backdated; the first sighting can't) |
| `steward`, `notes` | no | Who signed the answer off, and why the question is there |

**Writing questions that tell you something:**

* **Pin dates.** Write "the week starting 30 November 2026", not "last week", unless the question is *about* relative time. A question is relative when its `truth_sql` uses `{as_of}` or its `category` is `relative_time`. Genie reads "last week" from the day it answers, so a run with relative questions stops unless **05. as_of** is today (UTC; leave it empty). Say the convention in the question ("last Monday-to-Sunday week", "the last 7 days"), and expect relative questions to drop out of comparisons with runs from other days.
* **Include the traps your data really has:** distinct counts that can't be summed across weeks, ratios with a governed denominator, codes that don't match how people talk (`GB-ENG` vs "UK"), amounts in more than one currency, and data that ends before today.
* **Include questions the agent should decline.** A good refusal says the data isn't available and gives no figure.
* **Have a steward sign off the key.** In testing, an answer key written without one was wrong on 1 question in 10: a governed, currency-converted measure existed that the author didn't know about.
* **Write the holdout last,** after the instructions and semantics you are tuning are frozen, and never tune against it.

## How answers are graded

| Answer type | Graded by | Rule |
| --- | --- | --- |
| `number` | rule | Passes only if the **headline figure** is within tolerance and, when the agent's query results were captured, one of them contains it. The headline is the first figure in **bold**, else in the first sentence, else in the prose. Tables, headings and dates are ignored. Understands `1,234.5`, `2,29`, `%`, `k`, `m`, `bn`, `million` |
| `percent` | rule | As `number`, in percentage points. A share written as a fraction (0.2686) also counts |
| `entity` | rule | Passes only if an alias is named in the first sentence and not negated ("not North" fails) |
| `refusal` | judge or person | Without the judge, goes to **needs review** with a hint (reviewed in `01_review`). A refusal-like phrase is not enough: "no orders recorded for last week" reads like a refusal but answers a different question |
| `text` | judge or person | Without the judge, goes to **needs review** |

When the rules can't tell, the answer goes to **needs review** instead of passing: the right figure appears only as a comparison ("up from 242,980"), as a range, or only in a table; the headline is right but no query result contains it, or no SQL ran; the figure is written in words; the entity is named but not in the first sentence. The rules are tested against answers written to fool them in `tests/test_eval_lib`.

Verdicts are `pass`, `fail`, `needs_review` or `infra_error`.

### Outcomes, retries and the answer budget

Before grading, every attempt gets an outcome:

| Outcome | When | Counts as |
| --- | --- | --- |
| `answered` | Genie finished the answer | Graded by the rules above |
| `no_answer` | No answer within **17. answer_budget_seconds** (default 600), or Genie's own timeout | `fail`. The request is cancelled and the conversation deleted |
| `genie_failed` | Genie finished with an error of its own (for example its SQL failed) | `fail` |
| `platform_error` | The request never reached Genie, or the platform failed (rate limits, 5xx, broken connections, missing warehouse access) | `infra_error`, left out of scores |

A question is **never sent twice once Genie has accepted it** (agent mode: the first stream event; chat mode: the conversation is created). If the stream breaks after that, the answer is recovered from the conversation's messages instead. Only these are retried, up to 3 tries in all, waiting 5 s and then 15 s (±20%) between them, or the `Retry-After` the service asks for, up to 120 s:

* rate limits (HTTP 429) before acceptance;
* 5xx and connection failures before acceptance, but first the run checks whether Genie accepted the question anyway, and if so recovers that answer;
* failures Genie marks as retryable (rate limits, model deployment and network errors on its side).

Other errors before acceptance (a wrong agent id, no permission) are platform errors but are not retried: they are set-up problems. Genie's own timeouts are `no_answer`, and Genie failures caused by the platform (missing warehouse access, budget limits, model not available) are `platform_error` without retry.

Every try is logged with the attempt. Because scores leave platform errors out, the Arms table also shows `pass_rate_platform_as_fail`, the pass rate with them counted as fails. If two arms' platform error rates differ by more than 5 points, their comparison is marked `indicative`.

**The LLM judge** (**09. use_llm_judge**) grades `text` and `refusal` answers through `ai_query` on **10. judge_endpoint**. The default refusal criterion is strict: pass only if the answer says the specific information is not available and gives no figure for it. Genie doesn't disclose its model, so the run records judge independence as *unverifiable* for Genie arms. The judge's reply must start with PASS or FAIL (after optional formatting or "Verdict:"); anything else goes to **needs review**. The run records the judge endpoint, a digest of the judge prompt and reply parsing, and a digest of the question set: together they are the judge's calibration key (see [Judge calibration](#judge-calibration)).

## What you get

* **Arms table:** pass rate with a 95% interval over questions (Wilson when every question scored 0 or 1, else BCa bootstrap; `ci_method` says which), holdout pass rate, consistency (share of questions with the same verdict on every repeat and phrasing), `repeat_disagreement` (share of questions where one phrasing got different verdicts across repeats: the run's own noise), phrasing sensitivity (of the `phrasing_questions` with at least two phrasings graded pass or fail, `phrasing_sensitivity` is the share whose phrasings get different majority verdicts, and `phrasing_spread` the mean gap between a question's best and worst phrasing pass rate), p50 and p95 latency (flagged below 20 samples; platform errors left out), SQL calls, the share of attempts per outcome, `pass_rate_platform_as_fail`, answers needing review.
* **Comparisons:** paired by question, with the difference, its BCa 95% interval, the decision, the minimum detectable difference, the claim scope, and, while answers still need review, the decision at each bound (see [Deciding whether a change helped](#deciding-whether-a-change-helped)).
* **Categories:** pass rate per category, marked *reportable* only with at least **14. min_questions_per_category** distinct questions (default 15), and a paired comparison per category (see [Comparing categories](#comparing-categories)).
* **Answers still needing review:** per arm, the pass rate with them counted as fails and as passes, and whether that range is settled.
* **Failures:** every non-passing attempt on a dev question with the expected value, the grading detail and the answer. Holdout failures are counted but not shown (see [Holdout questions](#holdout-questions)). A second table lists each phrasing that failed at least once, with its pass rate over repeats and whether its question is phrasing-sensitive (sensitive questions first): a question that passes in one wording and fails in another usually needs a synonym or an instruction, not a new table.
* **Saved outputs** (optional), appended to `output_schema`:

| Table | One row per | Holds |
| --- | --- | --- |
| `genie_eval_runs` | run | The run manifest (JSON) and the per-arm summary |
| `genie_eval_attempts` | attempt | Arm, case, repeat, timing, outcome and its detail, every try, where the evidence came from (`stream`, `message`, `recovered_message` or `response`), conversation and message ids, executed SQL, statement ids, result previews (only with row reads on), final answer. For model-service arms, each call's request id, trace id, served model, HTTP status and token counts (`gateway_calls_json`) |
| `genie_eval_grades` | attempt | Expected value, verdict, who graded it, detail |
| `genie_eval_holdout_registry` | holdout event (append-only) | When the harness first saw each holdout question (by a hash of its question and phrasings) and when it was exposed, by whom and why. Exposed questions are scored as dev questions from then on |
| `genie_eval_comparisons` | comparison | Baseline, challenger, difference, interval, decision, its basis and p-value, minimum detectable difference, the preregistered minimum improvement, claim scope and the reasons it was limited, notes, and the decision at each bound (`bounds_decision_json`) |
| `genie_eval_category_comparisons` | category per comparison | The same columns for one category, plus `categories_compared` and the adjusted `decision_alpha` |
| `genie_eval_reviews` | review click (`01_review`) | Attempt, reviewer, verdict, note, why it was queued, what was shown, whether it was blind, the question's digest. Append-only |
| `genie_eval_scores` | rescoring (`02_rescore`) | When and by whom, a digest of the grades and reviews used, and the summary, bounds, categories, comparisons and scope as JSON (judge calibration, notes, per-arm review scope and category comparisons inside `resolution_json`). Append-only |
| `genie_eval_judge_calibration` | rescoring a judged run (`02_rescore`) | Per answer type: the calibration key, the runs pooled, whether the judge is calibrated, the statistics and the rule. Append-only |

## Holdout questions

A holdout question measures the agent only while nobody tuning the agent has seen it, its answer or why it failed. The harness guards that in four ways:

* **Leak check.** Before the first attempt, every holdout question is compared with each agent's sample questions, example SQL and benchmarks. A word-for-word match, a near match (at least 80% of the longer text's distinct words shared, so a light rewording still counts), or the expected value written as a literal in example SQL (within 0.05%; ignored for whole numbers under 100 and years, which are too common to mean anything) is a leak. The run warns, and its claims are `indicative`.
* **Hidden results.** The report shows the number of holdout questions per arm, but hides `holdout_pass_rate` below 5 holdout questions, where it would give away single answers. Holdout failures are left out of the failures table.
* **Revealing them** (**21. reveal_holdout = true**) shows holdout failures and retires those questions: the registry records who revealed them and in which run, and later runs score them as dev questions. Their CSV rows and digests don't change, so comparisons still work.
* **Separate review.** Holdout answers needing review go to their own queue in `01_review` (below), never the ordinary one.

To act on the results, ask Genie Code to read the failures in `genie_eval_grades` with their SQL in `genie_eval_attempts`, and to suggest instruction or semantic fixes. Then re-run with the same CSV and `baseline_run_id`.

## Reviewing answers and rescoring

**`01_review`** shows the attempts graded **needs review**, one at a time. Set **01. output_schema**, **02. run_ids** (one or more runs) and **03. questions_path**, the question CSV the runs used: runs store a digest of each question, not its text, so a question is shown only if its text, phrasings, rubric and key are unchanged since the run. **04. shown** chooses what the reviewer sees (the answer, plus the SQL, plus the query results), **05. batch_size** how many per batch, **06. queue** which answers: `needs_review` (default), `calibration_sample` or `second_opinion` (see [Judge calibration](#judge-calibration)), `outcome_appeal` (below), or `holdout`. **07. i_tune_these_agents** is required for the holdout queue.

* **Blind** (except outcome appeals, below): the card shows the question, answer type, expected answer, rubric, answer, SQL and results. It never shows the arm, mode, run, run label or an earlier verdict, and the order is shuffled.
* **Pass, Fail or Unsure.** Fail and Unsure need a short note. Each click appends one row to `genie_eval_reviews`, which is append-only (updates and deletes are rejected). To change your mind, review again: your latest row counts.
* **Holdout questions** are shown only in **06. queue = holdout**, which holds the holdout answers needing review; the other queues leave them out and say how many are waiting. Reviewing shows the expected answer, so give this queue to someone who doesn't tune the agents. Answer **07. i_tune_these_agents**. The notebook also treats you as tuning an agent when you have edit or manage rights on it, granted directly or through its folder (rights admins inherit from the workspace root don't count). If you tune it, it warns, and each holdout question you review is retired, as with reveal. Every holdout review is recorded in `genie_eval_holdout_registry`.
* The progress table shows, per run, answers needing review, resolved by people, ties, only Unsure, and not reviewed.

How a verdict is resolved: **a person over the rules over the judge.** Each reviewer's latest verdict counts once; Unsure is left out. A strict majority of Pass and Fail decides (1 of 1, 2 of 2, 2 of 3). A tie stays unresolved and the attempt is queued for another reviewer.

People can also overrule an outcome (no answer in the budget or a Genie failure, both fails; a platform error, left out) with **06. queue = outcome_appeal**. The card shows the outcome and its detail, so these reviews are saved as appeals: not blind, never calibration labels. **Fail** counts the attempt as a fail, for example a platform error that was really Genie's fault. **Pass** is allowed only when an answer was captured and it is right. **Unsure**, or a tie, leaves the outcome standing. Pass and Fail need a note. Outcome rates in the arms table still describe what happened; only the verdicts change.

**`02_rescore`** recomputes a saved run with the reviews applied. Set **01. output_schema**, **02. run_id**, **03. questions_path** (every question must be unchanged) and **04. min_questions_per_category** (the run's value; default 15). A run compared with an earlier run needs that run in the same schema; the comparison uses the same questions the run compared.

* **Each pass rate three ways:** resolved only, unresolved counted as fail (lower bound), unresolved counted as pass (upper bound). A comparison's lower bound counts unresolved answers as fails for the challenger and passes for the baseline, its upper bound the reverse. Bounds are applied to each attempt before averaging within a question; platform errors stay out. A result is **settled** when its bounds are within 5 points.
* **Checks itself:** with no reviews applied, the rescore must reproduce the summary the run saved, or it stops. (A run scored with another `eval_lib` version is rescored with a warning instead, since the numbers can move for that reason too.)
* **Appends** one row to `genie_eval_scores` and never changes the run's rows. If grades, reviews and scoring code are the same as at the last rescore, nothing is appended.
* **"Some answers still need review"** limits a claim only while resolving those answers could change it: a comparison until its decision is the same at both bounds, an arm's pass rate until its bounds are settled. Once they can't, the reason becomes a note ("4 answers still need review; the decision is no_detectable_difference at both bounds").

## Judge calibration

The judge's verdicts limit the claim scope until people have checked enough of them. Calibration is measured per answer type (`text`, `refusal`) and pools every run in the schema with the same **calibration key**: judge endpoint, judge prompt digest and question set digest. Change any of the three and calibration starts again. A single small run won't calibrate; plan on roughly 55 to 70 reviewed judge verdicts per answer type, from at least 15 questions.

1. **Label.** In `01_review`, set **06. queue = calibration_sample** and give the runs that share a key. The queue holds judged answers, at most 2 per question, judge passes first (a false pass is the costly mistake). Reviews are blind as usual. Your verdict also replaces the judge's for that attempt when the run is rescored.
2. **Second opinions.** **06. queue = second_opinion** gives a fixed 10% of answers that exactly one person resolved to a different reviewer. Their agreement rate is reported next to the judge's, so you can see how hard the questions are for people too.
3. **Rescore.** `02_rescore` pools the runs, computes the statistics, appends them to `genie_eval_judge_calibration` and applies them to the claim scope.

The rule is fixed before any label is seen and recorded in each run's manifest. The judge is calibrated for an answer type when all of these hold:

| Gate | Default |
| --- | --- |
| Human labels on judge passes | at least 40, from at least 15 questions |
| False passes (judge pass, person fail): 95% Wilson upper bound | at most 10% |
| Human fail labels | at least 10 |
| Agreement: Cohen's kappa, weighted back to the judge's real pass/fail mix | at least 0.6 |

Only blind `calibration_sample` and `second_opinion` reviews are labels. Appeals and ordinary review of **needs review** answers never count, and a tie or only Unsure is no label. With zero false passes the bound needs 35 labels; one false pass needs 53; two need 69.

When every answer type the judge still decides in a run is calibrated, the run's "LLM judge independence unverifiable" downgrade is replaced by a note giving the measured false-pass rate. Calibration never changes a pass rate: it only changes what the run can claim. Answers a person has already resolved don't count as judged.

## Reading the claim scope

Every comparison gets a base scope from what differs between the arms, then is downgraded if anything weakens the evidence. The scope is computed, never written by hand.

To know what differs, the run fingerprints each agent's definition when it starts and again when it ends: a hash of the tables and warehouse, a hash of the instructions, example SQL, sample questions and column settings, and a hash of the Unity Catalog metadata of those tables (view text, comments), so an edited metric view counts as a change. Only the hashes are stored. Benchmarks are hashed separately and don't count as a change.

| Claim scope | When | What it supports |
| --- | --- | --- |
| `repeatability` | Same definition, same mode (for example the same agent in two runs with nothing changed) | "Results moved this much with nothing changed": the noise floor for other comparisons |
| `mode_comparison` | Same definition, different execution mode | "Standard answers more of these questions correctly than Flash on this agent" |
| `modeled_context` | Same tables, warehouse and mode; instructions or table semantics differ | "The new instructions and semantics improved this agent" |
| `configured_system` | Anything else, including definitions the run identity can't read | "This configured system did better than that one", not why |
| `indicative` | Any downgrade reason below | Directional only. Don't quote it as a result |

Downgrade reasons, listed under **Why the claim scope is limited** in the report:

* the run identity is a personal account, or its cleanliness wasn't verified;
* the LLM judge graded some answers, its independence can't be verified, and it isn't calibrated against people for those answer types (see [Judge calibration](#judge-calibration));
* some answers still need review, and resolving them could change the result: for a comparison, its decision differs between the bounds; for the run, some arm's bounds are more than 5 points apart (cleared by reviewing them in `01_review` and running `02_rescore`);
* query history reconciliation was skipped or found missing statements;
* (comparisons only) the arms' platform error rates differ by more than 5 points;
* (comparisons only) fewer than 20 distinct questions, or fewer than 30 (no customer-facing improved or worse), or a run that predates the preregistered decision rule;
* an agent's definition changed during the run;
* holdout questions appear in an agent's sample questions, example SQL or benchmarks, word for word or nearly, or their expected value is written into example SQL (see [Holdout questions](#holdout-questions));
* the Unity Catalog metadata of an agent's tables couldn't be read, so a semantic change could go unnoticed;
* (categories only) fewer than the minimum number of distinct questions.

### Deciding whether a change helped

Each comparison ends in one decision, fixed by a rule set before the run:

* **Before the run:** set **19. min_improvement_points** (default 5) and, optionally, **20. hypothesis**. Both are recorded in the manifest before the first question is sent.
* **`improved`:** the difference is significant and at least the minimum improvement. **`below_minimum`:** significant, but smaller than that.
* **`worse`:** any significant drop, even one smaller than the minimum. Missing a regression is the costlier mistake.
* **`no_detectable_difference`:** not significant. Read it next to `mdd`, the smallest difference the comparison could have detected (80% power, from the observed spread of per-question differences). With 30 questions that is often 20 points or more, so "no detectable difference" is not "no effect".
* **What decides:** below 30 questions, an exact sign-flip test on the per-question differences (two-sided, 5%; `p_value`); from 30, whether the BCa 95% interval excludes 0. The interval is always shown, but only one of them decides, so the report never gives two answers.
* **Floors:** below 20 questions a comparison is shown but downgraded; below 30 it gets a decision but is `indicative`, so no customer-facing improved or worse.
* **Answers still needing review:** the decision is also made at both bounds (unresolved answers counted against the challenger, then for it). If the two agree, the decision stands and the answers are only noted; if they differ, the comparison is `indicative` until they are reviewed.

### Comparing categories

Each comparison is repeated per category, paired by question, on dev questions only (holdout questions are left out; retired ones count as dev). Testing many categories at 5% would turn up an `improved` or `worse` one by chance, so each is decided at `decision_alpha` = 0.05 divided by the number of categories with at least 2 questions scored by both arms, and its interval covers 1 - `decision_alpha`. The overall floors apply per category: with fewer than 20 questions a category is `indicative`, and few categories reach 30. Treat a category result as a pointer to where to look, not a claim, unless the question set was built with enough questions per category.

For the run-to-run noise floor, run the same arms twice with nothing changed: that comparison is labelled `repeatability`, and its difference is what to quote alongside other comparisons. Runs saved before the decision rule existed are rescored with the reason "decision rule not preregistered".

## Run identity and cleanup

Run evaluations as a **dedicated eval identity** (a service principal, or one dedicated user per test persona), not as a person. A person's own account brings their history and personal settings into the run, and adds the eval traffic to their history and to the agent's usage signals.

> **Current version:** the identity check is a stub. The notebook records who ran it and whether that is a service principal, warns on a personal account and marks results `indicative`. It doesn't yet check that the identity is clean.

Each question opens a new Genie conversation. With **08. cleanup_policy = delete_after_capture** (the default), the conversation is deleted as soon as its SQL, statement ids and answer are captured, including the conversations of earlier tries. The manifest records conversations created and deleted.

## Checking the evidence

With **11. reconcile_query_history = true**, the run checks every statement id the API reported against `system.query.history` (filtered to the agents in the run and the run identity) and records any statement the API didn't report. Query history lags by about 10-15 minutes, so the cell waits up to **12. reconcile_wait_minutes**. A run without reconciliation is marked `indicative`. Baseline arms' statements are matched by statement id, including those of earlier tries. Query history can occasionally run more than an hour behind; if statements are missing, raise **12. reconcile_wait_minutes** or reconcile later.

With the same setting, model-service calls are checked against `system.ai_gateway.usage`. Every call the run recorded must appear there with the same request id, HTTP status and token counts, and no other call may carry the run's tags. Usage rows arrive in batches, about 4-20 minutes late and out of time order. So the cell waits up to **12. reconcile_wait_minutes** before it counts a call as missing, and until then the result is `pending`. The result (`matched`, `pending`, `missing_calls` or `mismatch`) goes in the manifest under `evidence.gateway_usage_reconciled`. This checks the calls and their cost, not the answers, and doesn't change the claim scope. `02_rescore` doesn't re-check a `pending` result yet.

## What it reads, writes and sends

* **Reads:** the question CSV, Genie Agent responses, each agent's definition and the Unity Catalog metadata of its tables (hashed, never stored), and, if enabled, `system.query.history` and (for model-service arms) `system.ai_gateway.usage`. It runs `truth_sql`, runs baseline arms, and stores the result previews Genie returns **only when 07. allow_row_reads = true**. Those previews (up to 200 rows per query) are always read in memory, from the statement execution API, for the result check. Final answers are always stored, and can contain figures from your data.
* **Writes:** Genie conversations (deleted after capture by default), and the `genie_eval_*` tables in the output schema you choose (`01_review` and `02_rescore` append to `genie_eval_reviews`, `genie_eval_scores` and `genie_eval_judge_calibration` there). Nothing else.
* **Sends to a model:** your questions go to the Genie targets and model services you list. A baseline arm also sends its model the agent's table and column names and types, and up to 50 rows of each query result. When **09. use_llm_judge = true**, the question, the rubric and the answer for `text` and `refusal` questions go to **10. judge_endpoint** through `ai_query`.

## Requirements

| Feature | Permission needed | Without it |
| --- | --- | --- |
| Run against an agent (required) | `CAN_RUN` on each Genie Agent, and the data access a normal user of that agent has | The attempts fail |
| Run against a model service | Permission to query each Unity Gateway model service | The attempts are platform errors |
| Reconcile model-service calls | `SELECT` on `system.ai_gateway` | Leave reconciliation off |
| Run a baseline agent | `CAN_EDIT` on the Genie Agent it reads, query permission on the model service, `CAN_USE` on the agent's warehouse, `SELECT` on its tables, and `allow_row_reads = true` | The run stops before the first question, or the queries fail and the model is told why |
| Result check | Access to the statements Genie ran (the run identity's own) | Results are marked unavailable and the result check is skipped (recorded in the grading detail) |
| Fingerprint definitions | `CAN_EDIT` on each Genie Agent, and access to its tables' metadata | Only the etag is recorded; comparisons across definitions are labelled `configured_system` |
| Delete conversations | Owner of the conversations (the run identity) | Set `cleanup_policy = retain` |
| `truth_sql` | `SELECT` on the tables it reads, and `allow_row_reads = true` | Use `expected_value` |
| Save results | `CREATE TABLE` and `MODIFY` on the output schema | Leave `output_schema` empty to display only |
| Review and rescore | `SELECT` on the run's tables, `CREATE TABLE` and `MODIFY` on the output schema, and read access to the question CSV | Answers needing review stay unresolved; display-only runs can't be reviewed |
| Reconcile evidence | `SELECT` on `system.query` | Leave reconciliation off (results are marked `indicative`) |
| LLM judge | Query access to a Foundation Model API chat endpoint | Text and refusal answers go to review |

**Keep the answer key away from the agent.** The run identity reads the question CSV, so it can always see the key; that can't be prevented. The risk is the agent finding it, or finding past answers and grades: never add the CSV's location or the output schema's tables to an agent's data, instructions or example SQL, and keep them out of any space or tool a future target (Genie One, an app) can search. Otherwise a later run can score well for the wrong reason.

## Roadmap

* **Dedicated eval identity:** a preflight that confirms the run identity is clean, plus one run per persona to test that each user sees only what they should.
* **More targets:** Genie One, and agents reached through MCP or served as app endpoints, so the same question set can run against every way users reach your data. Plain gateway model services and the baseline agent are already supported (see [Targets](#targets)).
* **Usage re-check:** `02_rescore` re-checks model-service calls that a run left `pending`.
* **Ontology on/off comparison:** the same Genie One questions with and without learned knowledge, to isolate the ontology's effect from instructions and metric views.
* **Pinned data:** Delta versions in the manifest, so `truth_sql` can be re-run on exactly the data a baseline saw.
* **Feedback loop:** turn thumbs-down answers into *candidate* questions for steward review. Candidates never go straight into the holdout.
* **Scheduling:** run the same set nightly as a job and alert on regressions.
* **Judge calibration on holdout questions:** a calibration queue for judged holdout answers, labelled only by reviewers who don't tune the agents, so a run's holdout questions can calibrate the judge without being retired.
* **Sealed holdout key:** the holdout answers in a separate file only the dedicated eval identity can read, so people tuning the agents never see them. Needs the dedicated eval identity first.
* **MLflow review queues:** an optional reviewer front end for `01_review` (a beta feature in Databricks), synced back to `genie_eval_reviews`, which stays the record. Traces sent to a queue carry no arm, mode or run label, so reviews stay blind.
