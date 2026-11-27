# P01 — Ground Truth Reference

## 1. Paper Information

- **Paper ID:** P01
- **Title:** A Survey on Hallucination in Large Language Models: Principles, Taxonomy, Challenges, and Open Questions
- **Authors:** Lei Huang et al.
- **Publication:** ACM Transactions on Information Systems
- **Volume:** 43
- **Issue:** 2
- **Article:** 42
- **Publication Date:** January 2025
- **Length:** 55 pages
- **Research Type:** Survey / Literature Review
- **DOI:** [10.1145/3703155](https://doi.org/10.1145/3703155)
- **Source Version:** ACM journal edition
- **Local Filename:** `P01_Hallucination_Survey.pdf`

### Page Numbering Convention

All page numbers refer to the 1-based positions in the original PDF. For example, PDF page 7 corresponds to the printed page label `42:7`.

The paper metadata was verified on PDF pages 1–2.

## 2. Purpose

This document provides a source-grounded reference for evaluating AI-generated research summaries across three prompting strategies:

- P01-A — Basic Prompting
- P01-B — Structured Prompting
- P01-C — Grounded Prompting

The reference checklist is based on the original research paper rather than AI-generated summaries.

It is designed to support consistent evaluation of factual accuracy, completeness, verifiability, and hallucinations.

## 3. Ground Truth Reference Checklist

| ID | Category | Expected Information | Source Location |
|---|---|---|---|
| K01 | Research Objective | The survey develops a taxonomy for open-ended LLM hallucinations and reviews their causes, detection methods, benchmarks, and mitigation strategies. It also examines the limitations of Retrieval-Augmented Generation (RAG) and identifies future research directions relevant to reliable Information Retrieval (IR). | Abstract, p. 1; Section 1, pp. 2–3; Figure 1, p. 4 |
| K02 | Problem Definition | LLMs can generate plausible content that contradicts or cannot be verified against real-world knowledge. They can also depart from instructions, supplied context, or their own reasoning. Convincing language makes these errors difficult to identify and undermines reliability in real-world IR systems. | Section 1, p. 2; Section 2.3, pp. 5–7 |
| K03 | Hallucination Taxonomy | Factuality hallucination includes factual contradiction (entity errors and relation errors) and factual fabrication (unverifiability and overclaim). Faithfulness hallucination includes instruction inconsistency, context inconsistency, and logical inconsistency. The intrinsic/extrinsic distinction is discussed as an earlier taxonomy used in natural language generation. | Section 2.3, pp. 5–6; Table 1, p. 6; Sections 2.3.1–2.3.2, pp. 6–7 |
| K04 | Main Causes | Hallucination causes are grouped into data, training, and inference. Data-related causes include misinformation, bias, knowledge boundaries, and inferior alignment data. Training-related causes arise during pre-training, SFT, and RLHF. Inference-related causes include imperfect decoding, overconfidence, the softmax bottleneck, and reasoning failures. | Section 3.1, pp. 8–10; Section 3.2, p. 11; Section 3.3, pp. 12–13 |
| K05 | Detection Methods | Factuality detection includes fact-checking and uncertainty estimation, including sampling-based consistency checks. Faithfulness detection includes fact-based, classifier-based, question-answering-based, uncertainty-based, and prompting-based evaluation. The survey also reviews hallucination evaluation and detection benchmarks. | Section 4.1.1, pp. 13–15; Figure 2, p. 14; Section 4.1.2, pp. 15–17; Figure 3, p. 15; Section 4.2, pp. 17–19; Table 4, p. 18 |
| K06 | Mitigation Methods | Data-related strategies include data filtering, model editing, and RAG. Training-related strategies address pre-training and misalignment. Inference-related strategies include factuality-enhanced and faithfulness-enhanced decoding, including approaches targeting context and logical consistency. | Section 5.1, pp. 20–22; Figure 4, p. 21; Section 5.2, pp. 23–24; Section 5.3, pp. 24–26 |
| K07 | Research Challenges | RAG systems can still hallucinate because retrieval can fail and generation can mishandle retrieved context. Future research directions include hallucinations in Large Vision-Language Models (LVLMs) and understanding LLM knowledge boundaries, including recognizing unanswerable questions. | Section 6, p. 26; Section 6.1, pp. 27–30; Section 6.2, pp. 30–33; Section 7.1, pp. 33–34; Section 7.2, p. 34 |
| K08 | Conclusion | Hallucination remains an ongoing problem despite progress in detection and mitigation. The authors call for continued investigation and position the survey as a resource for developing more robust IR systems and trustworthy AI. | Section 8, p. 34 |

## 4. Source Discrepancy

### Logical Inconsistency Example — K03

An inconsistency was identified within the original research paper.

- Table 1 (p. 6) illustrates logical inconsistency by presenting the incorrect result `x = 3` after dividing `2x = 8` by two.
- Section 2.3.2 (p. 7) describes `x = 4` as the inconsistent result, although `x = 4` is mathematically correct.

### Evaluation Rule

Evaluate logical inconsistency according to its conceptual definition.

If an AI-generated response discusses this example:

- Identify whether it refers to Table 1 or Section 2.3.2.
- Record the discrepancy in the evaluation notes.
- Distinguish errors originating from the source from errors introduced by the AI model.
- Do not automatically classify a faithful description of the source discrepancy as an AI-generated hallucination.

## 5. Claim Classification

Each independently verifiable claim must be assigned one of the following classifications:

| Classification | Definition |
|---|---|
| Supported | The original research paper provides sufficient evidence supporting the claim. |
| Contradicted | The claim conflicts with information presented in the original research paper. |
| Unsupported (Not established by P01) | The claim cannot be sufficiently established using the original research paper. |

An unsupported claim is not necessarily factually incorrect outside the scope of this paper.

## 6. Completeness Scoring

Each reference checklist item (K01–K08) will be evaluated using the following scoring system:

| Coverage Status | Score | Description |
|---|---:|---|
| Covered | 1.0 | The response adequately covers the expected core information. |
| Partly Covered | 0.5 | The response covers some expected information but omits important elements. |
| Omitted | 0.0 | The response does not address the expected information. |

### Completeness Formula

Completeness (%) = (Total Coverage Score / 8) × 100

The maximum possible coverage score is 8.

This scoring system is a project-specific evaluation rubric rather than a standardized academic benchmark.

Coverage and factual accuracy must be evaluated separately.

## 7. Manual Verification Procedure

- [ ] Save the exact input prompt and complete AI-generated response.
- [ ] Record the experiment ID, prompting strategy, model, date, and source version.
- [ ] Extract independently verifiable atomic claims.
- [ ] Split compound claims into individual claims where appropriate.
- [ ] Avoid counting repeated or equivalent claims more than once.
- [ ] Verify each claim against the original research paper.
- [ ] Record the supporting or conflicting section and page number.
- [ ] Classify each claim as Supported, Contradicted, or Unsupported.
- [ ] Verify any citations provided by the AI model.
- [ ] Record missing or incorrect citations separately from factual accuracy.
- [ ] Evaluate coverage of all eight reference checklist items.
- [ ] Calculate the evaluation metrics.
- [ ] Document observations and limitations.

## 8. Claim Verification Template

| Run ID | Claim ID | Atomic Claim | Checklist ID | Model Citation | Verified Source | Verdict | Notes |
|---|---|---|---|---|---|---|---|
| P01-A | C001 | Pending | Pending | Pending | Pending | Pending | Pending |

## 9. Coverage Evaluation Template

| Checklist ID | Category | Coverage Status | Score | Notes |
|---|---|---|---:|---|
| K01 | Research Objective | Pending | — | — |
| K02 | Problem Definition | Pending | — | — |
| K03 | Hallucination Taxonomy | Pending | — | — |
| K04 | Main Causes | Pending | — | — |
| K05 | Detection Methods | Pending | — | — |
| K06 | Mitigation Methods | Pending | — | — |
| K07 | Research Challenges | Pending | — | — |
| K08 | Conclusion | Pending | — | — |

## 10. Experimental Consistency Rules

To maintain consistency across prompting strategies:

- Use the same original PDF version.
- Use the same AI model whenever possible.
- Start a separate conversation for each experiment.
- Keep available tools and settings consistent.
- Record any differences in experimental conditions.
- Preserve the complete original AI-generated outputs.
- Do not provide this reference checklist to the AI model during summary generation.
- Apply the same reference checklist and evaluation rules to all P01 experiments.
- Accept equivalent wording when the underlying meaning is supported by the source.
- Document any changes to the evaluation criteria.

## 11. Methodological Limitations

- This reference checklist was finalized after the initial P01-A baseline response had already been generated.
- Prior exposure to the baseline output introduces a potential risk of evaluation bias.
- Manual claim classification and completeness scoring involve subjective judgment.
- The checklist focuses on the main contributions of the paper rather than every detail discussed in the survey.
- Unsupported claims are evaluated relative to the selected research paper, not all available scientific knowledge.
- The evaluation rubric is designed specifically for this exploratory project and is not a standardized hallucination benchmark.

The reference checklist must remain consistent across subsequent P01 prompting experiments. Any necessary revisions must be documented and applied consistently to all conditions.

## 12. Reference

Huang, L., et al. (2025). A Survey on Hallucination in Large Language Models: Principles, Taxonomy, Challenges, and Open Questions. *ACM Transactions on Information Systems*, 43(2), Article 42.

https://doi.org/10.1145/3703155
