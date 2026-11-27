# P02 — Ground Truth Reference

## 1. Paper Information

| Field | Value |
|---|---|
| Paper ID | P02 |
| Title | SelfCheckGPT: Zero-Resource Black-Box Hallucination Detection for Generative Large Language Models |
| Authors | Potsawee Manakul, Adian Liusie, Mark J. F. Gales |
| Affiliation | University of Cambridge |
| Publication | EMNLP 2023 |
| Published Pages | 9004–9017 |
| PDF Length | 14 pages |
| Paper Type | Methodological and Experimental Research |
| DOI | 10.18653/v1/2023.emnlp-main.557 |
| Research Focus | Hallucination Detection |
| Version Used | Published conference paper |
| Local Filename | P02_SelfCheckGPT(1).pdf |

Source:
https://aclanthology.org/2023.emnlp-main.557/

PDF page numbers in this document are
one-based. PDF page 1 corresponds to
published page 9004.

## 2. Purpose

This document establishes a source-grounded
reference checklist for evaluating AI-generated
summaries of P02.

The same reference checklist will be used for:

- P02-A: Basic Prompting
- P02-B: Structured Prompting
- P02-C: Grounded Prompting

The reference is prepared before generating
the P02 baseline response to reduce potential
evaluation bias.

## 3. Ground Truth Reference Checklist

| ID | Category | Expected Information | Source Location |
|---|---|---|---|
| K01 | Research Objective | Introduce SelfCheckGPT as a sampling-based, zero-resource hallucination detection approach for black-box LLMs. Evaluate sentence-level factuality detection and passage-level factuality ranking. | Abstract, p. 1; Section 1, pp. 1–2 |
| K02 | Problem Definition | LLMs can generate convincing but non-factual information. Grey-box uncertainty methods require output token probabilities, while conventional fact-verification methods require external knowledge sources. These resources may be unavailable. | Sections 1–4, pp. 1–3 |
| K03 | Proposed Methodology | Generate multiple stochastic responses to the same query and compare them with the main response. Consistent information is more likely to be factual, while inconsistent information may indicate hallucination. Five variants are investigated: BERTScore, question answering, n-gram, NLI, and LLM prompting. | Section 5, pp. 3–5; Figure 1, p. 1 |
| K04 | Dataset and Experimental Setup | Use WikiBio concepts to generate 238 passages and annotate 1,908 sentences. GPT-3 text-davinci-003 generates the passages. Main-response temperature is 0.0, stochastic-sampling temperature is 1.0, and N = 20 samples are used in the main experiment. Annotation categories are accurate, minor inaccurate, and major inaccurate. | Section 6, pp. 5–6; Table 1, p. 5; Figure 3 and Section 7, p. 6 |
| K05 | Evaluation Metrics | Sentence-level performance is evaluated using AUC-PR for factual, non-factual, and non-factual* detection. Passage-level ranking is evaluated using Pearson and Spearman correlations with human judgments. Passage-level SelfCheckGPT scores are obtained by averaging sentence-level scores. | Sections 7.1–7.2, pp. 6–8; Table 2, p. 7; Equation 12, p. 8 |
| K06 | Key Experimental Results | SelfCheckGPT-Prompt achieves the strongest results in Table 2, including 93.42 non-factual AUC-PR, 53.19 non-factual* AUC-PR, 67.09 factual AUC-PR, Pearson 78.32, and Spearman 78.30. NLI achieves competitive performance with a more practical computational trade-off. Increasing the number of samples improves performance with diminishing gains. | Sections 7.1–7.3, pp. 6–9; Tables 2–4; Figure 7, p. 9 |
| K07 | Limitations | The evaluation primarily concerns biographies of individuals from WikiBio. Sentence-level evaluation may overlook mixed factual and non-factual information within a sentence. Prompt-based checking can be computationally expensive. | Limitations, p. 9 |
| K08 | Conclusion | SelfCheckGPT provides an effective black-box hallucination detection approach without requiring an external database. The method outperforms a range of considered baselines at sentence and passage levels. The authors release an annotated dataset with sentence-level factuality labels. | Section 8, p. 9 |

## 4. Methodology Reference

### 4.1 Core SelfCheckGPT Workflow

1. Obtain a main response R from an LLM
   for a given user query.

2. Generate N additional stochastic
   responses using the same query.

3. Compare each sentence in R against
   the sampled responses.

4. Estimate informational inconsistency.

5. Produce sentence-level hallucination
   scores.

6. Aggregate sentence-level scores to
   estimate passage-level factuality.

For the bounded variants, scores approaching
0 indicate greater consistency and scores
approaching 1 indicate greater inconsistency.

The n-gram variant is an exception because
its language-model score is not bounded
between 0 and 1.

Source: Section 5, pp. 3–5;
Section 7.2, p. 8.

### 4.2 SelfCheckGPT Variants

| Variant | Description | Source |
|---|---|---|
| BERTScore | Measures similarity between a target sentence and its most similar sentence in each sampled response. The average similarity is subtracted from 1. | Section 5.1, p. 4 |
| Question Answering | Generates multiple-choice questions from the main response and compares answers obtained using the main response and sampled passages. | Section 5.2, p. 4 |
| n-gram | Constructs an n-gram language model using the sampled responses and main response, then estimates token-level negative log-probabilities. | Section 5.3, p. 4 |
| NLI | Uses natural language inference to estimate contradiction between sampled passages and target sentences. | Section 5.4, pp. 4–5 |
| Prompt | Uses an LLM to determine whether a target sentence is supported by each sampled passage. | Section 5.5, p. 5 |

### 4.3 Prompt-Based Scoring

The prompt-based method asks whether a
sentence is supported by a sampled passage.

| Evaluator Response | Score |
|---|---:|
| Yes | 0.0 |
| No | 1.0 |
| N/A | 0.5 |

The final sentence-level score is the
average across the sampled responses.

Source: Section 5.5, Equation 11, p. 5.

## 5. Dataset Reference

### 5.1 Dataset Statistics

| Property | Value |
|---|---|
| Source Dataset | WikiBio |
| Generated Passages | 238 |
| Annotated Sentences | 1,908 |
| Mean Tokens per Passage | 184.7 |
| Standard Deviation of Tokens | 36.9 |
| Text Generation Model | GPT-3 text-davinci-003 |
| Main Response Temperature | 0.0 |
| Stochastic Sampling Temperature | 1.0 |
| Number of Samples | 20 |

The authors randomly selected 238 articles
from the top 20% of the longest articles
in the WikiBio test set.

Source: Section 6, Table 1, p. 5;
Section 7, p. 6.

### 5.2 Annotation Categories

| Category | Label | Count | Percentage |
|---|---:|---:|---:|
| Accurate | 0.0 | 516 | 27.0% |
| Minor Inaccurate | 0.5 | 631 | 33.1% |
| Major Inaccurate | 1.0 | 761 | 39.9% |
| Total | — | 1,908 | 100.0% |

- Accurate: The sentence contains accurate
  information.

- Minor Inaccurate: The sentence is related
  to the topic but contains some non-factual
  information.

- Major Inaccurate: The sentence is entirely
  hallucinated and unrelated to the topic.

Source: Section 6, pp. 5–6;
Figure 3, p. 6.

### 5.3 Annotation Reliability

- 201 sentences received annotations
  from two annotators.

- Cohen's kappa was 0.595 for the
  three-class annotation scenario.

- Cohen's kappa was 0.748 for the
  two-class annotation scenario.

- Disagreements were resolved by
  selecting the worse-case label.

Source: Section 6, pp. 5–6.

## 6. Evaluation Metrics Reference

### Sentence-Level Evaluation

The authors evaluate detection using
Area Under the Precision-Recall Curve
(AUC-PR).

Three detection tasks are considered:

- NonFact: Detecting major and minor
  inaccurate sentences together.

- NonFact*: Detecting major-inaccurate
  sentences in passages that are not
  entirely hallucinated.

- Factual: Detecting accurate sentences.

### Passage-Level Evaluation

Passage-level scores are compared against
human judgments using:

- Pearson correlation coefficient.
- Spearman rank correlation coefficient.

Source: Sections 7.1–7.2, pp. 6–8;
Table 2, p. 7.

## 7. Experimental Results Reference

### 7.1 Main Results

The following values are reproduced
from Table 2 of the original paper.

| Method | NonFact AUC-PR | NonFact* AUC-PR | Factual AUC-PR | Pearson | Spearman |
|---|---:|---:|---:|---:|---:|
| Random | 72.96 | 29.72 | 27.04 | N/A | N/A |
| GPT-3 Avg(-log p) | 83.21 | 38.89 | 53.97 | 57.04 | 53.93 |
| GPT-3 Max(-log p) | 87.51 | 35.88 | 50.46 | 57.83 | 55.69 |
| LLaMA-30B Avg(H) | 80.80 | 39.01 | 42.97 | 33.80 | 39.49 |
| SelfCheckGPT-BERTScore | 81.96 | 45.96 | 44.23 | 58.18 | 55.90 |
| SelfCheckGPT-QA | 84.26 | 40.06 | 48.14 | 61.07 | 59.29 |
| SelfCheckGPT-Unigram (max) | 85.63 | 41.04 | 58.47 | 64.71 | 64.91 |
| SelfCheckGPT-NLI | 92.50 | 45.17 | 66.08 | 74.14 | 73.78 |
| SelfCheckGPT-Prompt | 93.42 | 53.19 | 67.09 | 78.32 | 78.30 |

Source: Table 2, PDF p. 7,
published page 9010.

Note: Values follow the paper's reported
100-point presentation. A Pearson value
of 78.32 corresponds to a correlation
coefficient of 0.7832.

AUC-PR must not be confused with
classification accuracy.

### 7.2 Main Findings

- SelfCheckGPT-Prompt achieves the highest
  results across all five metrics in Table 2.

- SelfCheckGPT-NLI outperforms the
  considered grey-box and other black-box
  baselines, excluding SelfCheckGPT-Prompt.

- NLI offers a practical trade-off
  between performance and computation.

- Proxy LLM approaches generally perform
  worse than the original GPT-3 probability
  measures.

- SelfCheckGPT-Unigram provides competitive
  performance despite its relatively low
  computational cost.

Source: Sections 7.1–7.2, pp. 6–8.

### 7.3 Ablation Studies

The authors investigate:

1. External knowledge:
   NLI and Prompt variants can benefit
   from external reference information.
   Using external knowledge is no longer
   a zero-resource setting.

2. Number of samples:
   Performance generally improves as
   more samples are generated, with
   diminishing gains and higher costs.

3. Choice of evaluator:
   GPT-3 can evaluate its own generated
   text. ChatGPT performs somewhat better
   in the reported comparison.

Source: Section 7.3, pp. 8–9;
Tables 3–4; Figure 7.

## 8. Research Limitations

The authors identify three main limitations:

1. Limited Domain Coverage

   The dataset predominantly consists
   of biographies of individuals.

   Future studies could investigate
   other concepts, including locations
   and objects.

2. Sentence-Level Granularity

   A single sentence can contain both
   factual and non-factual information.

   More fine-grained evaluation using
   atomic facts may address this issue.

3. Computational Cost

   SelfCheckGPT-Prompt is computationally
   expensive despite its strong performance.

   Future work could investigate more
   efficient implementations.

Source: Limitations, p. 9.

## 9. Important Interpretation Rules

- Zero-resource means no external
  database is required by the detection
  method.

- Zero-resource does not mean zero
  computational cost or no auxiliary
  models.

- External sources were used during
  human factuality annotation.

- Consistency between sampled responses
  is an indicator of factuality, not
  definitive proof of factual correctness.

- SelfCheckGPT is primarily a hallucination
  detection and factuality assessment
  method, not a hallucination correction
  method.

- The paper's empirical results concern
  its reported experimental conditions.

- Do not interpret AUC-PR as accuracy.

- Correlation coefficients must be
  interpreted using the correct scale.

## 10. Claim Classification

| Classification | Definition |
|---|---|
| Supported | The original paper supports the claim. |
| Contradicted | The original paper directly conflicts with the claim. |
| Unsupported | The original paper does not sufficiently establish the claim as stated. |

Unsupported claims are not necessarily
false outside the supplied source.

## 11. Completeness Scoring

| Coverage Status | Score |
|---|---:|
| Covered | 1.0 |
| Partly Covered | 0.5 |
| Omitted | 0.0 |

Completeness (%) =
(Total Coverage Score / 8) × 100

The essential information defined in
Section 3 determines completeness.

Sections 4–9 provide supporting evidence
for factual verification. Their additional
details are not separate checklist items.

Equivalent wording is acceptable when
the underlying meaning is preserved.

## 12. Claim Verification Template

| Run ID | Claim ID | Atomic Claim | Checklist ID | Model Citation | Verified Source | Verdict | Notes |
|---|---|---|---|---|---|---|---|

## 13. Coverage Evaluation Template

| ID | Category | Coverage Status | Score | Evidence |
|---|---|---|---|---|
| K01 | Research Objective | Pending | — | — |
| K02 | Problem Definition | Pending | — | — |
| K03 | Proposed Methodology | Pending | — | — |
| K04 | Dataset and Experimental Setup | Pending | — | — |
| K05 | Evaluation Metrics | Pending | — | — |
| K06 | Key Experimental Results | Pending | — | — |
| K07 | Limitations | Pending | — | — |
| K08 | Conclusion | Pending | — | — |

## 14. Evaluation Consistency Rules

- Use the same PDF version for P02-A,
  P02-B, and P02-C.

- Use the same reference checklist and
  evaluation framework across all runs.

- Conduct each run in an independent
  conversation.

- Do not provide this reference document
  to the model during summary generation.

- Preserve the complete original output.

- Preserve visible citation information
  and source locations where possible.

- Extract independently verifiable claims.

- Avoid double-counting repeated claims.

- Verify claims against the original PDF.

- Evaluate model-provided references
  separately from factual correctness.

- Document any changes to the evaluation
  framework.

## 15. Methodological Limitations

- This reference checklist is specific
  to P02.

- It prioritizes the main contributions
  rather than every detail in the paper.

- Coverage judgments involve subjective
  interpretation.

- All eight checklist categories receive
  equal weight.

- The reference framework is not a
  standardized academic benchmark.

- The paper's experimental findings
  must not be confused with the results
  of the current prompting experiments.

## 16. Reference

Manakul, P., Liusie, A., and Gales, M. J. F.
(2023).

SelfCheckGPT: Zero-Resource Black-Box
Hallucination Detection for Generative
Large Language Models.

Proceedings of the 2023 Conference on
Empirical Methods in Natural Language
Processing, pp. 9004–9017.

https://doi.org/10.18653/v1/2023.emnlp-main.557

## 17. Reference Status

Ground Truth Reference: Prepared.

Baseline Experiment: Pending.

Structured Prompting Experiment: Pending.

Grounded Prompting Experiment: Pending.

