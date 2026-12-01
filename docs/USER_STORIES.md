# User Stories and Acceptance Criteria

## Epic E1: Scope and behaviour
### US-01: Confirm project scope
As a team member, I want a bounded multimodal scope so work stays feasible.
- Text, image understanding, OCR, and object detection are defined.
- Platform assumptions and research hypotheses are marked for verification.

### US-02: Define difficulty and preference labels
As a dataset curator, I want consistent independent labels.
- Difficulty: Easy, Medium, Hard.
- Preference: Quick, Balanced, Deep.
- Include all nine combinations and examples across supported task types.
- Ambiguous cases have a documented fallback.

## Epic E2: Data preparation
### US-03: Define multimodal dataset schema
- Define text, image-reference/payload, task-type, annotation, label, provenance, review, and split fields.
- Confirm actual Adaption format and image support before bulk creation.

### US-04: Generate a small pilot
- Generate a small text pilot first.
- Generate image examples only after confirming accepted formats and credit estimates.
- Cover OCR, object detection, image questions, and mixed requests where supported.

### US-05: Review pilot quality
- Review correctness, image relevance, OCR transcription, object labels/boxes, difficulty, preference, and duplicates.
- Log rejected and corrected examples.

### US-06: Expand balanced data
- Expand only after pilot approval.
- Track task-type, difficulty, preference, and domain coverage.

### US-07: Refine with Adaptive Data
- Apply documented style and quality rules.
- Preserve technical meaning and annotation correctness.

### US-08: Deduplicate and split
- Detect exact and near duplicates, including image duplicates where tooling supports it.
- Create isolated train, validation, and test splits.

## Epic E3: Dataset analysis
### US-09: Use Visualize
- Inspect task-type coverage, label balance, lengths, and gaps.
- Save screenshots and findings.

## Epic E4: Model and component selection
### US-10: Verify supported components
- Check AutoScientist's trainable text/vision model list, recipes, export, and licences.
- Verify whether OCR and object detection are external integrations or trainable components.
- Record evidence before selection.

### US-11: Define measurable objectives
- Score correctness, difficulty handling, preference adherence, OCR, and object detection separately.
- Define routing overhead and escalation measures.

### US-12: Run a pilot experiment
- Run only after platform support and credit estimate are confirmed.
- Record model, data version, recipe, estimate, actual credits, and results.

### US-13: Run final customization/integration
- Use reviewed data and supported recipes.
- Record component versions and configuration.

## Epic E5: Evaluation
### US-14: Prepare held-out evaluation
- Include all supported task types and nine difficulty-preference combinations where feasible.
- Keep test examples isolated.

### US-15: Compare baselines
- Compare fixed processing paths with adaptive routing on identical inputs.
- Report correctness, preference adherence, latency, cost, and task-specific metrics.

### US-16: Test robustness
- Include ambiguous, malformed, corrupted, low-quality, and unsupported inputs.
- Confirm safe fallback and escalation behaviour.

## Epic E6: Documentation and release
### US-17: Prepare model and dataset documentation
- Document intended use, data sources, model/components, evaluation, limitations, and licences.

### US-18: Publish on Hugging Face if permitted
- Export and publish only if supported and redistribution is allowed.

### US-19: Publish on Kaggle if permitted
- Publish versioned artifacts only if supported and permitted.

### US-20: Prepare final demo
- Demonstrate text, image understanding, OCR, object detection, and adaptive routing only where implemented and tested.
- Present measured results and limitations without unsupported claims.
