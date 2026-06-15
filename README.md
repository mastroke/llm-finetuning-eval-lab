# LLM Fine-Tuning Eval Lab

Evaluation-first workflow for LLM classification tasks with clear separation between data, model, metrics and release documentation.

## Problem

Notebook-only fine-tuning work is hard to reproduce, hard to compare and hard to trust in production. This repository defines a small but explicit pipeline from dataset definition to measurable evaluation.

## Architecture

```mermaid
flowchart LR
    Data["Dataset card"] --> Train["Training or baseline"]
    Train --> Metrics["Metric layer"]
    Metrics --> ModelCard["Model card"]
    Metrics --> Gate["CI quality gate"]
```

### Pipeline Stages

| Stage | Purpose |
| --- | --- |
| Dataset card | Document scope, limitations and intended use |
| Baseline | Deterministic classifier for CI-safe evaluation |
| Metrics | Accuracy, precision, recall and F1 as comparable signals |
| Model card | Capture intended use, limits and upgrade path |
| CI gate | Prevent silent regressions in the evaluation contract |

## Design Thinking

- **Measure before fine-tune** — establish a baseline so improvements are real.
- **Docs are part of the system** — dataset and model cards are not optional extras.
- **CI should not require GPUs** — the default path must run anywhere.
- **Upgrade path stays explicit** — LoRA/QLoRA can plug in without rewriting the eval layer.

## Quick Start

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
python -m llm_finetuning_eval_lab.evaluate
pytest
```

## Current Task

Sarcasm classification with a keyword baseline and a path toward Gemma-family fine-tuning.

## Evolution Path

- LoRA/QLoRA training configuration
- Prompt vs fine-tuned model comparison harness
- Calibration, robustness and bias checks
- Experiment registry for eval artifacts per release
