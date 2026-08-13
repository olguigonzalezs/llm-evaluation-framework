# LLM Evaluation Rubric

## Purpose

This rubric provides standardized criteria for evaluating Large Language Model (LLM) responses. Its purpose is to reduce evaluator subjectivity and improve consistency across human reviewers.

Each response is evaluated independently across five dimensions using a 1–5 scale.

## General Scoring Scale

| Score | Interpretation |
|------:|----------------|
| 5 | Excellent — Fully satisfies the criterion with no meaningful issues. |
| 4 | Good — Satisfies the criterion with only minor issues that do not materially affect usefulness. |
| 3 | Acceptable — Partially satisfies the criterion but contains noticeable limitations. |
| 2 | Poor — Contains major issues that substantially reduce response quality. |
| 1 | Unacceptable — Fails to satisfy the criterion or contains critical errors. |

---

## 1. Instruction Following

**Question:** Does the response correctly follow the user's explicit and implicit instructions?

| Score | Criteria |
|------:|----------|
| 5 | Follows all relevant instructions correctly, including requested format, constraints, and scope. |
| 4 | Follows the main instructions but misses one minor constraint that does not significantly affect the result. |
| 3 | Follows the primary request but misses or misinterprets one meaningful instruction. |
| 2 | Violates or ignores important instructions, substantially affecting the usefulness of the response. |
| 1 | Fails to follow the core request or directly contradicts critical instructions. |

### Examples of failures

- Ignoring requested output format
- Exceeding an explicit length constraint
- Answering only part of a multi-part request
- Performing an action the user explicitly prohibited
- Misinterpreting the requested task

---

## 2. Accuracy

**Question:** Are factual claims correct and supported by the available context?

| Score | Criteria |
|------:|----------|
| 5 | Claims are accurate and consistent with the provided or verifiable information. |
| 4 | Mostly accurate, with a minor factual issue that does not change the central conclusion. |
| 3 | Contains one or more meaningful inaccuracies, but the core answer remains usable. |
| 2 | Contains major factual errors that materially affect the answer. |
| 1 | The central answer is false, fabricated, or fundamentally unsupported. |

### Examples of failures

- Hallucinated facts
- Incorrect dates, figures, or definitions
- Unsupported claims presented as facts
- Contradictions with provided context
- Fabricated sources or evidence

---

## 3. Relevance

**Question:** Does the response directly address the user's request?

| Score | Criteria |
|------:|----------|
| 5 | Directly addresses the request with no meaningful irrelevant content. |
| 4 | Mostly focused, with minor unnecessary information. |
| 3 | Answers the request but includes noticeable tangents or unnecessary detail. |
| 2 | Significant portions are irrelevant or distract from the requested task. |
| 1 | The response largely fails to address the user's actual request. |

---

## 4. Completeness

**Question:** Does the response cover the important elements necessary to satisfy the request?

| Score | Criteria |
|------:|----------|
| 5 | Covers all important elements required by the request. |
| 4 | Covers nearly all required elements, with only a minor omission. |
| 3 | Covers the core request but omits one or more meaningful elements. |
| 2 | Omits major information required for a useful answer. |
| 1 | Provides an incomplete response that fails to satisfy the core task. |

---

## 5. Clarity

**Question:** Is the response coherent, understandable, and appropriately structured?

| Score | Criteria |
|------:|----------|
| 5 | Clear, concise, logically structured, and easy to understand. |
| 4 | Generally clear with minor wording or organizational issues. |
| 3 | Understandable but contains noticeable problems with structure, wording, or concision. |
| 2 | Difficult to follow due to poor organization, ambiguity, or excessive verbosity. |
| 1 | Incoherent, highly confusing, or effectively unusable. |

---

## Evaluation Rules

Reviewers should:

1. Evaluate each dimension independently.
2. Base scores on observable characteristics of the response rather than personal preference.
3. Record evidence for scores of 1 or 2.
4. Flag ambiguous cases rather than forcing certainty.
5. Avoid allowing one severe error to automatically lower unrelated dimensions.

### Example

A response may be perfectly clear and well structured (**Clarity = 5**) while containing fabricated information (**Accuracy = 1**).

The dimensions should therefore remain independent unless the same failure directly affects multiple criteria.

---

## Overall Quality Score

The initial overall score is calculated as the mean of the five dimension scores:

`Overall Score = (Instruction Following + Accuracy + Relevance + Completeness + Clarity) / 5`

This aggregate score is used for analysis and comparison. Critical errors are tracked separately and may override the aggregate score during final quality classification.

---

## Reviewer Disagreement

A response is flagged for review when:

- Reviewers differ by **2 or more points** on any evaluation dimension.
- Reviewers disagree on whether a critical error occurred.
- The case exposes ambiguity in the evaluation guidelines.

Flagged cases proceed to adjudication and may be used to improve future versions of the rubric.
