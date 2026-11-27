
# Evaluation Framework

## Objective

Evaluate the quality and reliability of AI-generated
research summaries across different prompting strategies.

The evaluation criteria are defined before conducting
the experiments to reduce evaluation bias.

## Claim Classification

Each independently verifiable factual claim will be
classified into one of the following categories:

- Supported: The claim is supported by the source paper.
- Contradicted: The claim conflicts with the source paper.
- Unsupported: The claim lacks sufficient evidence
  in the source paper.

Subjective statements and headings are excluded
from factual claim counts.

## Evaluation Metrics

### 1. Factual Accuracy

Accuracy (%) = Supported Claims /
Total Evaluated Claims * 100

### 2. Completeness

Completeness (%) = Covered Key Points /
Total Expected Key Points * 100

A paper-specific reference checklist will be
established before reviewing experimental outputs.

Only applicable and correctly covered key points
will be counted.

### 3. Organization

A five-point ordinal scale will be used:

1 - Disorganized
2 - Poorly organized
3 - Acceptable
4 - Well-structured
5 - Excellent organization

### 4. Verifiability

Verifiability (%) = Claims with Valid Source
References / Total Evaluated Claims * 100

References must be checked against the original
research paper.

### 5. Hallucination Rate

Hallucination Rate (%) =
(Contradicted Claims + Unsupported Claims) /
Total Evaluated Claims * 100

This is a source-grounded operational definition.
Unsupported claims are not necessarily false
outside the context of the source document.

Accuracy and hallucination rate are complementary
under this classification scheme.

## Evaluation Rules

- Evaluate all independently verifiable claims.
- Split compound claims into atomic claims.
- Avoid double-counting repeated claims.
- Verify claims against the original source.
- Record supporting pages or sections.
- Do not penalize unavailable or inapplicable information.
- Apply the same criteria across prompt variants.
- Preserve original AI-generated outputs.
- Report undefined metrics as N/A when the denominator
  is zero.

## Evaluation Limitations

- Manual evaluation may introduce subjectivity.
- The experiment uses a small sample of research papers.
- LLM outputs may vary between runs.
- Organization scores involve human judgment.
- The evaluation does not establish universal
  model performance.
