# Adaptive Reasoning Intelligence (ARI)

ARI is a hackathon research project to build, customize, evaluate, and release an open-weight model that adapts its response depth to problem difficulty and the user's requested answer style.

## Hackathon workflow
1. Build or refine a dataset with Adaption.
2. Train and customize a supported base model with AutoScientist.
3. Analyze the dataset with Visualize.
4. Export and release model weights on Hugging Face and Kaggle, subject to platform support and licensing.

## Initial scope
Domain: beginner-to-intermediate Python programming.

The model should learn two separate dimensions:
- Difficulty: Easy, Medium, Hard.
- User preference: Quick, Balanced, Deep.

Quick means concise but correct. Balanced means an answer with a short explanation or example. Deep means a structured explanation, solution steps, code, and complexity where relevant. Difficulty and answer depth must remain separate. The model must not expose hidden chain-of-thought.

## Research hypothesis
A customised model may improve preference adherence while preserving correctness. Lower latency is a separate hypothesis and must be measured. Fine-tuning alone does not guarantee faster inference. A future controller/router is optional and does not replace the trained-model deliverable.

## Repository
- `docs/PROJECT_CHARTER.md`: problem, goals, scope, success criteria.
- `docs/REQUIREMENTS.md`: functional and non-functional requirements.
- `docs/USER_STORIES.md`: epics, stories, acceptance criteria.
- `docs/TECHNICAL_PLAN.md`: workflow, baselines, evaluation.
- `docs/CREDIT_PLAN.md`: provisional 1,250-credit guardrails.
- `docs/RISK_REGISTER.md`: risks and mitigations.
- `docs/DEFINITION_OF_DONE.md`: completion checklist.
- `issues/`: issue-ready task descriptions.
- `backlog.csv`: task index.

## Start here
1. Confirm the scope and labels.
2. Check the actual Adaption dataset format and AutoScientist supported-model list.
3. Record credit estimates before every generation or training operation.
4. Generate a small pilot and manually review it.
5. Deduplicate and split data before training.
6. Compare base and adapted models on the same held-out test set.
7. Document settings, failures, limitations, and results.

## Guardrails
- Hosted Responses API prices are not training prices.
- Do not assume every hosted model is trainable.
- Do not spend credits without checking the platform estimate.
- Do not claim speed gains without controlled latency measurements.
- Check base-model and dataset licences before releasing weights or data.

## Current status
Planning scaffold only. No dataset generation, model training, benchmark, or model release is claimed as complete.
