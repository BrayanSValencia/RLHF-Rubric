
# Example 1

## Source Text

In June 2023, Nigerian marine biologist **Dr. Aisha Okonkwo** discovered a new species of bioluminescent jellyfish in the Mariana Trench during a deep-sea expedition. The jellyfish emits a blue-green glow and survives at depths greater than 8,000 meters. The discovery was later published in *Deep Sea Research* and renewed international interest in funding deep-sea exploration.

## Prompt

Summarize the passage in **2–3 sentences** and **emphasize the significance of the discovery**.

## Model Summary

Nigerian marine biologist Dr. Aisha Okonkwo discovered a glowing jellyfish species in the Mariana Trench in 2023. The discovery renewed global interest in deep-sea exploration.

---

### Annotator A

| Dimension | Score | Justification |
|---|---|---|
| Factual Consistency | 5 | All claims supported |
| Coverage | 4 | Missing depth and journal |
| Conciseness | 5 | Efficient |
| Clarity | 5 | Very readable |
| Instruction Adherence | 5 | Emphasizes significance |

---

### Annotator B

| Dimension | Score | Justification |
|---|---|---|
| Factual Consistency | 5 | Accurate paraphrase |
| Coverage | 4 | Some details missing |
| Conciseness | 4 | Slight repetition |
| Clarity | 5 | Clear |
| Instruction Adherence | 4 | Impact briefly mentioned |

---

### Annotator C

| Dimension | Score | Justification |
|---|---|---|
| Factual Consistency | 4 | “Glowing” less precise |
| Coverage | 3 | Missing key details |
| Conciseness | 5 | Concise |
| Clarity | 4 | Slightly abrupt |
| Instruction Adherence | 4 | Significance not emphasized |

---

# Example 2

## Source Text

In 2022, Copenhagen expanded its cycling infrastructure by adding over **40 km of protected bike lanes**. The initiative aimed to reduce car traffic, lower emissions, and improve public health. Early reports show increased bicycle commuting and reduced city congestion.

## Prompt

Summarize the passage in **2–3 sentences focusing on policy impact**.

## Model Summary

Copenhagen expanded its cycling infrastructure in 2022 by adding protected bike lanes. The initiative increased bicycle commuting and reduced traffic congestion.

---

### Annotator A

| Dimension | Score | Justification |
|---|---|---|
| Factual Consistency | 5 | Accurate |
| Coverage | 4 | Emissions goal omitted |
| Conciseness | 5 | Efficient |
| Clarity | 5 | Clear |
| Instruction Adherence | 5 | Focuses on impact |

---

### Annotator B

| Dimension | Score | Justification |
|---|---|---|
| Factual Consistency | 5 | Accurate |
| Coverage | 3 | Misses scale |
| Conciseness | 4 | Slight repetition |
| Clarity | 5 | Easy to read |
| Instruction Adherence | 4 | Impact briefly discussed |

---

### Annotator C

| Dimension | Score | Justification |
|---|---|---|
| Factual Consistency | 5 | Correct |
| Coverage | 4 | Omits emissions |
| Conciseness | 5 | Efficient |
| Clarity | 4 | Slightly abrupt |
| Instruction Adherence | 5 | Focus on policy impact |

---

# Reliability Example (Coverage Dimension)

| Text | Annotator A | Annotator B | Annotator C |
|---|---|---|---|
| Text 1 | 4 | 4 | 3 |
| Text 2 | 4 | 3 | 4 |

---

# Step 1 — Distance Function

![distance](https://latex.codecogs.com/png.image?d_{ij}=(i-j)^2)

---

# Step 2 — Observed Disagreement

Text 1

- (4−4)² = 0  
- (4−3)² = 1  
- (4−3)² = 1  

Total = 2

Text 2

- (4−3)² = 1  
- (4−4)² = 0  
- (3−4)² = 1  

Total = 2

Average:

![Do](https://latex.codecogs.com/png.image?D_o=\frac{2+2}{2})

---

# Step 3 — Score Distribution

| Score | Frequency |
|---|---|
| 3 | 2 |
| 4 | 4 |

Probabilities

| Score | Probability |
|---|---|
| 3 | 2/6 |
| 4 | 4/6 |

---

# Step 4 — Expected Disagreement

![De](https://latex.codecogs.com/png.image?D_e=\sum_i\sum_jp_ip_j(i-j)^2)

Possible score pairs:

- (3,3)
- (3,4)
- (4,3)
- (4,4)

Result:

![De value](https://latex.codecogs.com/png.image?D_e=0.444)

---

# Step 5 — Krippendorff’s Alpha

![alpha](https://latex.codecogs.com/png.image?\alpha=1-\frac{2}{0.444})

Result:

![alpha value](https://latex.codecogs.com/png.image?\alpha=-3.50)

---

# Interpretation

| α | Meaning |
|---|---|
| ≥ 0.80 | Strong agreement |
| 0.67–0.79 | Acceptable |
| < 0.67 | Low agreement |

This example demonstrates **low agreement**, illustrating how disagreement appears in reliability calculations. 
