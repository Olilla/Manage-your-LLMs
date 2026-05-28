# Lab: Micromanage Your Agents
## Domain: Automated Loan Rejection Letters (Meridian Bank)

This lab creates a custom LangSmith dataset from the loan rejection letter scenario
used in the previous lab, runs evaluations using LangSmith's experiment framework,
and compares two models on cost and performance.

---

## Chosen Domain

A regional bank (Meridian Bank) wants to automate loan rejection letters at scale.
Letters must state the rejection reason clearly, maintain an empathetic tone, and
include all required adverse action disclosures under US consumer credit regulation
(ECOA/FCRA). The dataset covers five scenario types: standard rejection, tone-sensitive
rejection, hallucination trap, dispute response, and fair lending edge case.

---

## How to Run

1. Add the `.env` file
2. Install dependencies: `pip install langsmith openai python-dotenv`
3. Place `evaluation_results.json` from the previous lab in the same folder.
4. Open `langsmith_evaluation.ipynb` and run all cells in order.

## File Map

| File | Description |
|---|---|
| `langsmith_evaluation.ipynb` | Main notebook: dataset creation, target functions, evaluators, experiments |
| `evaluation_results.json` | Output from previous lab, used as source data |
| `evaluation_summary.md` | Evaluation summary with key metrics |
| `optimization_summary.md` | Cost-performance comparison and recommendations |
| `README.md` | This file |

## LangSmith Links

- Dataset: `meridian-bank-loan-rejections`
- Experiment 1: `gpt4o-mini-eval`
- Experiment 2: `gpt35-turbo-eval`