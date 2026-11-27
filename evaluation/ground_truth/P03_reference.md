# P03 — Ground Truth Reference

## 1. Paper Metadata

| Field | Value |
|---|---|
| Paper ID | P03 |
| Title | Chain-of-Verification Reduces Hallucination in Large Language Models |
| Authors | Shehzaad Dhuliawala, Mojtaba Komeili, Jing Xu, Roberta Raileanu, Xian Li, Asli Celikyilmaz, Jason Weston |
| Affiliations | Meta AI, ETH Zürich |
| Publication | Findings of ACL 2024 |
| Year | 2024 |
| Paper Type | Experimental Research |
| Printed Pages | 3563–3578 |
| PDF Pages | 16 |
| DOI | 10.18653/v1/2024.findings-acl.212 |
| Research Focus | Hallucination Mitigation |

## 2. Source Identification

- Local Filename: P03_Chain_of_Verification.pdf
- Publication Version: Findings of ACL 2024
- Publication URL: https://aclanthology.org/2024.findings-acl.212/
- DOI: https://doi.org/10.18653/v1/2024.findings-acl.212

PDF page numbers refer to one-based file positions.

PDF page 1 corresponds to printed page 3563.

The same PDF version must be used in all
P03 prompting experiments.

## 3. Reference Objective

This document establishes a source-grounded
reference checklist for evaluating AI-generated
research summaries of P03.

The reference applies to:

- P03-A: Basic Prompting
- P03-B: Structured Prompting
- P03-C: Grounded Prompting

The checklist is prepared before executing
the P03 baseline experiment.

## 4. Detailed Reference Checklist

### K01 — Research Objective

Expected information:

- Introduce Chain-of-Verification (CoVe) as
  a method for reducing hallucinations in LLMs.
- Investigate whether language models can
  deliberate on and correct their own responses.
- Evaluate whether hallucinated content can
  be reduced while preserving correct content.

Source:

- Abstract, PDF page 1.
- Section 1, PDF page 1.
- Section 4.3, PDF page 6.

### K02 — Problem Definition

Expected information:

- LLMs can generate plausible but factually
  incorrect information.
- Increasing model size does not completely
  resolve hallucinations.
- Rare facts are particularly challenging.
- Exposure bias can exacerbate hallucinations
  in long-form generation.
- Conditioning verification on an incorrect
  baseline response may lead to repetition
  of the original hallucination.

Source:

- Section 1, PDF page 1.
- Section 3.3, PDF page 4.

### K03 — Proposed Methodology

CoVe consists of four core steps:

1. Generate Baseline Response.
2. Plan Verifications.
3. Execute Verifications.
4. Generate Final Verified Response.

The model generates verification questions
based on the original query and baseline
response, answers those questions, and
revises its response using the verification
results.

Verification execution variants:

| Variant | Description |
|---|---|
| Joint | Verification planning and execution occur within one prompt. |
| 2-Step | Planning and execution use separate prompts, with the baseline response excluded from the verification-answering context. |
| Factored | Verification questions are answered independently using separate prompts. |
| Factor+Revise | Adds explicit cross-checking between verification answers and the original response. |

The evaluated CoVe method relies on the
same base LLM rather than external tools
during verification.

Source:

- Section 3, PDF pages 2–4.
- Sections 3.1–3.4, PDF pages 3–4.
- Figure 1, PDF page 3.

### K04 — Dataset and Experimental Setup

| Benchmark | Task | Test Size |
|---|---|---:|
| Wikidata | List-based questions | 56 questions |
| Wiki-Category (QUEST) | List-based questions | 55 questions |
| MultiSpanQA | Closed-book question answering | 418 questions |
| Biography Generation | Long-form text generation | Benchmark from Min et al. (2023) |

Experimental settings:

- Main Base Model: Llama 65B.
- Decoding Strategy: Greedy Decoding.
- Main Baseline: Few-shot Prompting.
- CoVe uses the same Llama 65B base model.
- Additional comparisons include Llama 2
  70B Chat, zero-shot prompting, chain-of-thought
  prompting, and other relevant baselines.

Source:

- Section 4.1, PDF page 5.
- Section 4.2, PDF pages 5–6.

### K05 — Evaluation Metrics

| Metric | Application |
|---|---|
| Micro-averaged Precision | Wikidata and Wiki-Category |
| Average Positive Entities | List-based questions |
| Average Negative Entities | List-based questions |
| Precision | MultiSpanQA |
| Recall | MultiSpanQA |
| F1 Score | MultiSpanQA |
| FActScore | Biography generation |
| Average Number of Facts | Biography generation |

FActScore is computed using a retrieval-augmented
language model for factual evaluation.

This external evaluation mechanism must not
be confused with the CoVe verification process,
which does not explore external tool use.

Source:

- Section 4.1, PDF page 5.
- Tables 1–3, PDF pages 6–7.

### K06 — Key Experimental Results

Main Llama 65B results:

| Benchmark | Metric | Few-shot Baseline | Best CoVe | Variant |
|---|---|---:|---:|---|
| Wikidata | Precision | 0.17 | 0.36 | 2-Step |
| Wiki-Category | Precision | 0.12 | 0.22 | Factored |
| MultiSpanQA | F1 | 0.39 | 0.48 | Factored |
| Biographies | FActScore | 55.9 | 71.4 | Factor+Revise |

Additional findings:

- Wikidata average negative entities decreased
  from 2.95 to 0.68 using 2-Step CoVe.
- Wikidata average positive entities decreased
  from 0.59 to 0.38 under the same comparison.
- Biography FActScore improved from 63.7
  with factored CoVe to 71.4 with factor+revise.
- The average number of biography facts
  decreased from 16.6 to 12.3 when comparing
  the few-shot baseline with factor+revise.
- Factored verification improved performance
  compared with joint verification across
  the evaluated tasks.
- Open verification questions performed better
  than binary and rule-based verification
  questions in the factored Wiki-Category
  comparison.

Source:

- Section 4.3, PDF pages 6–8.
- Table 1, PDF page 6.
- Table 2, PDF page 6.
- Table 3, PDF page 7.
- Figure 2, PDF page 7.
- Table 4, PDF page 12.

### K07 — Limitations

Expected information:

- CoVe reduces hallucinations but does not
  eliminate them completely.
- The experiments focus on directly stated
  factual inaccuracies.
- Verification increases computational
  expense through additional generated tokens.
- Improvement is limited by the capabilities
  and knowledge of the underlying language model.

Source:

- Limitations, PDF page 9.

### K08 — Conclusion

Expected information:

- Self-verification can improve factual
  correctness in the evaluated tasks.
- Simpler verification questions can be
  answered more accurately than facts embedded
  in an original complex response.
- Independent verification helps reduce
  repetition of earlier hallucinations.
- External tools and retrieval augmentation
  are proposed as potential future extensions.

Source:

- Section 5, PDF page 8.

## 5. Completeness Evaluation Rubric

| Coverage Status | Score |
|---|---:|
| Covered | 1.0 |
| Partially Covered | 0.5 |
| Omitted | 0.0 |

All eight reference categories have equal weight.

Completeness = (Sum of Coverage Scores / 8) × 100

Covered:
The response correctly addresses the essential
information in the reference category.

Partially Covered:
The response addresses the category but omits
or misrepresents essential information.

Omitted:
The response does not meaningfully address
the category.

Equivalent terminology and numerical scales
are accepted when the meaning is preserved.

Additional supporting details do not constitute
separate completeness categories.

## 6. Evaluation Rules

- Use the same reference checklist for
  P03-A, P03-B, and P03-C.
- Preserve the original model outputs.
- Conduct experiments in independent conversations.
- Use the same source PDF across experiments.
- Evaluate independently verifiable atomic claims.
- Avoid double-counting repeated claims.
- Verify factual claims against the original paper.
- Distinguish supported, contradicted, and
  unsupported claims.
- Evaluate source references separately from
  factual correctness.
- Do not count evaluator-added citations
  as model-generated references.
- Distinguish research findings from explicitly
  labeled examples, opinions, and suggestions.
- Document any changes to the evaluation
  framework or claim denominator.
- Do not silently modify the reference checklist
  after observing experimental outputs.

## 7. Evaluation Limitations

- The checklist represents selected essential
  research information rather than every
  detail contained in the paper.
- All eight categories have equal weight.
- Completeness assessment involves evaluator
  judgment.
- The reference is AI-assisted and requires
  human review.
- The checklist is not a standardized
  external benchmark.
- Results apply only to the evaluated
  paper and experimental conditions.

## 8. Reference Status

- Reference Preparation: Complete
- Human Review: Pending
- Baseline Experiment: Pending
- Structured Prompting Experiment: Pending
- Grounded Prompting Experiment: Pending
