# Technical Plan

## Proposed architecture
1. Input layer: accept text and platform-supported image uploads; validate type, size, and readability.
2. Task classifier: identify text, image understanding, OCR, object detection, or mixed tasks.
3. Difficulty estimator: assign Easy, Medium, or Hard using documented features and calibrated rules/model.
4. Preference parser: identify Quick, Balanced, or Deep independently from difficulty.
5. Adaptive controller: select the least expensive suitable path and define an escalation condition.
6. Specialised components:
   - Text model for language and Python tasks.
   - Vision-language model for image questions and visual interpretation.
   - OCR engine for text extraction.
   - Object detector for object labels and locations.
7. Response layer: combine outputs, follow requested depth, and avoid unsupported claims.
8. Evaluation/logging: record route, component, confidence/quality signal, latency, and cost without exposing hidden chain-of-thought.

Component choices remain provisional until platform support, licences, hardware, and benchmark results are checked. Avoid separate components when one verified component handles the task adequately.

## Routing policy
- Easy tasks use a lightweight path when evaluation shows acceptable quality.
- Medium tasks use the standard suitable component or a small sequence of components.
- Hard tasks receive more capable processing or staged verification.
- Quick/Balanced/Deep controls answer presentation depth, not permission to reduce correctness.
- Escalate when confidence is low, output validation fails, or the task requires a capability unavailable in the selected path.
- If a capability is unsupported, explain the limitation rather than fabricating an answer.

## Baselines
- B0: one fixed capable path for all tasks.
- B1: one fixed lightweight path for all tasks.
- B2: task-type routing without difficulty/preference adaptation.
- B3: proposed adaptive controller with difficulty, preference, and selective escalation.

## Evaluation metrics
| Area | Metric |
|---|---|
| Text correctness | Human rubric or verified answer |
| Preference adherence | Quick/Balanced/Deep rubric |
| Difficulty handling | Correctness and suitability by difficulty |
| Image understanding | Human-rated answer accuracy |
| OCR | Character error rate and word error rate |
| Object detection | Precision, recall, and mAP where labels/boxes exist |
| Routing | Route accuracy, escalation rate, controller overhead |
| Performance | Median and p95 latency |
| Cost | Tokens, API cost, or actual platform credits |
| Robustness | Performance on ambiguous, corrupted, and unsupported inputs |

## Fair comparison
- Run the same held-out inputs through each baseline.
- Keep model versions and decoding settings controlled.
- Report sample size, hardware, repetitions, and confidence intervals where feasible.
- Include controller overhead in end-to-end latency.
- Keep the final test set isolated.
- Do not claim speed gains from fine-tuning alone.

## Staged implementation
Phase 1: text-only labels, dataset, and baseline.
Phase 2: verify image data and vision model support.
Phase 3: add image understanding and OCR pilot.
Phase 4: add object detection if supported and useful.
Phase 5: implement adaptive routing and escalation.
Phase 6: evaluate all implemented paths and document results.

## Experiment log
| Run | Components | Dataset version | Route policy | Split | Estimate | Actual | Outcome |
|---|---|---|---|---|---:|---:|---|
| EXP-001 | TBD | pilot-v0 | fixed baseline | train/val | TBD | TBD | Pending |
