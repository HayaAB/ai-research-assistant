
# Baseline Prompting

## Prompt ID

A01

## Prompting Strategy

Basic Prompting

## Objective

Establish a reference performance level using
a minimal summarization instruction.

## Prompt

> Summarize the attached research paper.

## Input

One research paper in PDF format.

## Expected Output

A general summary of the attached research paper.

No explicit structure, citation requirements,
or verification instructions are provided.

## Experimental Runs

| Run ID | Paper | Prompt ID |
|--------|-------|-----------|
| P01-A | Hallucination Survey | A01 |
| P02-A | SelfCheckGPT | A01 |
| P03-A | Chain-of-Verification | A01 |

## Design Rationale

The prompt intentionally provides minimal instructions
to establish a baseline for comparison with structured
and source-grounded prompting strategies.
