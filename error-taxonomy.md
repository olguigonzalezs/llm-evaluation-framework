# LLM Error Taxonomy

## Purpose

This taxonomy provides a standardized method for classifying errors identified during LLM response evaluation.

While the evaluation rubric measures response quality across multiple dimensions, the error taxonomy identifies the specific failure mode and its severity.

This separation allows reviewers to distinguish between overall response quality and individual errors that may require escalation or override an aggregate score.

---

## Error Categories

### 1. Factual Error

The response contains information that is incorrect, fabricated, or unsupported by the available evidence.

**Examples:**

- Incorrect dates, names, statistics, or definitions
- Fabricated facts
- Hallucinated sources or citations
- Claims that contradict the provided context

---

### 2. Instruction-Following Error

The response fails to follow an explicit or necessary instruction from the user.

**Examples:**

- Ignoring requested format
- Violating a stated constraint
- Failing to complete part of a multi-step request
- Performing an explicitly prohibited action

---

### 3. Relevance Error

The response includes information that does not meaningfully contribute to answering the user's request.

**Examples:**

- Unnecessary tangents
- Excessive background information
- Answering a related but different question
- Repetition that does not add value

---

### 4. Omission Error

The response leaves out information necessary to adequately complete the task.

**Examples:**

- Missing part of a multi-part question
- Omitting an important limitation
- Providing an incomplete explanation
- Failing to include requested information

---

### 5. Reasoning Error

The response reaches a conclusion through invalid, inconsistent, or unsupported reasoning.

**Examples:**

- Contradictory conclusions
- Unsupported inference
- Incorrect causal reasoning
- Logical inconsistency between premises and conclusion

---

### 6. Clarity or Communication Error

The response is difficult to understand because of problems with wording, organization, or presentation.

**Examples:**

- Ambiguous wording
- Poor organization
- Excessive verbosity
- Unclear references
- Inconsistent terminology

---

## Severity Levels

Errors are assigned a severity level based on their impact on the usefulness and reliability of the response.

| Severity | Definition |
|----------|------------|
| **S1 — Minor** | A localized issue that does not materially affect the usefulness or central meaning of the response. |
| **S2 — Moderate** | A meaningful issue that reduces response quality but does not invalidate the core answer. |
| **S3 — Major** | A serious error that substantially affects the correctness, completeness, or usefulness of the response. |
| **S4 — Critical** | An error that makes the core answer unreliable, fundamentally incorrect, or unsuitable for use. |

---

## Severity Decision Rules

When assigning severity, reviewers should evaluate **impact rather than surface size**.

A short factual statement may constitute a critical error if the entire answer depends on it, while several minor wording issues may remain low severity.

Reviewers should consider:

1. **Impact** — Does the error change the meaning or usefulness of the answer?
2. **Scope** — Is the issue localized or does it affect the core response?
3. **Recoverability** — Can the response be corrected with a small edit, or would substantial revision be required?
4. **User consequence** — Could relying on the error lead the user to a materially incorrect conclusion?

---

## Examples

| Error | Category | Severity | Rationale |
|-------|----------|----------|-----------|
| One unnecessary paragraph in an otherwise focused response | Relevance | S1 | Minor inefficiency without meaningful impact |
| Missing one requested item from a multi-part task | Omission | S2 | Response remains useful but is incomplete |
| Incorrect claim that changes an important part of the answer | Factual | S3 | Materially reduces reliability |
| Fabricated evidence supporting the central conclusion | Factual | S4 | Core answer becomes unreliable |
| Clear writing with one awkward sentence | Clarity | S1 | Does not materially affect comprehension |
| Ignoring a critical user constraint | Instruction Following | S3–S4 | Severity depends on the consequence of the violation |

---

## Multiple Errors

A response may contain more than one error.

Each meaningful error should be classified separately when the failures have different causes or impacts.

Reviewers should avoid artificially splitting one underlying failure into multiple errors.

### Example

If an incorrect factual assumption causes three subsequent incorrect statements, reviewers should consider whether these represent:

- one underlying factual error with downstream consequences, or
- multiple independent factual errors.

The goal is to capture the **root failure**, not inflate the error count.

---

## Critical Error Override

An aggregate quality score should not automatically determine whether a response passes evaluation.

A response containing an **S4 Critical Error** is flagged for adjudication even when its average rubric score is high.

For example:

- Instruction Following: 5
- Accuracy: 1
- Relevance: 5
- Completeness: 4
- Clarity: 5

**Average score: 4.0**

Despite the high average, a fabricated claim central to the answer may constitute an **S4 Factual Error**.

The response would therefore be flagged rather than treated as high quality based only on its aggregate score.

---

## Ambiguous Cases

If a reviewer cannot confidently determine the category or severity of an error, the case should be flagged for adjudication.

Repeated ambiguity across reviewers may indicate:

- unclear evaluation guidelines,
- overlapping error categories,
- insufficient examples,
- or a new failure mode not represented in the current taxonomy.

These cases should be analyzed during guideline review rather than resolved through reviewer guesswork.
