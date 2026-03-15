# Summary Evaluation Rubric

This repository contains a rubric for evaluating LLM-generated summaries.

The rubric evaluates summaries across five dimensions:

* Factual Consistency
* Coverage
* Conciseness
* Clarity / Readability
* Instruction Adherence

The evaluation framework includes example annotations and a demonstration of inter-rater reliability using Krippendorff’s Alpha.

## Repository Structure

```
rubric/
    rubric_v1.md
    rubric_v2_final.md

examples/
    annotated_examples.md

reliability/
    krippendorff_alpha_example.md
```

## Evaluation Workflow

1. Read the source text
2. Read the generated summary
3. Score **Factual Consistency**
4. If the score ≤ 2, continue step 6 and stop evaluation
5. Otherwise evaluate:

   * Coverage
   * Conciseness
   * Clarity / Readability
   * Instruction Adherence
6. Write a short justification


## Reliability

Agreement between annotators is measured using **Krippendorff’s Alpha**, computed separately for each scoring dimension.

## Purpose

This rubric is designed as a lightweight evaluation framework for analyzing the quality of model-generated summaries and illustrating how human annotation guidelines can be structured.

## License

MIT License

