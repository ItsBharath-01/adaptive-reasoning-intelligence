# Project Charter

## Working title
Adaptive Reasoning Intelligence (ARI)

## Problem
AI assistants may give answers with more or less detail than a user needs. ARI investigates whether a customised model can adapt its response depth to both task difficulty and an explicit user preference while preserving correctness.

This is a research hypothesis, not a claim that all existing assistants behave this way.

## Proposed solution
Build a curated instruction dataset for beginner-to-intermediate Python. Train an eligible base model with Adaption AutoScientist to recognise:
- Difficulty: Easy, Medium, Hard.
- Answer preference: Quick, Balanced, Deep.
- Correct programming assistance with an appropriate level of explanation.

Compare the original base model and adapted model on held-out examples. A separate difficulty-aware controller is optional future work.

## Challenge alignment
1. Invent or refine a dataset.
2. Train and customize a model using AutoScientist.
3. Analyze dataset patterns using Visualize.
4. Export and publish open weights on Hugging Face and Kaggle where supported and permitted.

## Users
- Students learning Python.
- Learners who prefer concise answers.
- Learners who need structured explanations for difficult problems.

## Goals
- Produce a balanced, documented, quality-checked dataset.
- Complete at least one supported model-training run.
- Measure behaviour changes after customization.
- Evaluate correctness separately from preference adherence.
- Prepare a model card, dataset documentation, and release evidence.

## Out of scope
- A general-purpose model for every domain.
- Training a foundation model from scratch.
- Guaranteed latency reduction from fine-tuning alone.
- Hidden chain-of-thought disclosure.
- High-stakes medical, legal, or financial advice.
- Production-scale model routing before the core model is complete.

## Assumptions to verify
- AutoScientist-supported base models and training recipes.
- Dataset input format and split support.
- Download/export availability and format.
- Actual credit estimates.
- Base-model licence and challenge release rules.

## Success criteria
- Dataset schema, provenance, quality checks, and splits are documented.
- Duplicate leakage across splits is checked.
- At least one adapted model is trained.
- Base and adapted models are tested on the same held-out prompts.
- Results include correctness, preference adherence, difficulty handling, response length, and latency where measurable.
- Release artifacts are published only when licensing and platform support allow it.
