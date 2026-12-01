# Adaptive Reasoning Intelligence (ARI)

ARI is a multimodal research prototype. It studies how an adaptive controller selects suitable processing effort for text and image tasks while respecting the user's preferred response depth.

## Supported task types
- Text questions and beginner/intermediate Python programming.
- Image understanding and visual question answering.
- OCR to extract text from images and documents.
- Object detection to locate and label visible objects.
- Mixed tasks combining image and text.

## Core behaviour
Task difficulty: Easy, Medium, Hard.
Response preference: Quick, Balanced, Deep.
Image task type: image understanding, OCR, object detection, or mixed.

Difficulty and preference are independent. A hard task with Quick preference still receives enough processing for a reliable answer. An easy task with Deep preference uses a suitable simple path but returns a fuller explanation.

## Proposed architecture
Input layer -> task classifier -> adaptive controller -> specialised components -> response/evaluation layer.
Components may include a text model, vision-language model, OCR engine, and object detector. The controller selects only the components needed for each request and escalates when confidence or quality checks require it. Final component choices depend on verified platform support, licence, hardware, and evaluation.

## Research hypotheses
1. Adaptive routing can reduce unnecessary processing on simpler requests.
2. User-aware response-depth control can improve preference adherence.
3. Selective escalation can preserve quality on harder or uncertain requests.

These are hypotheses, not established results. Measure quality, latency, and cost before making claims. Fine-tuning alone does not guarantee faster inference.

## Hackathon workflow
1. Define scope, labels, and evaluation.
2. Verify Adaption dataset formats and image support.
3. Verify AutoScientist-supported text and vision model training options.
4. Generate a small pilot only after reviewing credit estimates.
5. Review, deduplicate, and split data.
6. Use Visualize to inspect coverage and gaps.
7. Train only supported components.
8. Evaluate text and image paths against baselines.
9. Export and publish only when technically supported and licensing permits.

## Repository guide
- `docs/PROJECT_CHARTER.md`: project scope and success criteria.
- `docs/REQUIREMENTS.md`: functional and non-functional requirements.
- `docs/USER_STORIES.md`: epics and acceptance criteria.
- `docs/TECHNICAL_PLAN.md`: architecture and evaluation plan.
- `docs/CREDIT_PLAN.md`: provisional 1,250-credit guardrails.
- `docs/RISK_REGISTER.md`: risks and mitigations.
- `docs/DEFINITION_OF_DONE.md`: completion checklist.
- `backlog.csv`: task index.

## Guardrails
- Do not assume the platform supports image datasets, OCR, object detection, or vision-model training. Verify each capability first.
- Do not assume a hosted inference model is trainable.
- Inspect actual credit estimates before every paid operation.
- Do not expose hidden chain-of-thought. Return useful explanations and concise solution summaries.
- Do not use medical or other high-stakes image interpretation as a target task.
- Check dataset and model licences before redistribution.

## Current status
Planning and backlog refinement. No dataset generation, training run, benchmark result, or model release is claimed as complete.
