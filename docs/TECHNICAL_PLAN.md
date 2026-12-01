# Technical Plan

## Workflow
1. Define behaviour and labelling rules.
2. Generate a small pilot with Invent a Dataset.
3. Manually inspect and validate the pilot.
4. Refine with Adaptive Data.
5. Expand only after pilot quality is acceptable.
6. Deduplicate and create train/validation/test splits.
7. Inspect distributions and coverage with Visualize.
8. Confirm a trainable base model in AutoScientist.
9. Run pilot training.
10. Compare base and adapted models on held-out data.
11. Adjust the recipe using validation results.
12. Run final training and export.
13. Publish model documentation and weights where permitted.

## Baselines
- Original base model.
- Adapted model.
- Optional rule-based response-depth baseline.
- Optional adaptive controller as a separate experiment.

## Evaluation
| Dimension | Measurement |
|---|---|
| Correctness | Human rubric or verified expected output |
| Preference adherence | Quick/Balanced/Deep match |
| Difficulty handling | Accuracy and suitability by difficulty |
| Response length | Word or output-token count |
| Latency | Repeated wall-clock measurements |
| Cost | Actual platform credits or inference cost |
| Robustness | Ambiguous, malformed, and edge-case prompts |

## Fair comparison
- Use the same held-out prompts.
- Keep decoding settings comparable.
- Do not train or tune on the final test set.
- Report sample size and scoring method.
- Include failures and limitations.
- Do not infer faster inference from fine-tuning. Measure it separately.

## Experiment log
| Run | Base model | Dataset version | Recipe | Split | Estimated credits | Actual credits | Outcome |
|---|---|---|---|---|---:|---:|---|
| EXP-001 | TBD | pilot-v0 | TBD | train/val | TBD | TBD | Pending |
