# P02-A — Results and Discussion

## 1. Experiment Overview

| Field | Value |
|---|---|
| Experiment ID | P02-A |
| Research Paper | SelfCheckGPT |
| Prompt ID | A01 |
| Prompting Strategy | Basic Prompting |
| Included Attempt | 02 |
| Project Level | Level 1 — Manual Prompting |

### Input Prompt

Summarize the attached research paper.

### Experiment Objective

Evaluate the quality of an AI-generated academic
research summary produced using a basic prompt
without explicit instructions regarding output
structure, citation requirements, or verification.

## 2. Evaluation Results

### Claim Verification

| Classification | Count |
|---|---:|
| Total Atomic Claims | 169 |
| Supported Claims | 169 |
| Unsupported Claims | 0 |
| Contradicted Claims | 0 |

### Evaluation Metrics

| Metric | Result |
|---|---:|
| Factual Accuracy | 100% |
| Completeness | 100% (Provisional) |
| Organization | 5/5 |
| Observable Verifiability | 12.43% |
| Operational Hallucination Rate | 0% |

## 3. Results Interpretation

### 3.1 Factual Accuracy

The baseline response achieved a factual accuracy
score of 100% according to the verified claim
register.

All 169 evaluated atomic claims were classified
as supported by the original research paper.

This suggests that basic prompting can produce
factually accurate research summaries under
the evaluated conditions.

However, the result does not establish that
basic prompting consistently produces accurate
outputs across different papers, models, or runs.

### 3.2 Completeness

The response provisionally covered all eight
essential research categories identified in
the reference checklist:

- Research objective.
- Problem definition.
- Proposed methodology.
- Dataset and experimental setup.
- Evaluation metrics.
- Key experimental results.
- Limitations.
- Conclusion.

The provisional completeness score was 100%.

This result remains subject to confirmation
against the saved reference checklist.

### 3.3 Organization

The response achieved an organization score
of 5/5 based on qualitative evaluation.

Despite the absence of explicit formatting
instructions, the model produced a logically
structured summary containing clear headings,
tables, mathematical explanations, and examples.

The response also distinguished research findings
from illustrative examples and additional analysis.

### 3.4 Observable Verifiability

Only 21 of the 169 evaluated claims contained
accurate and precise references to the paper
under the strict citation evaluation criteria.

Observable Verifiability = 12.43%

The remaining claims contained broad references,
repository references, partial references,
mislocated references, filename-only references,
or no visible source locator.

The result indicates that factual correctness
does not necessarily guarantee traceability.

### 3.5 Hallucination Rate

No evaluated claims were classified as unsupported
or contradicted in the verified claim register.

Operational Hallucination Rate = 0%

This finding applies only to the selected
response and evaluated claim set.

It does not establish that the model is
hallucination-free.

## 4. Accuracy–Verifiability Gap

Factual Accuracy = 100%

Observable Verifiability = 12.43%

Accuracy–Verifiability Gap:

100% - 12.43% = 87.57 percentage points

This substantial gap highlights the distinction
between factual correctness and the ability
to trace generated information to precise
supporting evidence.

The finding motivates further investigation
of explicit source-reference requirements
through grounded prompting.

## 5. Comparison with P01-A

| Metric | P01-A | P02-A |
|---|---:|---:|
| Total Claims | 190 | 169 |
| Supported Claims | 183 | 169 |
| Unsupported Claims | 7 | 0 |
| Contradicted Claims | 0 | 0 |
| Factual Accuracy | 96.32% | 100% |
| Completeness | 93.75% | 100% (Provisional) |
| Organization | 5/5 | 5/5 |
| Observable Verifiability | 22.63% | 12.43% |
| Hallucination Rate | 3.68% | 0% |

P02-A achieved higher factual accuracy and
provisional completeness than P01-A.

However, P02-A achieved lower observable
verifiability.

The difference in observable verifiability
was 10.20 percentage points.

These results are descriptive because both
experiments used the same prompting strategy
but different research papers.

They do not establish a causal effect of
prompting strategy.

## 6. Strengths

- High factual accuracy within the evaluated
  claim set.
- Comprehensive coverage of the essential
  research categories.
- Clear and logical information organization.
- Detailed explanation of the proposed methods.
- Accurate reporting of experimental results
  according to the verified claim register.
- Effective use of tables and mathematical
  explanations.
- Separation of research findings from
  additional explanatory analysis.

## 7. Weaknesses

- Low observable verifiability.
- Limited use of precise source references.
- Some broad, partial, and mislocated references.
- Dependence on additional source verification.
- Lengthy output relative to the minimal prompt.
- Potential difficulty auditing claims without
  precise source locations.

## 8. Research Hypotheses

| Hypothesis | Status |
|---|---|
| H1 — Structured prompting improves factual accuracy | Pending |
| H2 — Structured prompting improves completeness and organization | Pending |
| H3 — Explicit source references improve verifiability | Pending |

The hypotheses cannot be evaluated conclusively
until the structured and grounded prompting
experiments have been completed.

## 9. Potential Ceiling Effect

The baseline response achieved the maximum
possible factual accuracy and organization
scores under the selected evaluation framework.

This creates a potential ceiling effect when
comparing the baseline with subsequent prompting
strategies.

Structured prompting may not demonstrate an
increase in metrics that have already reached
their maximum values.

Nevertheless, improvements may still be observed
in citation verifiability and other aspects
of research output quality.

## 10. Evaluation Limitations

- Only one accepted response was evaluated.
- Attempt 01 was excluded due to potential
  context contamination.
- The independence and recorded conditions of
  Attempt 02 require confirmation.
- The evaluation includes 12 metadata claims
  and 157 research-related claims.
- Some evaluated claims are not statistically
  independent.
- The original 169-claim denominator was retained.
- Exclusion audit entry E03 remains documented.
- Completeness scoring remains provisional.
- Organization scoring involves evaluator judgment.
- Interactive citation metadata may have been
  lost when copying the original response.
- Repository contents were not independently
  verified.
- The evaluation was AI-assisted and requires
  human review.
- Results cannot be generalized to all research
  papers, LLMs, or prompting conditions.

## 11. Conclusion

The P02-A baseline experiment demonstrates
that basic prompting can produce a highly
accurate and well-organized academic research
summary under the evaluated conditions.

However, the relatively low observable
verifiability highlights an important limitation
of the generated output.

The experiment provides a baseline for comparing
structured prompting and grounded prompting
strategies in subsequent experiments.

Future experiments will investigate whether
explicit instructions improve research output
quality, completeness, factual reliability,
and source traceability.

## 12. Related Files

- [Experimental Design](../../research/experimental_design.md)
- [Baseline Prompt](../../prompts/baseline_prompts.md)
- [Raw Experiment Output](../../experiments/baseline/P02-A.md)
- [Excluded Attempt 01](../../experiments/failed_runs/P02-A_attempt01.md)
- [Ground Truth Reference](../ground_truth/P02_reference.md)
- [Claim Analysis and Verification](../claim_analysis/P02-A.md)
- [Evaluation Framework](../evaluation_framework.md)

## 13. Experiment Status

Results and Discussion: Complete

Evaluation Status: Provisionally Complete

Pending confirmation:

- Saved reference checklist.
- Experiment model and conditions.
- Human review of evaluation results.
