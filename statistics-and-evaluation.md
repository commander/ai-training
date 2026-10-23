I will find the main sources and give you a short reading list.

Yes. No single source covers everything, but the sources below together cover metrics, statistics and methodology. I put them in groups by topic.

**1. Surveys for agentic AI evaluation**

- *Survey on Evaluation of LLM-based Agents* (Yehudai et al., arXiv 2503.16416). It analyzes benchmarks and frameworks in four dimensions: core agent capabilities (planning, tool use, self-reflection, memory), application benchmarks (web, software engineering, science, conversation), generalist agents, and evaluation frameworks. It is published in Findings of ACL 2026.
- *Evaluation and Benchmarking of LLM Agents: A Survey* (Mohammadi et al., SAP, arXiv 2507.21504). It gives a two-axis taxonomy: what to evaluate (behavior, capabilities, reliability, safety) and how to evaluate (interaction modes, datasets, metric computation, tooling). It also covers enterprise topics such as role-based data access and compliance.
- *τ-bench* (Yao et al., 2024). Read it for the **pass^k** metric, which measures consistency over repeated runs. Compare it with **pass@k** from the Codex paper (Chen et al., 2021, *Evaluating Large Language Models Trained on Code*).

**2. Surveys and papers for RAG evaluation**

- *Evaluation of Retrieval-Augmented Generation: A Survey* (Yu et al., arXiv 2405.07437). It lists retrieval metrics such as Precision, Recall@k, MRR and MAP, and generation metrics such as ROUGE, BLEU, BERTScore and LLM-as-a-judge. It also covers latency, robustness to noise, negative rejection and counterfactual robustness.
- *Retrieval Augmented Generation Evaluation in the Era of LLMs: A Comprehensive Survey* (2025). It also covers safety metrics: hallucination rate, citation accuracy, attack success rate, PII leakage rate, and bias metrics.
- *RAGAS* (Es et al., 2023) and *ARES* (Saad-Falcon et al., 2023). These define faithfulness, answer relevance and context relevance without reference answers.

**3. LLM-as-a-judge and generation metrics**

- *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena* (Zheng et al., 2023). Covers judge bias (position, length, self-preference) and agreement with humans.
- *G-Eval* (Liu et al., 2023). Judge scoring with rubrics and probability weighting.
- *HELM* (Liang et al., 2022). A multi-metric framework: accuracy, calibration, robustness, fairness, efficiency.

**4. Statistical methods**

- *Adding Error Bars to Evals* (Evan Miller, arXiv 2411.00640). It explains CLT and clustered standard errors, variance reduction with paired comparisons, and power analysis. There is a Python package, `errorbars`, that implements it.
- Dror et al., *Statistical Significance Testing for Natural Language Processing* (book, 2020). Covers bootstrap, permutation tests and multiple comparisons.
- Dietterich, *Approximate Statistical Tests for Comparing Supervised Classification Learning Algorithms* (1998). Classic paper on McNemar's test and the 5×2 cv test.
- Sakai, *Statistical Significance Testing in Information Retrieval* (book, 2018). Good for retrieval metrics.

**5. Books for the basic metrics**

- Manning, Raghavan, Schütze, *Introduction to Information Retrieval* (free online). Chapter 8 explains Precision, Recall, F1, MAP and nDCG clearly.
- Japkowicz & Shah, *Evaluating Learning Algorithms* (2011). Covers classification metrics, ROC/AUC, error estimation and significance tests.

**6. Practitioner blogs and docs**

- Hamel Husain, *Your AI Product Needs Evals* and his LLM-judge articles. Covers error analysis and how to build evals in practice.
- Eugene Yan, *Task-Specific LLM Evals that Do & Don't Work*. Gives a practical review of metrics by task type.
- Documentation for Ragas, DeepEval, Arize Phoenix and Inspect AI. Each gives the definition and formula for each metric it implements.

**Recommended reading order:** Manning (chapter 8) → Yu et al. RAG survey → Yehudai et al. agent survey → Zheng et al. (LLM-as-a-judge) → Miller (error bars).

I can make this into a markdown reference file, with a metric glossary (definition, formula, when to use it) for each metric. Do you want that?

Sources:
- [Survey on Evaluation of LLM-based Agents](https://arxiv.org/html/2503.16416v1)
- [ACL Anthology entry](https://preview.aclanthology.org/ingest-acl/2026.findings-acl.1330/)
- [Evaluation and Benchmarking of LLM Agents: A Survey](https://arxiv.org/pdf/2507.21504)
- [Evaluation of Retrieval-Augmented Generation: A Survey](https://arxiv.org/abs/2405.07437v2)
- [RAG Evaluation survey review](https://www.themoonlight.io/en/review/retrieval-augmented-generation-evaluation-in-the-era-of-large-language-models-a-comprehensive-survey)
- [Adding Error Bars to Evals](https://arxiv.org/abs/2411.00640v1)
- [errorbars on PyPI](https://pypi.org/project/errorbars/)