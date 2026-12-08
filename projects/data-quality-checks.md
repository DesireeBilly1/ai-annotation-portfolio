# Data Quality Checks and Error Detection

**Project type:** Self-directed practice demonstration  
**Task:** Review a small set of sample annotations for completeness, consistency, and guideline compliance.  
**Data:** Original illustrative examples created for this portfolio.

## Objective

Demonstrate a repeatable quality-checking approach for structured text annotation. The exercise focuses on identifying missing values, inconsistent labels, and decisions that require clarification.

## Sample annotation set

| ID | Text | Submitted label | QA finding | Suggested action |
|---|---|---|---|---|
| DQ-001 | “The support team solved my issue quickly.” | Positive | Consistent with the text | Accept |
| DQ-002 | “My order has not arrived, and nobody has replied.” | Positive | Label conflicts with expressed dissatisfaction | Correct to Negative |
| DQ-003 | “The meeting starts at 2 p.m.” | Neutral | Consistent with the text | Accept |
| DQ-004 | “The item is beautiful, but it arrived damaged.” | Positive | Mixed sentiment is not represented by a simple positive label | Flag for policy review or apply the project's mixed-label rule |
| DQ-005 | “I received the replacement today.” | [blank] | Required label is missing | Return for completion |

## Quality checks applied

1. **Completeness:** Confirm every required field has a value.
2. **Label validity:** Check that labels belong to the approved label set.
3. **Semantic consistency:** Compare each label with the meaning of its text.
4. **Ambiguity handling:** Flag mixed or unclear cases instead of guessing.
5. **Guideline consistency:** Apply the same decision rules across all examples.
6. **Traceability:** Record the issue and the reason for any proposed correction.

## Findings

- DQ-002 contains a clear label-to-text mismatch.
- DQ-004 requires a defined policy for mixed sentiment; the reviewer should not invent a rule.
- DQ-005 is incomplete because its label is missing.

## QA decision principles

A quality reviewer should distinguish between a definite error and an example that needs clarification. Clear errors can be corrected according to the documented guideline. Ambiguous cases should be flagged for adjudication or clarification.

## Project status

Completed as a self-directed practice exercise using original illustrative data. This is not paid client work and does not represent production annotation.
