# Definition of Done

A task is complete only when its acceptance criteria are met and evidence is saved.

## Scope and data
- [ ] Text and image task scope documented.
- [ ] Difficulty and preference are defined independently.
- [ ] Actual Adaption text/image schema verified.
- [ ] Data provenance and licences recorded.
- [ ] Pilot manually reviewed.
- [ ] Task-type and label coverage reported.
- [ ] Duplicates and leakage checked.
- [ ] Train, validation, and test splits documented.

## Platform and components
- [ ] AutoScientist-supported models and recipes evidenced.
- [ ] Image dataset and vision training support verified before use.
- [ ] OCR and object-detection component choices documented.
- [ ] Model/component licences and export conditions checked.
- [ ] Credit estimates and actual usage logged.

## Implementation and evaluation
- [ ] Text path tested.
- [ ] Image understanding tested if supported.
- [ ] OCR tested if supported.
- [ ] Object detection tested if supported.
- [ ] Adaptive controller and escalation tested.
- [ ] Fixed and adaptive baselines compared on the same held-out inputs.
- [ ] Correctness and preference adherence scored separately.
- [ ] Latency includes routing overhead.
- [ ] Task-specific metrics and limitations reported.

## Release
- [ ] Model card and dataset documentation prepared.
- [ ] No secrets, personal data, or unlicensed material included.
- [ ] Weights exported only if supported and permitted.
- [ ] Hugging Face release completed only if permitted.
- [ ] Kaggle release completed only if permitted.
- [ ] Demo and evidence package prepared.
