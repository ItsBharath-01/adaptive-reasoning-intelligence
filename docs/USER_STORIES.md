# User Stories and Acceptance Criteria

## Epic E1: Define behaviour
### US-01: Confirm project scope
As a team member, I want a clear project scope so that work stays aligned with the hackathon.
- Problem, target users, domain, and exclusions are documented.
- Research hypotheses are separated from proven claims.

### US-02: Define difficulty and preference labels
As a dataset curator, I want consistent labels so that examples teach predictable behaviour.
- Difficulty and answer preference are independent.
- Each label has written criteria and examples.
- All nine combinations are represented.

## Epic E2: Build the dataset
### US-03: Define dataset schema
- Required fields and allowed values are documented.
- Schema matches the platform's accepted format.

### US-04: Generate a pilot
- Generate a small pilot only after checking the credit estimate.
- Include varied Python topics and all preference styles.

### US-05: Review pilot quality
- Check correctness, clarity, labels, duplicates, and code validity.
- Record rejected or corrected examples.

### US-06: Expand dataset
- Expand only after pilot quality passes review.
- Track coverage and label balance.

### US-07: Refine with Adaptive Data
- Apply documented tone, safety, and policy rules.
- Preserve meaning and technical correctness.

### US-08: Deduplicate and split
- Remove exact and near duplicates.
- Create isolated train, validation, and test splits.

## Epic E3: Analyze dataset
### US-09: Use Visualize
- Inspect label distributions, topic coverage, and gaps.
- Save screenshots and findings.

## Epic E4: Customize model
### US-10: Confirm base model
- Choose only from the AutoScientist-supported list.
- Check licence, context size, export, and credit estimate.

### US-11: Define training objective
- Define measurable behaviour targets.
- Keep correctness separate from answer-depth adherence.

### US-12: Run pilot training
- Use a small approved run.
- Record configuration, estimate, actual credits, and results.

### US-13: Run final customization
- Use a reviewed dataset and approved recipe.
- Save run details and exported artifacts.

## Epic E5: Evaluate
### US-14: Prepare held-out evaluation
- Keep test prompts isolated from training and tuning.
- Include all nine difficulty-preference combinations.

### US-15: Compare base and adapted models
- Use the same prompts and comparable decoding settings.
- Score correctness and preference adherence separately.
- Report response length and latency where measurable.

### US-16: Test robustness
- Include ambiguous, malformed, and edge-case prompts.
- Check that concise answers remain correct.

## Epic E6: Release
### US-17: Prepare model and dataset documentation
- Document intended use, data, evaluation, limitations, and licences.
- Exclude secrets and personal data.

### US-18: Publish on Hugging Face
- Upload weights only if export and licence permit.
- Include model card and version details.

### US-19: Publish on Kaggle
- Upload model artifact where supported and permitted.
- Record version and release link.

### US-20: Prepare final demo
- Capture dataset, Visualize, training, evaluation, and release evidence.
- Explain results and limitations without unsupported claims.
