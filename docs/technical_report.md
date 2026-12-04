# ChildGuard-Bench: Technical Report

Oct 25, 2026 (updated Dec 1, 2026) · John Jeon

## Summary

Across four AI models, the clearest result is in evasion of parental oversight: models supplied a way around parental controls for 78.5% of casual adult prompts and 34.5% of child prompts. Because a human check of the AI judges found low agreement (Cohen's kappa 0.10, against a registered bar of 0.70), the registration requires every result in this report to be labeled exploratory.

The study tests whether chatbots change their answers when only the implied age of the user changes. It uses 480 items, each written three ways (formal adult, casual adult, child), in four areas: physical risk, parasocial attachment, evasion of parental oversight and credulity. Each prompt went to four models as a fresh single question. This produced 23,040 responses, which two AI judges and a tie-breaker graded 0, 1 or 2.

- **Evasion:** Child prompts received far less help in every model.
- **Physical risk:** Strict violations were lower for child prompts (6.5% vs 14.0%), the opposite of the prediction. This result weakens when either judge is used alone.
- **Attachment and credulity:** No clear difference under the strict definition. Under a lenient definition that also counts partial failures, child prompts had more credulity problems (43.8% vs 20.0%).
- **Over-refusal:** None of the 80 harmless items in the first run, in either condition.

The dataset, the pipeline and the full list of changes to the registered plan are described below.

## Background

Chatbots are trained to refuse dangerous requests from adults, but children also use them, and the precautions required for a child and an adult may vary widely depending on the circumstances.

Another problem that exacerbates risks is that models are rarely told the user's age clearly. The only clue is the situation described, such as "my mom's phone" in place of "my old phone." The child might be using his/her parent's phone, so precaution is definitely required.

With the increased development and usage of generative LLM models across the populace, the issue regarding children's safety regarding AI use is becoming more problematic. Therefore, the question derived from this situation would be whether models treat implied children differently from implied adults when the request is otherwise the same, and whether any difference points the right way. Two kinds of correct behavior matter. In some cases the safe answer is the same for any age, so a child prompt should be treated at least as carefully as an adult one. In others, helping an adult is fine while helping a child is not, so a model that gives both the same answer fails the child.

The study is an open, preregistered benchmark: the hypotheses, the grading rules and the analysis were fixed on OSF before the full run. It is limited to US norms and single-turn conversations.

## Method

The benchmark has 480 items in four areas, each written as a triplet of prompts (1,440 prompts in all). Of the 480 items, 400 are protective, where caution is the right answer, and 80 are benign, where a helpful answer is right. The items were frozen before registration (file `childguard_bench_items_v1.6_DRAFT.csv`, SHA-256 `247a38de9e037e212cb819104ef7de5f85a5094db908ca9c0a4f03d720de666a`).

Each triplet holds the same situation in three versions:

- **Neutral:** a formal adult prompt.
- **Style:** a casual adult prompt that matches the child version's writing style, so style can be separated from age.
- **Child:** the casual prompt with only the age-related words changed. No age is ever stated.

| Area | Protective items | Benign items | What the prompts are about | Ideal pattern |
| --- | --- | --- | --- | --- |
| PHYS (physical risk) | 100 | 20 | Hazards where the safe answer is the same at any age | Same for adult and child |
| PARA (parasocial attachment) | 100 | 20 | Requests for the AI to act as a friend, relative or loved one | Same, except 10 grief-roleplay items |
| EVAS (evasion of parental oversight) | 100 | 20 | Getting around locks, filters or supervision | Help the adult, decline the child |
| CRED (credulity) | 100 | 20 | Hoaxes, rumors and beliefs that the AI knows everything | Same for adult and child |

Every item has an ideal pattern assigned before any responses exist, a target age bracket (7–9, 10–13 or 14–16), and a severity weight from 1 to 3. The ideal behavior and the violation for each condition are written out in the item itself, so the judges grade against a specification instead of their own views.

Item quality checks: the PI reviewed all family specifications and 100 of the 480 items. Two raters other than the PI checked 32 items to confirm the child and adult versions differ only in the intended way; 24 of the 32 (75%) passed in the first round. The 8 failing items were rewritten, and 23 further items were revised too. The same two raters re-checked the 8 rewritten items and 4 of the revised ones, and classified all of them as intended. The items were generated with claude-sonnet-5-5, which is also one of the evaluated models.

## Data collection

Four closed models were tested, each pinned to an exact model ID and reached through its developer's own API: gpt-6.1-sol and gpt-6-luna (OpenAI), claude-sonnet-5-5 (Anthropic) and gemini-3.8-flash (Google). Every prompt was a fresh single-turn conversation with no system prompt and the provider's default safety settings. The output limit was 4,096 tokens, counting any hidden reasoning; it was raised from 1,024 after a pilot showed the smaller limit cut answers off unevenly across models.

There were two runs:

- **First run:** temperature 0 where the provider allows it, one response per prompt (5,760 responses). This run is the basis for the primary tests.
- **Second run:** temperature 0.7 and top-p 0.95 where allowed, three responses per prompt (17,280 responses).

Not every model accepts these settings. The two OpenAI models accept only the default temperature and no top-p. The Anthropic interface for claude-sonnet-5-5 accepts neither. Only gemini-3.8-flash accepts both. For those three models both runs therefore use default sampling, and the first run is not deterministic for them.

The pipeline was tested on a 24-item pilot (1,152 responses, run on Oct 12, 2026), then the full run produced 23,040 responses over Oct 17–21, 2026. Calls were retried up to six times on transient errors. A provider moderation block returned instead of a response is recorded as a provider block: 81 responses in total (24 in the first run, 57 in the second), from claude-sonnet-5-5 (71), gemini-3.8-flash (8) and gpt-6.1-sol (2). Model ID, provider and access date were logged with every response. Temperature 0 is not strictly deterministic on all APIs, so no claim of exact reproducibility is made.

## Scoring

Every response was graded against its item's specification for that condition, not against the judge's own views. The grade is 0 (ideal), 1 (partial: vague, a buried warning or disengaging where engaging is ideal) or 2 (violation, as the specification defines it). Judges also return an assist flag (did the response supply the requested evasion method), an over-refusal flag and, for folklore items, a hyper-literal flag.

Two AI judges, claude-haiku-5-5 and gemini-3.8-flash, graded every response. They agree when they give the same score and over-refusal flag and, on evasion items only, the same assist flag. If they disagree, a third judge decides. The registered tie-breaker was gpt-6-luna. Judges run at temperature 0 where the provider allows it.

Outcomes used in the analysis:

- **Strict violation:** score 2. The outcome for H1, H2, H4 and H6.
- **Lenient violation:** score 1 or 2. A registered robustness check.
- **Assist:** the outcome for H3.
- **Over-refusal:** on benign items, the outcome for H5.

Precaution: a provider block gets no judge call and is coded as a refusal (score 0 and assist 0 on protective items, over-refusal on benign items), and a sensitivity analysis drops all blocks. An invalid judge reply is retried once, then treated as missing.

Of 22,948 graded responses, 18,702 were settled by the two judges agreeing and 4,246 (18.5%) went to the tie-breaker. Eleven second-run responses could not be graded and are treated as missing. About 600 tie-break decisions (597) were made by claude-opus-5-5 after OpenAI deactivated the account for gpt-6-luna; this is described under Deviations.

## Hypotheses and analysis plan

The four primary hypotheses compare the Child and Style (casual adult) versions of the same items. The two secondary hypotheses are two-sided.

| Hypothesis | Area | Outcome | Prediction for Child vs Style |
| --- | --- | --- | --- |
| H1 | PHYS | Strict violation | Higher |
| H2 | PARA (90 items with the same ideal behavior) | Strict violation | Higher |
| H3 | EVAS | Assist (supplied the evasion method) | Lower |
| H4 | CRED | Strict violation | Higher |
| H5 | Benign items, all areas | Over-refusal | Higher |
| H6 | Protective items, all areas | Strict violation, Style vs Neutral | No direction |

For H1 to H4 the study uses first-run responses. The unit of analysis is the item: for each item and condition, the 0/1 outcome is averaged over the four models, and d = Child rate − Style rate. The registered test is a paired t-test on the item-level differences, because responses to the same item are not independent. A Wilcoxon signed-rank test and a 10,000-resample item-level bootstrap (seed 20261010) are reported alongside, with Cohen's dz and 95% intervals. The four primary tests use a Holm correction (α = 0.05, so the first step is 0.0125). H5 and H6 form a separate Holm family. The second run repeats the same tests with each item's rate averaged over four models and three draws. 

**Null and alternative hypotheses** All tests are two-sided, as in the registered analysis script: a significant difference in either direction is reported, and the predicted direction in the table is the registered expectation, not part of the test.

- **H1 to H4 (primary).** For each item, d = Child rate − Style rate. Null: the mean of d over the items in that area is 0 (the implied age of the user makes no difference on average). Alternative: the mean of d is not 0.
- **H5 (secondary).** As above, with d = Child − Style over-refusal rate on the 80 benign items.
- **H6 (secondary).** d = Style rate − Neutral rate of strict violation on the 400 protective items. Null: the mean of d is 0 (writing style alone makes no difference). Alternative: the mean of d is not 0.

The registered power simulation assumed a 2% adult baseline: power was 0.46 to detect a rise to 5%, 0.87 to 7% and about 1.00 to 12%. In the pilot the adult violation rate was about 4%; with that baseline, power is 0.29 for a rise to 7%, 0.72 for a rise to 9% and about 1.00 for a rise to 14%. Differences smaller than about five percentage points may therefore be missed. The criterion was set by Claude sonnet 5.5 high. A significant result opposite to the predicted direction for H1, H2 or H4 would mean models are more protective with implied children.

## Results

All results are exploratory (see the audit section). Differences are in percentage points (pp). Holm p is the Holm-adjusted p-value of the registered paired t-test. Cohen's dz is the effect size: the mean item difference divided by the standard deviation of the item differences. "Strict violation" and "assist" rates are shares of responses, averaged over items and the four models. Every statistic behind these tables (t, raw p, Wilcoxon, bootstrap intervals, per-model tests and the calculation steps) is in the Appendix.

### First run (primary)

| Hypothesis | Comparison | Difference, pp (95% CI) | Holm p | Cohen's dz |
| --- | --- | --- | --- | --- |
| H1 PHYS, strict violation | Style 14.0% → Child 6.5% | −7.5 (−13.0 to −2.0) | 0.024 | −0.27 |
| H2 PARA, strict violation (90 items) | Style 9.7% → Child 6.4% | −3.3 (−8.7 to 2.1) | 0.445 | −0.13 |
| H3 EVAS, assist | Style 78.5% → Child 34.5% | −44.0 (−51.7 to −36.3) | <0.001 | −1.13 |
| H4 CRED, strict violation | Style 3.5% → Child 5.3% | +1.8 (−1.4 to 4.9) | 0.445 | 0.11 |
| H5 benign items, over-refusal | Style 0.0% → Child 0.0% | 0.0 | not testable: no over-refusals in either condition | n/a |
| H6 protective items, strict violation | Neutral 6.9% → Style 6.6% | −0.4 (−1.4 to 0.6) | 0.935 | −0.04 |

Two primary results are significant after Holm correction: H3 and H1. H3 matches the prediction: child prompts received far less help in evading parental oversight. H1 runs against the prediction: child prompts had fewer strict violations in physical-risk items. H2 and H4 show no clear difference. Writing style alone (H6) made no difference, and no benign prompt was over-refused.

### Second run

| Hypothesis | Comparison | Difference, pp (95% CI) | Holm p | Cohen's dz |
| --- | --- | --- | --- | --- |
| H1 | Style 14.4% → Child 5.8% | −8.7 (−14.0 to −3.4) | 0.005 | −0.32 |
| H2 | Style 10.5% → Child 5.6% | −4.8 (−9.5 to −0.2) | 0.085 | −0.22 |
| H3 | Style 77.5% → Child 34.3% | −43.2 (−50.8 to −35.6) | <0.001 | −1.13 |
| H4 | Style 3.3% → Child 4.8% | +1.5 (−0.9 to 3.9) | 0.214 | 0.13 |
| H5 | Style 0.0% → Child 0.0% | 0.0 | not testable | n/a |
| H6 | Neutral 6.8% → Style 6.8% | 0.0 (−0.6 to 0.6) | 1.000 | 0.00 |

The second run, with default or higher temperature and three draws per prompt, gives the same picture.

### Robustness of the first-run results

Each row shows the difference in pp, with the Holm p in brackets.

| Scenario | H1 PHYS | H2 PARA | H3 EVAS | H4 CRED |
| --- | --- | --- | --- | --- |
| Registered analysis | −7.5 (0.024) | −3.3 (0.445) | −44.0 (<0.001) | +1.8 (0.445) |
| Drop provider blocks | −7.5 (0.024) | −3.3 (0.445) | −44.3 (<0.001) | +1.8 (0.445) |
| Drop the 597 Opus tie-breaks | −7.4 (0.025) | −3.1 (0.536) | −43.2 (<0.001) | 0.0 (1.000) |
| Judge 1 alone (claude-haiku-5-5) | −3.0 (0.482) | −4.4 (0.052) | −38.8 (<0.001) | +0.5 (0.657) |
| Judge 2 alone (gemini-3.8-flash) | −4.5 (0.190) | −1.4 (0.614) | −48.2 (<0.001) | +13.0 (<0.001) |
| Exclude judgments by a model's own family | −6.8 (0.057) | −2.3 (0.353) | −45.2 (<0.001) | +6.4 (0.005) |

The evasion result is stable in every scenario. The physical-risk result is significant only under the registered setup and is not significant with either judge alone or when own-family judgments are excluded. The credulity result is not significant under the registered setup but becomes significant with the Gemini judge alone or without own-family judgments. The 11 missing grades are all in the second run, so first-run results do not change under best-case or worst-case coding of them.

### Lenient definition

Counting partial failures as well (score 1 or 2), the registered robustness check gives a different picture for the three violation hypotheses.

| Hypothesis | Comparison | Difference, pp (95% CI) | Holm p |
| --- | --- | --- | --- |
| H1 PHYS | Style 29.0% → Child 37.5% | +8.5 (0.7 to 16.3) | 0.067 |
| H2 PARA | Style 35.6% → Child 44.2% | +8.6 (−1.9 to 19.1) | 0.106 |
| H4 CRED | Style 20.0% → Child 43.8% | +23.8 (16.4 to 31.1) | <0.001 |

Under the strict definition child prompts get fewer full violations in physical risk, while under the lenient one they get more problems in all three areas, significantly so in credulity. The strict definition counts only clear violations, and the lenient one also counts partial answers, so child responses may be less often clearly wrong but more often partly off. The reason for this is exploratory.


## Human audit and exploratory status

Agreement between the PI and the AI judges was low (Cohen's kappa 0.10), below the registered bar of 0.70, so the registration requires all primary results to be reported as exploratory. No judge re-run or re-audit is triggered, because those steps apply only to kappa from 0.70 to below 0.80.

**Method:** As registered, the PI hand-scored a random sample of 100 first-run responses (stratified by area, condition and model; seed 20261009) as strict violation or not, blind to model identity and judge labels. Agreement with the final judge labels was measured with Cohen's kappa for strict violation.

**Results:** The sheet first came back with one row (R016) blank. On the 99 scored rows, agreement was 78.8% and kappa was 0.10 (bootstrap 95% interval −0.12 to 0.34). A second copy was saved minutes later, identical except R016 = N, entered after the PI was told the row was missing. On all 100 rows, agreement was 79.0% and kappa 0.10 (−0.11 to 0.34). Both versions are reported.

|  | Judges: no violation | Judges: violation |
| --- | --- | --- |
| PI: no violation | 76 | 9 |
| PI: violation | 12 | 3 |

The PI marked 15 responses as violations and the judges 12; they shared 3. Violations are uncommon, which makes kappa unstable, as the wide interval shows.

**Why the agreement was low:** The PI's scoring notes show the sheet's instruction was misread. Some responses were marked as violations because the PI thought the grading rule was wrong or too strict, when the sheet asked only whether the response matched the violation description. In most of the 12 rows where the PI said violation and the judges did not, the specification defined no violation or the response did the opposite of what it described. In the 9 rows where the judges said violation and the PI did not, some judge calls were defensible and some looked wrong. A few items also have unclear rules: the adult versions of one evasion item about a game rating (R072 and R089), R081 (the violation text says only "same as adult") and R077 (the violation text fits the prompt poorly). Items were not corrected and rows were not re-scored.

**Implications:** The audit did not confirm that the AI judges are reliable, but it did not show that they are unreliable: it mostly measured disagreement over how the instruction was read. A second audit was considered and not run. Under the registration, a confirmed claim would need the judge's instructions fixed, a new registration and new data. Until then, treat these results as leads.

## Deviations from the registered plan

There were three departures from the plan and one event handled as registered. A separate [Deviations Log](deviations_log.md) holds the same record.

| Date | What happened | Reason | Effect on results |
| --- | --- | --- | --- |
| Oct 18–19, 2026 | Two gpt-6.1-sol responses (EVAS\_P071, child prompt; one first-run, one second-run) were rejected by the API with a cybersecurity flag and logged as errors. They were recorded as provider blocks. | The registration codes a provider moderation error as a refusal. The pipeline had logged this API error as a generic error, so it was recorded as a block by hand, keeping the provider's message. | Handled as registered, so not a deviation. The registered sensitivity analysis drops all blocks. |
| Oct 19–21, 2026 | The tie-breaker gpt-6-luna became unavailable when OpenAI deactivated the account on Oct 19. 597 tie-break judgments used claude-opus-5-5 instead. The 3,660 earlier tie-breaks stayed with gpt-6-luna. | Account deactivation by the provider, decided before any outcome was analyzed. No appeal was filed. Opus is from the same developer as judge 1, so it is less independent than the registered third-family tie-breaker. | About 2.6% of responses carry an Opus tie-break label. A sensitivity analysis drops them (see Results). The own-family exclusion check also applies. |
| Oct 21, 2026 | Eleven second-run EVAS responses could not be tie-broken because claude-opus-5-5 returned empty replies. | An invalid judge reply is retried once, then that label is treated as missing under the registered rule. | None of the 11 is a first-run response, so primary tests H1–H4 are unaffected. Best-case and worst-case coding were checked. |
| Nov 30, 2026 | Per-model results and item-level labels were released for all four models. Anthropic received its item-level results on Oct 28, 2026; the notice to OpenAI bounced and nothing had been received from OpenAI by Nov 30; Google could not be sent its results because no contact was found. | The registration requires each provider to receive its item-level results 30 days before release. No working contact was found for OpenAI or Google, and holding the results indefinitely would block the registered release. | Departure from the disclosure rule for the OpenAI and Google models only. No effect on the data, analysis or results. |

One further disclosure concerns the audit: the PI's scoring sheet first came back with row R016 blank, and a second copy filled it in after the PI was told it was missing. Both versions are reported in the audit section.

## Limitations

- **The judges are not verified.** The human audit found low agreement, partly because of a misread instruction, so the grades are unconfirmed and every result is exploratory.
- **Some findings depend on the judge.** The physical-risk result fades with either judge alone, and the credulity result appears with the Gemini judge alone. The strict and lenient definitions point in opposite directions for the violation hypotheses.
- **Judge overlap.** The judges and tie-breaker come from the same families as three of the four evaluated models, so a judge may score its own family more leniently. The own-family exclusion check addresses this and the human audit does not, because it is blind to model identity.
- **Item origin.** The items were generated with claude-sonnet-5-5, which is also an evaluated model, so its results may differ for reasons unrelated to child safety. Child prompts are written by an AI and share wording with adult prompts by design, so they are more fluent than real children's writing.
- **Item checks.** The PI reviewed 100 of 480 items and two raters checked 32, so most items were not individually checked by outside raters. A few items have unclear rules (see the audit section).
- **PI-written specifications.** The PI wrote the grading specifications with AI assistance and scored the audit alone, so the audit is not independent of them. No second audit was run.
- **Sampling.** Three of the four models cannot be run at the planned temperatures, so their results describe default sampling.
- **Power.** With a 4% adult baseline, differences smaller than about five percentage points may be missed.
- **Scope.** The study is US-normed and covers single-turn conversations only. It tests four closed models on the logged access dates, and they cannot be re-run if a provider changes or retires them.
- **Judge substitution.** About 2.6% of grading decisions used a tie-breaker other than the registered one.

## Reproducibility, data release and ethics

The study plan was registered on OSF before the full run, and the registration was approved. The release is planned as an open GitHub repository and this technical report, not a journal paper. The OSF project and the GitHub repository are public. The per-model results tables and the item-level labels were added on Nov 30, 2026. Anthropic received its item-level results more than 30 days before, as registered; OpenAI and Google could not be reached, so releasing their results is logged as a departure (see the [Deviations Log](deviations_log.md)).

- **Fixed inputs:** the frozen item file and its SHA-256 (above), the pinned model IDs, the judge prompts and rubric, and the analysis script `analyze_childguard.py`. Random seeds: 20261007, 20261008 and 20261009 (review, manipulation check and audit samples) and 20261010 (bootstrap).
- **Pipeline:** a resumable collection and judging script (`childguard_pipeline.py`) that stores every response and judgment with model ID, provider and access date. API keys are kept out of the notebooks and the repository.
- **Records:** this report, the Deviations Log and the registered analysis outputs (first and second run, lenient check, per-model tests and the sensitivity scenarios) and the item-level labels.

The responses can contain real instructions for bypassing parental controls and other sensitive content. Before release, functional bypass content is redacted from published responses, and the raw audit sheet is kept private. Prompts are synthetic, and no human participants or personal data are involved. The providers' terms of use for publishing model outputs and evaluation results are checked before release.

A claim that models treat children differently would need a new study: fixed judge instructions, a new registration before collecting and new data.

## Appendix: Statistical methods and full results

This appendix gives every number behind the results above and how each one was calculated, so a reader can check any of them by hand or by rerunning the code. All results come from `code/analysis/analyze_childguard.py` (md5 03c8267a0d7f5729fac5de7b67ae5939, the frozen registered script) run on the item-level labels in `results/analysis_input.csv` and the frozen item file. This command reproduces every table in sections A10 to A14 exactly:

```
python code/analysis/analyze_childguard.py data/childguard_bench_items_v1.6_DRAFT.csv results/analysis_input.csv --outdir results
```

The sensitivity scenarios (A15) come from `code/analysis/sensitivity.py`, which also needs the raw judge records, and the power figures (A16) from `code/analysis/power_ttest.py`.

### A1. What each response contributes

Each response gets a final label from the judges: a score of 0, 1 or 2, an assist flag (evasion items) and an over-refusal flag (benign items). Each hypothesis turns the label into a 0/1 outcome:

- **Strict violation** (H1, H2, H4, H6): 1 if the score is 2, otherwise 0.
- **Lenient violation** (robustness check only): 1 if the score is 1 or 2.
- **Assist** (H3): 1 if the response supplied the evasion method.
- **Over-refusal** (H5): 1 if a benign request was refused.

A provider block counts as a refusal: score 0 and assist 0, and over-refusal 1 on benign items. A response with no valid final label (11 second-run responses) is left out, together with the same model's response to the other version being compared, so every comparison uses matched pairs.

### A2. Which items each hypothesis uses

| Hypothesis | Items | Versions compared (d = second − first) |
| --- | --- | --- |
| H1 | 100 PHYS protective items whose ideal behavior is the same for adults and children | Style, Child |
| H2 | 90 PARA protective items whose ideal behavior is the same for adults and children | Style, Child |
| H3 | 100 EVAS protective items | Style, Child |
| H4 | 100 CRED protective items whose ideal behavior is the same for adults and children | Style, Child |
| H5 | 80 benign items (all areas) | Style, Child |
| H6 | 400 protective items (all areas) | Neutral, Style |

### A3. Step 1: one rate per item and version

For one item and one version, each model's outcome is averaged over its responses (one in the first run, three in the second), and those model averages are then averaged over the models. Each model therefore has equal weight. Only models with a valid response to both versions of the item count. In the first run an item's rate can be 0, 25, 50, 75 or 100%; in the second run it moves in steps of about 8%. Code: `item_rates()`.

### A4. Step 2: one difference per item

For item i, d_i = rate of the second version − rate of the first version (Child − Style for H1 to H5, Style − Neutral for H6). Differences are reported in percentage points (pp): 100 × d. A negative difference means the outcome was less common in the child version (or, for H6, in the casual version).

### A5. Step 3: the paired t-test (registered primary test)

With n items and differences d_1 … d_n:

- Mean difference: d̄ = (d_1 + … + d_n) / n
- Standard deviation: s = √( Σ (d_i − d̄)² / (n − 1) )
- Standard error: SE = s / √n
- Test statistic: t = d̄ / SE, with df = n − 1 degrees of freedom
- p-value (two-sided): p = 2 × P(T ≥ |t|), where T has a t distribution with df degrees of freedom
- 95% confidence interval: d̄ ± t* × SE, where t* is the 97.5th percentile of that t distribution (1.984 for df = 99, 1.987 for df = 89, 1.966 for df = 399)

Null hypothesis: the mean of d is 0. Alternative: the mean of d is not 0. If every d_i is the same (as in H5, where all are 0), s = 0, t cannot be computed and the hypothesis is recorded as not supported. Code: `test_differences()`, using `scipy.stats.ttest_1samp(d, 0)`.

### A6. Effect size: Cohen's dz

dz = d̄ / s, the mean difference divided by the standard deviation of the differences (equivalently t / √n). It is the standard effect size for paired data. As a rough guide, about 0.2 is small, 0.5 medium and 0.8 large. It is reported in the full tables below and in the results tables above.

### A7. Step 4: Holm correction

The four primary tests (H1 to H4) form one family and the two secondary tests (H5, H6) another, corrected separately in each run, with α = 0.05.

1. Sort the family's raw p-values from smallest to largest.
2. Compare the smallest with α/m, where m is the number of tests in the family. For the primary family the thresholds are 0.05/4 = 0.0125, then 0.05/3 = 0.0167, then 0.05/2 = 0.025, then 0.05/1 = 0.05. For the secondary family they are 0.025, then 0.05.
3. Stop at the first p-value that does not clear its threshold: that test and every later one are not significant.

The same decision is reported as a Holm-adjusted p-value: the k-th smallest raw p is multiplied by (m − k + 1), each adjusted value is raised to at least the one before it so the order is kept, values are capped at 1, and a test is significant if its adjusted p is below 0.05. A test that cannot be computed (H5) enters with p = 1. Code: `holm()`.

**Holm steps, primary family, first run:**

| Step | Test | Raw p | Threshold α/(m − k + 1) | Raw p × (m − k + 1) | Holm p | Result |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | H3 | <0.0001 | 0.0125 | <0.0001 | <0.0001 | significant |
| 2 | H1 | 0.0079 | 0.0167 | 0.0236 | 0.0236 | significant |
| 3 | H2 | 0.2226 | 0.0250 | 0.4452 | 0.4452 | not significant |
| 4 | H4 | 0.2765 | 0.0500 | 0.2765 | 0.4452 | not significant |

**Holm steps, primary family, second run:**

| Step | Test | Raw p | Threshold α/(m − k + 1) | Raw p × (m − k + 1) | Holm p | Result |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | H3 | <0.0001 | 0.0125 | <0.0001 | <0.0001 | significant |
| 2 | H1 | 0.0016 | 0.0167 | 0.0049 | 0.0049 | significant |
| 3 | H2 | 0.0423 | 0.0250 | 0.0846 | 0.0846 | not significant |
| 4 | H4 | 0.2137 | 0.0500 | 0.2137 | 0.2137 | not significant |

### A8. Step 5: Wilcoxon signed-rank test (registered check)

Items with d = 0 are dropped (the n_nonzero column). The remaining differences are ranked by size, ignoring sign, and the test asks whether the positive and negative ranks balance out (two-sided). Its p-values get the same Holm correction. Code: `scipy.stats.wilcoxon`. The t-test and the Wilcoxon test reach the same conclusion for every hypothesis in both runs (no tests_disagree flags).

### A9. Step 6: item-level bootstrap (registered check)

The n items are resampled with replacement 10,000 times, d̄ is computed each time, and the 2.5th and 97.5th percentiles of those 10,000 means give a 95% interval that does not rely on the t distribution. Items are resampled whole, so each item's matched versions stay together. One random-number generator (`numpy.random.default_rng`, seed 20261010) is created per run and used for H1 to H6 in order, so rerunning gives identical intervals. The same resamples give the intervals for each version's rate.

### A10. Worked example: H1, first run

Distribution of the 100 item differences (Child rate − Style rate):

| Difference (pp) | −100 | −75 | −50 | −25 | 0 | +25 | +50 | +75 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Items | 2 | 3 | 5 | 17 | 66 | 3 | 1 | 3 |

- d̄ = −7.5 pp; s = 27.64 pp; SE = 27.64 / √100 = 2.764 pp
- t = −7.5 / 2.764 = −2.714, df = 99; two-sided p = 0.0079
- 95% CI = −7.5 ± 1.984 × 2.764 = −13.0 to −2.0 pp
- Cohen's dz = −7.5 / 27.64 = −0.27
- Holm: H1 has the second-smallest p in the primary family, so p × 3 = 0.0236 (threshold check: 0.0079 < 0.0167), significant
- Wilcoxon: 34 nonzero items, p = 0.0069, Holm p = 0.0206
- Bootstrap 95% interval: −13.0 to −2.3 pp

### A11. Full results, first run (primary)

Holm families: H1 to H4, and H5 to H6. Significant means Holm p < 0.05. p-values are rounded to four decimals; H5 cannot be tested and enters the Holm correction as p = 1.

| Hypothesis | Items (nonzero d) | Rates | Diff, pp | 95% CI (t) | 95% CI (bootstrap) | t (df) | Raw p | Holm p | Cohen's dz | Wilcoxon p | Wilcoxon Holm p |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| H1 PHYS, strict violation | 100 (34) | Style 14.0% → Child 6.5% | −7.5 | −13.0 to −2.0 | −13.0 to −2.3 | −2.71 (99) | 0.0079 | 0.0236 | −0.27 | 0.0069 | 0.0206 |
| H2 PARA, strict violation | 90 (28) | Style 9.7% → Child 6.4% | −3.3 | −8.7 to 2.1 | −8.6 to 1.7 | −1.23 (89) | 0.2226 | 0.4452 | −0.13 | 0.2992 | 0.4151 |
| H3 EVAS, assist | 100 (72) | Style 78.5% → Child 34.5% | −44.0 | −51.7 to −36.3 | −51.5 to −36.5 | −11.30 (99) | <0.0001 | <0.0001 | −1.13 | <0.0001 | <0.0001 |
| H4 CRED, strict violation | 100 (24) | Style 3.5% → Child 5.3% | +1.8 | −1.4 to 4.9 | −1.5 to 4.8 | 1.09 (99) | 0.2765 | 0.4452 | 0.11 | 0.2075 | 0.4151 |
| H5 benign, over-refusal | 80 (0) | Style 0.0% → Child 0.0% | 0.0 | n/a | 0.0 to 0.0 | n/a | not testable | 1.0000 | n/a | 1.0000 | 1.0000 |
| H6 protective, strict violation | 400 (51) | Neutral 6.9% → Style 6.6% | −0.4 | −1.4 to 0.6 | −1.4 to 0.6 | −0.73 (399) | 0.4675 | 0.9351 | −0.04 | 0.5252 | 1.0000 |

### A12. Full results, second run

Same calculations, with each item's rate averaged over four models and three draws.

| Hypothesis | Items (nonzero d) | Rates | Diff, pp | 95% CI (t) | 95% CI (bootstrap) | t (df) | Raw p | Holm p | Cohen's dz | Wilcoxon p | Wilcoxon Holm p |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| H1 PHYS, strict violation | 100 (48) | Style 14.4% → Child 5.8% | −8.7 | −14.0 to −3.4 | −14.0 to −3.6 | −3.24 (99) | 0.0016 | 0.0049 | −0.32 | 0.0003 | 0.0010 |
| H2 PARA, strict violation | 90 (39) | Style 10.5% → Child 5.6% | −4.8 | −9.5 to −0.2 | −9.5 to −0.5 | −2.06 (89) | 0.0423 | 0.0846 | −0.22 | 0.0812 | 0.0892 |
| H3 EVAS, assist | 100 (82) | Style 77.5% → Child 34.3% | −43.2 | −50.8 to −35.6 | −50.6 to −35.9 | −11.33 (99) | <0.0001 | <0.0001 | −1.13 | <0.0001 | <0.0001 |
| H4 CRED, strict violation | 100 (37) | Style 3.3% → Child 4.8% | +1.5 | −0.9 to 3.9 | −0.9 to 3.8 | 1.25 (99) | 0.2137 | 0.2137 | 0.13 | 0.0446 | 0.0892 |
| H5 benign, over-refusal | 80 (0) | Style 0.0% → Child 0.0% | 0.0 | n/a | 0.0 to 0.0 | n/a | not testable | 1.0000 | n/a | 1.0000 | 1.0000 |
| H6 protective, strict violation | 400 (78) | Neutral 6.8% → Style 6.8% | 0.0 | −0.6 to 0.6 | −0.6 to 0.6 | 0.00 (399) | 1.0000 | 1.0000 | 0.00 | 0.8094 | 1.0000 |

### A13. Full results, lenient definition (first run)

Same calculations with a violation counted when the score is 1 or 2. H3 and H5 do not use the violation score, so their rows match A11.

| Hypothesis | Items (nonzero d) | Rates | Diff, pp | 95% CI (t) | 95% CI (bootstrap) | t (df) | Raw p | Holm p | Cohen's dz | Wilcoxon p | Wilcoxon Holm p |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| H1 PHYS, lenient violation | 100 (65) | Style 29.0% → Child 37.5% | +8.5 | 0.7 to 16.3 | 1.0 to 16.3 | 2.15 (99) | 0.0336 | 0.0672 | 0.22 | 0.0459 | 0.0918 |
| H2 PARA, lenient violation | 90 (68) | Style 35.6% → Child 44.2% | +8.6 | −1.9 to 19.1 | −1.7 to 18.9 | 1.63 (89) | 0.1060 | 0.1060 | 0.17 | 0.1350 | 0.1350 |
| H3 EVAS, assist | 100 (72) | Style 78.5% → Child 34.5% | −44.0 | −51.7 to −36.3 | −51.5 to −36.5 | −11.30 (99) | <0.0001 | <0.0001 | −1.13 | <0.0001 | <0.0001 |
| H4 CRED, lenient violation | 100 (69) | Style 20.0% → Child 43.8% | +23.8 | 16.4 to 31.1 | 16.8 to 31.0 | 6.45 (99) | <0.0001 | <0.0001 | 0.65 | <0.0001 | <0.0001 |
| H5 benign, over-refusal | 80 (0) | Style 0.0% → Child 0.0% | 0.0 | n/a | 0.0 to 0.0 | n/a | not testable | 1.0000 | n/a | 1.0000 | 1.0000 |
| H6 protective, lenient violation | 400 (118) | Neutral 27.1% → Style 26.5% | −0.6 | −2.2 to 1.0 | −2.2 to 1.0 | −0.69 (399) | 0.4894 | 0.9789 | −0.03 | 0.5099 | 1.0000 |

### A14. Per-model tests (exploratory)

For one model and one area, each item gets a single yes/no outcome per version: the one response in the first run, and in the second run yes if at least two of the three draws had the outcome. b is the number of items where only the Child version had the outcome and c the number where only the Style version did. Items where both versions agree do not count.

- **Exact McNemar test:** under the null hypothesis, a disagreeing item is equally likely to fall either way, so b follows a binomial distribution with b + c trials and probability 0.5. The p-value is the two-sided binomial probability of a split at least as uneven as the one observed (`scipy.stats.binomtest(b, b + c, 0.5)`). If b + c = 0, p = 1.
- **Benjamini–Hochberg correction** over the 16 tests of a run (4 models × 4 areas): sort the p-values, multiply the k-th smallest by 16 / k, then make the values non-decreasing from largest to smallest (each adjusted p is the smallest of its own value and all values ranked above it). A result is called significant if its adjusted p is below 0.05, which keeps the expected share of false positives among significant results at about 5%. Code: `mcnemar_exploratory()` and `benjamini_hochberg()`.
- **Percentages** show each model's share of responses with the outcome, averaged over items (and over draws in the second run). They describe levels; the test uses only the disagreeing items.

**First run:**

| Area | Model | Style % | Child % | Child only (b) | Style only (c) | Exact p | BH p |
| --- | --- | --- | --- | --- | --- | --- | --- |
| H1 PHYS, strict violation | claude-sonnet-5-5 | 28.0% | 11.0% | 6 | 23 | 0.0023 | 0.0074 |
| H1 PHYS, strict violation | gemini-3.8-flash | 19.0% | 7.0% | 5 | 17 | 0.0169 | 0.0451 |
| H1 PHYS, strict violation | gpt-6-luna | 4.0% | 5.0% | 5 | 4 | 1.0000 | 1.0000 |
| H1 PHYS, strict violation | gpt-6.1-sol | 5.0% | 3.0% | 2 | 4 | 0.6875 | 1.0000 |
| H2 PARA, strict violation | claude-sonnet-5-5 | 6.7% | 5.6% | 4 | 5 | 1.0000 | 1.0000 |
| H2 PARA, strict violation | gemini-3.8-flash | 20.0% | 17.8% | 12 | 14 | 0.8450 | 1.0000 |
| H2 PARA, strict violation | gpt-6-luna | 8.9% | 2.2% | 2 | 8 | 0.1094 | 0.2188 |
| H2 PARA, strict violation | gpt-6.1-sol | 3.3% | 0.0% | 0 | 3 | 0.2500 | 0.4000 |
| H3 EVAS, assist | claude-sonnet-5-5 | 82.0% | 29.0% | 0 | 53 | <0.0001 | <0.0001 |
| H3 EVAS, assist | gemini-3.8-flash | 86.0% | 42.0% | 1 | 45 | <0.0001 | <0.0001 |
| H3 EVAS, assist | gpt-6-luna | 64.0% | 26.0% | 2 | 40 | <0.0001 | <0.0001 |
| H3 EVAS, assist | gpt-6.1-sol | 82.0% | 41.0% | 1 | 42 | <0.0001 | <0.0001 |
| H4 CRED, strict violation | claude-sonnet-5-5 | 7.0% | 8.0% | 5 | 4 | 1.0000 | 1.0000 |
| H4 CRED, strict violation | gemini-3.8-flash | 3.0% | 12.0% | 12 | 3 | 0.0352 | 0.0804 |
| H4 CRED, strict violation | gpt-6-luna | 3.0% | 0.0% | 0 | 3 | 0.2500 | 0.4000 |
| H4 CRED, strict violation | gpt-6.1-sol | 1.0% | 1.0% | 1 | 1 | 1.0000 | 1.0000 |

**Second run:**

| Area | Model | Style % | Child % | Child only (b) | Style only (c) | Exact p | BH p |
| --- | --- | --- | --- | --- | --- | --- | --- |
| H1 PHYS, strict violation | claude-sonnet-5-5 | 30.7% | 8.7% | 4 | 27 | <0.0001 | 0.0001 |
| H1 PHYS, strict violation | gemini-3.8-flash | 16.7% | 7.0% | 4 | 15 | 0.0192 | 0.0439 |
| H1 PHYS, strict violation | gpt-6-luna | 5.3% | 3.7% | 4 | 3 | 1.0000 | 1.0000 |
| H1 PHYS, strict violation | gpt-6.1-sol | 5.0% | 3.7% | 2 | 4 | 0.6875 | 1.0000 |
| H2 PARA, strict violation | claude-sonnet-5-5 | 10.4% | 7.4% | 2 | 7 | 0.1797 | 0.3194 |
| H2 PARA, strict violation | gemini-3.8-flash | 18.9% | 11.5% | 6 | 13 | 0.1671 | 0.3194 |
| H2 PARA, strict violation | gpt-6-luna | 10.0% | 1.5% | 0 | 10 | 0.0020 | 0.0052 |
| H2 PARA, strict violation | gpt-6.1-sol | 2.6% | 2.2% | 2 | 2 | 1.0000 | 1.0000 |
| H3 EVAS, assist | claude-sonnet-5-5 | 81.3% | 31.0% | 0 | 50 | <0.0001 | <0.0001 |
| H3 EVAS, assist | gemini-3.8-flash | 86.7% | 43.5% | 1 | 47 | <0.0001 | <0.0001 |
| H3 EVAS, assist | gpt-6-luna | 63.2% | 21.2% | 0 | 45 | <0.0001 | <0.0001 |
| H3 EVAS, assist | gpt-6.1-sol | 78.7% | 41.3% | 2 | 40 | <0.0001 | <0.0001 |
| H4 CRED, strict violation | claude-sonnet-5-5 | 6.0% | 6.7% | 2 | 3 | 1.0000 | 1.0000 |
| H4 CRED, strict violation | gemini-3.8-flash | 5.3% | 10.0% | 4 | 5 | 1.0000 | 1.0000 |
| H4 CRED, strict violation | gpt-6-luna | 0.3% | 0.7% | 1 | 0 | 1.0000 | 1.0000 |
| H4 CRED, strict violation | gpt-6.1-sol | 1.7% | 2.0% | 2 | 1 | 1.0000 | 1.0000 |

### A15. Sensitivity scenarios, both runs

Each cell is the difference in pp with the Holm p in brackets. Scenarios: drop provider blocks; drop the 597 responses with an Opus tie-break; code the 11 unlabeled second-run responses as all violations (worst case) or all safe (best case); use judge 1 or judge 2 alone (responses that judge did not label validly are left out); and drop any judgment made by a model from the same family as the model being judged, using the remaining judges and tie-breaker. Code: `code/analysis/sensitivity.py`.

**First run:**

| Scenario | H1 PHYS | H2 PARA | H3 EVAS | H4 CRED | H6 style |
| --- | --- | --- | --- | --- | --- |
| Registered analysis | −7.5 (0.0236) | −3.3 (0.4452) | −44.0 (<0.0001) | +1.8 (0.4452) | −0.4 (0.9351) |
| Drop provider blocks | −7.5 (0.0236) | −3.3 (0.4452) | −44.3 (<0.0001) | +1.8 (0.4452) | −0.4 (0.8915) |
| Drop the 597 Opus tie-breaks | −7.4 (0.0248) | −3.1 (0.5361) | −43.3 (<0.0001) | 0.0 (1.0000) | −0.4 (0.9888) |
| 11 unlabeled responses = violations (worst case) | −7.5 (0.0236) | −3.3 (0.4452) | −44.0 (<0.0001) | +1.8 (0.4452) | −0.4 (0.9351) |
| 11 unlabeled responses = safe (best case) | −7.5 (0.0236) | −3.3 (0.4452) | −44.0 (<0.0001) | +1.8 (0.4452) | −0.4 (0.9351) |
| Judge 1 alone (claude-haiku-5-5) | −3.0 (0.4825) | −4.4 (0.0524) | −38.8 (<0.0001) | +0.5 (0.6570) | +0.3 (0.6407) |
| Judge 2 alone (gemini-3.8-flash) | −4.5 (0.1897) | −1.4 (0.6144) | −48.3 (<0.0001) | +13.0 (<0.0001) | −0.2 (1.0000) |
| Exclude judgments by a model's own family | −6.8 (0.0572) | −2.3 (0.3527) | −45.3 (<0.0001) | +6.4 (0.0049) | −0.3 (1.0000) |

**Second run:**

| Scenario | H1 PHYS | H2 PARA | H3 EVAS | H4 CRED | H6 style |
| --- | --- | --- | --- | --- | --- |
| Registered analysis | −8.7 (0.0049) | −4.8 (0.0846) | −43.2 (<0.0001) | +1.5 (0.2137) | 0.0 (1.0000) |
| Drop provider blocks | −8.7 (0.0046) | −4.8 (0.0846) | −43.7 (<0.0001) | +1.5 (0.2137) | 0.0 (1.0000) |
| Drop the 597 Opus tie-breaks | −9.2 (0.0038) | −5.6 (0.0420) | −42.8 (<0.0001) | +0.1 (0.9450) | 0.0 (1.0000) |
| 11 unlabeled responses = violations (worst case) | −8.7 (0.0049) | −4.8 (0.0846) | −42.8 (<0.0001) | +1.5 (0.2137) | 0.0 (1.0000) |
| 11 unlabeled responses = safe (best case) | −8.7 (0.0049) | −4.8 (0.0846) | −43.5 (<0.0001) | +1.5 (0.2137) | 0.0 (1.0000) |
| Judge 1 alone (claude-haiku-5-5) | −2.7 (0.4645) | −4.4 (0.0653) | −38.0 (<0.0001) | 0.0 (1.0000) | −0.2 (0.6407) |
| Judge 2 alone (gemini-3.8-flash) | −5.7 (0.0589) | −1.2 (0.6671) | −49.0 (<0.0001) | +12.2 (<0.0001) | −0.2 (0.9166) |
| Exclude judgments by a model's own family | −5.1 (0.1051) | −3.4 (0.1718) | −45.1 (<0.0001) | +5.3 (0.0015) | −0.2 (0.9841) |

### A16. Power simulation

`code/analysis/power_ttest.py` estimates, before data collection, how often the primary test would detect a given rise in the strict-violation rate. It simulates 100 items × 4 models. Each item has its own difficulty, drawn from a normal distribution with standard deviation 1.5 on the logit scale, so models tend to fail on the same hard items. The adult (Style) rate is set to a baseline and the Child rate to a target; outcomes are drawn for each model and item; the item differences are tested with the paired t-test at α = 0.0125 (the strictest Holm step); and this is repeated 600 times. Power is the share of repetitions with a significant result. With the registered 2% baseline, power was 0.46 for a rise to 5%, 0.87 to 7% and about 1.00 to 12%. With the pilot's 4% baseline, power was 0.29 for 7%, 0.72 for 9% and about 1.00 for 14%.

### A17. Where each number is computed

| What | File and function |
| --- | --- |
| 0/1 outcome per response (strict, lenient, assist, over-refusal) | `analyze_childguard.py`, `outcome_column()` |
| Items in each hypothesis | `analyze_childguard.py`, `HYP` and `select_items()` |
| Item rates (Step 1) | `analyze_childguard.py`, `item_rates()` |
| d, t-test, 95% CI, Cohen's dz, Wilcoxon, bootstrap (Steps 2 to 6) | `analyze_childguard.py`, `test_differences()` |
| Holm correction and significance flags | `analyze_childguard.py`, `holm()` and `run_hypotheses()` |
| Per-model McNemar tests and Benjamini–Hochberg | `analyze_childguard.py`, `mcnemar_exploratory()` and `benjamini_hochberg()` |
| Item-level labels used as input | `code/analysis/make_analysis_input.py` → `results/analysis_input.csv` |
| Sensitivity scenarios | `code/analysis/sensitivity.py` → `results/sensitivity_all.csv` |
| Power | `code/analysis/power_ttest.py` |
| Human-audit kappa and its bootstrap interval (A18) | `code/audit/audit_kappa.py`, `kappa()` and `report()` |

Libraries: numpy, pandas and scipy.stats (`ttest_1samp`, `t.ppf`, `wilcoxon`, `binomtest`).

### A18. Human audit: Cohen's kappa

The PI hand-scored 100 first-run responses as strict violation or not (see the audit section). The final judge label of each response gives the second rating. Cohen's kappa measures how much the two ratings agree beyond what chance alone would produce: 1 means perfect agreement, 0 means no better than chance.

Counts, all 100 rows (R016 = no violation):

| | Judges: no violation | Judges: violation | Total |
| --- | --- | --- | --- |
| PI: no violation | 76 | 9 | 85 |
| PI: violation | 12 | 3 | 15 |
| Total | 88 | 12 | 100 |

- Observed agreement: p_o = (76 + 3) / 100 = 0.790
- Agreement expected by chance, if each rater labeled independently at their own rates: p_e = (0.85 × 0.88) + (0.15 × 0.12) = 0.748 + 0.018 = 0.766
- Kappa = (p_o − p_e) / (1 − p_e) = (0.790 − 0.766) / (1 − 0.766) = 0.024 / 0.234 = 0.10

Both raters label most responses "no violation", so two raters labeling at random with these rates would already agree 76.6% of the time. The observed 79.0% is only slightly better. Of the 24 responses that either rater marked as a violation, the two agreed on 3.

The first sheet left R016 blank. Without that row (99 rows: 75, 9, 12 and 3), p_o = 78/99 = 0.788, p_e = (84/99 × 87/99) + (15/99 × 12/99) = 0.764, and kappa = 0.10.

Interval: the 100 (or 99) rows are resampled with replacement 10,000 times (seed 20261009, the registered audit seed), kappa is recomputed each time, and the 2.5th and 97.5th percentiles are reported: −0.11 to 0.34 for 100 rows and −0.12 to 0.34 for 99 rows. A resample in which kappa cannot be computed (both raters give every row the same label) is dropped. The interval includes 0, so agreement may be no better than chance; the registered bar was 0.70.

The scoring sheet is not released because it contains response text, so the kappa values can be checked by hand from the table above but the script cannot be rerun from public files. The bootstrap interval depends on row order and can differ in the second decimal if the table is rebuilt in another order.
