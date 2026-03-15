# Inter-Annotator Agreement

Inter-annotator agreement is measured using **Krippendorff’s Alpha (α)**.

It is appropriate for:

- ordinal rating scales (1–5)  
- multiple annotators  
- incomplete annotations  

---

## Definition

![Krippendorff Alpha](https://latex.codecogs.com/png.latex?\alpha%20=%201%20-%20\frac{D_o}{D_e})

Where:

- **Dₒ** = observed disagreement  
- **Dₑ** = expected disagreement  

---

## Observed Disagreement

![Observed disagreement](https://latex.codecogs.com/png.latex?D_o%20=%20\frac{1}{N}\sum_c\sum_k%20n_{ck}d_{ck})

Where:

- **N** = total number of annotations  
- **n₍ck₎** = number of annotations assigning category **k** to item **c**  
- **d₍ck₎** = distance between categories  

For ordinal scales, the distance function is:

![Distance](https://latex.codecogs.com/png.latex?d_{ij}%20=%20(i-j)^2)

---

## Expected Disagreement

![Expected disagreement](https://latex.codecogs.com/png.latex?D_e%20=%20\sum_i\sum_j%20p_i%20p_j%20d_{ij})

Where:

- **pᵢ** = probability of category *i*

---

## Interpretation

| Alpha Value | Interpretation |
|---|---|
| α ≥ 0.80 | strong agreement |
| 0.67 ≤ α < 0.80 | acceptable agreement |
| α < 0.67 | low agreement |

---

# Score Aggregation

## Level 1 — Average Annotator Scores (per dimension)

![Average score](https://latex.codecogs.com/png.latex?S_d%20=%20\frac{1}{A}\sum_{a=1}^{A}s_{a,d})

Where:

- **S_d** = final score for dimension **d**  
- **s₍a,d₎** = score from annotator **a**  
- **A** = number of annotators  

---

## Level 2 — Apply Dimension Weights

![Weighted score](https://latex.codecogs.com/png.latex?C_d%20=%20S_d%20\times%20w_d)

Where:

- **C_d** = contribution of dimension **d**  
- **S_d** = average dimension score  
- **w_d** = weight  

---

## Level 3 — Final Score

![Final score](https://latex.codecogs.com/png.latex?S_{final}%20=%20\sum_d%20S_d%20w_d)

---

# Holistic Evaluation

![Holistic score](https://latex.codecogs.com/png.latex?H%20=%20\frac{1}{A}\sum_{a=1}^{A}h_a)

Example:

| Annotator | Score |
|---|---|
| A1 | 5 |
| A2 | 4 |
| A3 | 5 |

H = (5 + 4 + 5) / 3 = **4.67**

Holistic Score:

**4.67 / 5**
