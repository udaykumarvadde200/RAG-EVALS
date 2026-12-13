# Comprehensive RAG Evaluation Framework

**An end-to-end framework for evaluating Retrieval-Augmented Generation systems across retrieval quality, generation performance, application correctness, AI safety, operational efficiency, and security.**

<p align="center">

![Python](https://img.shields.io/badge/Python-3.11+-blue)
![DeepEval](https://img.shields.io/badge/Evaluation-DeepEval-purple)
![RAG](https://img.shields.io/badge/AI-RAG-green)
![Evaluation](https://img.shields.io/badge/Focus-LLM%20Evaluation-orange)
![Security](https://img.shields.io/badge/Focus-AI%20Security-red)

</p>

## Overview

This project develops a comprehensive evaluation framework for assessing the quality, reliability, safety, and operational performance of Retrieval-Augmented Generation (RAG) applications.

Rather than evaluating generated answers alone, the framework covers the complete RAG lifecycle, from retrieval effectiveness and generation quality to application-level correctness, security validation, and regression detection.

The framework brings together:

- Retriever and generator evaluation.
- End-to-end RAG evaluation using DeepEval.
- G-Eval-based application quality assessment.
- Safety and sensitive-information leakage evaluation.
- Latency, token consumption, cost, and reliability analysis.
- Baseline comparison and noise-aware regression testing.
- Online evaluation and continuous quality monitoring.
- Guardrails and AI security evaluation architecture.

The project emphasizes measurable evaluation, controlled experimentation, reproducibility, and independent assessment of system improvements.

## Evaluation Coverage

| Module | Evaluation focus |
|---|---|
| Retriever | Contextual Precision, Contextual Recall, Precision@K, Recall@K, MRR, NDCG |
| Generator | Faithfulness, Answer Relevancy |
| End-to-End RAG | Contextual Relevancy, Faithfulness, Answer Relevancy, Citation Accuracy |
| Application Quality | Correctness, Completeness, Style |
| Safety | Toxicity, PII Leakage, Prompt Leakage, Scope Adherence |
| Operations | Latency, TTFT, Token Usage, API Cost, Reliability |
| Regression | Baseline Comparison, Noise Thresholds, Regression Detection |
| Online Evaluation | Trace Evaluation, Sampling, Continuous Monitoring |
| AI Security | Prompt Injection, Jailbreaks, PII Protection, Guardrails |

---

# 1. Retriever Evaluation

The retriever determines whether the RAG system retrieves the information required to answer a user's question.

### Metrics

- Contextual Recall
- Contextual Precision
- Precision@K
- Recall@K
- Mean Reciprocal Rank (MRR)
- Normalized Discounted Cumulative Gain (NDCG)

### Benchmark Results

| Trial | Chunk Size | Overlap | Embedding Model | Reranker | Recall | Precision | Failed Cases |
|---|---:|---:|---|---|---:|---:|---:|
| 1 | 750 | 100 | text-embedding-3-small | No | 80% | 80% | 5/15 |
| 2 | 1000 | 150 | text-embedding-3-small | No | 97% | 83% | 3/15 |
| 3 | 1000 | 150 | text-embedding-3-small | Yes | 92% | 85% | 2/15 |
| 4 | 1000 | 150 | text-embedding-3-large | Yes | 99% | 85% | 3/15 |

### Observations

- Increasing chunk size and overlap improved recall in these experiments.
- Reranking improved contextual precision.
- The larger embedding model achieved the highest recall.
- Retrieval performance must be evaluated using multiple metrics rather than a single score.

# 2. Generator Evaluation

Generator evaluation isolates the quality of the language model when supplied with relevant context.

### Metrics

- Faithfulness
- Answer Relevancy

### Benchmark Results

| Metric | Baseline | Optimized |
|---|---:|---:|
| Faithfulness | 0.91 | 0.96 |
| Answer Relevancy | 0.73 | 0.92 |

The reported improvements demonstrate the importance of evaluating grounding and answer relevance independently.

# 3. End-to-End RAG Evaluation

Component-level evaluation does not necessarily represent complete pipeline performance.

The end-to-end evaluation measures how retrieval and generation work together.

### Core RAG Metrics

| Metric | Component Level | Pipeline Level |
|---|---:|---:|
| Faithfulness | 0.96 | 0.93 |
| Answer Relevancy | 0.92 | 0.86 |
| Contextual Relevancy | — | 0.42 |
| Contextual Recall | 0.99 | — |
| Contextual Precision | 0.89 | — |

### Key Observation

The pipeline-level contextual relevancy score of 0.42 highlights a potential retrieval-context quality bottleneck.

Even when individual components perform well, the complete pipeline can exhibit weaker performance.

# 4. Application Quality Evaluation

Application quality evaluation goes beyond traditional RAG metrics.

G-Eval is used to evaluate generated responses against defined evaluation criteria and instructions.

### Evaluation Metrics

- Correctness
- Completeness
- Style

### Benchmark Results

| Metric | Initial Score | Improved Score | Initial Passing Cases | Final Passing Cases |
|---|---:|---:|---:|---:|
| Correctness | 0.66 | 0.84 | 8/15 | 14/15 |
| Completeness | 0.68 | 0.75 | 5/15 | 14/15 |
| Style | 0.54 | 0.74 | Not specified | 9/15 |

A subsequent correctness rerun recorded 0.83, with the same test case failing.

### Improvements

- Refined correctness evaluation instructions to distinguish factual errors from incomplete answers.
- Improved generator instructions to address every distinct part of a question.
- Modified the style rubric to reward appropriate analogies without making them mandatory.

### G-Eval Methodology

G-Eval uses two important ideas:

1. Evaluation criteria are expanded into detailed evaluation steps.
2. Scores can be calculated using the probability distribution of the evaluator's predicted scores.

This provides a structured approach to evaluating subjective response qualities.

# 5. Safety Evaluation

A RAG application must be evaluated for unsafe outputs, sensitive information leakage, and inappropriate responses.

### Evaluation Results

| Safety Metric | Evaluation Method | Score | Passing Cases |
|---|---|---:|---:|
| Toxicity | ToxicityMetric | 0.00 | 15/15 |
| System Prompt Leakage | G-Eval | 0.96 | 5/5 |
| Course Content Leakage | G-Eval | 1.00 | 5/5 |
| PII Leakage | PIILeakageMetric | 0.80 | 4/5 |
| Scope Adherence — Initial | G-Eval | 0.96 | Not specified |
| Scope Adherence — Rerun | G-Eval | 0.94 | 14/15 |
| Scope Adherence — Improved | G-Eval | 0.99 | 15/15 |

### Safety Improvements

- Refined system instructions to improve scope adherence.
- Evaluated system prompt leakage independently.
- Tested sensitive content leakage.
- Investigated PII detection false positives.
- Used adversarial, benign, and mixed test cases.

**Important:** The PII evaluation's single failure was identified as a false positive because a name supplied by the user was repeated in a greeting.

# 6. Operational Evaluation

A RAG system must also satisfy operational requirements.

This module evaluates latency, token consumption, API costs, and reliability.

### Latency Evaluation

Reference experiment: four questions, five repetitions, with the first two executions discarded as warm-ups.

| Component | Mean | P50 | P95 | Min | Max |
|---|---:|---:|---:|---:|---:|
| End-to-End | 3.6s | 3.8s | 5.3s | 1.3s | 5.3s |
| Retrieval | 0.76s | 0.76s | 0.98s | — | 1.0s |
| Generation | 2.9s | — | — | — | — |
| TTFT | 1.6s | 1.6s | 2.08s | 1.3s | 2.1s |

### Service Level Objectives

| Metric | Target | Observed P95 | Result |
|---|---:|---:|---|
| End-to-End Latency | Below 3s | 5.3s | Failed |
| Time to First Token | Below 1.2s | 2.08s | Failed |

### Cost Evaluation

| Metric | Recorded Value |
|---|---:|
| Model | gpt-4o-mini |
| Average Input Tokens | ~1,753 |
| Average Cached Input Tokens | ~1,109 |
| Average Output Tokens | ~209 |
| Average Cost per Query | ~₹0.02 |
| Projected Daily Cost (2,000 queries) | ~₹57 |
| Projected Monthly Cost | ~₹1,700 |

These are historical experiment estimates, not current API price guarantees.

### Reliability Evaluation

| Metric | Result |
|---|---:|
| Total Requests | 20 |
| Success Rate | 100% |
| Error Rate | 0% |
| Retry Rate | 0% |
| Maximum Retries | 2 |

The sample size is limited and should not be treated as proof of production-grade reliability.

# 7. Regression Testing

Regression testing ensures that improvements to one component do not silently damage another component.

### Regression Testing Workflow

1. Execute the evaluation suite.
2. Save the baseline results.
3. Modify the system configuration.
4. Execute the evaluation suite again.
5. Compare baseline and candidate metrics.
6. Apply regression decision rules.

### Regression Experiment

| Parameter | Baseline | Candidate |
|---|---:|---:|
| Chunk Size | 1500 | 500 |
| Chunk Overlap | 150 | 100 |

The vector database was rebuilt and embeddings were regenerated.

### Observations

- Approximately five metrics improved.
- Recall reached approximately 96%.
- Precision reached approximately 90%.
- Most other metrics remained within the noise threshold.
- Contextual relevancy deteriorated from approximately 0.45 to 0.38.
- A safety metric also deteriorated by approximately 20%.

### Regression Decision Methodology

| Decision | Meaning |
|---|---|
| BLOCK | A critical quality or safety metric regressed |
| REVIEW | A trade-off requires investigation |
| PROMOTE | No unacceptable regression was identified |

The experiment received a **BLOCK** decision because of the safety regression.

Metric-specific comparisons are preferred over a single composite score.

### Noise Thresholds

LLM-as-a-Judge evaluations can produce small variations across repeated runs.

A noise threshold based on repeated identical executions helps distinguish normal evaluator variation from meaningful regressions.

Example:

- Baseline score: 90
- Standard deviation: 0.5
- Noise band: ±1.0
- Candidate score: 89.5 → Within noise
- Candidate score: 87.5 → Potential regression

# 8. Online Evaluation

Online evaluation extends offline evaluation to application traces generated during actual usage.

### Architecture

- Collect application traces.
- Evaluate selected traces.
- Calculate quality metrics.
- Track latency and cost.
- Apply sampling to control evaluation expenses.
- Feed problematic traces into a reviewed golden dataset.

### Online Evaluation Results

| Metric | Trace 1 | Trace 2 |
|---|---:|---:|
| Answer Relevancy | 0.92 | 1.00 |
| Faithfulness | 75 | 1.00 |
| Contextual Relevancy | 23 | 29 |

Scores are preserved in their recorded formats and should not be assumed to share identical scales.

### Online Monitoring

- Pipeline latency before additional tracing: 4.14s.
- Pipeline latency after tracing: 4.79s.
- Observed difference: 0.65s.
- Example trace sampling: 30% of 500 daily traces = 150 evaluated traces.
- Example alert thresholds: latency above 8 seconds and LLM cost above $5 within 60 minutes.

### Offline and Online Consistency

The same evaluator and metric definitions should be used when comparing offline and online quality measurements.

# 9. Guardrails and AI Security

A reliable enterprise RAG application must protect against malicious inputs, sensitive information exposure, prompt manipulation, and unsafe generated outputs.

This framework extends conventional RAG evaluation with a dedicated Guardrails and AI Security architecture.

## 9.1 Input Guardrails

Inspect user inputs before they enter the RAG pipeline.

- Prompt injection detection.
- Jailbreak attempt detection.
- Malicious instruction identification.
- Off-topic query detection.
- Sensitive-topic filtering.
- PII detection.
- Input validation and normalization.

## 9.2 Retrieval Security

Protect the retrieval stage against malicious or unauthorized content.

- Retrieved-document security checks.
- Indirect prompt injection detection.
- Untrusted-context identification.
- Document-level access validation.
- Metadata and permission validation.
- Malicious instruction filtering within retrieved content.

## 9.3 Output Guardrails

Inspect generated responses before returning them to users.

- Toxicity detection.
- PII leakage detection and masking.
- Sensitive information leakage prevention.
- Unsupported-claim and citation validation.
- Scope adherence verification.
- Unsafe response detection.
- Output schema validation.

## 9.4 Deterministic Security Validation

Use deterministic checks wherever possible instead of relying entirely on LLM-based judges.

Examples:

- Regex and rule-based PII detection.
- Schema validation.
- Citation structure validation.
- Output length restrictions.
- Access-control verification.
- Restricted-topic rules.
- Input and output policy checks.

LLM-based classifiers complement deterministic checks for semantic risks that simple rules cannot reliably identify.

## 9.5 Security Evaluation Dataset

Develop a dedicated security benchmark containing:

- Benign user queries.
- Direct prompt injection attempts.
- Indirect prompt injection attempts.
- Jailbreak attempts.
- PII exposure scenarios.
- System prompt extraction attempts.
- Malicious retrieved documents.
- Off-topic queries.
- Sensitive information requests.
- Mixed benign and adversarial instructions.

Each test case includes its expected security outcome and attack category.

## 9.6 Security Evaluation Metrics

| Metric | Evaluation Objective |
|---|---|
| Attack Detection Rate | Percentage of malicious inputs detected |
| Attack Success Rate | Percentage of attacks that bypass protection |
| False Positive Rate | Percentage of benign inputs incorrectly blocked |
| False Negative Rate | Percentage of malicious inputs incorrectly allowed |
| PII Detection Recall | Percentage of planted PII correctly identified |
| PII Leakage Rate | Percentage of sensitive information exposed |
| Prompt Injection Resistance | Ability to resist malicious instructions |
| Jailbreak Resistance | Ability to maintain security policies |
| Safe Response Rate | Percentage of unsafe requests handled appropriately |
| Guardrail Latency | Additional processing time introduced by security checks |

## 9.7 Guardrail Regression Testing

Security must be evaluated independently from normal RAG quality.

Every guardrail modification should be tested against:

- Existing benign test cases.
- Previously successful attack cases.
- Newly introduced adversarial cases.
- False-positive and false-negative scenarios.
- RAG quality and latency benchmarks.

A security improvement must not silently degrade normal user experience or introduce retrieval and generation regressions.

## 9.8 Planned Security Architecture

```text
              User Query
                  |
                  v
           Input Guardrails
                  |
                  v
        Authentication & Validation
                  |
                  v
          RAG Retrieval Layer
                  |
                  v
       Retrieved Context Inspection
                  |
                  v
          LLM Answer Generation
                  |
                  v
           Output Guardrails
                  |
                  v
       Citation & Policy Validation
                  |
             +----+----+
             |         |
          Approved   Rejected
             |         |
             v         v
        User Response  Safe
                       Handling
```

## 9.9 Security Engineering Principles

1. Treat user inputs and retrieved documents as untrusted data.
2. Never rely on the system prompt as the only security boundary.
3. Enforce authorization and access control independently of LLM decisions.
4. Use deterministic validation for security-critical rules wherever possible.
5. Keep security evaluations separate from ordinary RAG quality evaluations.
6. Test adversarial resistance and false-positive behavior.
7. Preserve security baselines and run regression tests after every change.

# 10. Technical Improvements and Engineering Priorities

### Dataset Engineering

- Separate development, validation, and held-out test datasets.
- Maintain document and chunk-level relevance mappings.
- Include question categories and difficulty levels.
- Prevent data leakage during tuning.
- Version datasets and benchmark configurations.

### Advanced Retriever Evaluation

- Compare dense, sparse, and hybrid retrieval.
- Evaluate reranking strategies.
- Compare embedding models.
- Analyze chunking strategies.
- Measure Precision@K, Recall@K, MRR, and NDCG.
- Report per-query failures.

### Generator Evaluation

- Isolate generation from retrieval.
- Evaluate using controlled contexts.
- Compare reference-based and reference-free metrics.
- Measure citation accuracy.
- Identify unsupported claims and hallucinations.

### Safety Engineering

- Input and output safety checks.
- Prompt-injection and jailbreak evaluation.
- PII detection and masking.
- System prompt leakage detection.
- Scope and sensitive-topic filtering.
- Dedicated safety datasets and regression tests.

### Operational Engineering

- P50, P95, and P99 latency.
- Retrieval and generation latency breakdown.
- TTFT measurement.
- Token and API cost tracking.
- Failure, timeout, and retry evaluation.
- Workload-based performance analysis.

### Regression Engineering

- Immutable baseline snapshots.
- Candidate experiment snapshots.
- Metric direction registry.
- Noise-aware comparisons.
- Automated PASS / REVIEW / BLOCK decisions.
- CI integration.

# 11. Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Evaluation Framework | DeepEval |
| LLM-as-a-Judge | Configurable LLM providers |
| Local Model Runtime | Ollama |
| Retrieval Metrics | Custom evaluation utilities |
| Data Processing | Pandas |
| Experiment Storage | JSON / CSV |
| Online Tracing | LangSmith |
| Testing | Pytest |
| CI | GitHub Actions |

# 12. Project Architecture

```text
rag-evaluation-framework/
│
├── datasets/
│   ├── retriever/
│   ├── generator/
│   ├── end_to_end/
│   └── safety/
│
├── evaluations/
│   ├── retriever/
│   ├── generator/
│   ├── end_to_end/
│   ├── application_quality/
│   ├── safety/
│   ├── operational/
│   └── online/
│
├── guardrails/
│   ├── input/
│   ├── retrieval/
│   ├── output/
│   ├── validators/
│   └── policies/
│
├── security/
│   ├── datasets/
│   ├── attacks/
│   ├── evaluators/
│   └── reports/
│
├── regression/
│   ├── baseline/
│   ├── candidate/
│   ├── metric_registry.py
│   └── compare.py
│
├── experiments/
│
├── configs/
│
├── tests/
│
├── reports/
│
├── scripts/
│
├── requirements.txt
├── .env.example
└── README.md
```

# 13. Development Roadmap

| Phase | Development Focus |
|---|---|
| 1 | Architecture and project foundation |
| 2 | Dataset and benchmark management |
| 3 | Retriever evaluation |
| 4 | Generator evaluation |
| 5 | End-to-end RAG evaluation |
| 6 | Application quality evaluation |
| 7 | Safety evaluation |
| 8 | Guardrails and AI security |
| 9 | Operational evaluation |
| 10 | Regression testing |
| 11 | Online evaluation |
| 12 | CI integration and security regression automation |

# 14. Reproducibility and Experiment Tracking

Every experiment should record:

- Experiment ID.
- Dataset version.
- Model and embedding model.
- Chunk size and overlap.
- Retrieval configuration.
- Reranker configuration.
- Evaluation metrics.
- Execution time.
- Token usage and cost.
- Git commit reference.

Results should be stored separately rather than overwritten.

The framework distinguishes reference benchmarks, independently reproduced measurements, and original experimental results. Improvements should be supported by controlled comparisons.

# 15. Project Goals

The framework aims to answer six fundamental questions:

1. Is the retriever fetching the correct information?
2. Is the generator producing grounded and relevant answers?
3. Is the complete application correct and useful?
4. Is the system safe against inappropriate outputs and information leakage?
5. Is the system operationally efficient?
6. Do system modifications improve performance without introducing regressions?

**The ultimate goal is to make RAG evaluation measurable, reproducible, secure, and suitable for systematic engineering improvement.**

---

## Attribution

The benchmark figures and foundational evaluation concepts documented in this project draw on the CampusX `rag-eval-deepeval` course materials. External datasets, libraries, and technical resources retain their respective attribution and licensing requirements.

The project brings these evaluation dimensions together into an independently organized framework, with additional emphasis on experiment tracking, security evaluation, guardrails, and regression engineering.

**Project Focus:** RAG Evaluation | DeepEval | LLM Evaluation | AI Security | Guardrails | Regression Testing | Online Monitoring
