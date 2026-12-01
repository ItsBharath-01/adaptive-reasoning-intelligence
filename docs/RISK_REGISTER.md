# Risk Register

| ID | Risk | Impact | Mitigation |
|---|---|---|---|
| R-01 | Synthetic examples contain incorrect Python answers. | High | Human review and executable code checks. |
| R-02 | Difficulty labels get confused with answer length. | High | Separate labelling rules and nine-way coverage audit. |
| R-03 | Training consumes too many credits. | High | Estimate first, pilot first, enforce caps. |
| R-04 | Hosted model is not AutoScientist-trainable. | High | Select only from the actual supported list. |
| R-05 | Fine-tuning does not reduce latency. | Medium | Measure latency as a separate outcome. |
| R-06 | Train/test leakage inflates results. | High | Deduplicate before splitting and isolate test data. |
| R-07 | Base licence blocks open-weight release. | High | Check redistribution terms before training. |
| R-08 | Export is unavailable or incompatible. | High | Verify export formats and target platform rules early. |
| R-09 | Dataset is too narrow for broad claims. | Medium | Limit claims to beginner/intermediate Python. |
| R-10 | Preference leads to overly terse or verbose answers. | Medium | Score correctness separately from preference adherence. |
