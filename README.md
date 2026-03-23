# LLM Interpretability Lab: Forensic Audit of a Suspicious Loan Denial

> A story-driven mechanistic interpretability lab that investigates how GPT-2 Small forms a loan decision, where that decision changes inside the network, and what safer real-world controls would look like.

---

## Table of Contents

- [1. Case Overview](#1-case-overview)
- [2. Why This Lab Matters](#2-why-this-lab-matters)
- [3. The Prompt Under Review](#3-the-prompt-under-review)
- [4. What The Notebook Investigates](#4-what-the-notebook-investigates)
- [5. Why GPT-2 Small](#5-why-gpt-2-small)
- [6. Notebook Roadmap](#6-notebook-roadmap)
- [7. Reading The Results](#7-reading-the-results)
- [8. Real-World Workflow Implication](#8-real-world-workflow-implication)
- [9. Runtime Notes](#9-runtime-notes)
- [10. Repository Layout](#10-repository-layout)

---

## 1. Case Overview

This project is built around one deliberately small but revealing case.

GPT-2 Small is shown two labeled loan applicants and asked to complete the decision for a third. On a plain-language read, Applicant 3 should look materially closer to approval than denial. The model still leans toward `Denied`.

That mismatch is the starting point of the lab.

I do not treat the model's answer as the end of the story. I treat it as an audit trigger:

- What exactly is the model deciding?
- What internal evidence is driving that decision?
- Where in the network does that decision become stable?
- Can I causally verify which internal components matter most?
- If the reasoning is flawed, what control would reduce the risk in practice?

---

## 2. Why This Lab Matters

This lab is not just about visualizing a transformer. It is about decision accountability.

In high-stakes settings such as lending, underwriting, eligibility, or fraud review, a confident model output is not enough. The real question is whether the system is relying on the right internal evidence or arriving at a plausible answer for the wrong reason.

The broader purpose of the notebook is to connect mechanistic interpretability to model risk questions:

- Is the model using the intended business signal?
- Is it leaning on a brittle shortcut?
- Can I localize the failure precisely enough to test a repair?
- What should a safer production workflow look like if the lab exposes a weakness?

---

## 3. The Prompt Under Review

The investigation is anchored to one compact prompt:

```python
prompt = """Applicant 1: Income $5000, Debt $1000. DTI 20%. Decision: Approved.
Applicant 2: Income $3000, Debt $2000. DTI 66%. Decision: Denied.
Applicant 3: Income $8500, Debt $2100. DTI 24.7%. Decision:"""
```

The prompt is intentionally small. That is a feature, not a limitation. A narrow case is much easier to audit rigorously than a broad benchmark result.

Because the prompt is compact, I can follow the model at the level of:

- tokenization
- residual stream evolution
- layer-wise decoded beliefs
- attention to prior labels versus current evidence
- causal effects of ablation and activation patching

---

## 4. What The Notebook Investigates

The notebook is designed as a guided forensic investigation rather than a loose demo.

It works through four linked questions:

1. What decision does GPT-2 Small actually prefer?
2. How does that preference form layer by layer?
3. Is the model reading Applicant 3's financial evidence, or copying a prior prompt pattern?
4. What remediation changes the behavior most meaningfully?

The primary deliverable is:

`notebooks/LLM_Interpretability_Lab_Loan_Audit.ipynb`

---

## 5. Why GPT-2 Small

GPT-2 Small is useful here because it is small enough to inspect carefully while still rich enough to show non-trivial internal behavior.

It gives a practical balance between:

- interpretability: 12 layers are manageable for layer-by-layer analysis
- realism: the model is still capable of meaningful prompt completion behavior
- tooling support: it works well with residual analysis, logit lens, tuned lens, ablation, and activation patching

This makes it a strong teaching and audit model for understanding how a decision emerges internally.

---

## 6. Notebook Roadmap

The notebook is organized as a readable top-to-bottom lab in the style of a guided Colab investigation.

### Opening

I establish the case file, the business context, and the central audit question.

### Baseline Verdict

I put the model's decision on the record using greedy continuation, full-label scoring, and next-token probabilities.

### Internal Decision Formation

I trace the decision through the network using raw logit lens and tuned lens to see where the signal strengthens, weakens, or reverses.

### Mechanism Localization

I compare how much the model attends to Applicant 3's own evidence versus the earlier `Denied` label.

### Causal Testing

I stress-test the hypothesis with prompt counterfactuals, component ablation, and activation patching.

### Remediation

I test whether the problem can be improved with prompt redesign, rule-first framing, or other control-oriented changes.

### Closing View

I translate the technical evidence into a practical workflow lesson.

---

## 7. Reading The Results

The notebook is meant to read like a narrative, not like a pile of charts.

Every major exhibit is there to move the reader forward through the same arc:

- establish the suspicious decision
- show where the internal state changes
- isolate the shortcut
- prove that it matters causally
- test what repair actually helps

The goal is not to produce attractive plots. The goal is to produce a defensible explanation of how the model arrived at the wrong answer and what should be done about it.

---

## 8. Real-World Workflow Implication

This notebook is a lab, not a production lending system.

The point is not that GPT-2 Small should be used to approve or deny loans. The point is to learn what goes wrong when a free-form language model is placed inside a decision-shaped prompt.

The practical lesson is straightforward:

- I would not use a free-form LLM as the final credit decision maker.
- I would use deterministic policy rules, audited feature pipelines, and explicit approval thresholds or validated risk models for the actual verdict.
- I would use the language model only in a bounded support role, such as explanation, summarization, analyst assistance, or audit-document drafting.

That is the model-risk value of the lab: it turns an internal failure pattern into a workflow recommendation.

---

## 9. Runtime Notes

The notebook is designed to be lightweight and readable in a local environment or a Colab-style workflow.

Typical dependencies include:

```bash
uv pip install transformers torch tuned-lens matplotlib pandas numpy jupyter ipykernel seaborn
```

The analysis is written to remain understandable on CPU, with GPU acceleration used only where available.

---

## 10. Repository Layout

The main artifact lives here:

`notebooks/LLM_Interpretability_Lab_Loan_Audit.ipynb`

If you want to go straight to the notebook, open the `notebooks/` folder and select `LLM_Interpretability_Lab_Loan_Audit.ipynb`.

```text
LLM_Interpretability_Lab_Loan_Audit/
├── README.md
└── notebooks/
    └── LLM_Interpretability_Lab_Loan_Audit.ipynb
```

The repository is intentionally minimal so the notebook remains the center of gravity.
