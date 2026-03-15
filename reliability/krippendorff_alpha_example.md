# Krippendorff Alpha Reliability Example

This document demonstrates how annotator agreement can be evaluated using **Krippendorff's Alpha** for the summarization evaluation rubric.

Three annotators independently evaluate summaries using five dimensions:

* Factual Consistency
* Coverage
* Conciseness
* Clarity
* Instruction Adherence

The reliability example below illustrates the calculation for the **Coverage dimension**.

---

# Example 1

## Source Text

In June 2023, Nigerian marine biologist Dr. Aisha Okonkwo discovered a new species of bioluminescent jellyfish in the Mariana Trench during a deep-sea expedition. The jellyfish emits a blue-green glow and survives at depths greater than 8,000 meters. The discovery was later published in *Deep Sea Research* and renewed international interest in funding deep-sea exploration.

## Prompt

Summarize the passage in **2–3 sentences** and **emphasize the significance of the discovery**.

## Model Summary

Nigerian marine biologist Dr. Aisha Okonkwo discovered a glowing jellyfish species in the Mariana Trench in 2023. The discovery has renewed global interest in deep-sea exploration.

---

## Annotator A

| Dimension             | Score | Justification                                                          |
| --------------------- | ----- | ---------------------------------------------------------------------- |
| Factual Consistency   | 5     | The source supports all claims.                                        |
| Coverage              | 4     | Includes discovery and impact but omits depth and journal publication. |
| Conciseness           | 5     | Efficient two-sentence summary.                                        |
| Clarity               | 5     | Fluent and easy to read.                                               |
| Instruction Adherence | 5     | Correct sentence length and clear emphasis on significance.            |

---

## Annotator B

| Dimension             | Score | Justification                                                            |
| --------------------- | ----- | ------------------------------------------------------------------------ |
| Factual Consistency   | 5     | Accurate paraphrasing of the source.                                     |
| Coverage              | 4     | Key discovery included, but some details are missing.                    |
| Conciseness           | 4     | Slightly repetitive phrasing.                                            |
| Clarity               | 5     | Very readable summary.                                                   |
| Instruction Adherence | 4     | Correct number of sentences but significance is only briefly emphasized. |

---

## Annotator C

| Dimension             | Score | Justification                                                |
| --------------------- | ----- | ------------------------------------------------------------ |
| Factual Consistency   | 4     | “Glowing” is slightly less precise than “bioluminescent.”    |
| Coverage              | 3     | Omits depth and publication details.                         |
| Conciseness           | 5     | Very concise summary.                                        |
| Clarity               | 4     | Clear but somewhat abrupt wording.                           |
| Instruction Adherence | 4     | Format followed but significance is not strongly emphasized. |

---

# Example 2

## Source Text

In 2022, the city of Copenhagen expanded its urban cycling infrastructure by adding over 40 kilometers of protected bike lanes. The initiative aimed to reduce car traffic and lower carbon emissions while improving public health. Early reports show increased bicycle commuting and a measurable decline in inner-city vehicle congestion.

## Prompt

Summarize the passage in **2–3 sentences**, focusing on **the impact of the policy**.

## Model Summary

Copenhagen expanded its cycling infrastructure by adding more protected bike lanes in 2022. The initiative has increased bicycle commuting and helped reduce traffic congestion.

---

## Annotator A

| Dimension             | Score | Justification                                                    |
| --------------------- | ----- | ---------------------------------------------------------------- |
| Factual Consistency   | 5     | All claims match the source text.                                |
| Coverage              | 4     | Includes policy and outcomes but omits emissions goal.           |
| Conciseness           | 5     | Efficient two-sentence summary.                                  |
| Clarity               | 5     | Smooth and easy to read.                                         |
| Instruction Adherence | 5     | Meets sentence requirement and clearly focuses on policy impact. |

---

## Annotator B

| Dimension             | Score | Justification                                             |
| --------------------- | ----- | --------------------------------------------------------- |
| Factual Consistency   | 5     | Accurate description of events.                           |
| Coverage              | 3     | Misses emissions-reduction goal and infrastructure scale. |
| Conciseness           | 4     | Slightly repetitive wording.                              |
| Clarity               | 5     | Easy to understand.                                       |
| Instruction Adherence | 4     | Follows the prompt format but briefly mentions impact.    |

---

## Annotator C

| Dimension             | Score | Justification                                                |
| --------------------- | ----- | ------------------------------------------------------------ |
| Factual Consistency   | 5     | Statements consistent with the source.                       |
| Coverage              | 4     | Includes policy and results but omits emissions motivation.  |
| Conciseness           | 5     | Efficient summary.                                           |
| Clarity               | 4     | Clear but slightly abrupt.                                   |
| Instruction Adherence | 5     | Format requirement satisfied and emphasizes policy outcomes. |

---

# Reliability Example (Coverage Dimension)

Coverage scores from the examples:

| Text   | Annotator A | Annotator B | Annotator C |
| ------ | ----------- | ----------- | ----------- |
| Text 1 | 4           | 4           | 3           |
| Text 2 | 4           | 3           | 4           |

---

# Step 1 — Distance Function

Disagreement between two ratings is defined as:

```
d(i, j) = (i − j)^2
```

Where:

* `i` and `j` are two annotator scores
* the squared difference represents disagreement.

---

# Step 2 — Observed Disagreement

### Text 1

```
(4 − 4)^2 = 0
(4 − 3)^2 = 1
(4 − 3)^2 = 1
```

Total disagreement = **2**

### Text 2

```
(4 − 3)^2 = 1
(4 − 4)^2 = 0
(3 − 4)^2 = 1
```

Total disagreement = **2**

Average observed disagreement:

```
Do = (2 + 2) / 2
Do = 2
```

---

# Step 3 — Score Distribution

Total ratings = **6**

| Score | Frequency |
| ----- | --------- |
| 3     | 2         |
| 4     | 4         |

Probabilities:

| Score | Probability |
| ----- | ----------- |
| 3     | 2/6         |
| 4     | 4/6         |

---

# Step 4 — Expected Disagreement

Expected disagreement is defined as:

```
De = Σ Σ p(c) p(k) (c − k)^2
```

Where:

* `p(c)` = probability of score `c`
* `p(k)` = probability of score `k`

---

## Step 1: List Score Pairs

Possible scores:

```
3, 4
```

Score pairs:

```
(3,3)
(3,4)
(4,3)
(4,4)
```

---

## Step 2: Compute Each Term

### (3,3)

```
(2/6)(2/6)(3−3)^2 = 0
```

### (3,4)

```
(2/6)(4/6)(3−4)^2
= 8/36
≈ 0.222
```

### (4,3)

```
(4/6)(2/6)(4−3)^2
= 8/36
≈ 0.222
```

### (4,4)

```
(4/6)(4/6)(4−4)^2 = 0
```

---

## Step 3: Sum the Terms

```
De = 0 + 0.222 + 0.222 + 0
De ≈ 0.444
```

---

# Step 5 — Krippendorff's Alpha

Krippendorff's Alpha is calculated as:

```
α = 1 − (Do / De)
```

Substituting the values:

```
α = 1 − (2 / 0.444)
α ≈ −3.50
```

---

# Interpretation

| Alpha Value | Meaning              |
| ----------- | -------------------- |
| ≥ 0.80      | Strong agreement     |
| 0.67–0.79   | Acceptable agreement |
| < 0.67      | Low agreement        |

This example demonstrates **low agreement**, illustrating how disagreements between annotators reduce reliability.

