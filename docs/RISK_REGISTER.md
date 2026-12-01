# Risk Register

| ID | Risk | Impact | Mitigation |
|---|---|---|---|
| R-01 | Synthetic text examples contain incorrect answers. | High | Human review and executable checks where practical. |
| R-02 | Difficulty and answer depth are confused. | High | Independent definitions and nine-combination audit. |
| R-03 | Platform does not accept image datasets or image payloads. | High | Verify format and run a tiny pilot before planning image training. |
| R-04 | AutoScientist does not support selected vision models or recipes. | High | Use only evidenced supported options; keep vision integration modular. |
| R-05 | OCR errors or object annotations are inaccurate. | High | Use representative labelled test data and task-specific metrics. |
| R-06 | Separate components add latency and integration complexity. | Medium | Use only components justified by task and measured results. |
| R-07 | Training or data generation consumes too many credits. | High | Estimate first, pilot first, enforce caps and reserve. |
| R-08 | Hosted model is not trainable/exportable. | High | Verify supported model list and export path before selection. |
| R-09 | Fine-tuning or routing fails to reduce latency. | Medium | Measure end-to-end latency including controller overhead. |
| R-10 | Train/test leakage inflates results. | High | Deduplicate before splitting and isolate test data. |
| R-11 | Model or dataset licence blocks release. | High | Check redistribution terms before training and publishing. |
| R-12 | Scope becomes too broad for the hackathon. | High | Prioritise text baseline, then image understanding/OCR; treat object detection as conditional. |
| R-13 | Low-quality, ambiguous, or unsupported images cause hallucinations. | High | Validate inputs, use confidence/fallback rules, and state limitations. |
| R-14 | Dataset is too narrow for broad claims. | Medium | Limit claims to tested domains and task types. |
