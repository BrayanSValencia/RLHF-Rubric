# Table of Contents

- [Evaluation Rubric](#evaluation-rubric)
- [Task](#task)
- [Annotation Workflow](#annotation-workflow)
- [Scoring Dimensions](#scoring-dimensions)
  - [1. Factual Consistency](#1-factual-consistency)
  - [2. Coverage](#2-coverage)
  - [3. Conciseness](#3-conciseness)
  - [4. Clarity / Readability](#4-clarity--readability)
  - [5. Instruction Adherence](#5-instruction-adherence)
- [Inter-Rater Reliability (Krippendorff’s Alpha)](#inter-rater-reliability-krippendorffs-alpha)
- [Example 1](#example-1)
- [Example 2](#example-2)
- [Reliability Example (Coverage Dimension)](#reliability-example-coverage-dimension)
- [Interpretation](#interpretation)

---

# Evaluation Rubric

## Task

Evaluate a **generated summary** relative to the **source text and prompt instructions**.

Score the summary across **five dimensions (1–5 scale)** and provide **brief justifications**.

---

# Annotation Workflow

1. Read the source text  
2. Read the summary  
3. Score **Factual Consistency**

If score ≤ 2 → **HALLUCINATION FAILURE**  
Continue to step 8.

Otherwise continue:

4. Score Coverage  
5. Score Conciseness  
6. Score Clarity / Readability  
7. Score Instruction adherence  
8. Write a short justification  

**Target evaluation time:** ~60–120 seconds per summary.

---

# Scoring Dimensions

## 1. Factual Consistency

Are all claims supported by the source text?

| Score | Description |
|---|---|
| **5** | The source supports every claim in the summary. |
| **4** | Mostly accurate with minor ambiguity. |
| **3** | One noticeable factual error. |
| **2** | Multiple factual errors. |
| **1** | Largely incorrect or hallucinatory. |

⚠ If score ≤2 → stop evaluation.

---

## 2. Coverage

Does the summary include the most important information from the source?

| Score | Description |
|---|---|
| **5** | Includes all key information. |
| **4** | Missing one minor point. |
| **3** | Missing some important information. |
| **2** | Missing several important points. |
| **1** | Misses most key information. |

---

## 3. Conciseness

| Score | Description |
|---|---|
| **5** | Efficient compression, no redundancy |
| **4** | Minor redundancy |
| **3** | Some repetition |
| **2** | Significant unnecessary detail |
| **1** | Excessively verbose |

---

## 4. Clarity / Readability

| Score | Description |
|---|---|
| **5** | Clear and well structured |
| **4** | Mostly clear |
| **3** | Some awkward phrasing |
| **2** | Hard to follow |
| **1** | Incoherent |

---

## 5. Instruction Adherence

| Score | Description |
|---|---|
| **5** | Fully follows instructions |
| **4** | Minor deviation |
| **3** | Partial adherence |
| **2** | Major violations |
| **1** | Ignores instructions |

---

# Inter-Rater Reliability (Krippendorff’s Alpha)

Agreement between annotators is measured using:

![alpha](https://latex.codecogs.com/png.image?\alpha=1-\frac{D_o}{D_e})

Where:

- ![Do](https://latex.codecogs.com/png.image?D_o) = observed disagreement  
- ![De](https://latex.codecogs.com/png.image?D_e) = expected disagreement

Expected disagreement is calculated from the **distribution of all scores**.

---

### Observed Disagreement

![formula](https://latex.codecogs.com/png.image?D_o=\frac{1}{N}\sum_c\sum_kn_{ck}d_{ck})

Where

- ![N](https://latex.codecogs.com/png.image?N) = number of annotations  
- ![nck](https://latex.codecogs.com/png.image?n_{ck}) = number of ratings  
- ![dck](https://latex.codecogs.com/png.image?d_{ck}) = disagreement distance

For ordinal scales:

![distance](https://latex.codecogs.com/png.image?d_{ij}=(i-j)^2)

---

### Expected Disagreement

![expected](https://latex.codecogs.com/png.image?D_e=\sum_i\sum_jp_ip_jd_{ij})

Where

![pi](https://latex.codecogs.com/png.image?p_i)

is the probability of score *i*.

---


