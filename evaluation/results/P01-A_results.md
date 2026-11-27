# P01-A — Results and Discussion

## 1. Experiment Overview

| Field | Value |
|---|---|
| Experiment ID | P01-A |
| Paper ID | P01 |
| Prompt ID | A01 |
| Prompting Strategy | Basic Prompting |
| Evaluation Method | Source-grounded evaluation |

### Input Prompt

> Summarize the attached research paper.

The experiment investigates the performance of
a minimal prompt when summarizing an academic
research paper without explicit instructions
regarding structure, completeness, or citations.

## 2. Results

### 2.1 Final Evaluation Metrics

| Metric | Result |
|---|---:|
| Factual Accuracy | 96.32% |
| Completeness | 93.75% |
| Organization | 5/5 |
| Observable Verifiability | 22.63% |
| Hallucination Rate | 3.68% |

### 2.2 Claim Verification Results

| Classification | Count | Percentage |
|---|---:|---:|
| Supported | 183 | 96.32% |
| Unsupported | 7 | 3.68% |
| Contradicted | 0 | 0.00% |
| Total | 190 | 100.00% |

### 2.3 Completeness Results

| Coverage Status | Count |
|---|---:|
| Fully Covered | 7 |
| Partly Covered | 1 |
| Omitted | 0 |
| Total | 8 |

Total coverage score: 7.5/8.

Completeness: 93.75%.

### 2.4 Organization Results

The response received an organization score
of 5/5 under the project-specific rubric.

It contained fifteen numbered sections,
structured headings, tables, classifications,
and a short academic summary.

## 3. Discussion

### 3.1 Strong Baseline Performance

The baseline response achieved high source
support and completeness despite the absence
of detailed prompting instructions.

This demonstrates that the model was capable
of generating a comprehensive and logically
organized research summary in this particular
experimental setting.

However, this result does not establish the
superiority of basic prompting over other
prompting strategies.

### 3.2 Accuracy and Verifiability

Factual accuracy reached 96.32%, while
observable verifiability reached 22.63%.

The difference between these metrics was
73.69 percentage points.

This finding illustrates that source-supported
information does not necessarily include
precise and traceable source references.

In academic research, traceability is important
because readers must be able to independently
inspect the evidence supporting a claim.

The observable verifiability score must be
interpreted cautiously because interactive
citation metadata may have been lost during
response preservation.

### 3.3 Nature of Unsupported Claims

Seven claims were classified as unsupported,
while no directly contradicted claims were
identified.

The unsupported claims involved patterns
such as:

- Overgeneralization.
- Unsupported causal relationships.
- Unsupported attribution of research goals.
- Inferences extending beyond source evidence.

| Claim ID | Error Pattern |
|---|---|
| C033 | Overgeneralization |
| C059 | Unsupported causal relationship |
| C060 | Unsupported causal relationship |
| C128 | Unsupported attribution |
| C136 | Overgeneralization |
| C164 | Unsupported attribution |
| C175 | Overextended inference |

These findings suggest that source-grounding
failures can occur through subtle changes in
meaning rather than entirely fabricated facts.

Unsupported claims are not necessarily false
outside the supplied research paper.

### 3.4 Completeness and Information Coverage

The baseline response addressed all eight
major categories in the reference checklist.

Seven categories were fully covered and one
category was partially covered.

The earlier intrinsic/extrinsic hallucination
distinction was not represented in the
extracted claims.

This omission motivates further investigation
into whether structured prompting can improve
coverage of predefined research elements.

### 3.5 Output Organization and Control

The model independently produced a detailed
and well-organized response without explicit
formatting requirements.

Although the observed organization was strong,
basic prompting does not explicitly constrain
the structure of the generated output.

Whether structured prompting improves output
consistency remains to be investigated across
subsequent experiments.

## 4. Hypotheses Status

| Hypothesis | Status |
|---|---|
| H1: Structured prompting improves factual accuracy. | Pending |
| H2: Structured prompting improves completeness and organization. | Pending |
| H3: Explicit source-reference requirements improve verifiability. | Pending |

The current experiment establishes baseline
performance only.

No hypothesis can be accepted or rejected
until the corresponding comparative
experiments have been conducted.

## 5. Strengths

- High source-supported claim percentage.
- Broad coverage of essential research topics.
- Clear and logical organization.
- No directly contradicted claims identified.
- Effective use of headings and tables.
- Separation of research findings from
  model-generated critical assessment.

## 6. Weaknesses

- Limited observable citation traceability.
- Seven unsupported claims.
- Partial coverage of one reference category.
- No explicit control over output structure.
- Potential inconsistency across repeated runs.

## 7. Methodological Limitations

- The experiment represents one response
  to one research paper.

- No repeated trials have been conducted.

- The evaluation relies on a manually
  reviewed claim-verification ledger.

- Some extracted claims are related or
  structurally dependent.

- The original 190-claim denominator
  was retained for transparency.

- The reference checklist was finalized
  after the baseline response was generated,
  introducing a potential evaluation bias.

- Organization and completeness scores
  involve subjective judgment.

- Citation metadata may have been lost
  during response preservation.

- The hallucination rate is an operational,
  project-specific measure of unsupported
  and contradicted claims.

- The results cannot be generalized to all
  LLMs, research papers, or prompting tasks.

## 8. Conclusion

The P01-A experiment demonstrates that basic
prompting can produce a comprehensive and
well-organized academic research summary with
a high proportion of source-supported claims.

Nevertheless, unsupported inferences and
limited observable citation traceability
highlight the importance of evaluating
AI-generated research outputs.

The results establish a baseline for
investigating whether structured prompting
and explicit source-reference requirements
can improve research-summary reliability
and verifiability.

Further comparative experiments are required
before conclusions about prompting-strategy
effectiveness can be drawn.

## 9. Supporting Documentation

- [Baseline experiment](../../experiments/baseline/P01-A.md)
- [Ground truth reference](../ground_truth/P01_reference.md)
- [Claim analysis and evaluation](../claim_analysis/P01-A.md)
- [Evaluation framework](../evaluation_framework.md)
- [Experimental design](../../research/experimental_design.md)

## 10. Experiment Status

P01-A evaluation: Complete.

Comparative evaluation: Pending.
