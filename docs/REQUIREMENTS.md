# Requirements

## Functional requirements

| ID | Requirement | Priority | Verification |
|---|---|---|---|
| FR-01 | Include realistic beginner/intermediate Python prompts. | Must | Manual review |
| FR-02 | Each record includes query, difficulty, preference, target response, and quality criteria. | Must | Schema validation |
| FR-03 | Difficulty labels are Easy, Medium, or Hard. | Must | Label validation |
| FR-04 | Preferences are Quick, Balanced, or Deep. | Must | Label validation |
| FR-05 | Cover all nine difficulty-preference combinations. | Must | Distribution report |
| FR-06 | Cover fundamentals, control flow, functions, data structures, algorithms, debugging, and complexity. | Must | Coverage report |
| FR-07 | Code examples are syntactically valid and tested where practical. | Must | Automated checks |
| FR-08 | Review duplicates, ambiguity, correctness, and label consistency. | Must | Quality report |
| FR-09 | Keep train, validation, and test sets separate. | Must | Split audit |
| FR-10 | Select a base model supported by AutoScientist. | Must | Platform evidence |
| FR-11 | Use a supported AutoScientist training recipe. | Must | Run record |
| FR-12 | Record model, dataset version, configuration, and results. | Must | Experiment log |
| FR-13 | Compare base and adapted models on the same held-out prompts. | Must | Evaluation report |
| FR-14 | Measure correctness and preference adherence. | Must | Scored test set |
| FR-15 | Measure difficulty handling, response length, and latency where possible. | Should | Benchmark |
| FR-16 | Use Visualize to inspect dataset patterns. | Must | Screenshots and notes |
| FR-17 | Prepare a model card with intended use, limitations, and evaluation. | Must | Release checklist |
| FR-18 | Publish weights to Hugging Face and Kaggle if supported and permitted. | Must | Release links |

## Non-functional requirements
- NFR-01: Dataset is reproducible and versioned.
- NFR-02: No personal or confidential data.
- NFR-03: Test data is not used for training or final tuning.
- NFR-04: Quality and speed claims use repeatable measurements.
- NFR-05: Training and evaluation settings are documented.
- NFR-06: Released artifacts comply with applicable licences.
- NFR-07: Do not expose hidden chain-of-thought. Provide concise explanations and solution steps.
- NFR-08: Quick preference never overrides correctness or essential caveats.

## Proposed dataset record
```json
{
  "id": "python_0001",
  "domain": "python",
  "query": "What is a Python variable?",
  "difficulty": "Easy",
  "user_preference": "Quick",
  "target_response": "A variable is a name that refers to a value.",
  "quality_criteria": ["Correct definition", "Concise answer"],
  "source_type": "synthetic",
  "review_status": "pending"
}
```

Adapt this proposal to the exact format accepted by Adaption.
