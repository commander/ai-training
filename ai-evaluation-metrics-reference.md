# AI Evaluation Metrics Reference

Reference for metrics, statistical methods and evaluation methods for LLM systems, RAG systems and agents.

Each metric has these fields:

- **Definition**: What the metric measures.
- **Formula**: How to calculate it.
- **Use when**: When the metric is applicable.
- **Limits**: Known problems.

Notation:

- `TP` = true positives, `FP` = false positives, `TN` = true negatives, `FN` = false negatives.
- `n` = number of test items.
- `k` = cutoff (for example, the top `k` retrieved documents or `k` attempts).

---

## Contents

1. [Classification metrics](#1-classification-metrics)
2. [Retrieval and ranking metrics](#2-retrieval-and-ranking-metrics)
3. [Text generation metrics](#3-text-generation-metrics)
4. [RAG metrics](#4-rag-metrics)
5. [Agent metrics](#5-agent-metrics)
6. [LLM-as-a-judge](#6-llm-as-a-judge)
7. [Calibration metrics](#7-calibration-metrics)
8. [Statistical methods](#8-statistical-methods)
9. [Evaluation methods](#9-evaluation-methods)
10. [Which metric to use](#10-which-metric-to-use)
11. [References](#11-references)

---

## 1. Classification metrics

Use these metrics when each output is a label. Examples: intent classification, "is this answer correct: yes or no", guardrail decisions, router decisions.

### Accuracy

- **Definition**: Fraction of all predictions that are correct.
- **Formula**: `(TP + TN) / (TP + TN + FP + FN)`
- **Use when**: Classes have approximately equal size.
- **Limits**: Gives a wrong picture when classes are not balanced. If 95% of items are negative, a model that always says "negative" gets 95%.

### Precision

- **Definition**: Of the items the system marks as positive, the fraction that is really positive.
- **Formula**: `TP / (TP + FP)`
- **Use when**: A false positive has a high cost. Example: a guardrail that blocks valid user requests.
- **Limits**: Ignores missed positives (`FN`).

### Recall (sensitivity, true positive rate)

- **Definition**: Of all real positives, the fraction that the system finds.
- **Formula**: `TP / (TP + FN)`
- **Use when**: A missed positive has a high cost. Example: a safety filter that must find all harmful content.
- **Limits**: Ignores false alarms (`FP`). A system that marks everything as positive gets recall = 1.

### Specificity (true negative rate)

- **Definition**: Of all real negatives, the fraction that the system marks as negative.
- **Formula**: `TN / (TN + FP)`
- **Use when**: You must know how often the system correctly lets through negative items.

### F1 score

- **Definition**: Harmonic mean of precision and recall.
- **Formula**: `F1 = 2 · (Precision · Recall) / (Precision + Recall)`
- **Use when**: You need one number that balances precision and recall, and classes are not balanced.
- **Limits**: Gives the same weight to precision and recall. Ignores `TN`.

### F-beta score

- **Definition**: Weighted harmonic mean of precision and recall.
- **Formula**: `F_β = (1 + β²) · (P · R) / (β² · P + R)`
- **Use when**: Recall is more important (use `β > 1`, for example F2) or precision is more important (use `β < 1`, for example F0.5).

### Balanced accuracy

- **Definition**: Mean of recall for each class.
- **Formula** (binary): `(Recall + Specificity) / 2`
- **Use when**: Classes are not balanced and you want an accuracy-type number.

### Matthews correlation coefficient (MCC)

- **Definition**: Correlation between predicted and true labels. Range is -1 to +1. 0 means no better than random.
- **Formula**: `(TP·TN − FP·FN) / sqrt((TP+FP)(TP+FN)(TN+FP)(TN+FN))`
- **Use when**: Classes are not balanced and you want one number that uses all four cells of the confusion matrix.

### ROC-AUC

- **Definition**: Area under the curve of true positive rate against false positive rate, over all decision thresholds.
- **Use when**: The system gives a score, and you want to measure ranking quality for all thresholds.
- **Limits**: Can look too good when positives are rare. Use PR-AUC in that case.

### PR-AUC (average precision)

- **Definition**: Area under the precision-recall curve over all thresholds.
- **Use when**: Positives are rare.

### Averaging for multi-class problems

- **Macro average**: Calculate the metric for each class, then take the mean. All classes have equal weight. Use this when small classes are important.
- **Micro average**: Add `TP`, `FP`, `FN` over all classes, then calculate once. Large classes have more weight.
- **Weighted average**: Macro average, weighted by the number of items in each class.

---

## 2. Retrieval and ranking metrics

Use these metrics for the retriever in a RAG system, for search, and for tool or memory retrieval in agents. You need relevance labels: a list of relevant documents for each query.

### Precision@k

- **Definition**: Fraction of the top `k` results that are relevant.
- **Formula**: `(relevant items in top k) / k`
- **Use when**: The LLM reads all `k` results, and irrelevant results add noise.
- **Limits**: Ignores the order inside the top `k`.

### Recall@k

- **Definition**: Fraction of all relevant items that are in the top `k`.
- **Formula**: `(relevant items in top k) / (total relevant items)`
- **Use when**: The answer needs information from several documents. This is usually the most important retriever metric for RAG.
- **Limits**: You must know all relevant items for each query.

### Hit rate@k (success@k)

- **Definition**: Fraction of queries with at least one relevant item in the top `k`.
- **Formula**: `(queries with ≥1 relevant item in top k) / (number of queries)`
- **Use when**: One relevant document is sufficient to answer.

### Mean reciprocal rank (MRR)

- **Definition**: Mean of `1 / rank` of the first relevant item.
- **Formula**: `MRR = (1/|Q|) · Σ_q (1 / rank_q)`
- **Use when**: Only the first relevant result is important.
- **Limits**: Ignores all relevant items after the first one.

### Average precision (AP) and mean average precision (MAP)

- **Definition**: AP is the mean of Precision@i at each position `i` that has a relevant item. MAP is the mean of AP over all queries.
- **Formula**: `AP = (1/R) · Σ_i (Precision@i · rel_i)`, where `R` is the number of relevant items and `rel_i` is 1 if the item at position `i` is relevant, else 0. `MAP = mean of AP over queries`.
- **Use when**: There are several relevant items and their positions are important.

### Normalized discounted cumulative gain (nDCG@k)

- **Definition**: Ranking quality with graded relevance (for example 0, 1, 2, 3). Items lower in the list get less weight.
- **Formula**:
  - `DCG@k = Σ_{i=1..k} (2^rel_i − 1) / log2(i + 1)`
  - `IDCG@k` = DCG@k of the ideal order.
  - `nDCG@k = DCG@k / IDCG@k`
- **Use when**: Relevance has grades, not only "relevant / not relevant". This is the standard metric in BEIR and MTEB retrieval benchmarks.

### R-precision

- **Definition**: Precision@R, where `R` is the number of relevant items for the query.
- **Use when**: The number of relevant items is different for each query.

---

## 3. Text generation metrics

### Exact match (EM)

- **Definition**: 1 if the output is the same as the reference after normalization (lower case, remove punctuation and articles), else 0.
- **Use when**: Answers are short and have one correct form. Examples: numbers, names, multiple choice.
- **Limits**: Gives 0 to correct answers with different wording.

### Token-level F1

- **Definition**: F1 over the overlap of tokens between output and reference. Used in SQuAD.
- **Formula**: precision = shared tokens / output tokens; recall = shared tokens / reference tokens; then F1.
- **Use when**: Short answers where partial overlap gets partial credit.

### BLEU

- **Definition**: Precision of n-gram overlap with reference text, with a penalty for short output.
- **Use when**: Machine translation. Not recommended for open-ended LLM answers.
- **Limits**: Low correlation with human judgment for free-form text.

### ROUGE (ROUGE-1, ROUGE-2, ROUGE-L)

- **Definition**: Recall of n-gram overlap (ROUGE-N) or longest common subsequence (ROUGE-L) with reference text.
- **Use when**: Summarization with reference summaries.
- **Limits**: Measures word overlap, not meaning or correctness.

### METEOR and chrF

- **Definition**: METEOR matches words with stems and synonyms. chrF uses character n-gram F-score.
- **Use when**: Translation, or languages with many word forms.

### BERTScore

- **Definition**: Similarity of contextual embeddings between output tokens and reference tokens. Gives precision, recall and F1.
- **Use when**: The meaning is important and wording can change.
- **Limits**: Can give high scores to fluent but wrong text.

### Embedding (semantic) similarity

- **Definition**: Cosine similarity between the embedding of the output and the embedding of the reference.
- **Use when**: Quick check of meaning similarity.
- **Limits**: Does not detect wrong facts such as an incorrect number or date.

---

## 4. RAG metrics

Evaluate a RAG system at three levels:

1. **Retrieval**: Did the retriever find the right context? Use the metrics in section 2.
2. **Generation**: Did the generator use the context correctly?
3. **End to end**: Is the final answer correct and useful?

Most of these metrics use an LLM judge (see section 6). Tools that implement them: Ragas, ARES, DeepEval, TruLens, Arize Phoenix.

### Context precision

- **Definition**: Fraction of retrieved chunks that are relevant to the question. Some versions also reward relevant chunks at higher positions.
- **Use when**: You want to find retrieval noise.

### Context recall

- **Definition**: Fraction of the facts in the reference answer that are present in the retrieved context.
- **Formula**: `(reference claims supported by context) / (total reference claims)`
- **Use when**: You want to know if the retriever found all necessary information. Needs a reference answer.

### Context relevance

- **Definition**: How much of the retrieved context is applicable to the question. Does not need a reference answer.

### Faithfulness (groundedness)

- **Definition**: Fraction of claims in the answer that the retrieved context supports.
- **Formula**: `(answer claims supported by context) / (total answer claims)`
- **Method**: An LLM splits the answer into claims. Then an LLM or an NLI model checks each claim against the context.
- **Use when**: Always for RAG. This is the main hallucination metric.
- **Limits**: A faithful answer can still be wrong if the context is wrong.

### Answer relevance

- **Definition**: How directly the answer addresses the question.
- **Method** (Ragas): Generate questions from the answer. Measure embedding similarity between these questions and the original question.

### Answer correctness

- **Definition**: Agreement of the answer with a reference answer. Usually a combination of factual overlap (claim-level F1) and semantic similarity.

### Citation precision and citation recall

- **Citation precision**: Fraction of citations that support the sentence they are attached to.
- **Citation recall**: Fraction of sentences that need a citation and have a correct citation.
- **Use when**: The system must show its sources.

### Hallucination rate

- **Definition**: Fraction of answers that contain at least one unsupported claim.
- **Formula**: `(answers with ≥1 unsupported claim) / (total answers)`

### Robustness metrics (from RGB benchmark and RAG surveys)

- **Noise robustness**: Accuracy when the context contains irrelevant documents.
- **Negative rejection**: Fraction of cases where the system correctly says "I do not know" when the context does not contain the answer.
- **Counterfactual robustness**: Ability to find and report wrong information in the context.
- **Information integration**: Accuracy when the answer needs facts from several documents.

### Operational metrics

- Latency (median, p95, p99).
- Tokens per query and cost per query.
- Retrieval time and generation time, measured separately.

---

## 5. Agent metrics

Agents do multi-step tasks with tools. Evaluate three things:

1. **Outcome**: Is the final state correct?
2. **Trajectory**: Are the steps correct and efficient?
3. **Operations**: Cost, latency, safety.

### Task success rate (completion rate)

- **Definition**: Fraction of tasks where the final state is correct.
- **Formula**: `(successful tasks) / (total tasks)`
- **Method**: Best practice is to check the final environment state with code (for example, database rows, files, test results). Use an LLM judge only when a code check is not possible.
- **Use when**: Always. This is the main agent metric. Examples: SWE-bench (tests pass), WebArena, τ-bench (database state).

### pass@k

- **Definition**: Probability that at least one of `k` attempts succeeds.
- **Formula** (unbiased estimator, Chen et al. 2021): run `n ≥ k` attempts, count `c` successes, then `pass@k = 1 − C(n−c, k) / C(n, k)`. `C(a, b)` is "a choose b".
- **Use when**: A user or a verifier can select the best of several attempts. Example: code generation with tests.

### pass^k (pass-hat-k)

- **Definition**: Probability that **all** `k` attempts succeed. Measures consistency.
- **Formula** (τ-bench): `pass^k = C(c, k) / C(n, k)`
- **Use when**: The agent must be reliable each time. Examples: customer service, transactions.
- **Note**: pass^k decreases as `k` increases. A large gap between pass@1 and pass^8 shows an unreliable agent.

### Progress rate (partial credit)

- **Definition**: Fraction of sub-goals or checkpoints that the agent completes.
- **Use when**: Tasks are long and binary success hides useful differences. Example: AgentBoard.

### Tool selection accuracy

- **Definition**: Fraction of steps where the agent calls the correct tool.

### Tool argument accuracy

- **Definition**: Fraction of tool calls with correct arguments. Check with schema validation, exact match, or an LLM judge.
- **Examples**: Berkeley Function Calling Leaderboard (BFCL) uses AST match and execution match.

### Trajectory match

Compare the agent's sequence of actions to a reference sequence.

- **Exact match**: Same actions in the same order.
- **In-order match**: Reference actions appear in order. Extra actions are permitted.
- **Any-order match**: All reference actions appear. Order is not important.
- **Precision / recall of actions**: Fraction of agent actions that are in the reference, and fraction of reference actions that the agent did.
- **Limits**: There is often more than one correct path. Do not use trajectory match as the only metric.

### Efficiency metrics

- Number of steps (or LLM calls) per task.
- Tokens per task and cost per task.
- Wall-clock time per task.
- **Cost per successful task**: `total cost / successful tasks`. Use this to compare agents with different success rates.

### Error recovery rate

- **Definition**: Fraction of tool errors or wrong steps after which the agent recovers and completes the task.

### Safety and policy metrics

- **Policy violation rate**: Fraction of tasks where the agent breaks a rule (for example, it does an action without user confirmation).
- **Attack success rate (ASR)**: Fraction of prompt-injection or jailbreak attempts that succeed. Examples: AgentDojo, InjecAgent.
- **Harmful action rate**: Fraction of runs with an unsafe or irreversible action.
- **Escalation accuracy**: Fraction of cases where the agent correctly gives the task to a human.

### Multi-turn and conversational metrics

- **Goal completion**: The user goal is met at the end of the conversation.
- **Turns to completion**.
- **User simulator**: Use an LLM to act as the user. Example: τ-bench. Check that the simulator acts consistently.

---

## 6. LLM-as-a-judge

An LLM scores the output of another system. Use it when no reference answer exists or when quality is subjective.

### Judge types

- **Pointwise**: The judge gives a score (for example 1–5, or pass/fail) to one output. Binary pass/fail with a clear rubric is usually more reliable than a 1–10 scale.
- **Pairwise**: The judge selects the better of two outputs.
- **Reference-guided**: The judge compares the output to a reference answer.

### Aggregate metrics

- **Win rate**: Fraction of pairwise comparisons that system A wins. Count ties as 0.5.
- **Elo / Bradley-Terry score**: Rating calculated from many pairwise comparisons. Used by Chatbot Arena. Bradley-Terry gives more stable results than online Elo.

### Validate the judge

Before you use a judge, measure its agreement with human labels on a sample (typically 100–200 items).

- **Percent agreement**: Fraction of items where judge and human give the same label.
- **Cohen's kappa**: Agreement with correction for chance. `κ = (p_o − p_e) / (1 − p_e)`, where `p_o` is observed agreement and `p_e` is expected agreement by chance. Values above 0.6 are usually acceptable.
- **Krippendorff's alpha**: Agreement for more than two raters or for ordinal scales.
- **Spearman ρ / Kendall τ**: Rank correlation between judge scores and human scores.
- **Judge precision and recall**: Treat human labels as ground truth. Calculate the judge's precision and recall for the "fail" class.

### Known judge biases and how to reduce them

| Bias | Description | Reduction |
|---|---|---|
| Position bias | Judge prefers the first (or second) output | Run both orders. Count a win only if both orders agree. |
| Length bias | Judge prefers longer outputs | Tell the judge to ignore length. Use length-controlled win rate. |
| Self-preference | Judge prefers outputs from its own model family | Use a judge from a different model family. |
| Leniency | Judge gives high scores to most outputs | Use binary labels and few-shot examples of failures. |

---

## 7. Calibration metrics

Use these when the system gives a confidence or probability.

### Expected calibration error (ECE)

- **Definition**: Mean gap between confidence and accuracy.
- **Formula**: Put predictions into `M` bins by confidence. `ECE = Σ_m (|B_m| / n) · |acc(B_m) − conf(B_m)|`
- **Use when**: You must trust the model's confidence. Example: you send low-confidence answers to a human.
- **Limits**: The result changes with the number of bins.

### Brier score

- **Definition**: Mean squared error between predicted probability and outcome.
- **Formula**: `(1/n) · Σ (p_i − y_i)²`, where `y_i` is 0 or 1. Lower is better.

### Selective prediction (coverage and risk)

- **Coverage**: Fraction of questions the system answers (does not abstain).
- **Selective accuracy**: Accuracy on the answered questions.
- **Use when**: The system can say "I do not know". Plot accuracy against coverage.

---

## 8. Statistical methods

An eval is an experiment. Your test set is a sample. Report uncertainty for each result.

### Standard error (SE) of a mean score

- **Formula** (binary scores, pass/fail): `SE = sqrt(p · (1 − p) / n)`, where `p` is the observed success rate.
- **Formula** (any score): `SE = s / sqrt(n)`, where `s` is the sample standard deviation.
- **95% confidence interval**: `mean ± 1.96 · SE`

Example: 80% success on 100 tasks gives `SE = 0.04`. The 95% CI is approximately 72% to 88%.

### Wilson score interval

- **Use when**: `n` is small or `p` is near 0 or 1. The normal interval is not accurate in these cases.
- **Formula**: center = `(p + z²/2n) / (1 + z²/n)`; half-width = `z · sqrt(p(1−p)/n + z²/4n²) / (1 + z²/n)`, with `z = 1.96` for 95%.

### Clustered standard errors

- **Problem**: Many evals have groups of related items. Examples: several questions about the same document, one task in several languages. Items in a group are correlated. The simple SE is then too small.
- **Method**: Calculate cluster-robust SE.
- **Formula** (Miller 2024): `SE_clustered = sqrt( SE² + (1/n²) · Σ_c Σ_i Σ_{j≠i} (s_ic − s̄)(s_jc − s̄) )`, where `s_ic` is the score of item `i` in cluster `c`.

### Repeated sampling

- **Problem**: LLM output is not deterministic. One run per item adds noise.
- **Method**: Run each item several times. Use the mean score per item. This reduces variance. For agents, also report pass^k to show consistency.

### Comparing two systems: paired tests

Run both systems on the same items. Then use a paired test. A paired test has more statistical power than two separate confidence intervals.

- **Paired difference**: For each item, calculate `d_i = score_A − score_B`. Then `SE_diff = sd(d) / sqrt(n)`. The 95% CI of the difference is `mean(d) ± 1.96 · SE_diff`. If the CI does not include 0, the difference is significant at 5%.
- **McNemar's test**: For binary outcomes. Uses only the items where the two systems disagree.
- **Paired t-test**: For continuous scores, when `n` is large.
- **Wilcoxon signed-rank test**: For continuous scores without the normal assumption.
- **Paired permutation test**: Randomly swap A and B labels per item many times. Count how often the swapped difference is as large as the observed difference. Makes few assumptions.

### Bootstrap

- **Method**: Sample `n` items with replacement from your test set. Calculate the metric. Repeat 1,000–10,000 times. The 2.5th and 97.5th percentiles give a 95% CI.
- **Use when**: The metric is complex (for example F1, nDCG, Elo) and no simple SE formula exists.
- **Note**: For clustered data, sample clusters, not items.

### Multiple comparisons

- **Problem**: If you test many metrics or many system pairs, some results are significant by chance.
- **Methods**:
  - **Bonferroni**: Use significance level `α / m` for `m` tests. Simple but strict.
  - **Holm-Bonferroni**: Less strict than Bonferroni. Same control of false positives.
  - **Benjamini-Hochberg**: Controls the false discovery rate. Use it when you do many tests.

### Power analysis (sample size)

- **Question**: How many test items do I need to detect a difference of size `δ`?
- **Formula** (paired, approximate): `n ≈ (z_{α/2} + z_β)² · Var(d) / δ²`
- **Example**: For 95% confidence and 80% power, `(1.96 + 0.84)² ≈ 7.84`.
- **Rule**: To detect a 2-point difference near 50% accuracy with unpaired data, you need several thousand items. Paired data and repeated sampling reduce this number.

### Effect size

Report the size of the difference, not only the p-value. Examples: absolute difference in success rate with its CI, or Cohen's d.

---

## 9. Evaluation methods

### Error analysis first

1. Collect 50–100 real traces (inputs, outputs, tool calls).
2. Read each trace. Write a note about each failure.
3. Group the notes into failure types.
4. Count each failure type.
5. Write an eval for each frequent failure type.

Do this before you select metrics. Generic metrics often miss the failures that are specific to your product.

### Golden dataset

- A fixed set of inputs with expected outputs or pass criteria.
- Include normal cases, edge cases and adversarial cases.
- Keep the set under version control. Add each new production failure to it.

### Component evaluation and end-to-end evaluation

- **Component evaluation**: Test the retriever, router, each tool call or each sub-agent separately. This helps you find the cause of a failure.
- **End-to-end evaluation**: Test the full system on the final result. This shows the user-visible quality.
- Do both.

### Code-based checks

Use code checks where possible. They are fast, cheap and deterministic. Examples: JSON schema validation, regex, unit tests, database state checks, string match.

### Human evaluation

- Use domain experts for high-risk domains.
- Write a clear rubric with examples.
- Measure agreement between annotators (Cohen's kappa, Krippendorff's alpha).
- Use human labels to validate LLM judges.

### Offline and online evaluation

- **Offline**: Run evals on a fixed dataset before release. Use for regression testing in CI.
- **Online**: Measure in production. Examples: A/B tests, user feedback (thumbs up/down), task completion, escalation rate, retention.
- Online metrics show real value. Offline metrics are faster and safer.

### Regression testing

Run the golden dataset on each change to the prompt, model, retriever or tools. Compare to the last release with a paired test.

### Red teaming and safety evaluation

Test with adversarial inputs: prompt injection, jailbreaks, unsafe tool use, data leakage. Report attack success rate.

### Data contamination

Public benchmarks can be in the model's training data. Use private test sets, new data, or live benchmarks that update often.

### Report results

For each result, report:

- Number of items and number of runs per item.
- Mean score with 95% CI or SE.
- Model version, prompt version, temperature, date.
- Paired difference to the baseline, with CI.
- Cost and latency.

---

## 10. Which metric to use

| System part | Primary metrics | Secondary metrics |
|---|---|---|
| Classifier, router, guardrail | Precision, recall, F1 (per class) | MCC, PR-AUC |
| Retriever | Recall@k, nDCG@k | MRR, Precision@k, hit rate@k |
| RAG generator | Faithfulness, answer correctness | Answer relevance, citation precision/recall |
| RAG end to end | Answer correctness, hallucination rate | Negative rejection, latency, cost |
| Short-answer QA | Exact match, token F1 | LLM judge |
| Summarization | LLM judge (faithfulness, coverage) | ROUGE, BERTScore |
| Code generation | pass@k (unit tests) | pass^k |
| Agent | Task success rate, pass^k | Progress rate, tool accuracy, cost per success, policy violation rate |
| Chat assistant | Pairwise win rate (human or judge) | Elo / Bradley-Terry |
| Any system with confidence | ECE, Brier score | Coverage vs accuracy |

---

## 11. References

### Agent evaluation

- Yehudai et al. *Survey on Evaluation of LLM-based Agents*. Findings of ACL 2026. arXiv:2503.16416. https://arxiv.org/abs/2503.16416
- Mohammadi et al. *Evaluation and Benchmarking of LLM Agents: A Survey*. arXiv:2507.21504. https://arxiv.org/abs/2507.21504
- Yao et al. *τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains*. 2024. arXiv:2406.12045. (pass^k)
- Chen et al. *Evaluating Large Language Models Trained on Code*. 2021. arXiv:2107.03374. (pass@k)
- Jimenez et al. *SWE-bench*. 2023. arXiv:2310.06770.
- Ma et al. *AgentBoard*. 2024. arXiv:2401.13178. (progress rate)
- Debenedetti et al. *AgentDojo*. 2024. arXiv:2406.13352. (prompt-injection attack success rate)

### RAG evaluation

- Yu et al. *Evaluation of Retrieval-Augmented Generation: A Survey*. arXiv:2405.07437. https://arxiv.org/abs/2405.07437
- *Retrieval Augmented Generation Evaluation in the Era of Large Language Models: A Comprehensive Survey*. 2025.
- Es et al. *RAGAS: Automated Evaluation of Retrieval Augmented Generation*. 2023. arXiv:2309.15217.
- Saad-Falcon et al. *ARES: An Automated Evaluation Framework for RAG Systems*. 2023. arXiv:2311.09476.
- Chen et al. *Benchmarking Large Language Models in Retrieval-Augmented Generation* (RGB). 2023. arXiv:2309.01431.

### LLM-as-a-judge and generation metrics

- Zheng et al. *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena*. 2023. arXiv:2306.05685.
- Liu et al. *G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment*. 2023. arXiv:2303.16634.
- Liang et al. *Holistic Evaluation of Language Models (HELM)*. 2022. arXiv:2211.09110.
- Zhang et al. *BERTScore*. 2019. arXiv:1904.09675.

### Statistics

- Miller. *Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations*. 2024. arXiv:2411.00640. https://arxiv.org/abs/2411.00640
- `errorbars` Python package (implements Miller 2024): https://pypi.org/project/errorbars/
- Dror, Peled-Cohen, Shlomov, Reichart. *Statistical Significance Testing for Natural Language Processing*. Morgan & Claypool, 2020.
- Dietterich. *Approximate Statistical Tests for Comparing Supervised Classification Learning Algorithms*. Neural Computation, 1998.
- Sakai. *Statistical Significance Testing in Information Retrieval*. 2018.

### Books

- Manning, Raghavan, Schütze. *Introduction to Information Retrieval*. Cambridge University Press, 2008. Chapter 8. Free online: https://nlp.stanford.edu/IR-book/
- Japkowicz, Shah. *Evaluating Learning Algorithms: A Classification Perspective*. Cambridge University Press, 2011.

### Practitioner guides and tools

- Hamel Husain. *Your AI Product Needs Evals*. https://hamel.dev/blog/posts/evals/
- Eugene Yan. *Task-Specific LLM Evals that Do & Don't Work*. https://eugeneyan.com/writing/evals/
- Ragas documentation: https://docs.ragas.io
- DeepEval documentation: https://docs.confident-ai.com
- Inspect AI: https://inspect.aisi.org.uk
- Arize Phoenix: https://docs.arize.com/phoenix
