# Requirements

## Functional requirements

| ID | Requirement | Priority | Verification |
|---|---|---|---|
| FR-01 | Accept text prompts and supported image uploads. | Must | Input tests |
| FR-02 | Classify requests as text, image understanding, OCR, object detection, or mixed. | Must | Labelled test set |
| FR-03 | Support Easy, Medium, and Hard task-difficulty labels. | Must | Label audit |
| FR-04 | Support Quick, Balanced, and Deep response preferences. | Must | Preference audit |
| FR-05 | Keep task difficulty independent from response preference. | Must | Nine-combination tests |
| FR-06 | Route text tasks to a supported text model/component. | Must | Routing tests |
| FR-07 | Route image questions to a supported vision-language component. | Must | Image QA tests |
| FR-08 | Extract visible text using an OCR component where required. | Must | OCR character/word metrics |
| FR-09 | Detect and localise objects using an object-detection component where required. | Must | Detection benchmark |
| FR-10 | Select the minimum suitable processing path and allow escalation when quality/confidence is insufficient. | Must | Routing trace and comparison |
| FR-11 | Return concise, balanced, or detailed output according to preference without sacrificing correctness. | Must | Human rubric |
| FR-12 | Handle unsupported, corrupted, ambiguous, or oversized inputs safely. | Must | Negative tests |
| FR-13 | Store dataset provenance, labels, review status, and split assignment. | Must | Schema validation |
| FR-14 | Verify platform support before generating multimodal data or training models. | Must | Platform evidence |
| FR-15 | Compare adaptive routing with fixed/simple baselines. | Must | Evaluation report |
| FR-16 | Record model, dataset, configuration, estimated/actual credits, and results. | Must | Experiment log |
| FR-17 | Prepare model and dataset documentation. | Must | Documentation review |
| FR-18 | Export/publish only when platform and licence permit. | Must | Release checklist |

## Non-functional requirements
- NFR-01: Keep data versioned and reproducible.
- NFR-02: Use legally usable data and remove personal/confidential information.
- NFR-03: Keep final test data isolated from training and tuning.
- NFR-04: Report correctness separately from preference adherence.
- NFR-05: Measure latency under repeatable conditions, including p50 and p95 when sample size permits.
- NFR-06: Record cost or platform-credit usage per operation.
- NFR-07: Do not expose hidden chain-of-thought. Provide concise explanations, evidence, and solution steps.
- NFR-08: Quick preference never overrides correctness or essential safety caveats.
- NFR-09: Do not claim image capability until the chosen component passes representative tests.
- NFR-10: Exclude medical diagnosis and other high-stakes image interpretation.

## Proposed dataset record
Adapt this proposal to the exact schema accepted by Adaption. Image fields are conditional on verified image-data support.

```json
{
  "id": "ari_text_0001",
  "task_type": "text",
  "domain": "python",
  "input_text": "What is a Python variable?",
  "image_reference": null,
  "difficulty": "Easy",
  "user_preference": "Quick",
  "target_response": "A variable is a name that refers to a value.",
  "quality_criteria": ["Correct", "Concise"],
  "source_type": "synthetic",
  "review_status": "pending",
  "split": "train"
}
```

For image examples, use a licensed image reference or platform-supported image payload. Record task-specific annotations for OCR text or object labels/boxes where applicable. Never invent image support in a dataset format before verifying it.
